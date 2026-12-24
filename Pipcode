"""Pip v3.5 – Desktop Agent for Windows.  pip install PySide6  |  Ctrl+Space to summon."""
import ast, ctypes, difflib, json, math, operator, os, random, re, subprocess, sys, threading, time, webbrowser, winreg
from ctypes import wintypes
from datetime import datetime, timedelta
from pathlib import Path
from urllib.parse import quote
from PySide6.QtCore import *
from PySide6.QtGui import *
from PySide6.QtWidgets import *
import winsound

HERE = Path(__file__).parent
CONTACTS, TASKS = HERE / "contacts.json", HERE / "reminders.json"
SITES = {"youtube": "youtube.com", "gmail": "mail.google.com", "google": "google.com",
         "github": "github.com", "instagram": "instagram.com", "netflix": "netflix.com",
         "spotify": "open.spotify.com"}
INK, MAIN, DEEP, MINT, CORAL = "#1D1D1F", "#F2F2F2", "#6E6E73", "#1D1D1F", "#1D1D1F"
NO_WINDOW = 0x08000000


class SYSTEM_POWER_STATUS(ctypes.Structure):
    _fields_ = [
        ("ACLineStatus", ctypes.c_byte),
        ("BatteryFlag", ctypes.c_byte),
        ("BatteryLifePercent", ctypes.c_byte),
        ("SystemStatusFlag", ctypes.c_byte),
        ("BatteryLifeTime", ctypes.c_ulong),
        ("BatteryFullLifeTime", ctypes.c_ulong),
    ]


def load(path, default):
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except (OSError, ValueError):
        return default


def numbers(s):
    s = s.replace("half an hour", "30 minutes")
    words = "one two three four five six seven eight nine ten eleven twelve".split()
    for i, w in enumerate(words, 1):
        s = re.sub(rf"\b{w}\b", str(i), s)
    for w, n in (("fifteen", 15), ("twenty", 20), ("thirty", 30), ("forty five", 45)):
        s = s.replace(w, str(n))
    return re.sub(r"\ban? (?=hour|minute|second)", "1 ", s)


DURATION = r"(\d+)\s*(hours?|hrs?|minutes?|mins?|seconds?|secs?)\b"
CLOCK = r"\bat (\d{1,2})(?:[:. ](\d{2}))?\s*(a\.?m\.?|p\.?m\.?)?"


def when(s):
    """Return (datetime, text without the time part), or (None, s)."""
    now = datetime.now()
    found = re.findall(DURATION, s)
    if found:
        secs = sum(int(n) * {"h": 3600, "m": 60, "s": 1}[u[0]] for n, u in found)
        rest = re.sub(rf"(\b(in|for|after)\s+)?{DURATION}(\s+and)?", "", s)
        return now + timedelta(seconds=secs), rest
    m = re.search(CLOCK, s)
    if not m:
        return None, s
    h, mins, ap = int(m[1]), int(m[2] or 0), (m[3] or "")[:1]
    if h > 23 or mins > 59:
        return None, s
    hours = [h % 12 + (12 if ap == "p" else 0)] if ap else [h] if h > 12 else [h, (h + 12) % 24]
    day = 1 if "tomorrow" in s else 0
    options = [now.replace(hour=x, minute=mins, second=0) + timedelta(days=d)
               for x in hours for d in (day, day + 1)]
    return min(o for o in options if o > now), (s[:m.start()] + s[m.end():]).replace("tomorrow", "")


def safe_eval_math(expr):
    ops = {ast.Add: operator.add, ast.Sub: operator.sub, ast.Mult: operator.mul,
           ast.Div: operator.truediv, ast.FloorDiv: operator.floordiv, ast.Mod: operator.mod,
           ast.Pow: operator.pow, ast.USub: operator.neg, ast.UAdd: operator.pos}

    def _eval(node):
        if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
            return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in ops:
            left, right = _eval(node.left), _eval(node.right)
            if isinstance(node.op, ast.Pow) and abs(right) > 100:
                raise ValueError("Exponent too large")
            return ops[type(node.op)](left, right)
        if isinstance(node, ast.UnaryOp) and type(node.op) in ops:
            return ops[type(node.op)](_eval(node.operand))
        raise ValueError("Unsupported")

    return _eval(ast.parse(expr, mode="eval").body)


def try_quick_calc(s):
    clean = re.sub(r"^(?:calc|calculate|what is|what's)\s+", "", s.strip())
    if m := re.fullmatch(r"(\d+(?:\.\d+)?)\s*%\s*of\s*(\d+(?:\.\d+)?)", clean):
        res = (float(m[1]) / 100.0) * float(m[2])
        return f"{m[1]}% of {m[2]} = {res:,.4g}"
    if m := re.fullmatch(r"(-?\d+(?:\.\d+)?)\s*([a-z]+)\s+(?:to|in)\s+([a-z]+)", clean):
        val, u1, u2 = float(m[1]), m[2], m[3]
        aliases = {"cms": "cm", "centimeters": "cm", "feet": "ft", "foot": "ft",
                   "inches": "in", "inch": "in", "meters": "m", "meter": "m",
                   "kms": "km", "kilometers": "km", "mile": "mi", "miles": "mi",
                   "kgs": "kg", "kilograms": "kg", "lb": "lbs", "pounds": "lbs",
                   "celsius": "c", "fahrenheit": "f"}
        u1, u2 = aliases.get(u1, u1), aliases.get(u2, u2)
        if (u1, u2) == ("c", "f"):
            return f"{val:g} °C = {(val * 9 / 5 + 32):.2f} °F"
        if (u1, u2) == ("f", "c"):
            return f"{val:g} °F = {((val - 32) * 5 / 9):.2f} °C"
        factors = {("cm", "ft"): 0.0328084, ("ft", "cm"): 30.48,
                   ("cm", "in"): 0.393701, ("in", "cm"): 2.54,
                   ("m", "ft"): 3.28084, ("ft", "m"): 0.3048,
                   ("km", "mi"): 0.621371, ("mi", "km"): 1.60934,
                   ("kg", "lbs"): 2.20462, ("lbs", "kg"): 0.453592}
        if (u1, u2) in factors:
            return f"{val:g} {u1} = {val * factors[(u1, u2)]:.3g} {u2}"
    math_str = clean.replace("x", "*").replace("×", "*").replace("÷", "/")
    if re.fullmatch(r"[\d\s\.\+\-\*/\(\)%]+", math_str) and any(op in math_str for op in "+-*/%"):
        try:
            res = safe_eval_math(math_str)
            fmt = f"{int(res):,}" if float(res).is_integer() else f"{res:,.4f}".rstrip("0").rstrip(".")
            return f"= {fmt}"
        except Exception:
            return None
    return None


class AudioMeter:
    """Loudness of whatever Windows is playing (0 to 1). Reads the output level only; records nothing."""
    def __init__(self):
        self.meter, self.opened = None, 0.0

    @staticmethod
    def call(obj, index, types, *args):
        table = ctypes.cast(obj, ctypes.POINTER(ctypes.POINTER(ctypes.c_void_p))).contents
        return ctypes.WINFUNCTYPE(ctypes.c_long, ctypes.c_void_p, *types)(table[index])(obj, *args)

    def open(self):
        ole, P = ctypes.windll.ole32, ctypes.c_void_p
        def guid(text):
            g = (ctypes.c_byte * 16)()
            ole.CLSIDFromString(text, ctypes.byref(g))
            return g
        ole.CoInitialize(None)
        enum, dev, meter = P(), P(), P()
        ole.CoCreateInstance(guid("{BCDE0395-E52F-467C-8E3D-C4579291692E}"), None, 23,
                             guid("{A95664D2-9614-4F35-A746-DE8DB63617E6}"), ctypes.byref(enum))
        if not enum:
            return
        self.call(enum, 4, (ctypes.c_int, ctypes.c_int, P), 0, 0, ctypes.byref(dev))
        if dev:
            iid = guid("{C02216F6-8C67-4B5B-9D00-D008E73E0064}")
            self.call(dev, 3, (P, ctypes.c_ulong, P, P), ctypes.byref(iid), 23, None, ctypes.byref(meter))
            self.call(dev, 2, ())
        self.call(enum, 2, ())
        self.meter = meter if meter else None

    def level(self):
        try:
            if time.time() - self.opened > 5:  # follow headphone/speaker changes
                self.opened = time.time()
                if self.meter:
                    self.call(self.meter, 2, ())
                    self.meter = None
                self.open()
            if not self.meter:
                return 0.0
            peak = ctypes.c_float()
            self.call(self.meter, 3, (ctypes.c_void_p,), ctypes.byref(peak))
            return peak.value
        except (OSError, AttributeError):
            return 0.0


class Spring:
    def __init__(self, k=170, damp=18, x=0.0):
        self.x, self.to, self.v, self.k, self.damp = x, x, 0.0, k, damp

    def step(self, dt):
        self.v += ((self.to - self.x) * self.k - self.v * self.damp) * dt
        self.x += self.v * dt
        return self.x


# Every value except smile is per eye: (left, right)
EYE_KEYS = ("w0", "w1", "h0", "h1", "lid0", "lid1", "smile0", "smile1", "tilt0", "tilt1", "y0", "y1")


def eyes(w=1.0, h=1.0, lid=0.0, smile=0.0, tilt=0, y=0):
    """A single number applies to both eyes; a (left, right) tuple makes them differ."""
    out = []
    for v in (w, h, lid, smile, tilt, y):
        out += v if isinstance(v, tuple) else (v, v)
    return tuple(out)


EYES = {
    "calm":      eyes(),
    "curious":   eyes(w=(1.22, 1.06), h=(1.38, .92), lid=(0, .16), y=(-2.4, .6)),
    "hmm":       eyes(w=(1.12, .95), h=(1.3, .8), lid=(0, .5), tilt=(-4, 15), y=(-1.4, 1.4)),
    "wink":      eyes(w=(1.08, 1.2), h=(1.14, 1.0), smile=(.1, .82), y=(-.6, .6)),
    "bored":     eyes(lid=.45),
    "yawn":      eyes(w=1.24, h=.7, lid=.72, smile=.3, y=-1),
    "vibing":    eyes(w=1.15, smile=.82),
    "squished":  eyes(w=1.5, h=.6, lid=.3),
    "dizzy":     eyes(w=1.2, h=1.1),
    "sneeze":    eyes(w=1.25, h=.65, lid=.76, tilt=-14),
    "sleepy":    eyes(lid=.88),
    "happy":     eyes(w=1.2, smile=.55),
    "surprised": eyes(w=1.38, h=1.45),
    "focused":   eyes(w=1.1, h=.85, lid=.22),
    "watching":  eyes(w=1.15, h=1.15, smile=.15),
    "sad":       eyes(lid=.35, tilt=18),
}
ANTICS = {"ball": 3.4, "firefly": 4.6, "hum": 3.8, "sneeze": 2.0, "bubble": 4.5, "mug": 5.0, "book": 6.0}
KEYS = (8, 13, 32, *range(48, 91), *range(186, 192))


class Agent(QWidget):
    hotkey = Signal(str)
    heard = Signal(str)

    def __init__(self):
        super().__init__(None, Qt.FramelessWindowHint | Qt.WindowStaysOnTopHint | Qt.Tool)
        self.setAttribute(Qt.WA_TranslucentBackground)
        self.setFixedSize(460, 124)
        self.entry = QLineEdit(self, placeholderText="Ask Pip")
        self.hint, self.status = QLabel(self), QLabel(self, wordWrap=True)
        self.entry.setGeometry(84, 22, 310, 32)
        self.hint.setGeometry(84, 56, 310, 18)
        self.status.setGeometry(84, 16, 290, 48)
        self.fades = {}
        for w in (self.entry, self.hint, self.status):
            self.fades[w] = QGraphicsOpacityEffect(w, opacity=0)
            w.setGraphicsEffect(self.fades[w])
            w.hide()
        self.entry.returnPressed.connect(self.submit)
        self.entry.textEdited.connect(self.typing)
        self.entry.installEventFilter(self)

        self.sp = {
            **{k: Spring(260 if k[0] in "wh" else 230, 24, 1 if k[0] in "wh" else 0) for k in EYE_KEYS},
            "gx": Spring(420, 32), "gy": Spring(420, 32),
            "power": Spring(130, 21), "morph": Spring(170, 19), "lead": Spring(430, 31),
            "clock": Spring(120, 17), "music": Spring(150, 20), "beat": Spring(520, 30),
            "tall": Spring(240, 25, 56), "lift": Spring(280, 14),
            "squash": Spring(320, 13), "lean": Spring(110, 13),
            "shake": Spring(420, 14), "tuck": Spring(150, 20),
            "slider": Spring(190, 22), "kbd": Spring(180, 22), "tub": Spring(180, 22),
            "paw0": Spring(700, 28), "paw1": Spring(700, 28),
        }

        now = time.time()
        self.state, self.since = "idle", now
        self.prompt = self.msg = self.closing = self.quit_after = self.listening = False
        self.born = self.last = self.touched = now
        self.last_cursor = QCursor.pos()
        self.glance, self.glance_at, self.typed_at, self.scanned = (0, 0), 0.0, 0.0, 0.0
        self.held, self.strikes, self.watching, self.low, self.plugged = set(), 0, False, False, None
        self.prev, self.suggestion, self.backdrop, self.forced, self.dark = 0, "", None, None, False

        self.idle_act, self.idle_until, self.next_idle = "", 0.0, now + 2.8
        self.blink_at, self.blink_until = now + 2.8, 0.0
        self.was_asleep, self.wake_until, self.charge_at, self.force_tuck_until = False, 0.0, 0.0, 0.0
        self.slider_label, self.slider_val, self.est_vol = "", 0, 50
        self.tuck_enabled = True
        self.boot_at, self.quiet_until = 0.0, 0.0
        self.ringing, self.ring_until, self.burst_at, self.bye_at = False, 0.0, 0.0, 0.0
        self.nightcap, self.cap_at, self.blush_until = False, 0.0, 0.0
        self.meter, self.level, self.avg, self.music, self.music_enabled = AudioMeter(), 0.0, 0.0, False, True
        self.loud_since, self.quiet_since, self.beat_at, self.fake_music = 0.0, now, 0.0, 0.0
        self.spin, self.angle, self.dizzy_until, self.press_at = 0.0, None, 0.0, 0.0
        self.antic, self.antic_at, self.next_antic, self.sneezed = "", 0.0, now + 7.0, False

        self.clip_history = []
        self.clipboard = QApplication.clipboard()
        self.clipboard.dataChanged.connect(self.on_clipboard_changed)
        self.on_clipboard_changed()

        rate = QApplication.primaryScreen().refreshRate() or 60
        self.frames = QTimer(self, interval=max(6, int(1000 / rate)), timeout=self.step)
        self.frames.setTimerType(Qt.PreciseTimer)
        self.hider = QTimer(self, singleShot=True, timeout=self.collapse)
        self.ticker = QTimer(self, interval=1000, timeout=self.tick)
        self.ticker.start()
        self.hotkey.connect(self.on_hotkey)
        self.heard.connect(self.on_heard)
        self.tasks, self.apps = load(TASKS, []), {}

        icon = QPixmap(32, 32)
        icon.fill(QColor(MAIN))
        self.tray, self.menu = QSystemTrayIcon(QIcon(icon), self), QMenu()
        self.menu.addAction("Show Pip", self.summon)
        self.menu.addAction("Quit", QApplication.quit)
        self.tray.setContextMenu(self.menu)
        self.tray.show()
        self.apply_theme()
        threading.Thread(target=self.find_apps, daemon=True).start()
        threading.Thread(target=self.watch_keys, daemon=True).start()

    def on_clipboard_changed(self):
        txt = self.clipboard.text().strip()
        if txt and (not self.clip_history or self.clip_history[0] != txt):
            self.clip_history.insert(0, txt)
            self.clip_history = self.clip_history[:8]

    # ---- theme
    def apply_theme(self):
        dark = self.forced
        if dark is None:
            try:
                path = r"Software\Microsoft\Windows\CurrentVersion\Themes\Personalize"
                with winreg.OpenKey(winreg.HKEY_CURRENT_USER, path) as key:
                    dark = winreg.QueryValueEx(key, "AppsUseLightTheme")[0] == 0
            except OSError:
                dark = False
        self.dark = dark
        self.ink, self.body = ("#F2F2F2", "#161618") if dark else ("#1D1D1F", "#F2F2F2")
        style = f"background:transparent;border:none;color:{self.ink};font-family:'Segoe UI Variable Text','Segoe UI';"
        self.entry.setStyleSheet(style + "font-size:14px;")
        self.status.setStyleSheet(style + "font-size:12px;")
        self.hint.setStyleSheet(style.replace(self.ink, "#8E8E93") + "font-size:11px;")

    def set_windows_theme(self, dark=True):
        val = 0 if dark else 1
        key_path = r"Software\Microsoft\Windows\CurrentVersion\Themes\Personalize"
        try:
            with winreg.OpenKey(winreg.HKEY_CURRENT_USER, key_path, 0, winreg.KEY_SET_VALUE) as key:
                winreg.SetValueEx(key, "AppsUseLightTheme", 0, winreg.REG_DWORD, val)
                winreg.SetValueEx(key, "SystemUsesLightTheme", 0, winreg.REG_DWORD, val)
            return True
        except OSError:
            return False

    def theme(self, s):
        if m := re.match(r"system (dark|light) (mode|theme)$", s):
            ok = self.set_windows_theme(dark=(m[1] == "dark"))
            self.forced = None
            self.apply_theme()
            self.finish("theme", f"Windows {m[1]} mode" if ok else "Could not change Windows theme.")
            return True
        if m := re.match(r"(dark|light|auto) (mode|theme)$", s):
            self.forced = {"dark": True, "light": False, "auto": None}[m[1]]
            self.apply_theme()
            self.finish("theme", f"{m[1].title()} mode")
            return True
        return False

    # ---- behaviour
    def play(self, state):
        self.state, self.since = state, time.time()
        self.touched = time.time()
        if state == "charge":
            self.charge_at = time.time()
            self.hop(1.7)
            QTimer.singleShot(430, lambda: self.hop(1.45))
        else:
            self.hop(1 if state in ("wave", "done", "app") else .45)

    def hop(self, power=1.0):
        self.sp["squash"].v += 2.6 * power

        def jump():
            self.sp["lift"].v -= 190 * power
            self.sp["squash"].v -= 3.4 * power
        QTimer.singleShot(90, jump)

    def on_hotkey(self, what):
        if what == "failed":
            self.summon()
            self.react("error", "Both shortcuts are taken.", hide=0)
        elif self.isVisible() and not self.closing:
            self.dismiss()
        else:
            self.summon()

    def hush(self):
        """Put the keyboard away so it can't cover an animation."""
        self.typed_at, self.quiet_until = 0.0, time.time() + .5
        kbd = self.sp["kbd"]
        kbd.x = kbd.v = kbd.to = 0.0

    def summon(self):
        fresh = not self.isVisible() or self.closing
        if not self.isVisible():
            self.move(QApplication.primaryScreen().availableGeometry().topLeft())
            self.born = self.last = time.time()
            self.show()
        self.closing = False
        self.hush()
        self.frames.start()
        if not fresh:
            self.sp["power"].to = 1
            return self.play("wave")
        now = self.boot_at = self.touched = time.time()
        self.next_antic = now + 7
        for name, value in (("power", 1), ("lid0", .95), ("lid1", .95)):
            self.sp[name].x, self.sp[name].v, self.sp[name].to = value, 0.0, value
        QTimer.singleShot(700, lambda: None if self.closing or self.msg or self.prompt else self.play("wave"))

    def dismiss(self, quit_after=False):
        if self.isVisible() and not self.closing:
            self.collapse()
            self.closing, self.quit_after, self.bye_at = True, quit_after, time.time()
            self.antic, self.nightcap, self.ringing = "", False, False
            self.hop(.5)
            self.hush()

    def snap(self):
        """One blurred picture of what is behind, taken as the island opens."""
        if self.sp["morph"].x < .1:
            shot = QApplication.primaryScreen().grabWindow(0, self.x() + 16, self.y() + 12, 400, 72)
            small = shot.scaled(shot.width() // 4, shot.height() // 4, Qt.IgnoreAspectRatio, Qt.SmoothTransformation)
            small = small.scaled(shot.width() // 22, shot.height() // 22, Qt.IgnoreAspectRatio, Qt.SmoothTransformation)
            self.backdrop = small.scaled(shot.size(), Qt.IgnoreAspectRatio, Qt.SmoothTransformation)

    def open_prompt(self):
        self.snap()
        self.prompt, self.msg = True, False
        self.hider.stop()
        self.entry.clear()
        self.hint.clear()
        self.suggestion = ""
        self.play("typing")
        self.entry.show()
        self.activateWindow()
        ctypes.windll.user32.SetForegroundWindow(int(self.winId()))
        self.entry.setFocus()

    def collapse(self):
        self.prompt = self.msg = False
        if self.state in ("typing", "listening", "alarm", "slider"):
            self.state = "idle"

    def react(self, state, text, hide=3500):
        self.boot_at = 0.0
        self.snap()
        self.play(state)
        self.prompt, self.msg = False, True
        self.status.setText(text)
        self.hider.stop()
        if hide:
            self.hider.start(hide)

    def show_slider(self, label, value):
        self.slider_label = label
        self.slider_val = max(0, min(100, int(value)))
        self.sp["slider"].to = self.slider_val
        self.react("slider", "", hide=3000)

    def finish(self, state, text):
        self.react(state, text)
        if state not in ("media", "volume", "slider", "charge"):
            QTimer.singleShot(1400, lambda: self.play("done") if self.state == state else None)

    def strike(self):
        self.strikes += 1
        self.sp[f"paw{self.strikes % 2}"].v += 75
        self.sp["lift"].v -= 8

    def typing(self, text):
        self.strike()
        options = [
            "volume 40", "brightness 70", "test slider", "test charge", "test yawn",
            "test wink", "test hmm", "test curious", "test tuck",
            "test play", "test ball", "test firefly", "test hum", "test sneeze", "test bubble", "test mug", "test book", "tuck on", "tuck off", "test music", "test dizzy", "music on", "music off", "test ring", "good night", "thanks",
            "play", "pause", "next", "previous", "mute", "volume up", "volume down",
            "new tab", "close tab", "reopen tab", "next tab", "previous tab", "refresh",
            "screenshot", "lock", "sleep", "battery", "wifi", "bluetooth",
            "snap left", "snap right", "maximize", "minimize", "minimize all",
            "word count", "clean clipboard", "search this", "clip history",
            "open latest download", "find ", "open downloads", "open desktop", "empty recycle bin",
            "show reminders", "cancel", "dark mode", "light mode", "auto mode",
            "system dark mode", "system light mode",
            "set a timer for 5 minutes", "remind me to ",
        ] + [f"open {a}" for a in self.apps]
        t = text.lower()
        self.suggestion = next((o for o in options if t and o.startswith(t) and o != t), "")
        self.hint.setText(f"{self.suggestion}    Tab" if self.suggestion else "")

    def sense(self, now):
        """Keys are only checked for being down, never recorded."""
        user = ctypes.windll.user32
        keys = set() if self.prompt else {k for k in KEYS if user.GetAsyncKeyState(k) & 0x8000}
        # Shortcuts such as Ctrl+Space are not typing
        shortcut = now < self.quiet_until or user.GetAsyncKeyState(0x11) & 0x8000 or user.GetAsyncKeyState(0x12) & 0x8000
        fresh, self.held = keys - self.held, keys
        if not shortcut:
            for _ in fresh:
                self.strike()
        if keys and not shortcut:
            self.typed_at = self.touched = now
        if (fg := user.GetForegroundWindow()) != int(self.winId()):
            self.prev = fg
        if now - self.scanned > 1.2:
            self.scanned = now
            title = ctypes.create_unicode_buffer(300)
            user.GetWindowTextW(self.prev, title, 300)
            self.watching = any(n in title.value.lower() for n in
                                ("youtube", "netflix", "prime video", "hotstar", "vlc", "media player", "twitch"))
            st = SYSTEM_POWER_STATUS()
            ctypes.windll.kernel32.GetSystemPowerStatus(ctypes.byref(st))
            ac = st.ACLineStatus == 1
            if ac and self.plugged is False:
                self.play("charge")
            self.plugged, self.low = ac, not ac and st.BatteryLifePercent <= 20
            self.apply_theme()

    def mood(self, now, dist):
        s = self.state
        if self.closing:
            return "happy"
        if now < self.blush_until:
            return "vibing"
        if self.nightcap:
            return "yawn" if now - self.cap_at < 2 else "sleepy"
        if self.press_at and now - self.press_at > .2:
            return "squished"
        if now < self.dizzy_until:
            return "dizzy"
        if now < self.wake_until:
            return "surprised"
        # Explicit idle/test expressions take priority when Pip is idle
        if now < self.idle_until and self.idle_act in EYES and not (self.prompt or self.msg):
            return self.idle_act
        if s in ("done", "charge", "wave", "media", "app") or (dist < 34 and not self.msg):
            return "happy"
        if s in ("error", "alarm", "listening"):
            return {"error": "sad", "alarm": "surprised", "listening": "curious"}[s]
        if self.prompt or now - self.typed_at < 1.2:
            return "focused"
        if self.watching:
            return "watching"
        if self.music:
            return "vibing"
        idle_for = now - self.touched
        sleep_after = 9.0 if self.low else 21.0  # low battery: dozes off sooner, can still be woken
        if idle_for >= sleep_after:
            return "sleepy"
        if idle_for >= sleep_after - 3:
            return "yawn"
        if dist < 220:
            return "curious"
        return "bored" if idle_for > 10 else "calm"

    def step(self):
        now = time.time()
        dt, self.last = min(.033, now - self.last), now
        self.sense(now)
        if self.state not in ("idle", "typing", "listening", "alarm", "slider") and now - self.since > 2.6:
            self.state = "typing" if self.prompt else "idle"

        gpos = QCursor.pos()
        moved = (gpos - self.last_cursor).manhattanLength() > 2
        self.last_cursor = gpos

        cur = self.mapFromGlobal(gpos)
        dx, dy = cur.x() - 45, cur.y() - 40
        dist = math.hypot(dx, dy)
        hover_corner = cur.x() < 95 and cur.y() < 85
        # Only reset idle timer when cursor actually moves
        if moved:
            self.touched = now

        # Corner tuck on video (or force_tuck during test tuck)
        forced_tuck = now < self.force_tuck_until
        should_tuck = (forced_tuck or (self.tuck_enabled and self.watching and not hover_corner)) and not (self.prompt or self.msg or self.listening)
        self.sp["tuck"].to = 1.0 if should_tuck else 0.0

        # Music: needs 1.5 s of steady sound to start, 2 s of silence to stop
        self.level = abs(math.sin(now * 6.3)) ** 3 * .7 if now < self.fake_music else self.meter.level()
        if self.level > .01:
            self.quiet_since = now
            self.loud_since = self.loud_since or now
        elif now - self.quiet_since > .5:
            self.loud_since = 0.0
        if now < self.fake_music or (self.music_enabled and self.loud_since and now - self.loud_since > 1.5):
            self.music = not self.watching
        elif now - self.quiet_since > 2 or not self.music_enabled or self.watching:
            self.music = False
        if self.music:
            self.touched = now
            if self.level > max(.05, self.avg * 1.18) and now - self.beat_at > .28 and not self.sp["morph"].to:
                self.beat_at = now
                self.sp["lift"].v -= 85
                self.sp["squash"].v += 1.3
        self.avg += (self.level - self.avg) * min(1, dt * 3)

        # Circle the cursor around Pip about twice to make it dizzy
        if 14 < dist < 150 and not self.prompt:
            angle = math.atan2(dy, dx)
            if self.angle is not None:
                self.spin += (angle - self.angle + math.pi) % math.tau - math.pi
            self.angle = angle
        else:
            self.angle = None
        self.spin *= max(0, 1 - dt * .55)
        if abs(self.spin) > 9 and now > self.dizzy_until + 1:
            self.dizzy_until, self.spin = now + 2.6, 0.0
            self.sp["shake"].v += 250

        if self.nightcap and (self.prompt or (moved and now - self.cap_at > 3)):
            self.nightcap, self.touched = False, now
        if self.ringing and now >= self.ring_until:  # alarm over: burst back into eyes
            self.ringing, self.burst_at, self.wake_until = False, now, now + .9
            self.hop(1.5)

        # Clock face while a timer runs; hover to peek at the eyes
        clock = bool(self.timer()) and dist >= 34 and not (self.prompt or self.msg or self.listening
                                                           or now < self.dizzy_until or self.press_at)
        clock = self.ringing or (clock and now - self.burst_at > 1.2)
        self.sp["clock"].to = 1.0 if clock else 0.0
        if self.timer() or self.ringing:
            self.touched = now

        mood = self.mood(now, dist)
        asleep = mood == "sleepy"
        if self.was_asleep and not asleep:
            self.wake_until = now + 0.7
            self.sp["shake"].v += 420
            self.hop(0.6)
        self.was_asleep = asleep

        # Side antics: little things Pip does by itself
        free = (self.state == "idle" and not (self.prompt or self.msg or self.listening or should_tuck or asleep or self.closing or self.nightcap or now < self.blush_until
                or self.watching or self.music or clock or self.press_at or now < self.dizzy_until) and now - self.typed_at > 1.5 and mood not in ("yawn", "surprised"))
        if self.antic and (not free or now - self.antic_at > ANTICS[self.antic]):
            self.antic, self.next_antic = "", now + random.uniform(7, 13)
        if not self.antic and free and now > self.next_antic and now - self.touched < 11:
            self.start_antic(random.choice(list(ANTICS)))
        if self.antic:
            self.next_idle = now + 1.5

        # Small expressions when idle & awake
        if (now > self.next_idle and self.state == "idle"
                and not (self.prompt or self.msg or asleep or should_tuck or mood == "yawn")):
            act = random.choice(["wink", "hmm", "curious", "hop", "stretch", "glance_side"])
            self.next_idle = now + random.uniform(2.5, 4.5)
            if act in ("wink", "hmm", "curious"):
                self.idle_act = act
                self.idle_until = now + (0.65 if act == "wink" else random.uniform(1.4, 2.2))
            elif act == "hop":
                self.hop(0.75)
            elif act == "stretch":
                self.sp["squash"].v -= 2.8
                self.idle_act, self.idle_until = "happy", now + 1.0
            elif act == "glance_side":
                self.glance = random.choice([(6, -1), (-5, 0), (4, -3), (5, 2)])
                self.glance_at = now + 1.8

        # Organic randomized blinking (with occasional double-blink)
        if now > self.blink_at:
            self.blink_until = now + 0.12
            self.blink_at = now + (0.24 if random.random() < 0.2 else random.uniform(2.4, 5.2))

        if now > self.glance_at:
            self.glance_at = now + random.uniform(1.6, 4.2)
            self.glance = random.choice([(0, 0), (0, 0), (5, 0), (5, 3), (-4, 0), (3, -3)])

        n = max(60, dist)
        gx, gy = (dx / n * 5, dy / n * 4) if dist < 700 else self.glance
        if mood == "focused":
            gx, gy = 4 + math.sin(now * 5) * 1.5, 2.5
        elif mood == "watching":
            gx, gy = 3 + math.sin(now * .8), 2.5
        elif mood == "yawn":
            gx, gy = 0, -2.5

        sp = self.sp
        lean, stretch = None, -0.2 if mood == "yawn" else 0.0
        if self.antic:
            u = (now - self.antic_at) / ANTICS[self.antic]
            if self.antic in ("ball", "firefly"):
                ox, oy = self.antic_pos(u, now)
                gx, gy = min(5, ox / 10), max(-4, min(4, oy / 5))
                mood = "happy" if self.antic == "ball" and u > .75 else "curious"
            elif self.antic == "hum":
                mood, gx, gy, lean = "happy", 2, -1, math.sin(now * 5) * 9
            elif self.antic == "bubble":
                mood, gx, gy = ("focused", 4, 0) if u < .75 else ("surprised", 4, -3)
            elif self.antic == "mug":
                mood, gx, gy = ("vibing", 2, 2) if .3 < u < .7 else ("calm", 4, 3)
            elif self.antic == "book":
                mood, gx, gy = "focused" if u < .85 else "happy", math.sin(now * 2.4) * 3.5, 4
            elif u < .5:  # sneeze build-up
                mood, gx, gy, stretch = "sneeze", 0, -3.5, -0.16 * u * 2
            else:
                mood, gx, gy = "surprised" if u > .62 else "sneeze", 2, 2
                if not self.sneezed:
                    self.sneezed = True
                    sp["squash"].v += 5
                    sp["shake"].v += 300
                    self.hop(.5)
        for name, value in zip(EYE_KEYS, EYES[mood]):
            sp[name].to = value
        if mood == "vibing":
            lean, gx, gy = math.sin(now * 3.4) * 8, math.sin(now * 3.4) * 2, 0
        if mood == "dizzy":
            lean = math.sin(now * 9) * 12
        sp["squash"].to = .24 if mood == "squished" else stretch
        sp["gx"].to, sp["gy"].to, sp["lean"].to = gx, gy, gx * 1.8 if lean is None else lean
        sp["morph"].to = 1 if self.prompt or self.msg or self.state in ("listening", "slider") else 0
        sp["lead"].to = sp["morph"].to
        sp["music"].to = 1.0 if self.music and not (sp["morph"].to or clock) else 0.0
        sp["beat"].to = self.level
        sp["tall"].to = 74 if self.prompt and self.suggestion else 56
        sp["kbd"].to = now - self.typed_at < 1.2 and not (sp["morph"].to or clock)
        sp["tub"].to = mood == "watching" and not sp["morph"].to and not sp["kbd"].to and not (should_tuck or clock)

        for spring in sp.values():
            spring.step(dt / 2)
            spring.step(dt / 2)

        for w, on in ((self.entry, self.prompt), (self.hint, self.prompt),
                      (self.status, self.msg and self.state not in ("listening", "slider"))):
            fx = self.fades[w]
            goal = 1 if on and sp["morph"].x > .75 else 0
            fx.setOpacity(fx.opacity() + (goal - fx.opacity()) * min(1, dt * 16))
            w.setVisible(on or fx.opacity() > .05)

        if self.closing and now - self.bye_at > 1.7:
            sp["power"].x = sp["power"].v = sp["power"].to = 0
            self.frames.stop()
            self.hide()
            if self.quit_after:
                QApplication.quit()
        self.update()

    # ---- input
    def shape(self):
        m = max(0, self.sp["morph"].x)
        tuck = self.sp["tuck"].x
        grow = self.sp["clock"].x * max(0, 1 - m)
        thin = max(-5, min(7, self.sp["morph"].v * 1.6))
        h = 54 + (self.sp["tall"].x - 54) * min(1, m) - thin + 10 * grow
        return QRectF(
            16 - 45 * tuck + self.sp["shake"].x * 0.4,
            12 - 6 * tuck + self.sp["lift"].x * .4 * max(0, 1 - m),
            58 + 342 * m + 10 * grow,
            h,
        )

    def mousePressEvent(self, e):
        if not self.closing and self.shape().adjusted(-12, -12, 12, 12).contains(e.position()):
            self.press_at = time.time()
            self.sp["squash"].v += 3

    def mouseReleaseEvent(self, e):
        if not self.press_at:
            return
        held, self.press_at = time.time() - self.press_at, 0.0
        if held > .35:  # it was a squish, so spring back instead of opening
            self.sp["squash"].v -= 5
            self.hop(.7)
        elif not (self.prompt and e.position().x() > 80):
            self.collapse() if self.prompt or self.msg else self.open_prompt()

    def mouseDoubleClickEvent(self, e):
        if self.shape().adjusted(-12, -12, 12, 12).contains(e.position()):
            self.listen()

    def changeEvent(self, e):
        if e.type() == QEvent.ActivationChange and not self.isActiveWindow() and self.prompt:
            self.collapse()

    def keyPressEvent(self, e):
        if e.key() == Qt.Key_Escape:
            self.collapse() if self.prompt or self.msg else self.dismiss()

    def eventFilter(self, obj, e):
        if e.type() == QEvent.KeyPress and e.key() == Qt.Key_Tab and self.suggestion:
            self.entry.setText(self.suggestion)
            return True
        return False

    # ---- drawing
    def paintEvent(self, _):
        p = QPainter(self)
        p.setRenderHints(QPainter.Antialiasing | QPainter.SmoothPixmapTransform)
        v = {k: s.x for k, s in self.sp.items()}
        now = time.time()
        T, t, m = now - self.born, now - self.since, max(0, min(1, v["morph"]))
        tuck = max(0, min(1, v["tuck"]))
        p.setOpacity(1.0 - 0.62 * tuck)

        r = self.shape()
        bye = now - self.bye_at if self.closing else 0.0
        if bye > .9:
            return self.draw_tv_off(p, r, bye - .9)
        boot = (now - self.boot_at) / .55
        if boot < 1:  # the goodbye in reverse: dot, line, Pip
            return self.draw_tv_off(p, r, .499 * (1 - max(0, boot)))
        if self.ringing:
            swing = math.sin(now * 42) * (1 if now % .7 < .5 else .25)  # ring, pause, ring
            p.translate(r.center().x() + swing * 3, r.center().y())
            p.rotate(swing * 9)
            p.translate(-r.center().x(), -r.center().y())
        rad, cx, cy = r.height() / 2, r.x() + 29, r.center().y()
        on = max(0, v["power"])
        p.translate(cx, cy)
        p.scale(max(.05, min(1, on * 2)), max(.04, min(1.05, on * 2 - 1)))
        breathe = math.sin(T * (1.2 if self.was_asleep else 2.4)) * (.028 if self.was_asleep else .018)
        sq = (v["squash"] + breathe) * (1 - m)
        p.rotate(v["lean"] * (1 - m) * .6)
        p.scale(1 + sq, 1 - sq)
        p.translate(-cx, -cy)

        p.setPen(Qt.NoPen)
        for i in range(8, 0, -1):
            p.setBrush(QColor(0, 0, 0, 6))
            p.drawRoundedRect(r.adjusted(-i, -i + 4, i, i + 4), rad + i, rad + i)

        path = QPainterPath()
        path.addRoundedRect(r, rad, rad)
        ahead = min(30, (v["lead"] - v["morph"]) * 342)
        if ahead > 4:  # a droplet runs ahead and the body flows after it
            size = r.height() * .44
            hx = min(442 - size, r.right() + ahead - size)
            neck = QPainterPath(QPointF(r.right() - rad, r.top()))
            neck.quadTo(r.right(), cy - size * .75, hx, cy - size)
            neck.lineTo(hx, cy + size)
            neck.quadTo(r.right(), cy + size * .75, r.right() - rad, r.bottom())
            head = QPainterPath()
            head.addEllipse(QPointF(hx, cy), size, size)
            path = path.united(neck).united(head)
        p.save()
        p.setClipPath(path)
        fill = QColor(self.body)
        if self.backdrop and m > .02:
            p.drawPixmap(QRectF(10, 9, 412, 78), self.backdrop, QRectF(self.backdrop.rect()))
            fill.setAlpha(int(255 - 70 * m))
        p.fillPath(path, fill)
        shine = QLinearGradient(r.topLeft(), r.bottomLeft())
        shine.setColorAt(0, QColor(255, 255, 255, 40 if self.dark else 190))
        shine.setColorAt(.55, QColor(255, 255, 255, 0))
        p.fillRect(r, shine)
        p.restore()

        p.setBrush(Qt.NoBrush)
        p.setPen(QPen(QColor(255, 255, 255, 60) if self.dark else QColor(0, 0, 0, 35), 1.2))
        p.drawPath(path)

        clock = max(0, min(1, v["clock"]))
        lean_in = max(-4, min(30, ahead * .55))  # eyes lead the way
        if clock < .95:
            p.save()
            p.setOpacity(p.opacity() * (1 - clock))
            p.translate(cx + lean_in + 5 * clock, cy)
            p.rotate(clock * 200)  # eyes spin and shrink into the hub
            p.scale(1 - clock * .85, 1 - clock * .85)
            p.translate(-cx, -cy)
            self.face(p, v, cx, cy, T, now)
            p.restore()
        if clock > .02:
            self.draw_clock(p, r, clock, now)

        if m < .99:
            p.save()
            p.setClipPath(path)
            p.setOpacity(1 - m)
            line = QColor(255, 255, 255, 20) if self.dark else QColor(0, 0, 0, 20)
            for i in range(int(r.height() // 3) + 1):
                p.fillRect(QRectF(r.x(), r.y() + i * 3, r.width(), 1), line)
            y = r.y() - 18 + (T * 26) % (r.height() + 36)
            band = QLinearGradient(0, y, 0, y + 18)
            for stop, alpha in ((0, 0), (.5, 34), (1, 0)):
                band.setColorAt(stop, QColor(255, 255, 255, alpha) if self.dark else QColor(0, 0, 0, alpha))
            p.fillRect(QRectF(r.x(), y, r.width(), 18), band)

            ct = now - self.charge_at
            if 0 < ct < 0.9:
                prog = ct / 0.9
                sx = r.x() - 16 + prog * (r.width() + 32)
                surge = QLinearGradient(sx, 0, sx + 16, 0)
                col = QColor(255, 255, 255, 195) if self.dark else QColor(29, 29, 31, 130)
                surge.setColorAt(0, QColor(col.red(), col.green(), col.blue(), 0))
                surge.setColorAt(.5, col)
                surge.setColorAt(1, QColor(col.red(), col.green(), col.blue(), 0))
                p.fillRect(QRectF(sx, r.y(), 16, r.height()), surge)

            p.fillRect(r, QColor(128, 128, 128, int(5 + 5 * math.sin(T * 47))))
            p.restore()

        self.extras(p, v, cx, cy, T, t, now, m)
        self.draw_moments(p, r, cx, cy, now, bye)

    def face(self, p, v, cx, cy, T, now):
        ink = QColor(self.ink)
        blink = .1 if now < self.blink_until else 1.0
        charge_flash = 0 < (now - self.charge_at) < 0.5

        for i, side in enumerate((-1, 1)):
            x, y = cx + side * 9 + v["gx"], cy - 1 + v["gy"] + v[f"y{i}"]
            w = 4.2 * max(.3, v[f"w{i}"])
            h = 6.4 * max(.3, v[f"h{i}"]) * blink
            if now < self.dizzy_until:
                swirl = QPainterPath(QPointF(x, y))
                for n in range(1, 40):
                    a = n * .36 + now * 12 * side
                    swirl.lineTo(x + math.cos(a) * n * .14, y + math.sin(a) * n * .14)
                p.setBrush(Qt.NoBrush)
                p.setPen(QPen(ink, 1.5, Qt.SolidLine, Qt.RoundCap))
                p.drawPath(swirl)
                continue
            eye = QPainterPath()
            eye.addEllipse(QPointF(x, y), w, h)
            lid = QPainterPath()
            lid.addRect(QRectF(-w * 2, -h + 2 * h * max(0, v[f"lid{i}"]), w * 4, h * 3))
            eye = eye.intersected(QTransform().translate(x, y).rotate(side * v[f"tilt{i}"]).map(lid))
            smile = v[f"smile{i}"]
            if smile > .03:
                cut = QPainterPath()
                cut.addEllipse(QRectF(x - w * 1.3, y + h - 2 * h * smile, w * 2.6, h * 2))
                eye = eye.subtracted(cut)
            if self.dark or charge_flash:
                glow = QColor(ink)
                glow.setAlpha(135 if charge_flash else 45)
                p.setPen(QPen(glow, 6 if charge_flash else 4))
                p.setBrush(Qt.NoBrush)
                p.drawPath(eye)
            p.setPen(Qt.NoPen)
            p.setBrush(ink)
            p.drawPath(eye)
        yawning = max(0, -v["squash"] - .06)  # tiny mouth that opens with the stretch
        if yawning > 0 and self.sp["squash"].to < 0:
            p.drawEllipse(QPointF(cx + v["gx"], cy + 13), 2 + yawning * 9, 1 + yawning * 22)
        if self.watching and v["tub"] > .5:
            p.drawEllipse(QPointF(cx + v["gx"], cy + 11), 2, .8 + abs(math.sin(T * 8)) * 1.6)

    def extras(self, p, v, cx, cy, T, t, now, m):
        ink, body = QColor(self.ink), QColor(self.body)
        base = p.opacity()
        edge = QPen(QColor(128, 128, 134), 1)
        p.setPen(edge)
        if v["kbd"] > .02:
            p.setOpacity(base * min(1, v["kbd"]))
            p.setBrush(body)
            p.drawRoundedRect(QRectF(cx - 20, cy + 26, 40, 11), 4, 4)
            for i in range(8):
                p.fillRect(QRectF(cx - 16 + i * 4.2, cy + 30, 2.8, 2.8),
                           ink if i == self.strikes * 3 % 8 else QColor(150, 150, 156))
            for i, side in enumerate((-1, 1)):
                p.drawEllipse(QPointF(cx + side * 12, cy + 25 + v[f"paw{i}"]), 4.5, 3.8)
        if v["tub"] > .02:
            p.setOpacity(base * min(1, v["tub"]))
            p.setBrush(body)
            p.drawPolygon(QPolygonF([QPointF(cx + a, cy + b) for a, b in ((12, 13), (30, 13), (27, 32), (15, 32))]))
            for a in (15, 21, 27):
                p.drawEllipse(QPointF(cx + a, cy + 12), 3.6, 3.3)
            k = max(0, math.sin(T * 2.5))
            p.drawEllipse(QPointF(cx + 14 - 13 * k, cy + 15 - 4 * k), 4, 3.6)
        p.setOpacity(base)
        if m < .2:
            self.draw_antics(p, cx, cy, now, base)
        p.setOpacity(base)
        if v["music"] > .02:
            self.draw_music(p, v, cx, cy, now, base * min(1, v["music"]))
        if now < self.dizzy_until:
            p.setPen(Qt.NoPen)
            for i in range(3):
                a = now * 6 + i * math.tau / 3
                p.setBrush(QColor(255, 196, 80))
                p.drawEllipse(QPointF(cx + 22 * math.cos(a), cy - 23 + 6 * math.sin(a)), 2.6, 2.6)
        p.setOpacity(base)

        if m > .8 and not self.prompt:
            if self.state == "slider":
                p.setPen(ink)
                p.setFont(QFont("Segoe UI Variable Text", 10, QFont.Medium))
                p.drawText(QRectF(84, cy - 12, 74, 24), Qt.AlignVCenter | Qt.AlignLeft, self.slider_label)
                track = QRectF(162, cy - 3.5, 185, 7)
                p.setPen(Qt.NoPen)
                p.setBrush(QColor(255, 255, 255, 38) if self.dark else QColor(0, 0, 0, 26))
                p.drawRoundedRect(track, 3.5, 3.5)
                fill_w = max(7.0, 185.0 * max(0.0, min(100.0, v["slider"])) / 100.0)
                p.setBrush(ink)
                p.drawRoundedRect(QRectF(162, cy - 3.5, fill_w, 7), 3.5, 3.5)
                p.setPen(ink)
                p.drawText(QRectF(354, cy - 12, 46, 24), Qt.AlignVCenter | Qt.AlignRight, f"{self.slider_val}%")
            else:
                p.setPen(Qt.NoPen)
                p.setBrush(ink)
                if self.state in ("listening", "media", "volume"):
                    for i in range(5):
                        h = 4 + abs(math.sin(t * 8 + i * 1.3)) * 18
                        p.drawRoundedRect(QRectF(380 + i * 6, cy - h / 2, 3, h), 1.5, 1.5)
                elif self.state == "done":
                    p.setPen(QPen(ink, 2.6, Qt.SolidLine, Qt.RoundCap, Qt.RoundJoin))
                    p.drawPolyline(QPolygonF([QPointF(382, cy), QPointF(387, cy + 5), QPointF(397, cy - 6)]))

    # ---- side antics
    def start_antic(self, name):
        self.antic, self.antic_at, self.sneezed = name, time.time(), False

    def antic_pos(self, u, now):
        """Where the ball or firefly is, relative to Pip's centre."""
        if self.antic == "ball":
            bounce = abs(math.sin(u * math.pi * 4)) * 30 * (1 - u * .55)
            return 46 + 26 * math.sin(u * math.pi * 1.5), 16 - bounce
        t = now - self.antic_at
        away = max(0, u - .8) * 260
        return 56 + 18 * math.sin(t * 2.1) + 7 * math.sin(t * 5.3) + away, 9 * math.sin(t * 3.2) - away * .2

    def stroke(self, p, path, width=1.8):
        """Outlined in the body colour so it shows on light and dark wallpapers."""
        p.setBrush(Qt.NoBrush)
        for colour, extra in ((self.body, 3), (self.ink, 0)):
            p.setPen(QPen(QColor(colour), width + extra, Qt.SolidLine, Qt.RoundCap, Qt.RoundJoin))
            p.drawPath(path)

    def draw_antics(self, p, cx, cy, now, base):
        if self.was_asleep and self.sp["tuck"].x < .5 and self.sp["clock"].x < .3:  # drifting z's
            for i in range(3):
                k = (now * .35 + i / 3) % 1
                x, y, z = cx + 34 + 26 * k, cy + 6 - 28 * k, 3 + 4 * k
                path = QPainterPath(QPointF(x, y))
                for px, py in ((x + z, y), (x, y + z), (x + z, y + z)):
                    path.lineTo(px, py)
                p.setOpacity(base * math.sin(k * math.pi))
                self.stroke(p, path, 1.5)
        if not self.antic:
            return
        u = max(0, min(1, (now - self.antic_at) / ANTICS[self.antic]))
        fade = base * max(0, min(1, u * 8, (1 - u) * 6))
        p.setOpacity(fade)
        if self.antic in ("ball", "firefly"):
            ox, oy = self.antic_pos(u, now)
            at = QPointF(cx + ox, cy + oy)
            p.setPen(Qt.NoPen)
            if self.antic == "firefly":
                glow = QRadialGradient(at, 11)
                glow.setColorAt(0, QColor(255, 196, 80, int(150 + 90 * math.sin(now * 9))))
                glow.setColorAt(1, QColor(255, 196, 80, 0))
                p.setBrush(glow)
                p.drawEllipse(at, 11, 11)
            p.setPen(QPen(QColor(128, 128, 134), 1))
            p.setBrush(QColor(self.body))
            r = 5.5 if self.antic == "ball" else 2.4
            p.drawEllipse(at, r, r)
        elif self.antic == "hum":
            for i in range(3):
                k = (u * 2.4 + i / 3) % 1
                x, y = cx + 36 + 30 * k + math.sin(k * 7 + i) * 3, cy + 8 - 28 * k
                path = QPainterPath()
                path.addEllipse(QPointF(x, y), 2.3, 1.8)
                path.moveTo(x + 2.3, y)
                path.lineTo(x + 2.3, y - 9)
                path.lineTo(x + 6, y - 6)
                p.setOpacity(fade * math.sin(k * math.pi))
                self.stroke(p, path, 1.4)
        elif self.antic == "bubble":
            p.setPen(Qt.NoPen)
            p.setBrush(QColor(self.ink))
            p.drawEllipse(QPointF(cx + 5, cy + 12), 2.6, 2.6)
            grow = min(1, u / .75)
            at = QPointF(cx + 14 + 34 * grow, cy + 12 - 8 * grow + math.sin(now * 6) * grow * 1.5)
            size = 3 + 13 * grow
            if u < .75:
                ring = QPainterPath()
                ring.addEllipse(at, size, size)
                self.stroke(p, ring, 1.4)
                shine = QPainterPath()
                shine.arcMoveTo(QRectF(at.x() - size * .6, at.y() - size * .6, size * 1.2, size * 1.2), 100)
                shine.arcTo(QRectF(at.x() - size * .6, at.y() - size * .6, size * 1.2, size * 1.2), 100, 60)
                self.stroke(p, shine, 1.2)
            elif u < .85:  # pop
                k = (u - .75) / .1
                for i in range(8):
                    a = i * math.tau / 8
                    ray = QPainterPath(at + QPointF(math.cos(a), math.sin(a)) * (size + 5 * k))
                    ray.lineTo(at + QPointF(math.cos(a), math.sin(a)) * (size + 4 + 8 * k))
                    self.stroke(p, ray, 1.5)
        elif self.antic == "mug":
            lift = max(0, min(1, (u - .15) / .15, (.85 - u) / .15))  # up, sip, down
            x, y = cx + 44 - 29 * lift, cy + 12 - 2 * lift
            p.translate(x, y)
            p.rotate(-28 * lift)
            handle = QPainterPath()
            handle.addEllipse(QRectF(5, -4, 9, 10))
            self.stroke(p, handle, 2)
            p.setPen(QPen(QColor(self.ink), 1.5))
            p.setBrush(QColor(self.body))
            p.drawRoundedRect(QRectF(-9, -8, 18, 19), 4, 4)
            p.drawLine(QPointF(-6, -4), QPointF(6, -4))
            for i in (-4, 3):
                steam = QPainterPath(QPointF(i, -11))
                for n in range(1, 8):
                    steam.lineTo(i + math.sin(n + now * 5 + i) * 2, -11 - n * 2)
                self.stroke(p, steam, 1)
            p.rotate(28 * lift)
            p.translate(-x, -y)
        elif self.antic == "book":
            y = cy + 19 + math.sin(now * 2) * .8
            p.setPen(QPen(QColor(self.ink), 1.5, Qt.SolidLine, Qt.RoundCap, Qt.RoundJoin))
            p.setBrush(QColor(self.body))
            for side in (-1, 1):
                p.drawPolygon(QPolygonF([QPointF(cx, y + 3), QPointF(cx + side * 23, y - 2),
                                         QPointF(cx + side * 23, y + 14), QPointF(cx, y + 19)]))
                for row in (5, 9, 13):
                    p.drawLine(QPointF(cx + side * 4, y + row), QPointF(cx + side * 19, y + row - 3))
            turn = (now % 2.0) / .45
            if turn < 1:  # page flip
                edge = math.cos(turn * math.pi) * 23
                p.drawPolygon(QPolygonF([QPointF(cx, y + 3), QPointF(cx + edge, y - 6),
                                         QPointF(cx + edge, y + 10), QPointF(cx, y + 19)]))
        elif u > .5:  # sneeze puff
            k = (u - .5) * 2
            p.setOpacity(base * (1 - k))
            p.setPen(QPen(QColor(128, 128, 134), 1))
            p.setBrush(QColor(self.body))
            for i, dy in enumerate((-12, -4, 4, 12, 0)):
                d = 30 + k * (30 + i * 5)
                p.drawEllipse(QPointF(cx + d, cy + 6 + dy * (.4 + k)), 3.5 - 2 * k, 3.5 - 2 * k)

    # ---- clock face and music
    def timer(self):
        timed = [k for k in self.tasks if k.get("total") and k["kind"] == "timer"]
        return min(timed, key=lambda k: k["at"]) if timed else None

    def draw_clock(self, p, r, c, now):
        k = self.timer()
        left = max(0, k["at"] - now) if k else 0
        frac = max(0, min(1, left / k["total"])) if k else 0
        ink, c0 = QColor(self.ink), r.center()
        faint = QColor(ink)
        faint.setAlpha(45)
        p.save()
        p.setOpacity(p.opacity() * c)
        rx, ry = r.width() / 2 - 4, r.height() / 2 - 4
        for i in range(40):
            if i / 40 > c:  # ticks draw in one by one
                break
            a = i / 40 * math.tau - math.pi / 2
            p.setPen(QPen(ink if i / 40 < frac else faint, 1.5, Qt.SolidLine, Qt.RoundCap))
            p.drawLine(QPointF(c0.x() + rx * math.cos(a), c0.y() + ry * math.sin(a)),
                       QPointF(c0.x() + (rx - 4) * math.cos(a), c0.y() + (ry - 4) * math.sin(a)))
        secs = math.ceil(left)
        h, rem = divmod(secs, 3600)
        mins, sec = divmod(rem, 60)
        text = f"{h}h {mins:02}" if h else f"{mins}:{sec:02}" if mins else str(sec)
        pulse = 1 + .16 * (left % 1) ** 3 if 0 < left <= 10 else 1
        font = QFont("Segoe UI Variable Text")
        font.setPixelSize(int((22 if secs < 60 else 15) * pulse * (.6 + .4 * c)))
        font.setWeight(QFont.DemiBold)
        p.setFont(font)
        p.setPen(ink)
        p.drawText(r, Qt.AlignCenter, text)
        p.restore()

    def draw_music(self, p, v, cx, cy, now, alpha):
        p.setOpacity(alpha)
        band = QPainterPath()
        band.arcMoveTo(QRectF(cx - 27, cy - 31, 54, 54), 10)
        band.arcTo(QRectF(cx - 27, cy - 31, 54, 54), 10, 160)
        self.stroke(p, band, 3)
        p.setPen(QPen(QColor(self.body), 1.5))
        p.setBrush(QColor(self.ink))
        for side in (-1, 1):
            p.drawRoundedRect(QRectF(cx + side * 27 - 4.5, cy - 11, 9, 17), 4, 4)
        level = max(0, min(1, v["beat"]))
        for i in range(4):
            h = 4 + level * 24 * (.45 + .55 * abs(math.sin(now * 7 + i * 1.7)))
            bar = QPainterPath()
            bar.moveTo(cx + 42 + i * 7, cy - h / 2)
            bar.lineTo(cx + 42 + i * 7, cy + h / 2)
            self.stroke(p, bar, 3)

    # ---- moments
    def ring(self):
        self.collapse()
        self.state, self.nightcap, self.antic = "idle", False, ""
        self.ringing, self.ring_until = True, time.time() + 3.2

    def draw_tv_off(self, p, r, e):
        c = r.center()
        p.setPen(QPen(QColor(128, 128, 134), 1))
        p.setBrush(QColor(self.body))
        if e < .25:  # squash to a bright line
            k = e / .25
            w, h = r.width() * (1 + .25 * k), max(3, r.height() * (1 - k) ** 2)
        elif e < .5:  # line collapses to a dot
            k = (e - .25) / .25
            w, h = max(7, r.width() * 1.25 * (1 - k) ** 2), 3 + 4 * k
        else:  # dot blinks twice and dies
            if .58 < e < .65 or e > .76:
                return
            w = h = 7
        p.drawRoundedRect(QRectF(c.x() - w / 2, c.y() - h / 2, w, h), h / 2, h / 2)

    def draw_moments(self, p, r, cx, cy, now, bye):
        p.setOpacity(1)
        ink, body = QColor(self.ink), QColor(self.body)
        if self.closing:  # waving hand
            swing = math.sin(bye * 17) * .6
            hand = QPointF(cx + 38 + 9 * math.sin(swing), cy + 8 - 9 * math.cos(swing))
            p.setPen(QPen(QColor(128, 128, 134), 1))
            p.setBrush(body)
            p.drawEllipse(hand, 6, 6.5)
        if self.ringing:  # bells and hammer
            p.setPen(QPen(body, 1.5))
            p.setBrush(ink)
            for side in (-1, 1):
                p.save()
                p.translate(cx + side * 22, cy - 27)
                p.rotate(side * 38)
                p.drawChord(QRectF(-10, -7, 20, 16), 0, 180 * 16)
                p.restore()
            p.drawEllipse(QPointF(cx + math.sin(now * 55) * 7, cy - 35), 3, 3)
        k = (now - self.burst_at) / .5
        if k < 1:
            p.setOpacity(1 - k)
            for i in range(10):
                a = i * math.tau / 10
                ray = QPainterPath(QPointF(cx + math.cos(a) * (30 + 14 * k), cy + math.sin(a) * (30 + 14 * k)))
                ray.lineTo(cx + math.cos(a) * (36 + 22 * k), cy + math.sin(a) * (36 + 22 * k))
                self.stroke(p, ray, 2)
            p.setOpacity(1)
        if now < self.blush_until:
            p.setPen(Qt.NoPen)
            p.setBrush(QColor(255, 110, 130, int(150 * min(1, (self.blush_until - now) * 2))))
            for side in (-1, 1):
                p.drawEllipse(QPointF(cx + side * 18, cy + 8), 6, 3.5)
        if self.nightcap:
            drop = max(0, 1 - (now - self.cap_at) * 3)  # cap drops onto the head
            p.translate(0, -18 * drop)
            cap = QPainterPath(QPointF(cx - 20, cy - 19))
            cap.quadTo(cx - 6, cy - 37, cx + 16, cy - 30)
            cap.quadTo(cx + 30, cy - 28, cx + 32, cy - 12)
            cap.quadTo(cx + 22, cy - 24, cx + 19, cy - 19)
            cap.closeSubpath()
            p.setPen(QPen(body, 1.5))
            p.setBrush(ink)
            p.drawPath(cap)
            p.setBrush(body)
            p.drawRoundedRect(QRectF(cx - 21, cy - 22, 42, 6), 3, 3)
            p.setPen(QPen(QColor(128, 128, 134), 1))
            p.drawEllipse(QPointF(cx + 32, cy - 10), 4.5, 4.5)
            p.translate(0, 18 * drop)

    # ---- system hooks
    def watch_keys(self):
        u = ctypes.windll.user32
        name = "Ctrl+Space"
        if not u.RegisterHotKey(None, 1, 0x4002, 0x20):
            name = "Ctrl+Alt+Space"
            if not u.RegisterHotKey(None, 1, 0x4003, 0x20):
                return self.hotkey.emit("failed")
        print("Pip v3.5 ready (Boot Up + Idle Doodles). Press", name)
        msg = wintypes.MSG()
        while u.GetMessageW(ctypes.byref(msg), None, 0, 0) > 0:
            if msg.message == 0x0312:
                self.hotkey.emit("press")

    def find_apps(self):
        cmd = "[Console]::OutputEncoding=[Text.Encoding]::UTF8; Get-StartApps | %{$_.Name+'|'+$_.AppID}"
        out = subprocess.run(["powershell", "-NoProfile", "-Command", cmd], capture_output=True,
                             text=True, encoding="utf-8", errors="ignore", creationflags=NO_WINDOW).stdout
        self.apps = {n.lower(): i for n, i in (l.split("|", 1) for l in out.splitlines() if "|" in l)}

    def listen(self):
        if self.listening:
            return
        self.listening = True
        self.react("listening", "Listening…", hide=0)
        script = ("Add-Type -AssemblyName System.Speech;"
                  "$r=New-Object System.Speech.Recognition.SpeechRecognitionEngine;"
                  "$r.SetInputToDefaultAudioDevice();"
                  "$r.LoadGrammar((New-Object System.Speech.Recognition.DictationGrammar));"
                  "$x=$r.Recognize([TimeSpan]::FromSeconds(7)); if($x){$x.Text}")

        def work():
            out = subprocess.run(["powershell", "-NoProfile", "-Command", script], capture_output=True,
                                 text=True, errors="ignore", creationflags=NO_WINDOW).stdout
            self.heard.emit(out.strip())
        threading.Thread(target=work, daemon=True).start()

    def on_heard(self, text):
        self.listening = False
        if not text:
            return self.react("error", "I didn't catch that. Try again or type it.")
        self.entry.setText(text)
        self.submit()

    # ---- controls
    def press(self, *keys):
        for k in keys:
            ctypes.windll.user32.keybd_event(k, 0, 0, 0)
        for k in reversed(keys):
            ctypes.windll.user32.keybd_event(k, 0, 2, 0)

    def test_anim(self, s):
        now = time.time()
        if s in ("music on", "music off"):
            self.music_enabled = s == "music on"
            self.finish("done", f"Music mode {s.split()[1]}.")
            return True
        if s in ("test music", "test dizzy"):
            self.collapse()
            self.state, self.antic = "idle", ""
            if s == "test music":
                self.fake_music = now + 7
            else:
                self.dizzy_until = now + 3
            return True
        if s == "test ring":
            self.ring()
            return True
        if s in ("tuck on", "tuck off"):
            self.tuck_enabled = s == "tuck on"
            self.finish("done", f"Video corner tuck {s.split()[1]}.")
            return True
        if s == "test play" or (s.startswith("test ") and s[5:] in ANTICS):
            self.collapse()
            self.state, self.touched = "idle", now
            self.start_antic(random.choice(list(ANTICS)) if s == "test play" else s[5:])
            return True
        if s == "test slider":
            self.show_slider("Volume", 65)
            return True
        if s == "test charge":
            self.collapse()
            self.play("charge")
            return True
        if s == "test yawn":
            self.collapse()
            self.antic, self.next_idle, self.next_antic = "", now + 4, now + 8
            self.idle_act = "yawn"
            self.idle_until = now + 2.5
            self.touched = now - 18.5
            return True
        if s in ("test wink", "test hmm", "test curious"):
            self.collapse()
            self.antic, self.next_idle, self.next_antic = "", now + 4, now + 8
            self.idle_act = s.split()[1]
            self.idle_until = now + 2.2
            return True
        if s == "test tuck":
            self.collapse()
            self.force_tuck_until = now + 4.0
            return True
        return False

    def clipboard_control(self, s):
        txt = self.clipboard.text()
        if s in ("word count", "words", "char count", "count"):
            if not txt.strip():
                self.react("error", "Clipboard is empty.")
                return True
            self.react("done", f"Clipboard: {len(txt.split())} words • {len(txt)} chars", hide=5000)
            return True
        if s in ("clean", "clean clipboard", "strip formatting"):
            self.clipboard.setText(txt)
            self.finish("done", "Clipboard cleaned to plain text.")
            return True
        if s in ("search this", "google this"):
            if not txt.strip():
                self.react("error", "Clipboard is empty.")
                return True
            webbrowser.open_new_tab("https://www.google.com/search?q=" + quote(txt.strip()))
            self.finish("tab", "Searching clipboard text.")
            return True
        if s in ("clip history", "clipboard", "history"):
            if not self.clip_history:
                self.react("idle", "No clipboard history yet.")
                return True
            preview = " | ".join(
                f"{i+1}: {item[:16]}…" if len(item) > 16 else f"{i+1}: {item}"
                for i, item in enumerate(self.clip_history[:4])
            )
            self.react("done", preview, hide=6500)
            return True
        if m := re.fullmatch(r"copy (\d)", s):
            idx = int(m[1]) - 1
            if 0 <= idx < len(self.clip_history):
                self.clipboard.setText(self.clip_history[idx])
                self.finish("done", f"Restored item {idx + 1} to clipboard.")
            else:
                self.react("error", "No item at that slot.")
            return True
        return False

    def file_control(self, s):
        if s in ("open latest download", "latest download"):
            dl = Path.home() / "Downloads"
            files = [f for f in dl.iterdir() if f.is_file()]
            if not files:
                self.react("error", "Downloads folder is empty.")
                return True
            latest = max(files, key=lambda f: f.stat().st_mtime)
            os.startfile(str(latest))
            self.finish("app", f"Opened {latest.name}")
            return True
        if m := re.match(r"find (.+)", s):
            query = m[1].strip().lower()
            matches = [
                f for root in (Path.home() / "Downloads", Path.home() / "Desktop", Path.home() / "Documents")
                if root.exists() for f in root.iterdir() if f.is_file() and query in f.name.lower()
            ]
            if not matches:
                self.react("error", f"No file matching '{query}'.")
                return True
            best = max(matches, key=lambda f: f.stat().st_mtime)
            os.startfile(str(best))
            self.finish("app", f"Opened {best.name}")
            return True
        return False

    def window_control(self, s):
        user = ctypes.windll.user32
        area = QApplication.primaryScreen().availableGeometry()
        if s in ("minimize all", "show desktop"):
            self.press(0x5B, 0x44)
            self.finish("done", "Desktop shown.")
            return True
        if not self.prev:
            return False
        if s in ("snap left", "tile left"):
            user.ShowWindow(self.prev, 9)
            user.MoveWindow(self.prev, area.left(), area.top(), area.width() // 2, area.height(), True)
            self.finish("done", "Snapped left.")
            return True
        if s in ("snap right", "tile right"):
            user.ShowWindow(self.prev, 9)
            user.MoveWindow(self.prev, area.left() + area.width() // 2, area.top(), area.width() // 2, area.height(), True)
            self.finish("done", "Snapped right.")
            return True
        if s == "maximize":
            user.ShowWindow(self.prev, 3)
            self.finish("done", "Maximized.")
            return True
        if s == "minimize":
            user.ShowWindow(self.prev, 6)
            self.finish("done", "Minimized.")
            return True
        return False

    def windows_control(self, s):
        if s in ("screenshot", "take screenshot", "snip"):
            QTimer.singleShot(150, lambda: self.press(0x5B, 0x10, 0x53))
            self.finish("done", "Snipping tool opened.")
            return True
        if s in ("lock", "lock pc", "lock screen"):
            self.finish("done", "Locking screen…")
            QTimer.singleShot(300, ctypes.windll.user32.LockWorkStation)
            return True
        if s in ("sleep", "sleep pc", "go to sleep"):
            self.finish("done", "Putting PC to sleep…")
            QTimer.singleShot(400, lambda: ctypes.windll.powrprof.SetSuspendState(0, 1, 0))
            return True
        if s in ("battery", "battery status", "power"):
            st = SYSTEM_POWER_STATUS()
            ctypes.windll.kernel32.GetSystemPowerStatus(ctypes.byref(st))
            ac = "Charging" if st.ACLineStatus == 1 else "On battery"
            rem = ""
            if st.ACLineStatus != 1 and st.BatteryLifeTime not in (0xFFFFFFFF, 0):
                hrs, mins = divmod(st.BatteryLifeTime // 60, 60)
                rem = f" • {hrs}h {mins}m left"
            self.react("done", f"Battery: {st.BatteryLifePercent}% ({ac}{rem})", hide=5000)
            return True
        if s in ("wifi", "wi-fi"):
            os.startfile("ms-settings:network-wifi")
            self.finish("app", "Opened Wi-Fi settings.")
            return True
        if s == "bluetooth":
            os.startfile("ms-settings:bluetooth")
            self.finish("app", "Opened Bluetooth settings.")
            return True
        if m := re.match(r"(?:set )?brightness(?: to)? (\d+)%?$", s):
            lvl = max(0, min(100, int(m[1])))
            cmd = f"(Get-WmiObject -Namespace root/WMI -Class WmiMonitorBrightnessMethods).WmiSetBrightness(1,{lvl})"
            subprocess.Popen(["powershell", "-NoProfile", "-Command", cmd], creationflags=NO_WINDOW)
            self.show_slider("Brightness", lvl)
            return True
        if m := re.match(r"open (downloads|desktop|documents|pictures)$", s):
            os.startfile(str(Path.home() / m[1].title()))
            self.finish("app", f"Opened {m[1].title()}.")
            return True
        if s in ("empty recycle bin", "clear recycle bin"):
            ctypes.windll.shell32.SHEmptyRecycleBinW(None, None, 0x0007)
            self.finish("done", "Recycle Bin emptied.")
            return True
        return False

    def control(self, s):
        if (self.test_anim(s) or self.clipboard_control(s) or self.file_control(s)
                or self.window_control(s) or self.windows_control(s)):
            return True
        media = {"play": 0xB3, "pause": 0xB3, "resume": 0xB3, "next": 0xB0, "skip": 0xB0,
                 "previous": 0xB1, "mute": 0xAD, "unmute": 0xAD}
        if m := re.match(r"(play|pause|resume|next|skip|previous|mute|unmute)( (the )?(music|video|song|track))?$", s):
            self.press(media[m[1]])
            self.finish("media", m[1].title())
            return True
        if m := re.match(r"(?:set )?volume(?: to)? (up|down|\d+)%?$", s):
            v = m[1]
            if v.isdigit():
                lvl = min(100, int(v))
                for _ in range(50):
                    self.press(0xAE)
                for _ in range(lvl // 2):
                    self.press(0xAF)
                self.est_vol = lvl
                self.show_slider("Volume", lvl)
            else:
                for _ in range(5):
                    self.press(0xAF if v == "up" else 0xAE)
                self.est_vol = max(0, min(100, self.est_vol + (10 if v == "up" else -10)))
                self.show_slider("Volume", self.est_vol)
            return True
        tabs = {"close tab": (0x11, 0x57), "reopen tab": (0x11, 0x10, 0x54), "next tab": (0x11, 0x09),
                "previous tab": (0x11, 0x10, 0x09), "refresh": (0x74,)}
        key = re.sub(r"\b(the|this) ", "", s)
        if key in tabs:
            user, title = ctypes.windll.user32, ctypes.create_unicode_buffer(300)
            user.GetWindowTextW(self.prev, title, 300)
            if not any(b in title.value.lower() for b in ("chrome", "edge", "brave", "firefox", "opera")):
                self.react("error", "Click your browser first, then ask again.")
                return True
            user.SetForegroundWindow(self.prev)
            QTimer.singleShot(180, lambda: self.press(*tabs[key]))
            self.finish("tab", key.capitalize())
            return True
        return False

    def submit(self):
        raw = self.entry.text().strip().rstrip(".?!")
        self.quiet_until = time.time() + .4  # the Enter key isn't typing either
        self.entry.clear()
        if raw:
            try:
                self.run(raw)
            except Exception as err:
                self.react("error", f"That didn't work: {err}")

    def run(self, raw):
        raw = re.sub(r"^(hey |hi )?(pip[, ]+)?((can|could) you )?(please )?| please$", "", raw, flags=re.I)
        s = numbers(raw.lower()).replace("wake me", "set a timer")
        if re.match(r"(good ?night|gn|sweet dreams)( pip)?$", s):
            self.collapse()
            self.nightcap, self.cap_at, self.antic, self.blush_until = True, time.time(), "", 0.0
            return
        if re.match(r"(thanks?( you)?|thank u|thx|ty)( so much| a lot)?( pip)?$", s):
            self.collapse()
            self.play("done")
            self.nightcap, self.antic, self.blush_until = False, "", time.time() + 3
            return
        if calc_res := try_quick_calc(s):
            return self.react("done", calc_res, hide=5500)
        if self.theme(s) or self.control(s):
            return
        if s in ("quit", "exit"):
            return self.dismiss(quit_after=True)
        if m := re.match(r"add contact (.+?) (\+?[\d ]{10,})$", s):
            num = re.sub(r"\D", "", m[2])
            book = load(CONTACTS, {})
            book[m[1]] = "91" + num if len(num) == 10 else num
            CONTACTS.write_text(json.dumps(book, indent=2), encoding="utf-8")
            return self.finish("message", f"Saved {m[1]}.")
        if s in ("show reminders", "reminders", "list reminders", "timers"):
            if not self.tasks:
                return self.react("idle", "No active timers or reminders.")
            lines = [f"{t['text']} ({datetime.fromtimestamp(t['at']):%I:%M %p})"
                     for t in sorted(self.tasks, key=lambda x: x["at"])[:3]]
            return self.react("reminder", " • ".join(lines), hide=6000)
        if s.startswith("cancel"):
            self.tasks = []
            self.save()
            return self.finish("timer", "Cleared all timers and reminders.")
        if s.startswith("remind") or "timer" in s:
            return self.schedule(s)
        if re.match(r"(send|text|message|whatsapp)\b", s):
            return self.message(raw)
        if re.match(r"(open )?(a )?(new )?tab$", s):
            webbrowser.open_new_tab("https://www.google.com")
            return self.finish("tab", "Opened a new tab.")
        if m := re.match(r"(?:search|google)(?: for)? (.+)", s):
            webbrowser.open_new_tab("https://www.google.com/search?q=" + quote(m[1]))
            return self.finish("tab", f"Searching for {m[1]}.")
        if m := re.match(r"(?:open|launch|start) (?:a )?(?:new )?(?:tab (?:for |with )?)?(.+)", s):
            name = m[1]
            url = SITES.get(name) or (name if re.fullmatch(r"[\w-]+(\.[a-z]{2,})+(/\S*)?", name) else None)
            if url:
                webbrowser.open_new_tab("https://" + url)
                return self.finish("tab", f"Opened {name}.")
            hit = (name if name in self.apps else
                   next((a for a in sorted(self.apps, key=len) if name in a), None) or
                   next(iter(difflib.get_close_matches(name, self.apps, 1, .7)), None))
            if not hit:
                return self.react("error", f"I couldn't find an app called {name}.")
            os.startfile("shell:AppsFolder\\" + self.apps[hit])
            return self.finish("app", f"Opening {hit.title()}.")
        self.react("error", "Try: test slider, test charge, test wink, volume 40, or open spotify.")

    def message(self, s):
        book = load(CONTACTS, {})
        s = re.sub(r"^(send (a )?(text|message|whatsapp) to|text|message|whatsapp|send)\s+", "", s, flags=re.I)
        for name in sorted(book, key=len, reverse=True):
            m = re.match(rf"{re.escape(name)}\b\s*(?:saying |that )?(.*)", s, re.I) or \
                re.match(rf"(.+) to {re.escape(name)}$", s, re.I)
            if m:
                os.startfile(f"whatsapp://send?phone={book[name]}&text={quote(m[1])}")
                return self.finish("message", f"Your message to {name} is ready. Press Enter in WhatsApp.")
        self.react("error", "Save them first: add contact name 9876543210", hide=7000)

    def schedule(self, s):
        at, rest = when(s)
        if not at:
            return self.react("error", "When? Say “in 10 minutes” or “at 6 pm”.")
        if s.startswith("remind"):
            text = re.sub(r"^remind me( to| that| about)?|^\s*to\b", "", rest.strip()).strip()
            text = re.sub(r"^to ", "", text) or "Reminder"
            kind, reply = "reminder", f"I'll remind you to {text} at {at:%I:%M %p}."
        else:
            text, kind = "Time's up!", "timer"
            reply = f"Timer set. It ends at {at:%I:%M:%S %p}."
        self.tasks.append({"at": at.timestamp(), "total": at.timestamp() - time.time(), "text": text, "kind": kind})
        self.save()
        self.react(kind, reply)

    def save(self):
        TASKS.write_text(json.dumps(self.tasks), encoding="utf-8")

    def tick(self):
        due = [t for t in self.tasks if t["at"] <= time.time()]
        if due:
            self.tasks = [t for t in self.tasks if t not in due]
            self.save()
            if not self.isVisible() or self.closing:
                self.summon()
            if all(t["kind"] == "timer" for t in due):
                self.ring()
            else:  # reminders still need room to show their text
                self.react("alarm", "\n".join(t["text"] for t in due), hide=0)
            winsound.PlaySound("SystemExclamation", winsound.SND_ALIAS | winsound.SND_ASYNC)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    app.setQuitOnLastWindowClosed(False)
    agent = Agent()
    agent.summon()
    sys.exit(app.exec())
