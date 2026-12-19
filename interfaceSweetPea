#!/usr/bin/env bash
# =====================================================================
#  RetroBrutal Desktop v12 — tema Sweet Pea (claro e noite preto e rosa antigo) — Openbox + tint2 + LightDM
#  Versão enxuta para hardware legado (Atom + 2 GB de RAM)
#
#  • Barra superior SEMPRE fixa (sem autohide, com reserva de tela e
#    supervisor que a recria se ela morrer)
#  • Dock inferior flutuante no estilo do protótipo (tint2)
#  • Widgets GTK com UM único timer, cache de texto e polling lento
#  • Modo noturno escuro com acentos rosa (tema Sakura)
#  • Slider de velocidade do mouse na Central gráfica
#  • Central gráfica com salvamento automático (retrobrutal gui)
#  • Aba Sistema > Rede: status, Wi-Fi liga/desliga, buscar e conectar (NetworkManager)
#  • Moldura ao redor de TODO o sistema: barra, widgets, ícones e dock ficam dentro dela
#  • Fundo automático em xadrez rosa; modo noturno só em pretos e rosas
#  • Tela de login própria (caixa 'entrar' em janela + relógio ao vivo), com volta automática à padrão
#  • Widgets com contorno e profundidade; cores do fundo e dos números configuráveis
#  • Bateria e carregamento (⚡) na tela de login, na barra e no widget sistema
#  • Instalador avisa se uma atualização deixar o Xorg sem driver de mouse/teclado
#  • Tela inicial (login/bloqueio) no estilo Sweet Pea, com relógio AO VIVO no painel do topo
#  • Aba "Apps & ícones": troca o ícone de qualquer programa e do dock por uma imagem sua
#
#  Arquivos de configuração:  ~/.config/retrobrutal/theme.conf
#  Ajuda:                      retrobrutal help
# =====================================================================
set -u

BIN="$HOME/.local/bin"
CFG="$HOME/.config/retrobrutal"
DATA="$HOME/.local/share/retrobrutal"
LOCKDIR="/usr/share/backgrounds/retrobrutal"

echo "==> 1. Instalando pacotes..."
XORG_BEFORE=$(pacman -Q xorg-server 2>/dev/null); LIBINPUT_BEFORE=$(pacman -Q xf86-input-libinput 2>/dev/null)
if command -v pacman >/dev/null 2>&1; then
  sudo pacman -Syu --needed \
    openbox tint2 picom pcmanfm gvfs \
    lightdm lightdm-gtk-greeter breeze-icons imagemagick librsvg zenity \
    network-manager-applet playerctl ttf-jetbrains-mono noto-fonts \
    xterm xorg-server xorg-xinit xorg-xrandr xorg-xrdb xorg-xset xorg-xinput xorg-xhost xdotool \
    scrot firefox nano gawk python python-gobject python-cairo gtk3 \
    || { echo "Falha no pacman."; exit 1; }
  # Se o Xorg mudou de versão e o driver de mouse/teclado não, o espelho ainda não tem o driver novo:
  # reiniciar agora deixaria mouse e teclado sem funcionar na tela gráfica.
  if [ -n "$XORG_BEFORE" ] && [ "$(pacman -Q xorg-server 2>/dev/null)" != "$XORG_BEFORE" ] &&
     [ "$(pacman -Q xf86-input-libinput 2>/dev/null)" = "$LIBINPUT_BEFORE" ]; then
    echo
    echo "!!! ATENÇÃO: o Xorg foi atualizado, mas o driver de mouse/teclado (xf86-input-libinput) não."
    echo "!!! NÃO reinicie ainda. Rode 'sudo pacman -Syyu' e confira se o xf86-input-libinput mudou."
    echo "!!! Se reiniciar e travar, entre por SSH e rode 'sudo pacman -Syyu'."
    echo
    printf "Continuar a instalação do tema mesmo assim? [s/N] "; read -r ans
    case "$ans" in s|S) ;; *) exit 1 ;; esac
  fi
elif command -v apt-get >/dev/null 2>&1; then
  sudo apt-get update && sudo apt-get install -y \
    openbox tint2 picom pcmanfm gvfs \
    lightdm lightdm-gtk-greeter breeze-icon-theme imagemagick librsvg2-bin zenity \
    network-manager-gnome playerctl fonts-jetbrains-mono fonts-noto-core \
    xterm xorg x11-xserver-utils xinput xdotool \
    scrot firefox nano gawk python3 python3-gi python3-gi-cairo gir1.2-gtk-3.0 gir1.2-lightdm-1 \
    || { echo "Falha no apt."; exit 1; }
else
  echo "Gerenciador de pacotes não reconhecido (precisa de pacman ou apt)."; exit 1
fi

echo "==> 2. Criando pastas..."
mkdir -p "$BIN" "$CFG" "$DATA/notes" "$DATA/lib" "$HOME/Desktop" "$HOME/Downloads" "$HOME/Pictures" \
  "$HOME/.cache" "$HOME/.config/"{openbox,tint2,picom,gtk-3.0,gtk-4.0,pcmanfm/default} \
  "$HOME/.local/share/applications"

cat > "$BIN/rb-shot" <<'EOF'
#!/usr/bin/env bash
mkdir -p "$HOME/Pictures"
sleep 0.4
scrot "$HOME/Pictures/captura_%Y%m%d_%H%M%S.png"
EOF

# Bateria para a barra: lê dois arquivos do kernel a cada 20 s e só escreve quando muda.
cat > "$BIN/rb-batt" <<'EOF'
#!/bin/sh
b=""
for d in /sys/class/power_supply/BAT*; do [ -r "$d/capacity" ] && { b=$d; break; }; done
[ -z "$b" ] && { echo ""; exec sleep 2147483647; }
last=""
while :; do
  c=$(cat "$b/capacity" 2>/dev/null); s=$(cat "$b/status" 2>/dev/null)
  case "$s" in
    Charging) t="⚡ carregando $c%" ;;
    Full|"Not charging") t="⚡ na tomada $c%" ;;
    *) if [ "${c:-100}" -le 15 ]; then t="bateria $c% · baixa"; else t="bat $c%"; fi ;;
  esac
  [ "$t" != "$last" ] && { echo "$t"; last=$t; }
  sleep 20
done
EOF
chmod +x "$BIN/rb-batt"

# Supervisor minúsculo: só espera o processo morrer (0% de CPU) e o recria.
# Usado na barra superior para ela nunca sumir.
cat > "$BIN/rb-keep" <<'EOF'
#!/usr/bin/env bash
while :; do
  t=$SECONDS
  "$@" >/dev/null 2>&1
  [ $((SECONDS - t)) -lt 5 ] && sleep 15   # evita laço rápido se a config estiver quebrada
  sleep 1
done
EOF

# =====================================================================
echo "==> 3. Biblioteca Python comum..."
cat > "$DATA/lib/rbcommon.py" <<'RCEOF'
"""Funções compartilhadas entre rb-widgets e retrobrutal-gui."""
import json
import os
import re
import subprocess

HOME = os.path.expanduser("~")
CONF_PATH = os.path.join(HOME, ".config", "retrobrutal", "theme.conf")
DATA_DIR = os.path.join(HOME, ".local", "share", "retrobrutal")
NOTES_DIR = os.path.join(DATA_DIR, "notes")
WIDGETS_PATH = os.path.join(DATA_DIR, "widgets.json")
BIN = os.path.join(HOME, ".local", "bin")
RB = os.path.join(BIN, "retrobrutal")

DEFAULT_THEME = {
    "CREAM": "#FFFCFB", "INK": "#5F4F53", "MUTED": "#7A6A6E",
    "ACCENT": "#F6CFD6", "ACCENT_LIGHT": "#FDECEF", "ACCENT_DARK": "#C98B99",
    "DESK_BG": "#FBE4E7", "NOTE_YELLOW": "#FBF0C6", "NOTE_GREEN": "#E5EFCD",
    "SHADOW": "#B9A6A8", "FIELD_BG": "#FFFFFF", "SHADOW_OFFSET": "0",
    "WIDGET_BG": "", "STATS_NUM": "", "GREETER": "rb",
    "LINE": "#CDBFBF", "BAND": "#D3E6EE", "HL": "#F1A9B8", "MINT": "#DFE9CF",
    "MODE": "day", "NIGHT_AUTO": "no",
    "FONT": "Noto Serif", "MONO_FONT": "JetBrains Mono", "FONT_SIZE": "9", "ICON_THEME": "RetroBrutal",
    "SCREEN_RES": "auto", "UI_DPI": "96", "DESKTOP_ICON_SIZE": "48",
    "DESKTOP_WALLPAPER": "auto-gingham", "DESKTOP_FRAME": "yes", "LOCK_WALLPAPER": "auto-gingham",
    "LOCK_BAKE_INFO": "yes", "DATE_LOCALE": "pt_BR.UTF-8",
    "BAR_POSITION": "top", "BAR_HEIGHT": "30",
    "DOCK_ENABLED": "yes", "DOCK_POSITION": "bottom", "DOCK_ICON_SIZE": "44",
    "DOCK_MARGIN": "26", "DOCK_AUTOHIDE": "no",
    "DOCK_ITEMS": "trash computer camera folder music settings",
    "MOUSE_SPEED": "0", "COMPOSITOR": "no",
}

_KEY = re.compile(r"^\s*([A-Za-z_][A-Za-z0-9_]*)=(.*)$")


def _value(raw):
    raw = raw.strip()
    if raw[:1] in ('"', "'"):
        end = raw.find(raw[0], 1)
        return raw[1:end] if end > 0 else raw[1:]
    return raw.split("#", 1)[0].strip()


def read_conf():
    cfg = dict(DEFAULT_THEME)
    try:
        with open(CONF_PATH, "r", encoding="utf-8", errors="ignore") as f:
            for line in f:
                m = _KEY.match(line.rstrip("\n"))
                if m:
                    cfg[m.group(1)] = _value(m.group(2))
    except FileNotFoundError:
        pass
    return cfg


def write_conf_keys(updates):
    """Atualiza chaves no theme.conf preservando comentários e a ordem."""
    os.makedirs(os.path.dirname(CONF_PATH), exist_ok=True)
    try:
        with open(CONF_PATH, "r", encoding="utf-8", errors="ignore") as f:
            lines = f.readlines()
    except FileNotFoundError:
        lines = []
    done, out = set(), []
    for line in lines:
        m = _KEY.match(line.rstrip("\n"))
        if m and m.group(1) in updates:
            k = m.group(1)
            if k not in done:
                out.append(f'{k}="{updates[k]}"\n')
                done.add(k)
            continue
        out.append(line)
    if out and not out[-1].endswith("\n"):
        out[-1] += "\n"
    for k, v in updates.items():
        if k not in done:
            out.append(f'{k}="{v}"\n')
    tmp = CONF_PATH + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        f.writelines(out)
    os.replace(tmp, CONF_PATH)


def mtime(path):
    try:
        return os.stat(path).st_mtime
    except OSError:
        return 0.0


def read_widgets():
    try:
        with open(WIDGETS_PATH, "r", encoding="utf-8") as f:
            data = json.load(f)
        if isinstance(data, dict) and isinstance(data.get("widgets"), list):
            return data
    except Exception:
        pass
    return None


def write_widgets(data):
    os.makedirs(DATA_DIR, exist_ok=True)
    tmp = WIDGETS_PATH + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=2, ensure_ascii=False)
    os.replace(tmp, WIDGETS_PATH)


def spawn(args):
    """Executa um programa em segundo plano e colhe o processo filho
    (evita processos zumbis acumulando)."""
    from gi.repository import GLib
    try:
        p = subprocess.Popen(args, stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
                             stderr=subprocess.DEVNULL, start_new_session=True)
    except OSError:
        return None
    GLib.child_watch_add(GLib.PRIORITY_DEFAULT, p.pid, lambda *_a: None)
    return p
RCEOF

# =====================================================================
echo "==> 4. Motor de widgets (rb-widgets)..."
cat > "$BIN/rb-widgets" <<'RWEOF'
#!/usr/bin/env python3
"""Widgets de desktop: arraste pelo título/corpo, redimensione pelas bordas.

Otimizado para pouca CPU/RAM:
  * UM único timer (TICK segundos) atualiza todos os widgets;
  * texto só é reescrito quando muda (evita redesenho);
  * widgets ocultos não são atualizados;
  * notas só são relidas se o arquivo mudou.
"""
import calendar
import datetime
import os
import re
import signal
import subprocess
import sys
import threading
import time

sys.path.insert(0, os.path.join(os.path.expanduser("~"), ".local", "share", "retrobrutal", "lib"))
import gi
gi.require_version("Gtk", "3.0")
gi.require_version("Gdk", "3.0")
from gi.repository import Gdk, GLib, Gtk, Pango
import rbcommon as rb

PID_PATH = os.path.join(rb.DATA_DIR, "widgets.pid")
MIN_W, MIN_H = 130, 85
SEP = "\x1f"
TICK = 5  # segundos entre atualizações (único timer do processo)
# a cada quantos ticks cada tipo atualiza
EVERY = {"music": 1, "stats": 1, "clock": 6, "calendar": 12, "note": 6}


def screen_size():
    try:
        scr = Gdk.Screen.get_default()
        return scr.get_width(), scr.get_height()
    except Exception:
        return 1024, 600


def run(args, timeout=1.0):
    try:
        return subprocess.check_output(args, text=True, timeout=timeout,
                                       stderr=subprocess.DEVNULL).strip()
    except Exception:
        return None


def set_txt(label, text):
    """Só reescreve se mudou — evita relayout/redesenho à toa."""
    if label.get_text() != text:
        label.set_text(text)


def default_widgets():
    sw, _sh = screen_size()
    rx = max(250, sw - 314)
    return {"widgets": [
        {"id": "cal", "type": "calendar", "title": "calendário",
         "x": 40, "y": 68, "w": 204, "h": 186, "visible": True, "bg": "CREAM"},
        {"id": "music", "type": "music", "title": "agora tocando",
         "x": 40, "y": 268, "w": 204, "h": 118, "visible": True, "bg": "CREAM"},
        {"id": "stats", "type": "stats", "title": "sistema",
         "x": rx, "y": 68, "w": 200, "h": 132, "visible": True, "bg": "CREAM"},
        {"id": "nota-amarela", "type": "note", "title": "nota", "note_file": "amarela.txt",
         "x": rx, "y": 214, "w": 200, "h": 134, "visible": True, "bg": "NOTE_YELLOW"},
        {"id": "nota-verde", "type": "note", "title": "nota", "note_file": "verde.txt",
         "x": rx, "y": 362, "w": 200, "h": 112, "visible": True, "bg": "NOTE_GREEN"},
    ]}


def ensure_notes():
    os.makedirs(rb.NOTES_DIR, exist_ok=True)
    defaults = {
        "amarela.txt": "Lembretes:\n- Clique em ✎ (ou 2 cliques) para editar\n- Arraste pelo título\n- Redimensione pelas bordas",
        "verde.txt": "To-do:\n- Abrir 'Sistema' na barra\n- Personalizar tema e dock",
    }
    for name, text in defaults.items():
        p = os.path.join(rb.NOTES_DIR, name)
        if not os.path.exists(p):
            with open(p, "w", encoding="utf-8") as f:
                f.write(text)


OLD_TITLES = {"NOW PLAYING": "agora tocando", "AGORA TOCANDO": "agora tocando", "SYSTEM": "sistema",
              "SISTEMA": "sistema", "NOTA": "nota", "NOTE": "nota", "CALENDAR": "calendário",
              "CALENDÁRIO": "calendário"}
MESES = ("janeiro", "fevereiro", "março", "abril", "maio", "junho", "julho", "agosto",
         "setembro", "outubro", "novembro", "dezembro")
DIAS_CURTOS = ("seg", "ter", "qua", "qui", "sex", "sáb", "dom")


def load_widgets():
    ensure_notes()
    data = rb.read_widgets()
    if data is None:
        data = default_widgets()
        rb.write_widgets(data)
    changed = False
    for w in data.get("widgets", []):          # títulos das versões antigas (MAIÚSCULAS/inglês) -> estilo novo
        t = w.get("title", "")
        if t and t.isupper():
            w["title"] = OLD_TITLES.get(t, t.lower())
            changed = True
    if changed:
        rb.write_widgets(data)
    return data


def resolve_color(theme, val):
    if not val:
        return theme["CREAM"]
    if val.startswith("#"):
        return val
    return theme.get(val, theme["CREAM"])


class WidgetWindow(Gtk.Window):
    def __init__(self, mgr, spec):
        super().__init__(type=Gtk.WindowType.TOPLEVEL)
        self.mgr = mgr
        self.spec = spec
        self.wid = spec["id"]
        self.ready_ts = time.monotonic() + 0.8
        self.editing = False
        self.note_timer = None
        self.prev_cpu = None
        self._cmd_busy = False
        self._cal_key = None
        self._note_mtime = 0.0
        self._bat_path = False      # False = ainda não procurou; None = sem bateria
        self._mus_skip = 0

        self.set_title(f"rb-widget-{self.wid}")
        self.set_decorated(False)
        self.set_skip_taskbar_hint(True)
        self.set_skip_pager_hint(True)
        self.set_keep_below(True)
        self.stick()
        self.set_resizable(True)
        self.set_size_request(MIN_W, MIN_H)
        self.set_name(f"rb-w-{self.wid}")
        self.get_style_context().add_class("rb-widget")

        overlay = Gtk.Overlay()
        self.add(overlay)
        self.content = Gtk.EventBox()
        self.content.set_visible_window(False)
        self.content.add_events(Gdk.EventMask.BUTTON_PRESS_MASK)
        self.content.connect("button-press-event", self._on_body_press)
        overlay.add(self.content)

        self.outer = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=4)
        self.content.add(self.outer)

        self._build_ui()
        self._add_handles(overlay)
        self.connect("configure-event", self._on_configure)
        self.refresh_content(force=True)

    # ------------------------------------------------------------ geometria
    def apply_geometry(self):
        sw, sh = screen_size()
        w = max(MIN_W, int(self.spec.get("w", 200)))
        h = max(MIN_H, int(self.spec.get("h", 150)))
        x, y = self._clamped_xy()
        self.ready_ts = time.monotonic() + 0.8
        self.resize(w, h)
        self.move(x, y)

    def show_positioned(self):
        self.apply_geometry()
        self.show_all()
        GLib.idle_add(self._reposition)

    def _clamped_xy(self):
        sw, sh = screen_size()
        framed = self.mgr.theme.get("DESKTOP_FRAME", "yes") == "yes"
        mx, my = (30, 62) if framed else (0, 0)       # nunca embaixo da barra nem da moldura
        x = max(mx, min(int(self.spec.get("x", 20)), max(mx, sw - 80)))
        y = max(my, min(int(self.spec.get("y", 46)), max(my, sh - 60)))
        return x, y

    def _reposition(self):
        self.move(*self._clamped_xy())
        return False

    def _on_configure(self, _w, ev):
        if time.monotonic() < self.ready_ts or not self.get_visible():
            return False
        new = (int(ev.x), int(ev.y), int(ev.width), int(ev.height))
        old = tuple(int(self.spec.get(k, -1)) for k in ("x", "y", "w", "h"))
        if new == old:
            return False
        self.spec["x"], self.spec["y"], self.spec["w"], self.spec["h"] = new
        self.mgr.schedule_save()
        return False

    # ------------------------------------------------------------ interface
    def _build_ui(self):
        wtype = self.spec.get("type", "note")
        self.header = Gtk.EventBox()
        self.header.set_visible_window(True)
        self.header.get_style_context().add_class("rb-head")
        self.header.add_events(Gdk.EventMask.BUTTON_PRESS_MASK)
        self.header.connect("button-press-event", self._on_header_press)
        hbox = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=4)
        self.header.add(hbox)
        if wtype == "calendar":
            self.header.get_style_context().add_class("rb-head-cal")
        else:
            dot = Gtk.Label(label="●")
            dot.get_style_context().add_class("rb-dot")
            hbox.pack_start(dot, False, False, 0)
        self.title_lbl = Gtk.Label(label=self.spec.get("title", wtype.upper()))
        self.title_lbl.set_xalign(0.5 if wtype == "calendar" else 1.0)
        self.title_lbl.set_hexpand(True)
        self.title_lbl.get_style_context().add_class("rb-title")
        hbox.pack_start(self.title_lbl, True, True, 0)
        if wtype == "note":
            self.edit_btn = Gtk.Button(label="✎")
            self.edit_btn.set_relief(Gtk.ReliefStyle.NONE)
            self.edit_btn.get_style_context().add_class("rb-mini-btn")
            self.edit_btn.set_tooltip_text("Editar nota")
            self.edit_btn.connect("clicked", self._toggle_note_edit)
            hbox.pack_end(self.edit_btn, False, False, 0)
        self.outer.pack_start(self.header, False, False, 0)


        self.body = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=4)
        self.body.set_margin_top(8)
        self.body.set_margin_start(10)
        self.body.set_margin_end(10)
        self.outer.pack_start(self.body, True, True, 0)

        if wtype == "calendar":
            self.cal_grid = Gtk.Grid(column_homogeneous=True, row_spacing=2, column_spacing=2)
            self.body.pack_start(self.cal_grid, False, False, 0)
        elif wtype == "music":
            self.mus_artist = Gtk.Label(label="Sem mídia ativa")
            self.mus_artist.set_xalign(0.0)
            self.mus_artist.set_ellipsize(Pango.EllipsizeMode.END)
            self.mus_title = Gtk.Label(label="")
            self.mus_title.set_xalign(0.0)
            self.mus_title.set_ellipsize(Pango.EllipsizeMode.END)
            self.mus_bar = Gtk.ProgressBar()
            self.mus_bar.get_style_context().add_class("rb-bar")
            ctrl = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=4)
            for sym, cmd in (("‹‹", "previous"), ("▸ / ❚❚", "play-pause"), ("››", "next")):
                b = Gtk.Button(label=sym)
                b.get_style_context().add_class("rb-mini-btn")
                b.connect("clicked", lambda _b, c=cmd: self._player_cmd(c))
                ctrl.pack_start(b, True, True, 0)
            self.body.pack_start(self.mus_artist, False, False, 0)
            self.body.pack_start(self.mus_title, False, False, 0)
            self.body.pack_start(self.mus_bar, False, False, 2)
            self.body.pack_end(ctrl, False, False, 0)
        elif wtype == "stats":
            self.stat_rows = {}
            for key, label in (("cpu", "cpu"), ("ram", "ram"), ("disk", "disco"), ("bat", "bat")):
                name = Gtk.Label(label=label)
                name.set_xalign(0.0)
                name.set_width_chars(5)
                bar = Gtk.ProgressBar()
                bar.get_style_context().add_class("rb-bar")
                bar.set_valign(Gtk.Align.CENTER)
                lbl = Gtk.Label(label="0%")              # número (cor configurável: STATS_NUM)
                lbl.set_xalign(1.0)
                lbl.set_width_chars(5)
                lbl.get_style_context().add_class("rb-num")
                box = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=6)
                box.pack_start(name, False, False, 0)
                box.pack_start(bar, True, True, 0)
                box.pack_start(lbl, False, False, 0)
                self.body.pack_start(box, False, False, 2)
                self.stat_rows[key] = (box, lbl, bar, label)
        elif wtype == "clock":
            self.clk_time = Gtk.Label()
            self.clk_time.get_style_context().add_class("rb-clock-big")
            self.clk_date = Gtk.Label()
            self.body.pack_start(self.clk_time, True, True, 0)
            self.body.pack_start(self.clk_date, False, False, 0)
        elif wtype == "command":
            sw = Gtk.ScrolledWindow()
            sw.set_policy(Gtk.PolicyType.AUTOMATIC, Gtk.PolicyType.AUTOMATIC)
            self.cmd_lbl = Gtk.Label(label="...")
            self.cmd_lbl.set_xalign(0.0)
            self.cmd_lbl.set_yalign(0.0)
            self.cmd_lbl.set_line_wrap(True)
            sw.add(self.cmd_lbl)
            self.body.pack_start(sw, True, True, 0)
        else:  # note
            self.note_stack = Gtk.Stack()
            sw_view = Gtk.ScrolledWindow()
            sw_view.set_policy(Gtk.PolicyType.NEVER, Gtk.PolicyType.AUTOMATIC)
            self.note_lbl = Gtk.Label()
            self.note_lbl.set_xalign(0.0)
            self.note_lbl.set_yalign(0.0)
            self.note_lbl.set_line_wrap(True)
            self.note_lbl.set_line_wrap_mode(Pango.WrapMode.WORD_CHAR)
            sw_view.add(self.note_lbl)
            sw_edit = Gtk.ScrolledWindow()
            sw_edit.set_policy(Gtk.PolicyType.NEVER, Gtk.PolicyType.AUTOMATIC)
            self.note_tv = Gtk.TextView()
            self.note_tv.set_wrap_mode(Gtk.WrapMode.WORD_CHAR)
            self.note_tv.get_buffer().connect("changed", self._on_note_changed)
            sw_edit.add(self.note_tv)
            self.note_stack.add_named(sw_view, "view")
            self.note_stack.add_named(sw_edit, "edit")
            self.body.pack_start(self.note_stack, True, True, 0)

        row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL)
        sp = Gtk.Label()
        sp.set_hexpand(True)
        grip = Gtk.Label(label="◢")
        grip.get_style_context().add_class("rb-grip")
        row.pack_start(sp, True, True, 0)
        row.pack_end(grip, False, False, 0)
        row.set_margin_end(6)
        row.set_margin_bottom(3)
        self.outer.pack_end(row, False, False, 0)

    def _add_handles(self, overlay):
        """Alças invisíveis nas bordas para redimensionar com o mouse."""
        specs = (
            (Gtk.Align.END, Gtk.Align.FILL, 8, -1, Gdk.WindowEdge.EAST, "ew-resize"),
            (Gtk.Align.FILL, Gtk.Align.END, -1, 8, Gdk.WindowEdge.SOUTH, "ns-resize"),
            (Gtk.Align.END, Gtk.Align.END, 18, 18, Gdk.WindowEdge.SOUTH_EAST, "se-resize"),
        )
        for ha, va, w, h, edge, cursor in specs:
            eb = Gtk.EventBox()
            eb.set_visible_window(False)
            eb.set_above_child(True)
            eb.set_halign(ha)
            eb.set_valign(va)
            eb.set_size_request(w, h)
            eb.add_events(Gdk.EventMask.BUTTON_PRESS_MASK)
            eb.connect("realize", self._set_cursor, cursor)
            eb.connect("button-press-event", self._on_resize_press, edge)
            overlay.add_overlay(eb)

    @staticmethod
    def _set_cursor(widget, name):
        gw = widget.get_window()
        if gw:
            try:
                gw.set_cursor(Gdk.Cursor.new_from_name(widget.get_display(), name))
            except Exception:
                pass

    @staticmethod
    def _player_cmd(cmd):
        rb.spawn(["playerctl", cmd])

    # ------------------------------------------------------------ mouse
    def _on_resize_press(self, _w, ev, edge):
        if ev.button == 1:
            self.begin_resize_drag(edge, 1, int(ev.x_root), int(ev.y_root), ev.time)
            return True
        return False

    def _on_header_press(self, _w, ev):
        if ev.button == 3:
            self._popup(ev)
            return True
        if ev.button == 1 and ev.type == Gdk.EventType.BUTTON_PRESS:
            self.begin_move_drag(1, int(ev.x_root), int(ev.y_root), ev.time)
            return True
        return False

    def _on_body_press(self, _w, ev):
        if ev.button == 3:
            self._popup(ev)
            return True
        if ev.button == 1:
            if self.spec.get("type") == "note" and ev.type == Gdk.EventType._2BUTTON_PRESS:
                self._toggle_note_edit()
                return True
            if self.editing:
                return False
            if ev.type == Gdk.EventType.BUTTON_PRESS:
                self.begin_move_drag(1, int(ev.x_root), int(ev.y_root), ev.time)
                return True
        return False

    def _popup(self, ev):
        menu = Gtk.Menu()
        menu.connect("selection-done", lambda m: m.destroy())  # não deixa menus acumulando na RAM
        if self.spec.get("type") == "note":
            it = Gtk.MenuItem(label="Editar nota")
            it.connect("activate", lambda _i: self._toggle_note_edit())
            menu.append(it)
        it_hide = Gtk.MenuItem(label="Ocultar este widget")
        it_hide.connect("activate", lambda _i: self.mgr.hide_widget(self.wid))
        it_gui = Gtk.MenuItem(label="Central de personalização...")
        it_gui.connect("activate", lambda _i: rb.spawn([rb.RB, "gui"]))
        menu.append(it_hide)
        menu.append(it_gui)
        menu.show_all()
        menu.popup_at_pointer(ev)

    # ------------------------------------------------------------ notas
    def _note_path(self):
        return os.path.join(rb.NOTES_DIR, self.spec.get("note_file") or f"{self.wid}.txt")

    def _load_note_text(self):
        p = self._note_path()
        os.makedirs(rb.NOTES_DIR, exist_ok=True)
        if not os.path.exists(p):
            with open(p, "w", encoding="utf-8") as f:
                f.write("Nova nota...")
        self._note_mtime = rb.mtime(p)
        with open(p, "r", encoding="utf-8", errors="ignore") as f:
            txt = f.read()
        set_txt(self.note_lbl, txt)
        buf = self.note_tv.get_buffer()
        buf.handler_block_by_func(self._on_note_changed)
        buf.set_text(txt)
        buf.handler_unblock_by_func(self._on_note_changed)

    def _toggle_note_edit(self, _btn=None):
        self.editing = not self.editing
        if self.editing:
            self.edit_btn.set_label("OK")
            self.note_stack.set_visible_child_name("edit")
            self.note_tv.grab_focus()
        else:
            self.edit_btn.set_label("✎")
            self._save_note_now()
            self.note_stack.set_visible_child_name("view")

    def _on_note_changed(self, _buf):
        if self.note_timer:
            GLib.source_remove(self.note_timer)
        self.note_timer = GLib.timeout_add(800, self._save_note_now)

    def _save_note_now(self):
        self.note_timer = None
        buf = self.note_tv.get_buffer()
        txt = buf.get_text(buf.get_start_iter(), buf.get_end_iter(), True)
        p = self._note_path()
        with open(p, "w", encoding="utf-8") as f:
            f.write(txt)
        self._note_mtime = rb.mtime(p)
        set_txt(self.note_lbl, txt)
        return False

    # ------------------------------------------------------------ atualização
    def due(self, tick):
        wtype = self.spec.get("type", "note")
        if wtype == "command":
            every = max(1, max(10, int(self.spec.get("interval", 10))) // TICK)
        else:
            every = EVERY.get(wtype, 1)
        return tick % every == 0

    def refresh_content(self, force=False):
        wtype = self.spec.get("type", "note")
        if wtype == "calendar":
            self._refresh_calendar(force)
        elif wtype == "music":
            self._refresh_music()
        elif wtype == "stats":
            self._refresh_stats()
        elif wtype == "clock":
            now = datetime.datetime.now()
            set_txt(self.clk_time, now.strftime("%H:%M"))
            set_txt(self.clk_date, now.strftime("%a, %d %b %Y"))
        elif wtype == "command":
            self._refresh_command()
        elif wtype == "note" and not self.editing:
            if force or rb.mtime(self._note_path()) != self._note_mtime:
                self._load_note_text()

    def _refresh_calendar(self, force):
        now = datetime.datetime.now()
        key = (now.year, now.month, now.day)
        if not force and key == self._cal_key:
            return                                   # nada mudou: não refaz o markup
        self._cal_key = key
        theme = self.mgr.theme
        set_txt(self.title_lbl, f"{MESES[now.month - 1].upper()} {now.year}")
        for ch in self.cal_grid.get_children():          # refeito só quando o dia muda
            self.cal_grid.remove(ch)
            ch.destroy()
        for col, d in enumerate("dstqqss"):
            lb = Gtk.Label(label=d)
            lb.get_style_context().add_class("rb-dow")
            self.cal_grid.attach(lb, col, 0, 1, 1)
        for row, week in enumerate(calendar.Calendar(calendar.SUNDAY).monthdayscalendar(now.year, now.month), 1):
            for col, d in enumerate(week):
                if not d:
                    continue
                lb = Gtk.Label(label=str(d))
                ctx = lb.get_style_context()
                ctx.add_class("rb-day")
                if d == now.day:
                    ctx.add_class("rb-today")
                self.cal_grid.attach(lb, col, row, 1, 1)
        self.cal_grid.show_all()

    def _refresh_music(self):
        if self._mus_skip > 0:        # sem player: espera mais antes de perguntar de novo
            self._mus_skip -= 1
            return
        fmt = SEP.join(["{{status}}", "{{artist}}", "{{title}}", "{{position}}", "{{mpris:length}}"])
        raw = run(["playerctl", "metadata", "--format", fmt], timeout=0.8)
        if not raw or SEP not in raw:
            set_txt(self.mus_artist, "Sem mídia ativa")
            set_txt(self.mus_title, "")
            if self.mus_bar.get_fraction() != 0.0:
                self.mus_bar.set_fraction(0.0)
            self._mus_skip = 2
            return
        self._mus_skip = 0
        parts = (raw.split(SEP) + [""] * 5)[:5]
        status, artist, title, pos, length = parts
        icon = "▸" if status == "Playing" else "❚❚"
        set_txt(self.mus_artist, f"{icon} {artist or 'Mídia'}")
        set_txt(self.mus_title, title)
        try:
            frac = max(0.0, min(1.0, float(pos) / float(length)))
        except Exception:
            frac = 0.0
        if abs(self.mus_bar.get_fraction() - frac) > 0.005:
            self.mus_bar.set_fraction(frac)

    def _find_battery(self):
        for name in ("BAT0", "BAT1"):
            p = f"/sys/class/power_supply/{name}/capacity"
            if os.path.exists(p):
                return p
        return None

    def _refresh_stats(self):
        cpu = 0.0
        try:
            with open("/proc/stat") as f:
                nums = [int(x) for x in f.readline().split()[1:]]
            idle = nums[3] + (nums[4] if len(nums) > 4 else 0)
            total = sum(nums)
            if self.prev_cpu:
                dt, di = total - self.prev_cpu[0], idle - self.prev_cpu[1]
                if dt > 0:
                    cpu = (dt - di) * 100.0 / dt
            self.prev_cpu = (total, idle)
        except Exception:
            pass
        ram = 0.0
        try:
            mem = {}
            with open("/proc/meminfo") as f:
                for line in f:
                    k, v = line.split(":", 1)
                    if k in ("MemTotal", "MemAvailable", "MemFree"):
                        mem[k] = int(v.split()[0])
                    if "MemTotal" in mem and "MemAvailable" in mem:
                        break
            tot = mem.get("MemTotal", 1)
            ram = (tot - mem.get("MemAvailable", mem.get("MemFree", 0))) * 100.0 / tot
        except Exception:
            pass
        disk = 0.0
        try:
            st = os.statvfs("/")
            used = st.f_blocks - st.f_bfree
            total = used + st.f_bavail
            disk = used * 100.0 / total if total else 0.0
        except Exception:
            pass
        bat = None
        if self._bat_path is False:
            self._bat_path = self._find_battery()
        charging = False
        if self._bat_path:
            try:
                with open(self._bat_path) as f:
                    bat = int(f.read().strip())
                with open(os.path.join(os.path.dirname(self._bat_path), "status")) as f:
                    charging = f.read().strip() in ("Charging", "Full", "Not charging")
            except Exception:
                pass
        for key, val in (("cpu", cpu), ("ram", ram), ("disk", disk)):
            _box, lbl, bar, label = self.stat_rows[key]
            pct = int(round(val))
            set_txt(lbl, f"{pct}%")
            frac = max(0.0, min(1.0, pct / 100.0))
            if bar.get_fraction() != frac:
                bar.set_fraction(frac)
        box, lbl, bar, label = self.stat_rows["bat"]
        if bat is None:
            if box.get_visible():
                box.set_no_show_all(True)
                box.hide()
        else:
            if not box.get_visible():
                box.set_no_show_all(False)
                box.show_all()
            set_txt(lbl, f"⚡{bat}%" if charging else f"{bat}%")
            frac = max(0.0, min(1.0, bat / 100.0))
            if bar.get_fraction() != frac:
                bar.set_fraction(frac)

    def _refresh_command(self):
        cmd = self.spec.get("command", "").strip()
        if not cmd or self._cmd_busy:
            return
        self._cmd_busy = True

        def work():
            try:
                out = subprocess.check_output(["sh", "-c", cmd], text=True, timeout=5,
                                              stderr=subprocess.STDOUT).strip()
            except Exception as e:
                out = str(e)
            GLib.idle_add(self._set_cmd_text, (out or "(sem saída)")[:4000])

        threading.Thread(target=work, daemon=True).start()

    def _set_cmd_text(self, txt):
        set_txt(self.cmd_lbl, txt)
        self._cmd_busy = False
        return False


class Manager:
    def __init__(self):
        self.theme = rb.read_conf()
        self.cfg = load_widgets()
        self.windows = {}
        self.save_timer = None
        self.ticks = 0
        self.css = Gtk.CssProvider()
        self.t_mtime = rb.mtime(rb.CONF_PATH)
        self.w_mtime = rb.mtime(rb.WIDGETS_PATH)
        Gtk.StyleContext.add_provider_for_screen(Gdk.Screen.get_default(), self.css, 860)
        self.apply_css()
        self.sync()
        # únicos timers do processo (em segundos inteiros: o GLib agrupa os despertares)
        GLib.timeout_add_seconds(TICK, self.tick)
        GLib.timeout_add_seconds(3, self.watch)

    def tick(self):
        self.ticks += 1
        for w in self.windows.values():
            if w.get_visible() and w.due(self.ticks):
                w.refresh_content()
        return True

    def apply_css(self):
        t = self.theme
        ink, font, fs = t["INK"], t["FONT"], int(float(t.get("FONT_SIZE", 9)))
        line, band, hl = t["LINE"], t["BAND"], t["HL"]
        accent, alight, field, muted = t["ACCENT"], t["ACCENT_LIGHT"], t["FIELD_BG"], t["MUTED"]
        adark, depth = t.get("ACCENT_DARK", line), t.get("SHADOW", line)
        wbg = t.get("WIDGET_BG") or t["CREAM"]
        num = t.get("STATS_NUM") or ink
        dot = "#8A5F6E" if t.get("MODE") == "night" else "#B9CC8E"
        lines = [
            # contorno fino + borda grossa embaixo/à direita = profundidade sem compositor
            f".rb-widget {{ border-style: solid; border-width: 1px 2px 3px 1px; "
            f"border-color: {line} {depth} {depth} {line}; border-radius: 0; }}",
            f".rb-widget .rb-dot {{ color: {dot}; font-size: {max(6, fs - 2)}pt; }}",
            f".rb-widget .rb-dow {{ color: {muted}; font-size: {max(7, fs - 1)}pt; }}",
            f".rb-widget .rb-day {{ border: 1px solid {line}; background-color: {wbg}; font-size: {max(7, fs - 1)}pt; padding: 1px 0; }}",
            f".rb-widget .rb-today {{ background-color: {accent}; border-color: {adark}; font-weight: bold; }}",
            f".rb-widget .rb-num {{ color: {num}; font-weight: bold; }}",
            f".rb-widget, .rb-widget * {{ color: {ink}; font-family: '{font}', serif; font-size: {fs}pt; text-shadow: none; }}",
            f".rb-widget .rb-head {{ background-color: {band}; border-bottom: 1px dotted {line}; padding: 3px 8px; }}",
            ".rb-widget .rb-title { font-style: italic; }",
            f".rb-widget .rb-clock-big {{ font-size: {int(fs * 2.6)}pt; }}",
            f".rb-widget .rb-grip {{ font-size: {max(6, fs - 2)}pt; color: {muted}; }}",
            f".rb-widget .rb-mini-btn {{ padding: 1px 8px; border: 1px solid {line}; background-image: linear-gradient({alight}, {accent}); "
            f"border-radius: 10px; box-shadow: none; min-height: 16px; min-width: 16px; }}",
            f".rb-widget .rb-bar trough {{ background-color: {field}; border: 1px solid {line}; border-radius: 4px; min-height: 8px; }}",
            f".rb-widget .rb-bar progress {{ background-image: linear-gradient({alight}, {hl}); border-radius: 4px; min-height: 8px; }}",
            ".rb-widget viewport, .rb-widget scrolledwindow, .rb-widget .view, "
            ".rb-widget textview, .rb-widget textview text "
            "{ background-color: transparent; background-image: none; border: none; box-shadow: none; }",
        ]
        for spec in self.cfg.get("widgets", []):
            bgk = spec.get("bg", "CREAM")
            bg = wbg if bgk in ("", "CREAM") else resolve_color(t, bgk)
            lines.append(f"#rb-w-{spec['id']} {{ background-color: {bg}; }}")
            if spec.get("type") == "note":       # nota: faixa da mesma cor do papel, linha cheia
                lines.append(f"#rb-w-{spec['id']} .rb-head {{ background-color: {bg}; border-bottom: 1px solid {line}; }}")
        lines.append(f".rb-widget .rb-head-cal {{ background-color: {accent}; border-bottom: 1px solid {adark}; }}")
        lines.append(".rb-widget .rb-head-cal .rb-title { font-style: normal; letter-spacing: 3px; }")
        try:
            self.css.load_from_data("\n".join(lines).encode("utf-8"))
        except Exception as e:
            print("css:", e, file=sys.stderr)

    def sync(self):
        desired = {w["id"]: w for w in self.cfg.get("widgets", [])}
        for wid in list(self.windows):
            if wid not in desired or not desired[wid].get("visible", True):
                self.windows.pop(wid).destroy()
        for wid, spec in desired.items():
            if not spec.get("visible", True):
                continue
            win = self.windows.get(wid)
            if win is None:
                win = WidgetWindow(self, spec)
                self.windows[wid] = win
                win.show_positioned()
            else:
                win.spec = spec
                set_txt(win.title_lbl, spec.get("title", wid))
                win.apply_geometry()

    def schedule_save(self):
        if self.save_timer:
            GLib.source_remove(self.save_timer)
        self.save_timer = GLib.timeout_add(800, self.save_now)

    def save_now(self):
        self.save_timer = None
        rb.write_widgets(self.cfg)
        self.w_mtime = rb.mtime(rb.WIDGETS_PATH)
        return False

    def hide_widget(self, wid):
        for w in self.cfg.get("widgets", []):
            if w["id"] == wid:
                w["visible"] = False
        self.save_now()
        self.sync()

    def watch(self):
        changed = False
        tm = rb.mtime(rb.CONF_PATH)
        if tm != self.t_mtime:
            self.t_mtime = tm
            self.theme = rb.read_conf()
            for w in self.windows.values():
                w.refresh_content(force=True)
            changed = True
        wm = rb.mtime(rb.WIDGETS_PATH)
        if wm != self.w_mtime:
            self.w_mtime = wm
            self.cfg = load_widgets()
            self.sync()
            changed = True
        if changed:
            self.apply_css()
        return True


def kill_old():
    try:
        with open(PID_PATH) as f:
            pid = int(f.read().strip())
        if pid != os.getpid():
            with open(f"/proc/{pid}/cmdline", "rb") as f:
                if b"rb-widgets" in f.read():
                    os.kill(pid, signal.SIGTERM)
                    time.sleep(0.4)
    except Exception:
        pass


def main():
    os.makedirs(rb.DATA_DIR, exist_ok=True)
    kill_old()
    with open(PID_PATH, "w") as f:
        f.write(str(os.getpid()))
    signal.signal(signal.SIGINT, signal.SIG_DFL)
    signal.signal(signal.SIGTERM, signal.SIG_DFL)
    Manager()
    Gtk.main()


if __name__ == "__main__":
    main()
RWEOF

# =====================================================================
echo "==> 5. Central gráfica (retrobrutal-gui)..."
cat > "$BIN/retrobrutal-gui" <<'RGEOF'
#!/usr/bin/env python3
"""Central de personalização — tudo é salvo e aplicado automaticamente."""
import fcntl
import glob
import os
import shutil
import subprocess
import sys
import threading
import time

sys.path.insert(0, os.path.join(os.path.expanduser("~"), ".local", "share", "retrobrutal", "lib"))
import gi
gi.require_version("Gtk", "3.0")
gi.require_version("Gdk", "3.0")
from gi.repository import Gdk, GdkPixbuf, GLib, Gtk
import rbcommon as rb

PRESETS = (("sweetpea", "Sweet Pea"), ("matcha", "Matcha"), ("noite", "Noite (preto e rosa)"))
COLORS = (
    ("CREAM", "Fundo / janelas"), ("INK", "Contorno / texto"),
    ("ACCENT", "Destaque / cabeçalho do calendário"), ("ACCENT_LIGHT", "Destaque claro / xadrez"),
    ("ACCENT_DARK", "Destaque escuro"), ("DESK_BG", "Borda de fora da moldura"),
    ("NOTE_YELLOW", "Nota amarela"), ("NOTE_GREEN", "Nota verde"),
    ("SHADOW", "Profundidade (borda grossa)"), ("FIELD_BG", "Campos de texto"),
    ("LINE", "Bordas finas"), ("BAND", "Faixa de título"),
    ("HL", "Barras e seleção forte"), ("MINT", "Moldura e dock"),
)
BG_CHOICES = (("CREAM", "Creme"), ("NOTE_YELLOW", "Amarelo"), ("NOTE_GREEN", "Verde"),
              ("ACCENT", "Destaque"), ("ACCENT_LIGHT", "Claro"))


def rgba_hex(c):
    return "#{:02X}{:02X}{:02X}".format(*(max(0, min(255, round(v * 255))) for v in (c.red, c.green, c.blue)))


def hex_rgba(h):
    c = Gdk.RGBA()
    c.parse(h)
    return c


def parse_desktop(path):
    name, icon, hidden = os.path.basename(path).replace(".desktop", ""), "application-x-executable", False
    try:
        in_entry = False
        with open(path, "r", encoding="utf-8", errors="ignore") as f:
            for line in f:
                s = line.strip()
                if s.startswith("["):
                    in_entry = s == "[Desktop Entry]"
                    continue
                if not in_entry or "=" not in s:
                    continue
                k, v = s.split("=", 1)
                if k == "Name":
                    name = v.strip()
                elif k == "Icon":
                    icon = v.strip()
                elif k == "NoDisplay":
                    hidden = v.strip().lower() == "true"
    except OSError:
        pass
    return name, icon, hidden


def dock_item_path(item):
    if "/" in item:
        return item
    return os.path.join(rb.HOME, ".local", "share", "applications", f"rb-{item}.desktop")


USER_APPS = os.path.join(rb.HOME, ".local", "share", "applications")
USER_ICONS = os.path.join(rb.HOME, ".local", "share", "retrobrutal", "icons-user")
ICON_KEYS = ("Icon", "X-RB-Orig-Icon", "X-RB-Override", "X-RB-Orig-Path")


def icon_image(icon, size):
    """Gtk.Image a partir de um nome de ícone ou de um arquivo (arquivos já são
    carregados reduzidos: imagem grande não ocupa RAM à toa)."""
    if icon.startswith("/"):
        try:
            return Gtk.Image.new_from_pixbuf(GdkPixbuf.Pixbuf.new_from_file_at_size(icon, size, size))
        except Exception:
            icon = "application-x-executable"
    img = Gtk.Image.new_from_icon_name(icon, Gtk.IconSize.MENU)
    img.set_pixel_size(size)
    return img


def import_icon(src, stem):
    """Guarda a imagem escolhida na pasta de ícones do usuário, reduzida a no máximo
    128 px (poupa memória no dock e não quebra se o arquivo original for movido)."""
    os.makedirs(USER_ICONS, exist_ok=True)
    ext = os.path.splitext(src)[1].lower()
    if ext in (".svg", ".xpm"):
        dst = os.path.join(USER_ICONS, stem + ext)
        shutil.copyfile(src, dst)
        return dst
    dst = os.path.join(USER_ICONS, stem + ".png")
    pb = GdkPixbuf.Pixbuf.new_from_file_at_scale(src, 128, 128, True)
    pb.savev(dst, "png", [], [])
    return dst


def _read_lines(path):
    with open(path, "r", encoding="utf-8", errors="ignore") as f:
        return f.read().splitlines()


def _entry_kv(lines):
    kv, in_entry = {}, False
    for ln in lines:
        s = ln.strip()
        if s.startswith("["):
            in_entry = s == "[Desktop Entry]"
            continue
        if in_entry and "=" in s and not s.startswith("#"):
            k, v = s.split("=", 1)
            kv.setdefault(k.strip(), v.strip())
    return kv


def _rewrite(lines, icon, extra):
    """Troca a linha Icon= do grupo [Desktop Entry] (e as marcas X-RB-*)."""
    out, in_entry, found = [], False, False
    for ln in lines:
        s = ln.strip()
        if s.startswith("["):
            in_entry = s == "[Desktop Entry]"
            out.append(ln)
            if in_entry:
                found = True
                out.append(f"Icon={icon}")
                out.extend(extra)
            continue
        if in_entry and "=" in s:
            k = s.split("=", 1)[0].strip()
            if k in ICON_KEYS or k.startswith("Icon["):
                continue
        out.append(ln)
    if not found:
        raise ValueError("arquivo .desktop sem [Desktop Entry]")
    return out


def _write_desktop(target, lines):
    os.makedirs(USER_APPS, exist_ok=True)
    tmp = target + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        f.write("\n".join(lines) + "\n")
    os.replace(tmp, target)


def set_app_icon(path, icon):
    """Grava o ícone num .desktop do usuário (cópia que se sobrepõe ao do sistema).
    Devolve o caminho do arquivo gravado."""
    target = os.path.join(USER_APPS, os.path.basename(path))
    existed = os.path.exists(target)
    lines = _read_lines(target if existed else path)
    kv = _entry_kv(lines)
    orig = kv.get("X-RB-Orig-Icon") or kv.get("Icon") or "application-x-executable"
    if existed:
        override, orig_path = kv.get("X-RB-Override") == "true", kv.get("X-RB-Orig-Path", "")
    else:
        override, orig_path = (path != target), path
    extra = [f"X-RB-Orig-Icon={orig}"]
    if override:
        extra += ["X-RB-Override=true", f"X-RB-Orig-Path={orig_path}"]
    _write_desktop(target, _rewrite(lines, icon, extra))
    old = kv.get("Icon", "")
    if existed and old.startswith(USER_ICONS) and old != icon:
        try:
            os.remove(old)
        except OSError:
            pass
    return target


def has_custom_icon(path):
    target = os.path.join(USER_APPS, os.path.basename(path))
    try:
        return "X-RB-Orig-Icon=" in "\n".join(_read_lines(target))
    except OSError:
        return False


def restore_app_icon(path):
    """Volta ao ícone original. Devolve o caminho que o dock deve usar."""
    target = os.path.join(USER_APPS, os.path.basename(path))
    if not os.path.exists(target):
        return path
    lines = _read_lines(target)
    kv = _entry_kv(lines)
    orig = kv.get("X-RB-Orig-Icon")
    if orig is None:
        return target
    cur = kv.get("Icon", "")
    if kv.get("X-RB-Override") == "true":
        result = kv.get("X-RB-Orig-Path") or path
        os.remove(target)
    else:
        _write_desktop(target, _rewrite(lines, orig, []))
        result = target
    if cur.startswith(USER_ICONS):
        try:
            os.remove(cur)
        except OSError:
            pass
    return result


def nm_run(args, timeout=25):
    try:
        r = subprocess.run(["nmcli", *args], stdin=subprocess.DEVNULL, capture_output=True,
                           text=True, timeout=timeout)
        return r.returncode, (r.stdout or "").strip(), (r.stderr or "").strip()
    except (OSError, subprocess.TimeoutExpired) as e:
        return 127, "", str(e)


def nm_split(line):
    """Divide uma linha 'a:b:c' do 'nmcli -t' respeitando o escape '\\:'."""
    out, cur, i = [], "", 0
    while i < len(line):
        ch = line[i]
        if ch == "\\" and i + 1 < len(line):
            cur += line[i + 1]
            i += 2
            continue
        if ch == ":":
            out.append(cur)
            cur = ""
        else:
            cur += ch
        i += 1
    out.append(cur)
    return out


class App(Gtk.Window):
    def __init__(self):
        super().__init__(title="RetroBrutal — Central de Personalização")
        self.set_default_size(800, 560)
        self.set_position(Gtk.WindowPosition.CENTER)
        self.cfg = rb.read_conf()
        self.loading = False
        self.color_btns = {}
        self.parts = set()
        self.part_timer = None
        self.busy = False
        self.apps_cache = None
        self.apps_built = False
        self.apps_box = None
        self.apps_list = None
        self.apps_search = None
        self.sys_page = None
        self.net_inited = False
        self.net_busy = False
        self.net_wifi_dev = None
        self.net_loading = False

        self.css = Gtk.CssProvider()
        Gtk.StyleContext.add_provider_for_screen(Gdk.Screen.get_default(), self.css, 801)
        self.refresh_css()

        root = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=6)
        for m in ("top", "bottom", "start", "end"):
            getattr(root, f"set_margin_{m}")(10)
        self.add(root)
        nb = Gtk.Notebook()
        nb.append_page(self.tab_theme(), Gtk.Label(label="Tema & cores"))
        nb.append_page(self.tab_wallpapers(), Gtk.Label(label="Papéis de parede"))
        nb.append_page(self.tab_widgets(), Gtk.Label(label="Widgets"))
        nb.append_page(self.tab_dock(), Gtk.Label(label="Dock & barra"))
        nb.append_page(self.tab_apps(), Gtk.Label(label="Apps & ícones"))
        nb.append_page(self.tab_screen(), Gtk.Label(label="Tela"))
        nb.append_page(self.tab_mouse(), Gtk.Label(label="Mouse"))
        nb.append_page(self.tab_system(), Gtk.Label(label="Sistema"))
        nb.connect("switch-page", self.on_switch_page)
        root.pack_start(nb, True, True, 0)
        self.status = Gtk.Label(label="Tudo é salvo e aplicado automaticamente.")
        self.status.set_xalign(0.0)
        root.pack_end(self.status, False, False, 2)
        self.connect("destroy", Gtk.main_quit)

    # ------------------------------------------------------------ infra
    def set_status(self, msg):
        self.status.set_text(msg)

    def refresh_css(self):
        path = os.path.join(rb.HOME, ".config", "gtk-3.0", "gtk.css")
        try:
            self.css.load_from_path(path)
        except Exception:
            pass

    def save(self, **kv):
        rb.write_conf_keys({k: str(v) for k, v in kv.items()})
        self.cfg.update({k: str(v) for k, v in kv.items()})

    def run_async(self, args, done=None, msg="Aplicando..."):
        self.set_status(msg)
        try:
            p = subprocess.Popen(args, stdin=subprocess.DEVNULL,
                                 stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
        except OSError as e:
            self.set_status(f"Erro: {e}")
            return

        def finished(_pid, _status):
            self.set_status("Salvo e aplicado.")
            if done:
                done()

        GLib.child_watch_add(GLib.PRIORITY_DEFAULT, p.pid, finished)

    def schedule(self, part):
        """Aplica 'part' depois de uma pausa (junta várias mudanças seguidas)."""
        self.parts.add(part)
        if self.part_timer:
            GLib.source_remove(self.part_timer)
        self.part_timer = GLib.timeout_add(600, self.flush_parts)
        self.set_status("Salvo — aplicando em instantes...")

    def flush_parts(self):
        self.part_timer = None
        if self.busy:
            self.part_timer = GLib.timeout_add(600, self.flush_parts)
            return False
        parts = ["all"] if "all" in self.parts else sorted(self.parts)
        self.parts = set()
        self.run_parts(parts)
        return False

    def run_parts(self, parts):
        if not parts:
            self.busy = False
            return
        self.busy = True
        p = parts.pop(0)
        self.run_async([rb.RB, "part", p], done=lambda: self.run_parts(parts))

    def after_theme_change(self):
        self.cfg = rb.read_conf()
        self.loading = True
        for k, btn in self.color_btns.items():
            btn.set_rgba(hex_rgba(self.cfg.get(k, "#FFFFFF")))
        self.night_sw.set_active(self.cfg.get("MODE") == "night")
        self.loading = False
        self.refresh_css()
        self.reload_previews()

    # ------------------------------------------------------------ aba: tema
    def tab_theme(self):
        sw = Gtk.ScrolledWindow()
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=10)
        for m in ("top", "bottom", "start", "end"):
            getattr(box, f"set_margin_{m}")(10)
        sw.add(box)

        row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
        row.pack_start(Gtk.Label(label="Modo noturno (preto e rosa)", xalign=0), False, False, 0)
        self.night_sw = Gtk.Switch()
        self.night_sw.set_active(self.cfg.get("MODE") == "night")
        self.night_sw.connect("notify::active", self.on_night)
        row.pack_start(self.night_sw, False, False, 0)
        row.pack_start(Gtk.Label(label="   Automático (19h–6h)", xalign=0), False, False, 0)
        auto = Gtk.Switch()
        auto.set_active(self.cfg.get("NIGHT_AUTO") == "yes")
        auto.connect("notify::active", lambda s, _p: self.save(NIGHT_AUTO="yes" if s.get_active() else "no"))
        row.pack_start(auto, False, False, 0)
        box.pack_start(row, False, False, 0)

        box.pack_start(Gtk.Label(label="Paletas prontas:", xalign=0), False, False, 0)
        prow = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        for pid, label in PRESETS:
            b = Gtk.Button(label=label)
            b.connect("clicked", lambda _b, p=pid: self.run_async(
                [rb.RB, "preset", p], done=self.after_theme_change, msg="Trocando paleta..."))
            prow.pack_start(b, True, True, 0)
        box.pack_start(prow, False, False, 0)
        box.pack_start(Gtk.Separator(), False, False, 4)

        grid = Gtk.Grid(column_spacing=12, row_spacing=8)
        for i, (key, text) in enumerate(COLORS):
            cb = Gtk.ColorButton()
            cb.set_rgba(hex_rgba(self.cfg.get(key, "#FFFFFF")))
            cb.connect("color-set", self.on_color, key)
            self.color_btns[key] = cb
            grid.attach(Gtk.Label(label=text, xalign=0), (i % 2) * 2, i // 2, 1, 1)
            grid.attach(cb, (i % 2) * 2 + 1, i // 2, 1, 1)
        box.pack_start(grid, False, False, 0)
        box.pack_start(Gtk.Separator(), False, False, 4)
        self.build_widget_colors(box)
        box.pack_start(Gtk.Separator(), False, False, 4)

        g2 = Gtk.Grid(column_spacing=12, row_spacing=8)
        g2.attach(Gtk.Label(label="Tamanho da fonte", xalign=0), 0, 0, 1, 1)
        fs = Gtk.SpinButton.new_with_range(7, 16, 1)
        fs.set_value(float(self.cfg["FONT_SIZE"]))
        fs.connect("value-changed", lambda w: (self.save(FONT_SIZE=int(w.get_value())), self.schedule("all")))
        g2.attach(fs, 1, 0, 1, 1)
        g2.attach(Gtk.Label(label="Sombra dura (px)", xalign=0), 2, 0, 1, 1)
        sh = Gtk.SpinButton.new_with_range(0, 16, 1)
        sh.set_value(float(self.cfg["SHADOW_OFFSET"]))
        sh.connect("value-changed", lambda w: (self.save(SHADOW_OFFSET=int(w.get_value())), self.schedule("shadow")))
        g2.attach(sh, 3, 0, 1, 1)
        box.pack_start(g2, False, False, 0)
        return sw

    # bolinhas de cor (as do modo atual) + seletor completo + automático
    def build_widget_colors(self, box):
        night = self.cfg.get("MODE") == "night"
        sets = (
            ("WIDGET_BG", "Fundo dos widgets",
             ("#161416", "#1F1D1F", "#2E2328", "#3F3036", "#121012") if night else
             ("#FFFFFF", "#FFFDF3", "#FDECEF", "#EEF6F9", "#F1F6E6", "#F3ECF6")),
            ("STATS_NUM", "Números do bloco sistema",
             ("#ECE4E6", "#F1A9B8", "#C9A0AE", "#E8C6D2", "#FFFFFF") if night else
             ("#5F4F53", "#C8607F", "#4F7A8E", "#5F7F45", "#8D3A52", "#2F2A2C")),
        )
        for key, title, colors in sets:
            box.pack_start(Gtk.Label(label=title, xalign=0), False, False, 0)
            row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=6)
            for col in colors:
                b = Gtk.Button()
                b.set_size_request(26, 26)
                b.set_tooltip_text(col)
                prov = Gtk.CssProvider()
                prov.load_from_data(f"button {{ background-image: none; background-color: {col}; border: 1px solid #9a8a8e; "
                                    f"border-radius: 7px; min-width: 22px; min-height: 22px; padding: 0; }}".encode())
                b.get_style_context().add_provider(prov, Gtk.STYLE_PROVIDER_PRIORITY_USER + 10)
                b.connect("clicked", lambda _b, k=key, c=col: self.set_widget_color(k, c))
                row.pack_start(b, False, False, 0)
            cb = Gtk.ColorButton()
            cb.set_tooltip_text("outra cor…")
            cur = self.cfg.get(key, "")
            if cur:
                cb.set_rgba(hex_rgba(cur))
            cb.connect("color-set", lambda w, k=key: self.set_widget_color(k, rgba_hex(w.get_rgba())))
            row.pack_start(cb, False, False, 6)
            auto = Gtk.Button(label="automático")
            auto.connect("clicked", lambda _b, k=key: self.set_widget_color(k, ""))
            row.pack_start(auto, False, False, 0)
            box.pack_start(row, False, False, 0)
        hint = Gtk.Label(label="'Automático' segue o tema; ao trocar entre claro e escuro, volta ao automático.", xalign=0)
        hint.set_line_wrap(True)
        box.pack_start(hint, False, False, 0)

    def set_widget_color(self, key, color):
        self.save(**{key: color})
        self.set_status("Cor aplicada nos widgets." if color else "Cor automática.")

    def on_night(self, sw, _p):
        if self.loading:
            return
        self.run_async([rb.RB, "night", "on" if sw.get_active() else "off"],
                       done=self.after_theme_change, msg="Trocando modo...")

    def on_color(self, btn, key):
        self.save(**{key: rgba_hex(btn.get_rgba())})
        self.schedule("all")

    # ------------------------------------------------------------ aba: wallpapers
    def tab_wallpapers(self):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=12)
        for m in ("top", "bottom", "start", "end"):
            getattr(box, f"set_margin_{m}")(12)
        fr = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
        fr.pack_start(Gtk.Label(label="Moldura xadrez ao redor da tela", xalign=0), False, False, 0)
        frs = Gtk.Switch()
        frs.set_active(self.cfg.get("DESKTOP_FRAME", "yes") == "yes")
        frs.connect("notify::active", lambda w, _p: self.run_async(
            [rb.RB, "set", "DESKTOP_FRAME", "yes" if w.get_active() else "no"],
            done=self.reload_previews, msg="Aplicando moldura..."))
        fr.pack_start(frs, False, False, 0)
        box.pack_start(fr, False, False, 0)
        cols = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=16)
        self.previews = {}
        for which, title, auto_label in (("desktop", "Área de trabalho", "Automático (xadrez)"),
                                         ("lock", "Tela de bloqueio / login", "Automático (xadrez)")):
            col = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=6)
            col.pack_start(Gtk.Label(label=title, xalign=0), False, False, 0)
            img = Gtk.Image()
            img.set_size_request(300, 170)
            self.previews[which] = img
            col.pack_start(img, False, False, 0)
            b1 = Gtk.Button(label=auto_label)
            b1.connect("clicked", lambda _b, w=which: self.set_wallpaper(w, "auto"))
            b2 = Gtk.Button(label="Escolher imagem...")
            b2.connect("clicked", lambda _b, w=which: self.pick_wallpaper(w))
            col.pack_start(b1, False, False, 0)
            col.pack_start(b2, False, False, 0)
            cols.pack_start(col, True, True, 0)
        box.pack_start(cols, False, False, 0)
        row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        row.pack_start(Gtk.Label(label="Desenhar cadeado, relógio e música ao bloquear (Super+L)", xalign=0), True, True, 0)
        sw = Gtk.Switch()
        sw.set_active(self.cfg.get("LOCK_BAKE_INFO", "yes") == "yes")
        sw.connect("notify::active", lambda s, _p: self.save(LOCK_BAKE_INFO="yes" if s.get_active() else "no"))
        row.pack_end(sw, False, False, 0)
        box.pack_start(row, False, False, 6)
        self.reload_previews()
        return box

    def reload_previews(self):
        cfg = rb.read_conf()
        d = cfg["DESKTOP_WALLPAPER"]
        if d == "auto-floral":
            d = os.path.join(rb.DATA_DIR, "desktop_floral.png")
        elif d == "auto-gingham" or not os.path.exists(d):
            d = os.path.join(rb.DATA_DIR, "gingham.png")
        l = cfg["LOCK_WALLPAPER"]
        if l in ("auto-gingham", "auto-waves") or not os.path.exists(l):
            l = os.path.join(rb.DATA_DIR, "gingham.png")
        for which, path in (("desktop", d), ("lock", l)):
            try:
                self.previews[which].set_from_pixbuf(
                    GdkPixbuf.Pixbuf.new_from_file_at_scale(path, 300, 170, True))
            except Exception:
                pass

    def set_wallpaper(self, which, value):
        self.run_async([rb.RB, "wallpaper", which, value],
                       done=self.reload_previews, msg="Gerando papel de parede...")

    def pick_wallpaper(self, which):
        dlg = Gtk.FileChooserDialog(title="Escolha uma imagem", parent=self,
                                    action=Gtk.FileChooserAction.OPEN)
        dlg.add_buttons("Cancelar", Gtk.ResponseType.CANCEL, "Abrir", Gtk.ResponseType.OK)
        flt = Gtk.FileFilter()
        flt.set_name("Imagens")
        for p in ("*.png", "*.jpg", "*.jpeg", "*.webp"):
            flt.add_pattern(p)
        dlg.add_filter(flt)
        if dlg.run() == Gtk.ResponseType.OK:
            self.set_wallpaper(which, dlg.get_filename())
        dlg.destroy()

    # ------------------------------------------------------------ aba: widgets
    def tab_widgets(self):
        outer = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=8)
        for m in ("top", "bottom", "start", "end"):
            getattr(outer, f"set_margin_{m}")(10)
        tip = Gtk.Label(label="Na área de trabalho: arraste pelo título ou corpo; redimensione pelas bordas e pelo canto ◢; "
                              "botão direito para ocultar. Notas: 2 cliques ou ✎ para editar. "
                              "Dica: menos widgets visíveis = menos CPU/RAM.")
        tip.set_xalign(0.0)
        tip.set_line_wrap(True)
        outer.pack_start(tip, False, False, 0)
        sw = Gtk.ScrolledWindow()
        self.w_list = Gtk.ListBox()
        self.w_list.set_selection_mode(Gtk.SelectionMode.NONE)
        sw.add(self.w_list)
        outer.pack_start(sw, True, True, 0)

        add = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=6)
        self.new_type = Gtk.ComboBoxText()
        for tid, tl in (("note", "Nota adesiva"), ("clock", "Relógio grande"), ("command", "Comando shell"),
                        ("calendar", "Calendário"), ("music", "Música"), ("stats", "Monitor do sistema")):
            self.new_type.append(tid, tl)
        self.new_type.set_active_id("note")
        self.new_title = Gtk.Entry(placeholder_text="Título")
        self.new_cmd = Gtk.Entry(placeholder_text="Comando (para 'Comando shell', atualiza a cada 10s+)")
        self.new_bg = Gtk.ComboBoxText()
        for cid, cl in BG_CHOICES:
            self.new_bg.append(cid, cl)
        self.new_bg.set_active_id("NOTE_YELLOW")
        b = Gtk.Button(label="+ Adicionar")
        b.connect("clicked", self.on_add_widget)
        reset = Gtk.Button(label="Layout padrão")
        reset.connect("clicked", self.on_reset_widgets)
        for w in (self.new_type, self.new_title, self.new_cmd, self.new_bg, b, reset):
            add.pack_start(w, w in (self.new_title, self.new_cmd), True, 0)
        outer.pack_start(add, False, False, 0)
        self.fill_widgets()
        return outer

    def fill_widgets(self):
        for c in self.w_list.get_children():
            self.w_list.remove(c)
            c.destroy()
        data = rb.read_widgets() or {"widgets": []}
        for spec in data["widgets"]:
            row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
            for m in ("top", "bottom", "start", "end"):
                getattr(row, f"set_margin_{m}")(4)
            row.pack_start(Gtk.Label(label=f"{spec.get('title', spec['id'])}  [{spec.get('type')}]", xalign=0), True, True, 0)
            for key, lo, hi in (("w", 130, 900), ("h", 85, 900)):
                row.pack_start(Gtk.Label(label=key.upper()), False, False, 0)
                sp = Gtk.SpinButton.new_with_range(lo, hi, 10)
                sp.set_value(float(spec.get(key, 200)))
                sp.connect("value-changed", self.on_widget_size, spec["id"], key)
                row.pack_start(sp, False, False, 0)
            cb = Gtk.ComboBoxText()
            for cid, cl in BG_CHOICES:
                cb.append(cid, cl)
            cb.set_active_id(spec.get("bg", "CREAM"))
            cb.connect("changed", self.on_widget_bg, spec["id"])
            row.pack_start(cb, False, False, 0)
            sw = Gtk.Switch()
            sw.set_active(bool(spec.get("visible", True)))
            sw.connect("notify::active", self.on_widget_visible, spec["id"])
            row.pack_start(sw, False, False, 0)
            d = Gtk.Button(label="✕")
            d.connect("clicked", self.on_widget_delete, spec["id"])
            row.pack_start(d, False, False, 0)
            self.w_list.add(row)
        self.w_list.show_all()

    def edit_widget(self, wid, **changes):
        data = rb.read_widgets()
        if not data:
            return
        for w in data["widgets"]:
            if w["id"] == wid:
                w.update(changes)
        rb.write_widgets(data)
        self.set_status("Widget salvo automaticamente.")

    def on_widget_size(self, sp, wid, key):
        self.edit_widget(wid, **{key: int(sp.get_value())})

    def on_widget_bg(self, cb, wid):
        if cb.get_active_id():
            self.edit_widget(wid, bg=cb.get_active_id())

    def on_widget_visible(self, sw, _p, wid):
        self.edit_widget(wid, visible=sw.get_active())

    def on_widget_delete(self, _b, wid):
        data = rb.read_widgets()
        if data:
            data["widgets"] = [w for w in data["widgets"] if w["id"] != wid]
            rb.write_widgets(data)
        self.fill_widgets()
        self.set_status("Widget removido.")

    def on_add_widget(self, _b):
        wtype = self.new_type.get_active_id() or "note"
        title = self.new_title.get_text().strip() or {
            "note": "nota", "clock": "relógio", "command": "comando",
            "calendar": "calendário", "music": "agora tocando", "stats": "sistema"}[wtype]
        data = rb.read_widgets() or {"widgets": []}
        off = (len(data["widgets"]) % 6) * 24
        wid = f"{wtype}-{int(time.time()) % 1000000}"
        spec = {"id": wid, "type": wtype, "title": title, "x": 280 + off, "y": 80 + off,
                "w": 210, "h": 150, "visible": True, "bg": self.new_bg.get_active_id() or "CREAM",
                "command": self.new_cmd.get_text().strip(), "interval": 10}
        if wtype == "note":
            spec["note_file"] = f"{wid}.txt"
        data["widgets"].append(spec)
        rb.write_widgets(data)
        self.new_title.set_text("")
        self.new_cmd.set_text("")
        self.fill_widgets()
        self.set_status(f"Widget '{title}' adicionado.")

    def on_reset_widgets(self, _b):
        try:
            os.remove(rb.WIDGETS_PATH)
        except OSError:
            pass
        GLib.timeout_add(3500, lambda: (self.fill_widgets(), False)[1])
        self.set_status("Layout padrão restaurado.")

    # ------------------------------------------------------------ aba: dock & barra
    def tab_dock(self):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=10)
        for m in ("top", "bottom", "start", "end"):
            getattr(box, f"set_margin_{m}")(10)
        r = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
        r.pack_start(Gtk.Label(label="Tamanho dos ícones (px)", xalign=0), False, False, 0)
        scale = Gtk.Scale.new_with_range(Gtk.Orientation.HORIZONTAL, 24, 96, 2)
        scale.set_value(float(self.cfg["DOCK_ICON_SIZE"]))
        scale.set_value_pos(Gtk.PositionType.RIGHT)
        scale.connect("value-changed", lambda s: (self.save(DOCK_ICON_SIZE=int(s.get_value())), self.schedule("bars")))
        r.pack_start(scale, True, True, 0)
        box.pack_start(r, False, False, 0)

        o = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=12)
        o.pack_start(Gtk.Label(label="Dock:"), False, False, 0)
        en = Gtk.Switch()
        en.set_active(self.cfg["DOCK_ENABLED"] == "yes")
        en.connect("notify::active", lambda s, _p: (self.save(DOCK_ENABLED="yes" if s.get_active() else "no"), self.schedule("bars")))
        o.pack_start(en, False, False, 0)
        o.pack_start(Gtk.Label(label="Posição:"), False, False, 0)
        pos = Gtk.ComboBoxText()
        for pid, pl in (("bottom", "Inferior"), ("top", "Superior"), ("left", "Esquerda"), ("right", "Direita")):
            pos.append(pid, pl)
        pos.set_active_id(self.cfg["DOCK_POSITION"])
        pos.connect("changed", lambda w: (self.save(DOCK_POSITION=w.get_active_id()), self.schedule("bars")))
        o.pack_start(pos, False, False, 0)
        o.pack_start(Gtk.Label(label="Auto-ocultar (só o dock):"), False, False, 0)
        ah = Gtk.Switch()
        ah.set_active(self.cfg["DOCK_AUTOHIDE"] == "yes")
        ah.connect("notify::active", lambda s, _p: (self.save(DOCK_AUTOHIDE="yes" if s.get_active() else "no"), self.schedule("bars")))
        o.pack_start(ah, False, False, 0)
        box.pack_start(o, False, False, 0)

        o2 = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=12)
        o2.pack_start(Gtk.Label(label="Margem do dock (px):"), False, False, 0)
        mg = Gtk.SpinButton.new_with_range(0, 80, 2)
        mg.set_value(float(self.cfg["DOCK_MARGIN"]))
        mg.connect("value-changed", lambda w: (self.save(DOCK_MARGIN=int(w.get_value())), self.schedule("bars")))
        o2.pack_start(mg, False, False, 0)
        o2.pack_start(Gtk.Label(label="Barra superior (sempre fixa):"), False, False, 0)
        bp = Gtk.ComboBoxText()
        bp.append("top", "Topo")
        bp.append("bottom", "Inferior")
        bp.set_active_id(self.cfg["BAR_POSITION"])
        bp.connect("changed", lambda w: (self.save(BAR_POSITION=w.get_active_id()), self.schedule("bars")))
        o2.pack_start(bp, False, False, 0)
        o2.pack_start(Gtk.Label(label="Altura (px):"), False, False, 0)
        bh = Gtk.SpinButton.new_with_range(22, 60, 2)
        bh.set_value(float(self.cfg["BAR_HEIGHT"]))
        bh.connect("value-changed", lambda w: (self.save(BAR_HEIGHT=int(w.get_value())), self.schedule("bars")))
        o2.pack_start(bh, False, False, 0)
        box.pack_start(o2, False, False, 0)
        box.pack_start(Gtk.Separator(), False, False, 2)

        top = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        top.pack_start(Gtk.Label(label="Ícones do dock (ordem):", xalign=0), True, True, 0)
        add = Gtk.Button(label="+ Adicionar app")
        add.connect("clicked", self.on_add_app)
        top.pack_end(add, False, False, 0)
        box.pack_start(top, False, False, 0)
        sw = Gtk.ScrolledWindow()
        self.dock_list = Gtk.ListBox()
        self.dock_list.set_selection_mode(Gtk.SelectionMode.NONE)
        sw.add(self.dock_list)
        box.pack_start(sw, True, True, 0)
        self.fill_dock()
        return box

    def dock_items(self):
        return [i for i in self.cfg.get("DOCK_ITEMS", "").split() if i]

    def save_dock(self, items):
        self.save(DOCK_ITEMS=" ".join(items))
        self.schedule("bars")
        self.fill_dock()

    def fill_dock(self):
        for c in self.dock_list.get_children():
            self.dock_list.remove(c)
            c.destroy()
        items = self.dock_items()
        for idx, item in enumerate(items):
            name, icon, _h = parse_desktop(dock_item_path(item))
            row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
            for m in ("top", "bottom", "start", "end"):
                getattr(row, f"set_margin_{m}")(3)
            row.pack_start(icon_image(icon, 24), False, False, 0)
            row.pack_start(Gtk.Label(label=name, xalign=0), True, True, 0)
            up = Gtk.Button(label="▲")
            up.set_sensitive(idx > 0)
            up.connect("clicked", self.on_move, idx, -1)
            dn = Gtk.Button(label="▼")
            dn.set_sensitive(idx < len(items) - 1)
            dn.connect("clicked", self.on_move, idx, 1)
            rm = Gtk.Button(label="✕")
            rm.connect("clicked", self.on_remove_item, idx)
            ic = Gtk.Button(label="Ícone…")
            ic.connect("clicked", self.on_set_icon, dock_item_path(item))
            for b in (ic, up, dn, rm):
                row.pack_start(b, False, False, 0)
            self.dock_list.add(row)
        self.dock_list.show_all()

    def on_move(self, _b, idx, delta):
        items = self.dock_items()
        j = idx + delta
        if 0 <= j < len(items):
            items[idx], items[j] = items[j], items[idx]
            self.save_dock(items)

    def on_remove_item(self, _b, idx):
        items = self.dock_items()
        if 0 <= idx < len(items):
            items.pop(idx)
            self.save_dock(items)

    def on_add_app(self, _b):
        dlg = Gtk.Dialog(title="Adicionar app ao dock", transient_for=self, flags=0)
        dlg.add_buttons("Cancelar", Gtk.ResponseType.CANCEL)
        dlg.set_default_size(400, 420)
        area = dlg.get_content_area()
        search = Gtk.SearchEntry(placeholder_text="Buscar...")
        area.pack_start(search, False, False, 4)
        sw = Gtk.ScrolledWindow()
        lb = Gtk.ListBox()
        sw.add(lb)
        area.pack_start(sw, True, True, 4)
        apps = []
        for d in ("/usr/share/applications", os.path.join(rb.HOME, ".local", "share", "applications")):
            for p in glob.glob(os.path.join(d, "*.desktop")):
                if " " in p:
                    continue
                n, i, hidden = parse_desktop(p)
                if not hidden:
                    apps.append((n, i, p))
        apps.sort(key=lambda a: a[0].lower())

        def pick(path):
            items = self.dock_items()
            items.append(path)
            self.save_dock(items)
            dlg.response(Gtk.ResponseType.OK)

        def fill(filt=""):
            for c in lb.get_children():
                lb.remove(c)
                c.destroy()
            for n, i, p in apps:
                if filt and filt.lower() not in n.lower():
                    continue
                b = Gtk.Button(label=f"  {n}")
                b.set_relief(Gtk.ReliefStyle.NONE)
                b.set_image(icon_image(i, 16))
                b.set_always_show_image(True)
                b.set_halign(Gtk.Align.START)
                b.connect("clicked", lambda _w, path=p: pick(path))
                lb.add(b)
            lb.show_all()

        search.connect("search-changed", lambda e: fill(e.get_text()))
        fill()
        dlg.show_all()
        dlg.run()
        dlg.destroy()

    # ------------------------------------------------------------ aba: apps & ícones
    def tab_apps(self):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=8)
        for m in ("top", "bottom", "start", "end"):
            getattr(box, f"set_margin_{m}")(14)
        hint = Gtk.Label(label="Troque o ícone de qualquer programa por uma imagem sua (png, svg, jpg...). "
                               "Vale para o dock, os menus e os atalhos. 'Restaurar' volta ao original.",
                         xalign=0)
        hint.set_line_wrap(True)
        box.pack_start(hint, False, False, 0)
        self.apps_search = Gtk.SearchEntry(placeholder_text="Buscar programa...")
        self.apps_search.connect("search-changed", lambda e: self.fill_apps(e.get_text()))
        box.pack_start(self.apps_search, False, False, 0)
        sw = Gtk.ScrolledWindow()
        self.apps_list = Gtk.ListBox()
        self.apps_list.set_selection_mode(Gtk.SelectionMode.NONE)
        sw.add(self.apps_list)
        box.pack_start(sw, True, True, 0)
        self.apps_box = box
        return box

    def on_switch_page(self, _nb, page, _n):
        # as abas pesadas só são montadas na primeira vez que aparecem (poupa RAM/CPU na abertura)
        if page is self.apps_box and not self.apps_built:
            self.apps_built = True
            GLib.idle_add(self.fill_apps, "")
        elif page is self.sys_page and not self.net_inited:
            self.net_inited = True
            GLib.idle_add(self.net_first_load)

    def list_apps(self):
        found = {}
        for d in ("/usr/share/applications", USER_APPS):
            for p in glob.glob(os.path.join(d, "*.desktop")):
                if " " in p:
                    continue
                n, i, hidden = parse_desktop(p)
                if hidden and not os.path.basename(p).startswith("rb-"):
                    continue
                found[os.path.basename(p)] = (n, i, p)
        return sorted(found.values(), key=lambda a: a[0].lower())

    def fill_apps(self, filt=""):
        if self.apps_cache is None:
            self.apps_cache = self.list_apps()
        for c in self.apps_list.get_children():
            self.apps_list.remove(c)
            c.destroy()
        shown = 0
        for n, i, p in self.apps_cache:
            if filt and filt.lower() not in n.lower():
                continue
            if shown >= 120:
                break
            shown += 1
            row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
            for m in ("top", "bottom", "start", "end"):
                getattr(row, f"set_margin_{m}")(3)
            row.pack_start(icon_image(i, 24), False, False, 0)
            row.pack_start(Gtk.Label(label=n, xalign=0), True, True, 0)
            rs = Gtk.Button(label="Restaurar")
            rs.set_sensitive(has_custom_icon(p))
            rs.connect("clicked", self.on_reset_icon, p)
            ch = Gtk.Button(label="Trocar ícone…")
            ch.connect("clicked", self.on_set_icon, p)
            row.pack_start(ch, False, False, 0)
            row.pack_start(rs, False, False, 0)
            self.apps_list.add(row)
        if shown >= 120:
            more = Gtk.Label(label="Mostrando os 120 primeiros — use a busca para achar os outros.", xalign=0)
            self.apps_list.add(more)
        self.apps_list.show_all()
        return False

    def choose_image(self):
        dlg = Gtk.FileChooserDialog(title="Escolher ícone", transient_for=self, action=Gtk.FileChooserAction.OPEN)
        dlg.add_buttons("Cancelar", Gtk.ResponseType.CANCEL, "Usar", Gtk.ResponseType.OK)
        flt = Gtk.FileFilter()
        flt.set_name("Imagens")
        flt.add_pixbuf_formats()
        flt.add_pattern("*.svg")
        flt.add_pattern("*.xpm")
        dlg.add_filter(flt)
        pics = os.path.join(rb.HOME, "Pictures")
        if os.path.isdir(pics):
            dlg.set_current_folder(pics)
        fn = dlg.get_filename() if dlg.run() == Gtk.ResponseType.OK else None
        dlg.destroy()
        return fn

    def on_set_icon(self, _b, path):
        fn = self.choose_image()
        if not fn:
            return
        try:
            base = os.path.basename(path)
            stem = os.path.splitext(base)[0] + "-" + str(int(time.time()))
            target = set_app_icon(path, import_icon(fn, stem))
        except Exception as e:
            self.set_status(f"Não consegui usar essa imagem: {e}")
            return
        self.after_icon({path, os.path.join("/usr/share/applications", base)}, target)

    def on_reset_icon(self, _b, path):
        try:
            new = restore_app_icon(path)
        except Exception as e:
            self.set_status(f"Não consegui restaurar: {e}")
            return
        self.after_icon({path}, new)

    def after_icon(self, olds, new):
        items = self.dock_items()
        swapped = [new if it in olds else it for it in items]
        if swapped != items:
            self.save(DOCK_ITEMS=" ".join(swapped))
        self.schedule("bars")
        self.fill_dock()
        self.apps_cache = None
        if self.apps_built:
            self.fill_apps(self.apps_search.get_text())
        self.set_status("Ícone atualizado.")

    # ------------------------------------------------------------ aba: tela
    def tab_screen(self):
        grid = Gtk.Grid(column_spacing=12, row_spacing=12)
        for m in ("top", "bottom", "start", "end"):
            getattr(grid, f"set_margin_{m}")(14)
        grid.attach(Gtk.Label(label="Resolução", xalign=0), 0, 0, 1, 1)
        self.res_combo = Gtk.ComboBoxText()
        self.res_combo.append("auto", "auto (nativa)")
        try:
            out = subprocess.check_output([rb.RB, "resolution"], text=True, timeout=5,
                                          stderr=subprocess.DEVNULL)
            for line in out.split():
                self.res_combo.append(line, line)
        except Exception:
            pass
        self.res_combo.set_active_id(self.cfg["SCREEN_RES"])
        grid.attach(self.res_combo, 1, 0, 1, 1)
        apply_b = Gtk.Button(label="Aplicar resolução")
        apply_b.connect("clicked", lambda _b: self.run_async(
            [rb.RB, "set", "SCREEN_RES", self.res_combo.get_active_id() or "auto"], msg="Mudando resolução..."))
        grid.attach(apply_b, 2, 0, 1, 1)

        grid.attach(Gtk.Label(label="DPI da interface (96 = normal)", xalign=0), 0, 1, 1, 1)
        dpi = Gtk.SpinButton.new_with_range(72, 240, 6)
        dpi.set_value(float(self.cfg["UI_DPI"]))
        dpi.connect("value-changed", lambda w: (self.save(UI_DPI=int(w.get_value())), self.schedule("all"),
                                                self.set_status("DPI salvo — vale a partir do próximo login.")))
        grid.attach(dpi, 1, 1, 1, 1)

        grid.attach(Gtk.Label(label="Tamanho dos ícones do desktop", xalign=0), 0, 2, 1, 1)
        di = Gtk.SpinButton.new_with_range(24, 128, 4)
        di.set_value(float(self.cfg["DESKTOP_ICON_SIZE"]))
        di.connect("value-changed", lambda w: (self.save(DESKTOP_ICON_SIZE=int(w.get_value())), self.schedule("desktop")))
        grid.attach(di, 1, 2, 1, 1)
        note = Gtk.Label(label="Os ícones do desktop mudam de tamanho no próximo login.", xalign=0)
        grid.attach(note, 0, 3, 3, 1)
        return grid

    # ------------------------------------------------------------ aba: mouse
    def tab_mouse(self):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=12)
        for m in ("top", "bottom", "start", "end"):
            getattr(box, f"set_margin_{m}")(16)
        box.pack_start(Gtk.Label(label="Velocidade do ponteiro (mouse e touchpad)", xalign=0), False, False, 0)

        row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
        row.pack_start(Gtk.Label(label="Lento"), False, False, 0)
        try:
            cur = int(round(float(self.cfg.get("MOUSE_SPEED", "0")) * 100))
        except ValueError:
            cur = 0
        self.mouse_scale = Gtk.Scale.new_with_range(Gtk.Orientation.HORIZONTAL, -100, 100, 5)
        self.mouse_scale.set_digits(0)
        self.mouse_scale.set_value(max(-100, min(100, cur)))
        self.mouse_scale.set_value_pos(Gtk.PositionType.TOP)
        self.mouse_scale.add_mark(-100, Gtk.PositionType.BOTTOM, None)
        self.mouse_scale.add_mark(0, Gtk.PositionType.BOTTOM, "Normal")
        self.mouse_scale.add_mark(100, Gtk.PositionType.BOTTOM, None)
        self.mouse_scale.connect("value-changed", self.on_mouse_speed)
        row.pack_start(self.mouse_scale, True, True, 0)
        row.pack_start(Gtk.Label(label="Rápido"), False, False, 0)
        box.pack_start(row, False, False, 0)

        reset = Gtk.Button(label="Voltar ao normal (0)")
        reset.connect("clicked", lambda _b: self.mouse_scale.set_value(0))
        box.pack_start(reset, False, False, 0)

        tip = Gtk.Label(label="−100 = bem lento · 0 = padrão · +100 = bem rápido.\n"
                              "Aplica na hora e é reaplicado a cada login. "
                              "Se plugar outro mouse depois, mexa no slider para reaplicar nele.")
        tip.set_xalign(0.0)
        tip.set_line_wrap(True)
        box.pack_start(tip, False, False, 0)
        return box

    def on_mouse_speed(self, scale):
        self.save(MOUSE_SPEED=f"{scale.get_value() / 100.0:.2f}")
        self.schedule("mouse")

    # ------------------------------------------------------------ aba: sistema
    def tab_system(self):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=10)
        for m in ("top", "bottom", "start", "end"):
            getattr(box, f"set_margin_{m}")(14)

        def row(title, items):
            box.pack_start(Gtk.Label(label=title, xalign=0), False, False, 0)
            r = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
            for label, cmd in items:
                b = Gtk.Button(label=label)
                b.connect("clicked", lambda _b, c=cmd: rb.spawn(c))
                r.pack_start(b, True, True, 0)
            box.pack_start(r, False, False, 0)

        row("Atalhos:", (("Arquivos", ["pcmanfm", rb.HOME]), ("Terminal", ["xterm"]),
                         ("Navegador", ["firefox"]),
                         ("Editar theme.conf", ["xterm", "-e", "sh", "-c",
                                                f"${{EDITOR:-nano}} '{rb.CONF_PATH}'; '{rb.RB}' apply"])))
        row("Se algo travar ou ficar estranho:", (("Reiniciar visual", [rb.RB, "restart"]),
                                                  ("Diagnóstico", ["xterm", "-hold", "-e", rb.RB, "doctor"])))
        row("Sessão e energia:", (("Bloquear (Super+L)", [rb.RB, "lock"]), ("Sair", ["openbox", "--exit"]),
                                   ("Reiniciar", ["systemctl", "reboot"]), ("Desligar", ["systemctl", "poweroff"])))

        box.pack_start(Gtk.Separator(), False, False, 4)
        perf = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
        perf.pack_start(Gtk.Label(label="Compositor (opcional; desligado poupa CPU e RAM):", xalign=0),
                        False, False, 0)
        comp = Gtk.Switch()
        comp.set_active(self.cfg.get("COMPOSITOR", "yes") == "yes")
        comp.connect("notify::active", lambda s, _p: (self.save(COMPOSITOR="yes" if s.get_active() else "no"),
                                                      self.schedule("shadow")))
        perf.pack_start(comp, False, False, 0)
        box.pack_start(perf, False, False, 0)
        box.pack_start(Gtk.Separator(), False, False, 4)
        self.build_network(box)
        sw = Gtk.ScrolledWindow()
        sw.set_policy(Gtk.PolicyType.NEVER, Gtk.PolicyType.AUTOMATIC)
        sw.add(box)
        self.sys_page = sw
        return sw

    # ------------------------------------------------------------ rede (NetworkManager / nmcli)
    def build_network(self, box):
        box.pack_start(Gtk.Label(label="Rede:", xalign=0), False, False, 0)
        self.net_status = Gtk.Label(label="(abra esta aba para verificar)", xalign=0)
        self.net_status.set_line_wrap(True)
        self.net_status.set_selectable(True)
        box.pack_start(self.net_status, False, False, 0)

        r = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        r.pack_start(Gtk.Label(label="Wi-Fi:", xalign=0), False, False, 0)
        self.net_switch = Gtk.Switch()
        self.net_switch.connect("notify::active", self.on_wifi_toggle)
        r.pack_start(self.net_switch, False, False, 0)
        for label, cb in (("Atualizar", lambda _b: self.net_refresh()),
                          ("Buscar redes", lambda _b: self.net_scan(True)),
                          ("Desconectar", self.on_net_disconnect),
                          ("Editar conexões…", lambda _b: rb.spawn(["nm-connection-editor"]))):
            b = Gtk.Button(label=label)
            b.connect("clicked", cb)
            if label == "Editar conexões…":
                b.set_sensitive(shutil.which("nm-connection-editor") is not None)
            if label == "Desconectar":
                self.net_disc_btn = b
            r.pack_start(b, False, False, 0)
        box.pack_start(r, False, False, 0)

        sw = Gtk.ScrolledWindow()
        sw.set_min_content_height(130)
        self.net_list = Gtk.ListBox()
        self.net_list.set_selection_mode(Gtk.SelectionMode.NONE)
        sw.add(self.net_list)
        box.pack_start(sw, True, True, 0)

    def net_first_load(self):
        self.net_refresh()
        self.net_scan(False)
        return False

    def net_refresh(self):
        if self.net_busy:
            return
        self.net_busy = True
        self.net_status.set_text("Verificando...")

        def work():
            info = {"lines": [], "wifi_dev": None, "radio": None, "error": None}
            if not shutil.which("nmcli"):
                info["error"] = ("NetworkManager não encontrado. Instale 'networkmanager' e rode: "
                                 "sudo systemctl enable --now NetworkManager")
            else:
                rc, out, err = nm_run(["-t", "-f", "DEVICE,TYPE,STATE,CONNECTION", "device"], 10)
                if rc != 0:
                    info["error"] = ("NetworkManager não está rodando: sudo systemctl enable --now NetworkManager"
                                     + (f" ({err})" if err else ""))
                else:
                    for ln in out.splitlines():
                        p = nm_split(ln)
                        if len(p) < 4:
                            continue
                        dev, typ, state, conn = p[:4]
                        if typ == "wifi" and info["wifi_dev"] is None:
                            info["wifi_dev"] = dev
                        if typ in ("wifi", "ethernet") and state == "connected":
                            _rc, ip, _e = nm_run(["-g", "IP4.ADDRESS", "device", "show", dev], 5)
                            kind = "Wi-Fi" if typ == "wifi" else "Cabo"
                            info["lines"].append(f"{kind}: conectado a {conn} ({dev}) {ip.splitlines()[0] if ip else ''}".strip())
                    _rc, radio, _e = nm_run(["radio", "wifi"], 5)
                    info["radio"] = radio.strip() == "enabled"
            GLib.idle_add(self.net_show, info)

        threading.Thread(target=work, daemon=True).start()

    def net_show(self, info):
        self.net_busy = False
        if info["error"]:
            self.net_status.set_text(info["error"])
        else:
            self.net_status.set_text("\n".join(info["lines"]) if info["lines"] else "Sem conexão.")
        self.net_wifi_dev = info["wifi_dev"]
        self.net_disc_btn.set_sensitive(bool(info["lines"]))
        self.net_loading = True
        self.net_switch.set_sensitive(info["radio"] is not None)
        self.net_switch.set_active(bool(info["radio"]))
        self.net_loading = False
        return False

    def on_wifi_toggle(self, sw, _p):
        if self.net_loading:
            return
        state = "on" if sw.get_active() else "off"
        self.set_status("Wi-Fi " + ("ligando..." if state == "on" else "desligando..."))

        def work():
            nm_run(["radio", "wifi", state], 15)
            GLib.idle_add(self.net_refresh)
            if state == "on":
                time.sleep(3)
                GLib.idle_add(self.net_scan, False)

        threading.Thread(target=work, daemon=True).start()

    def on_net_disconnect(self, _b):
        dev = self.net_wifi_dev
        if not dev:
            return

        def work():
            nm_run(["device", "disconnect", dev], 15)
            GLib.idle_add(self.net_refresh)

        threading.Thread(target=work, daemon=True).start()

    def net_scan(self, rescan=True):
        if not shutil.which("nmcli"):
            return False
        self.set_status("Buscando redes Wi-Fi...")

        def work():
            args = ["-t", "-f", "IN-USE,SSID,SIGNAL,SECURITY", "device", "wifi", "list",
                    "--rescan", "yes" if rescan else "no"]
            rc, out, _err = nm_run(args, 25)
            nets = {}
            if rc == 0:
                for ln in out.splitlines():
                    p = nm_split(ln)
                    if len(p) < 4 or not p[1]:
                        continue
                    use, ssid, sig, sec = p[0] == "*", p[1], int(p[2] or 0), p[3]
                    old = nets.get(ssid)
                    if old is None or use or (not old[0] and sig > old[1]):
                        nets[ssid] = (use, sig, sec)
            GLib.idle_add(self.net_fill, nets)

        threading.Thread(target=work, daemon=True).start()
        return False

    def net_fill(self, nets):
        for c in self.net_list.get_children():
            self.net_list.remove(c)
            c.destroy()
        ordered = sorted(nets.items(), key=lambda kv: (not kv[1][0], -kv[1][1]))[:25]
        for ssid, (use, sig, sec) in ordered:
            row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
            for m in ("top", "bottom", "start", "end"):
                getattr(row, f"set_margin_{m}")(3)
            bars = "▂▄▆█"[min(3, sig // 26)]
            lab = Gtk.Label(label=("● " if use else "") + ssid, xalign=0)
            row.pack_start(Gtk.Label(label=bars), False, False, 0)
            row.pack_start(lab, True, True, 0)
            row.pack_start(Gtk.Label(label=("🔒 " + sec) if sec and sec != "--" else "aberta"), False, False, 0)
            b = Gtk.Button(label="Conectado" if use else "Conectar")
            b.set_sensitive(not use)
            b.connect("clicked", lambda _b, s=ssid, k=(sec not in ("", "--")): self.net_connect(s, k))
            row.pack_start(b, False, False, 0)
            self.net_list.add(row)
        if not ordered:
            self.net_list.add(Gtk.Label(label="Nenhuma rede encontrada (Wi-Fi desligado ou fora de alcance).", xalign=0))
        self.net_list.show_all()
        self.set_status("Pronto.")
        return False

    def net_connect(self, ssid, secured):
        self.set_status(f"Conectando a {ssid}...")

        def work():
            rc, _o, _e = nm_run(["-w", "25", "connection", "up", "id", ssid], 30)   # perfil já salvo
            if rc != 0 and not secured:
                rc, _o, _e = nm_run(["-w", "25", "device", "wifi", "connect", ssid], 30)
            if rc == 0:
                GLib.idle_add(self.net_connected, ssid, True)
            elif secured:
                GLib.idle_add(self.net_ask_password, ssid)
            else:
                GLib.idle_add(self.net_connected, ssid, False)

        threading.Thread(target=work, daemon=True).start()

    def net_ask_password(self, ssid):
        dlg = Gtk.Dialog(title=f"Senha de {ssid}", transient_for=self, flags=0)
        dlg.add_buttons("Cancelar", Gtk.ResponseType.CANCEL, "Conectar", Gtk.ResponseType.OK)
        dlg.set_default_response(Gtk.ResponseType.OK)
        area = dlg.get_content_area()
        area.set_spacing(8)
        area.pack_start(Gtk.Label(label=f"Senha da rede {ssid}:", xalign=0), False, False, 6)
        ent = Gtk.Entry()
        ent.set_visibility(False)
        ent.set_activates_default(True)
        area.pack_start(ent, False, False, 6)
        show = Gtk.CheckButton(label="Mostrar senha")
        show.connect("toggled", lambda c: ent.set_visibility(c.get_active()))
        area.pack_start(show, False, False, 0)
        dlg.show_all()
        pw = ent.get_text() if dlg.run() == Gtk.ResponseType.OK else None
        dlg.destroy()
        if not pw:
            self.set_status("Conexão cancelada.")
            return False

        def work():
            rc, _o, _e = nm_run(["-w", "30", "device", "wifi", "connect", ssid, "password", pw], 35)
            GLib.idle_add(self.net_connected, ssid, rc == 0)

        threading.Thread(target=work, daemon=True).start()
        return False

    def net_connected(self, ssid, ok):
        self.set_status(f"Conectado a {ssid}." if ok else f"Não consegui conectar a {ssid} (senha errada ou sinal fraco).")
        self.net_refresh()
        self.net_scan(False)
        return False


def main():
    lock = open(os.path.join(os.path.expanduser("~"), ".cache", "retrobrutal-gui.lock"), "w")
    try:
        fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
    except OSError:
        subprocess.call("xdotool search --name 'RetroBrutal — Central' windowactivate 2>/dev/null", shell=True)
        return
    win = App()
    win.show_all()
    Gtk.main()


if __name__ == "__main__":
    main()
RGEOF

# =====================================================================
echo "==> 6. Motor de estética (comando 'retrobrutal')..."
cat > "$BIN/retrobrutal" <<'RBEOF'
#!/usr/bin/env bash
# retrobrutal — aplica a estética do sistema a partir de ~/.config/retrobrutal/theme.conf
set -u
CFGDIR="$HOME/.config/retrobrutal"
CONF="$CFGDIR/theme.conf"
DAYPAL="$CFGDIR/day.palette"
DATA="$HOME/.local/share/retrobrutal"
BIN="$HOME/.local/bin"
LOCKDIR="/usr/share/backgrounds/retrobrutal"
LOG="$HOME/.cache/retrobrutal.log"
PAL_KEYS="CREAM INK MUTED ACCENT ACCENT_LIGHT ACCENT_DARK DESK_BG NOTE_YELLOW NOTE_GREEN SHADOW FIELD_BG LINE BAND HL MINT"
export PATH="$BIN:$PATH"

# ImageMagick 7 usa "magick"; o 6 (Ubuntu/Lubuntu) usa "convert"
if command -v magick >/dev/null 2>&1; then IM=magick; else IM=convert; fi

# ================================================================ utilidades
load() {
  [ -f "$CONF" ] && . "$CONF"
  : "${CREAM:=#FFFCFB}" "${INK:=#5F4F53}" "${MUTED:=#7A6A6E}"
  : "${ACCENT:=#F6CFD6}" "${ACCENT_LIGHT:=#FDECEF}" "${ACCENT_DARK:=#C98B99}"
  : "${DESK_BG:=#FBE4E7}" "${NOTE_YELLOW:=#FBF0C6}" "${NOTE_GREEN:=#E5EFCD}"
  : "${SHADOW:=#CDBFBF}" "${FIELD_BG:=#FFFFFF}" "${SHADOW_OFFSET:=0}"
  : "${LINE:=#CDBFBF}" "${BAND:=#D3E6EE}" "${HL:=#F1A9B8}" "${MINT:=#DFE9CF}"
  : "${MODE:=day}" "${NIGHT_AUTO:=no}" "${NIGHT_FROM:=19}" "${NIGHT_TO:=6}"
  : "${FONT:=Noto Serif}" "${MONO_FONT:=JetBrains Mono}" "${FONT_SIZE:=9}" "${ICON_THEME:=RetroBrutal}"
  : "${SCREEN_RES:=auto}" "${UI_DPI:=96}" "${DESKTOP_ICON_SIZE:=48}"
  : "${DESKTOP_WALLPAPER:=auto-gingham}" "${LOCK_WALLPAPER:=auto-gingham}"
  [ "$LOCK_WALLPAPER" = auto-waves ] && LOCK_WALLPAPER=auto-gingham   # nome antigo
  : "${LOCK_BAKE_INFO:=yes}" "${LOCK_CLOCK_FORMAT:=%H:%M}" "${LOCK_DATE_FORMAT:=%a, %b %d}"
  : "${DATE_LOCALE:=pt_BR.UTF-8}" "${BAR_CLOCK_FORMAT:=%A, %d de %B · %H:%M}"
  : "${GREETER:=rb}" "${WIDGET_BG=}" "${STATS_NUM=}"
  : "${BAR_POSITION:=top}" "${BAR_HEIGHT:=30}"
  : "${DOCK_ENABLED:=yes}" "${DOCK_ITEMS:=trash computer camera folder music settings}"
  : "${DOCK_ICON_SIZE:=44}" "${DOCK_POSITION:=bottom}" "${DOCK_MARGIN:=26}" "${DOCK_AUTOHIDE:=no}"
  : "${MOUSE_SPEED:=0}" "${COMPOSITOR:=no}" "${DESKTOP_FRAME:=yes}"
}

nohash() { printf '%s' "${1#\#}"; }
chan() { local h; h=$(nohash "$1"); awk -v v=$((16#${h:$2:2})) 'BEGIN { printf "%.3f", v/255 }'; }
esc() { printf '%s' "${1//%/%%}"; }
has_tty() { [ -t 2 ]; }
session_alive() { xrandr >/dev/null 2>&1; }
screen_res() { local r; r=$(xrandr 2>/dev/null | awk '/\*/ { print $1; exit }'); echo "${r:-1024x600}"; }
primary_output() { xrandr 2>/dev/null | awk '/ connected/ { print $1; exit }'; }

# ImageMagick com prioridade mínima e limites de memória (não deixa a máquina de 2 GB engasgar)
im_run() { nice -n 19 "$IM" -limit thread 1 -limit memory 256MiB -limit map 512MiB "$@"; }

set_key() {  # troca o valor no lugar (mantém comentários) ou acrescenta
  local k=$1 v=$2
  mkdir -p "$CFGDIR"; touch "$CONF"
  if grep -q "^${k}=" "$CONF"; then
    K="$k" V="$v" awk '{ if (index($0, ENVIRON["K"] "=") == 1) print ENVIRON["K"] "=\"" ENVIRON["V"] "\""; else print }' \
      "$CONF" > "$CONF.tmp" && mv "$CONF.tmp" "$CONF"
  else
    printf '%s="%s"\n' "$k" "$v" >> "$CONF"
  fi
}

priv_write() {  # destino ; conteúdo via stdin (usa sudo só se for preciso e houver terminal)
  local dst=$1 tmp; tmp=$(mktemp); cat > "$tmp"
  if [ -w "$dst" ] || { [ ! -e "$dst" ] && [ -w "$(dirname "$dst")" ]; }; then
    cat "$tmp" > "$dst"
  elif has_tty; then
    sudo tee "$dst" < "$tmp" >/dev/null
  else
    echo "sem permissão para escrever $dst (rode 'retrobrutal apply' num terminal)" >&2
  fi
  rm -f "$tmp"
}

sys_copy_dir() {  # origem destino
  if [ -d "$2" ] && [ -w "$2" ]; then
    find "$2" -mindepth 1 -delete; cp -r "$1"/. "$2"/
  elif has_tty; then
    sudo rm -rf "$2"; sudo cp -r "$1" "$2"; sudo chown -R "$(id -un)": "$2"
  else
    echo "sem permissão para atualizar $2 (rode 'retrobrutal apply' num terminal)" >&2
  fi
}

# ================================================================ wallpapers automáticos
# (sem ruído gaussiano: gera mais rápido, usa menos RAM e o PNG fica bem menor)
gen_gingham() {  # xadrez vichy: faixas ACCENT_LIGHT cruzadas, cruzamento em ACCENT
  local t="$DATA/tile_gingham.png"
  im_run -size 48x48 "xc:$CREAM" -stroke none \
    -fill "$ACCENT_LIGHT" -draw "rectangle 24,0 47,23" -draw "rectangle 0,24 23,47" \
    -fill "$ACCENT" -draw "rectangle 0,0 23,23" "$t"
  im_run -size 1600x900 "tile:$t" "$1"
}

# Moldura do mockup: 8 px da cor de fundo, faixa xadrez verde de 10 px com borda fina,
# e o papel de parede (floral ou o seu) dentro. Gerada uma vez por aplicação; custo zero depois.
gen_frame() {  # entrada saída largura altura
  local in=$1 out=$2 w=$3 h=$4 t="$DATA/tile_frame.png" m=18 st="rgba(255,255,255,0.55)"
  [ "$MODE" = night ] && st="rgba(255,255,255,0.07)"
  im_run -size 8x8 "xc:$MINT" -stroke none -fill "$st" \
    -draw "rectangle 0,0 3,7" -draw "rectangle 0,0 7,3" "$t"
  im_run -size "${w}x${h}" "xc:$DESK_BG" \
    \( -size "$((w-16))x$((h-16))" "tile:$t" \) -gravity NorthWest -geometry +8+8 -composite \
    \( "$in" -resize "$((w-2*m))x$((h-2*m))^" -gravity center -extent "$((w-2*m))x$((h-2*m))" \) \
    -gravity NorthWest -geometry "+$m+$m" -composite \
    -fill none -stroke "$LINE" -strokewidth 1 -draw "rectangle 8,8 $((w-9)),$((h-9))" \
    -stroke "$LINE" -draw "rectangle $((m-1)),$((m-1)) $((w-m)),$((h-m))" "$out"
}

gen_floral() {  # saída largura altura
  local out=$1 w=$2 h=$3 t="$DATA/tile_floral.png" p cx cy a pet=$ACCENT_LIGHT mid=$NOTE_YELLOW
  [ "$MODE" = night ] && { pet=$MUTED; mid=$HL; }      # no escuro as flores ficam claras sobre o verde
  local cmd=(nice -n 19 "$IM" -limit thread 1 -limit memory 256MiB -limit map 512MiB
             -size 128x96 "xc:$MINT" -stroke none
             -fill "$NOTE_GREEN" -draw "translate 60,52 rotate 40 ellipse 0,0 3,8 0,360"
             -fill "$NOTE_GREEN" -draw "translate 116,16 rotate -40 ellipse 0,0 3,8 0,360")
  for p in "32,28" "96,76"; do
    cx=${p%,*}; cy=${p#*,}
    for a in 0 72 144 216 288; do
      cmd+=(-fill "$pet" -stroke "$LINE" -strokewidth 1
            -draw "translate $cx,$cy rotate $a ellipse 0,-9 6,9 0,360")
    done
    cmd+=(-fill "$mid" -stroke none -draw "circle $cx,$cy $((cx+4)),$cy")
  done
  "${cmd[@]}" "$t"
  im_run -size "${w}x${h}" "tile:$t" "$out"
}

# ================================================================ ícones line-art
svg_icon() {  # pasta nome conteúdo
  cat > "$1/rb-$2.svg" <<EOF
<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64' fill='none' stroke='$INK' stroke-width='3' stroke-linejoin='round' stroke-linecap='round'>
$3
</svg>
EOF
}

apply_icons() {
  local d="$HOME/.local/share/icons/RetroBrutal" a
  a="$d/scalable/apps"; mkdir -p "$a"
  cat > "$d/index.theme" <<'EOF'
[Icon Theme]
Name=RetroBrutal
Comment=Icones line-art Sweet Pea
Inherits=breeze,hicolor
Directories=64x64/apps,128x128/apps

[64x64/apps]
Size=64
Type=Fixed
Context=Applications

[128x128/apps]
Size=128
Type=Fixed
Context=Applications
EOF
  svg_icon "$a" trash "<path d='M16 22 L20 56 H44 L48 22 Z' fill='$ACCENT_LIGHT'/>
<path d='M12 22 H52 M26 22 V14 H38 V22 M27 30 V48 M32 30 V48 M37 30 V48'/>"

  svg_icon "$a" computer "<rect x='12' y='8' width='40' height='42' rx='5' fill='$CREAM'/>
<rect x='18' y='14' width='28' height='20' rx='2' fill='$ACCENT'/>
<path d='M21 42 H43 M38 46 H42 M10 57 H54'/>"

  svg_icon "$a" camera "<path d='M8 22 H20 L24 14 H40 L44 22 H56 V50 H8 Z' fill='$CREAM'/>
<circle cx='32' cy='35' r='11' fill='$ACCENT'/>
<circle cx='32' cy='35' r='4'/>
<path d='M48 28 H51'/>"

  svg_icon "$a" folder "<path d='M8 16 H26 L32 22 H56 V52 H8 Z' fill='$ACCENT'/>
<path d='M8 30 H56'/>"

  svg_icon "$a" downloads "<path d='M8 16 H26 L32 22 H56 V52 H8 Z' fill='$ACCENT'/>
<path d='M32 28 V44 M24 37 L32 45 L40 37'/>"

  svg_icon "$a" music "<path d='M26 46 V16 L46 12 V42'/>
<circle cx='20' cy='46' r='6' fill='$ACCENT'/>
<circle cx='40' cy='42' r='6' fill='$ACCENT'/>"

  svg_icon "$a" settings "<path d='M10 20 H54 M10 44 H54'/>
<circle cx='24' cy='20' r='7' fill='$ACCENT'/>
<circle cx='42' cy='44' r='7' fill='$ACCENT'/>"

  svg_icon "$a" internet "<circle cx='32' cy='32' r='24' fill='$BAND'/>
<ellipse cx='32' cy='32' rx='10' ry='24'/>
<path d='M8 32 H56 M12 20 Q32 26 52 20 M12 44 Q32 38 52 44'/>"

  svg_icon "$a" desktop "<rect x='8' y='12' width='48' height='40' rx='4' fill='$CREAM'/>
<path d='M8 16 A4 4 0 0 1 12 12 H52 A4 4 0 0 1 56 16 V24 H8 Z' fill='$BAND'/>
<circle cx='15' cy='18' r='1.5' fill='$INK'/>
<circle cx='21' cy='18' r='1.5' fill='$INK'/>"

  svg_icon "$a" terminal "<rect x='8' y='12' width='48' height='40' rx='4' fill='$INK'/>
<path d='M18 26 L26 32 L18 38 M30 40 H42' stroke='$CREAM'/>"

  # PNG em 64 e 128 px: o dock (tint2) e os ícones do desktop abrem PNG sempre,
  # mesmo sem o leitor de SVG — era isso que deixava o dock vazio e os ícones com "!"
  local f n
  mkdir -p "$d/64x64/apps" "$d/128x128/apps"
  for f in "$a"/rb-*.svg; do
    n=$(basename "$f" .svg)
    if command -v rsvg-convert >/dev/null 2>&1; then
      rsvg-convert -w 128 -h 128 "$f" -o "$d/128x128/apps/$n.png" 2>/dev/null &&
        rsvg-convert -w 64 -h 64 "$f" -o "$d/64x64/apps/$n.png" 2>/dev/null
    else
      im_run -background none -density 192 "$f" -resize 128x128 "$d/128x128/apps/$n.png" &&
        im_run "$d/128x128/apps/$n.png" -resize 64x64 "$d/64x64/apps/$n.png"
    fi
  done
  command -v gtk-update-icon-cache >/dev/null && gtk-update-icon-cache -q -f -t "$d" 2>/dev/null
  return 0
}

# ================================================================ Openbox
apply_rc() {
  local rc="$HOME/.config/openbox/rc.xml"
  [ -f "$rc" ] || cp /etc/xdg/openbox/rc.xml "$rc"
  awk -v font="$FONT" '
    /<theme>/ { t = 1; first = 1 }
    /<\/theme>/ { t = 0 }
    t && /<font / { f = 1 }
    t && /<\/font>/ { f = 0 }
    t && /<name>/ {
      if (f) sub(/<name>[^<]*<\/name>/, "<name>" font "</name>")
      else if (first) { sub(/<name>[^<]*<\/name>/, "<name>RetroBrutal</name>"); first = 0 }
    }
    { print }' "$rc" > "$rc.tmp" && mv "$rc.tmp" "$rc"
  local fm=0
  [ "$DESKTOP_FRAME" = yes ] && fm=18
  sed -i -e "/<margins>/,/<\/margins>/{s|<left>[0-9]*</left>|<left>$fm</left>|;s|<right>[0-9]*</right>|<right>$fm</right>|;s|<bottom>[0-9]*</bottom>|<bottom>$fm</bottom>|}" "$rc"
}

xbm() {  # pasta nome bytes
  printf '#define %s_width 8\n#define %s_height 8\nstatic unsigned char %s_bits[] = { %s };\n' \
    "$2" "$2" "$2" "$3" > "$1/$2.xbm"
}

apply_openbox() {
  local d="$HOME/.themes/RetroBrutal/openbox-3"
  mkdir -p "$d"
  cat > "$d/themerc" <<EOF
border.width: 1
padding.width: 6
padding.height: 4
window.client.padding.width: 0
window.client.padding.height: 0
window.handle.width: 0
window.active.border.color: $LINE
window.inactive.border.color: $LINE
window.active.client.color: $CREAM
window.inactive.client.color: $CREAM
window.active.title.separator.color: $LINE
window.inactive.title.separator.color: $LINE
window.active.title.bg: flat solid
window.active.title.bg.color: $ACCENT
window.inactive.title.bg: flat solid
window.inactive.title.bg.color: $CREAM
window.active.label.bg: parentrelative
window.active.label.text.color: $INK
window.inactive.label.bg: parentrelative
window.inactive.label.text.color: $MUTED
window.label.text.justify: left
window.active.button.unpressed.bg: flat solid border
window.active.button.unpressed.bg.color: $CREAM
window.active.button.unpressed.bg.border.color: $LINE
window.active.button.unpressed.image.color: $INK
window.active.button.pressed.bg: flat solid border
window.active.button.pressed.bg.color: $HL
window.active.button.pressed.bg.border.color: $ACCENT_DARK
window.active.button.pressed.image.color: $INK
window.active.button.hover.bg: flat solid border
window.active.button.hover.bg.color: $ACCENT_LIGHT
window.active.button.hover.bg.border.color: $ACCENT_DARK
window.active.button.hover.image.color: $INK
window.inactive.button.unpressed.bg: flat solid border
window.inactive.button.unpressed.bg.color: $CREAM
window.inactive.button.unpressed.bg.border.color: $LINE
window.inactive.button.unpressed.image.color: $MUTED
menu.border.width: 1
menu.border.color: $LINE
menu.items.bg: flat solid
menu.items.bg.color: $CREAM
menu.items.text.color: $INK
menu.items.active.bg: flat solid
menu.items.active.bg.color: $ACCENT
menu.items.active.text.color: $INK
menu.items.disabled.text.color: $MUTED
menu.title.bg: flat solid
menu.title.bg.color: $BAND
menu.title.text.color: $INK
menu.separator.color: $LINE
osd.border.width: 1
osd.border.color: $LINE
osd.bg: flat solid
osd.bg.color: $CREAM
osd.label.bg: parentrelative
osd.label.text.color: $INK
EOF
  xbm "$d" close       "0x81,0x42,0x24,0x18,0x18,0x24,0x42,0x81"
  xbm "$d" max         "0xff,0x81,0x81,0x81,0x81,0x81,0x81,0xff"
  xbm "$d" max_toggled "0xf0,0x90,0x9f,0xf1,0x11,0x11,0x1f,0x00"
  xbm "$d" iconify     "0x00,0x00,0x00,0x00,0x00,0x00,0xff,0xff"
}

# ================================================================ GTK
gtk_css() {
  cat <<EOF
* { font-family: "$FONT", serif; font-size: ${FONT_SIZE}pt; text-shadow: none; }
window, dialog, .background { background-color: $CREAM; color: $INK; }
headerbar, .titlebar {
  background-image: none; background-color: $BAND; color: $INK;
  border-bottom: 1px solid $LINE; box-shadow: none; min-height: 26px;
}
button {
  background-image: linear-gradient($ACCENT_LIGHT, $ACCENT); color: $INK;
  border: 1px solid $LINE; border-radius: 10px; padding: 3px 12px; box-shadow: none;
}
button:hover { background-image: linear-gradient($CREAM, $ACCENT_LIGHT); border-color: $ACCENT_DARK; }
button:active, button:checked { background-image: none; background-color: $HL; color: $INK; }
entry, textview text, spinbutton {
  background-image: none; background-color: $FIELD_BG; color: $INK;
  border: 1px solid $LINE; border-radius: 6px; box-shadow: none;
}
entry { padding: 4px 8px; }
menu, .menu, .popup, popover { background-color: $CREAM; border: 1px solid $LINE; border-radius: 0; }
menuitem:hover, row:selected, .view:selected, selection { background-color: $ACCENT; color: $INK; }
scrollbar slider { background-color: $LINE; border-radius: 4px; min-width: 8px; min-height: 8px; }
notebook > header { background-color: $CREAM; border-color: $LINE; }
notebook > header > tabs > tab:checked { background-color: $ACCENT; }
progressbar trough, scale trough { background-image: none; background-color: $FIELD_BG; border: 1px solid $LINE; border-radius: 4px; }
progressbar progress, scale highlight { background-image: linear-gradient($ACCENT_LIGHT, $HL); border: none; border-radius: 4px; }
scale slider { background-image: linear-gradient($ACCENT_LIGHT, $HL); border: 1px solid $ACCENT_DARK; border-radius: 50%; box-shadow: none; }
switch { background-image: none; background-color: $FIELD_BG; border: 1px solid $LINE; border-radius: 12px; }
switch:checked { background-color: $HL; border-color: $ACCENT_DARK; }
switch slider { background-image: none; background-color: $CREAM; border: 1px solid $LINE; border-radius: 50%; }
check:checked, radio:checked { background-image: none; background-color: $HL; color: $INK; }
*:link, *:visited { color: $INK; text-decoration: underline; }
tooltip { background-color: $CREAM; color: $INK; border: 1px solid $LINE; border-radius: 0; }
#panel_window { background-color: $CREAM; color: $INK; border-bottom: 1px solid $LINE; }
#login_window, #shutdown_dialog {
  background-color: $CREAM; color: $INK; border: 1px solid $LINE;
  border-radius: 14px; box-shadow: none; padding: 16px;
}
EOF
}

apply_gtk() {
  local t="$HOME/.themes/RetroBrutal"
  mkdir -p "$t/gtk-3.0" "$HOME/.config/gtk-3.0" "$HOME/.config/gtk-4.0"
  cat > "$t/index.theme" <<EOF
[Desktop Entry]
Type=X-GNOME-Metatheme
Name=RetroBrutal
Comment=Neobrutalismo retrô
Encoding=UTF-8

[X-GNOME-Metatheme]
GtkTheme=RetroBrutal
IconTheme=$ICON_THEME
EOF
  { echo '@import url("resource:///org/gtk/libgtk/theme/Adwaita/gtk-contained.css");'; gtk_css; } > "$t/gtk-3.0/gtk.css"
  gtk_css > "$HOME/.config/gtk-3.0/gtk.css"
  gtk_css > "$HOME/.config/gtk-4.0/gtk.css"
  cat > "$HOME/.config/gtk-3.0/settings.ini" <<EOF
[Settings]
gtk-icon-theme-name=$ICON_THEME
gtk-font-name=$FONT $FONT_SIZE
gtk-application-prefer-dark-theme=$([ "$MODE" = night ] && echo 1 || echo 0)
gtk-enable-animations=false
EOF
  cp "$HOME/.config/gtk-3.0/settings.ini" "$HOME/.config/gtk-4.0/settings.ini"
  cat > "$HOME/.gtkrc-2.0" <<EOF
gtk-icon-theme-name="$ICON_THEME"
gtk-font-name="$FONT $FONT_SIZE"
EOF
}

apply_xterm() {
  cat > "$HOME/.Xresources" <<EOF
Xft.dpi: $UI_DPI
XTerm*background: $CREAM
XTerm*foreground: $INK
XTerm*cursorColor: $ACCENT_DARK
XTerm*faceName: $MONO_FONT
XTerm*faceSize: $FONT_SIZE
XTerm*internalBorder: 10
XTerm*scrollBar: false
XTerm*selectToClipboard: true
XTerm*saveLines: 1000
EOF
  session_alive && xrdb -merge "$HOME/.Xresources"
  return 0
}

# ================================================================ mouse
apply_mouse() {   # MOUSE_SPEED vai de -1.0 (lento) a 1.0 (rápido); 0 = padrão
  session_alive || return 0
  local s id n=0
  s=$(awk -v s="$MOUSE_SPEED" 'BEGIN { s += 0; if (s > 1) s = 1; if (s < -1) s = -1; printf "%.2f", s }')
  if command -v xinput >/dev/null 2>&1; then
    for id in $(xinput list --short 2>/dev/null | awk '/slave +pointer/ {
        for (i = 1; i <= NF; i++) if ($i ~ /^id=/) { sub(/^id=/, "", $i); print $i } }'); do
      if xinput list-props "$id" 2>/dev/null | grep -q 'libinput Accel Speed ('; then
        xinput set-prop "$id" 'libinput Accel Speed' "$s" 2>/dev/null && n=$((n+1))
      fi
    done
  fi
  if [ "$n" = 0 ]; then   # driver sem libinput: usa a aceleração do X (0.3x a 4x)
    xset m "$(awk -v s="$s" 'BEGIN { printf "%d", 10 * 2 ^ (2 * s) + 0.5 }')/10" 4 2>/dev/null
  fi
  return 0
}

# ================================================================ barra superior + dock (tint2)
apply_tint2() {
  local side=B res sw bw bm=0
  [ "$BAR_POSITION" = bottom ] && side=T
  res=$(screen_res); sw=${res%x*}; bw=$sw
  if [ "$DESKTOP_FRAME" = yes ]; then   # a barra fica dentro da moldura, com contorno completo
    side=TBLR; bm=26; bw=$((sw-52))
  fi

  # Barra principal: SEM autohide, strut ativo (janelas maximizadas não a cobrem),
  # sempre na camada de cima.
  cat > "$HOME/.config/tint2/bar.tint2rc" <<EOF
# fundo 1: barra (fina, borda só do lado de dentro)
rounded = 0
border_width = 1
border_sides = $side
background_color = $CREAM 100
border_color = $LINE 100

# fundo 2: botão e tarefa ativa (pílula rosa)
rounded = 10
border_width = 1
border_sides = TBLR
background_color = $ACCENT 100
border_color = $LINE 100

# fundo 3: tarefas inativas
rounded = 10
border_width = 1
border_sides = TBLR
background_color = $CREAM 100
border_color = $LINE 100

panel_items = PFCFSE
panel_size = $bw $BAR_HEIGHT
panel_position = $BAR_POSITION center horizontal
panel_margin = 0 $bm
panel_layer = top
panel_padding = 8 3 8
panel_background_id = 1
panel_window_name = rb-topbar
strut_policy = follow_size
autohide = 0
wm_menu = 0
mouse_effects = 0

button = new
button_text = sistema ▾
button_font = $FONT Bold $FONT_SIZE
button_font_color = $INK 100
button_background_id = 2
button_padding = 10 3 6
button_lclick_command = $BIN/retrobrutal gui

taskbar_mode = single_desktop
taskbar_padding = 6 0 4
task_text = 1
task_maximum_size = 160 26
task_font = $FONT $FONT_SIZE
task_font_color = $INK 100
task_active_font_color = $INK 100
task_background_id = 3
task_active_background_id = 2
task_padding = 8 2 6

systray_padding = 6 2 4
systray_icon_size = 16

# bateria com estado de carregamento (rb-batt)
execp = new
execp_command = $BIN/rb-batt
execp_interval = 0
execp_continuous = 1
execp_has_icon = 0
execp_centered = 1
execp_font = $FONT $FONT_SIZE
execp_font_color = $MUTED 100
execp_padding = 8 0
execp_background_id = 0

time1_format = $BAR_CLOCK_FORMAT
time1_font = $FONT Italic $FONT_SIZE
clock_font_color = $INK 100
clock_padding = 10 0
clock_tooltip =
EOF

  # ---- dock flutuante (o auto-ocultar vale SÓ para o dock, nunca para a barra) ----
  local dh=$((DOCK_ICON_SIZE+28)) dpos dsize dmargin items="" extra="" it f
  case "$DOCK_POSITION" in
    top)   dpos="top center horizontal";    dsize="100% $dh"; dmargin="0 $DOCK_MARGIN" ;;
    left)  dpos="center left vertical";     dsize="$dh 100%"; dmargin="$DOCK_MARGIN 0" ;;
    right) dpos="center right vertical";    dsize="$dh 100%"; dmargin="$DOCK_MARGIN 0" ;;
    *)     dpos="bottom center horizontal"; dsize="100% $dh"; dmargin="0 $DOCK_MARGIN" ;;
  esac
  for it in $DOCK_ITEMS; do
    case "$it" in
      */*) f=$it ;;
      *)   f="$HOME/.local/share/applications/rb-$it.desktop" ;;
    esac
    [ -f "$f" ] && items+="launcher_item_app = $f"$'\n'
  done
  if [ "$DOCK_AUTOHIDE" = yes ]; then
    # escondido, ele encosta na borda da tela: assim a faixa que o traz de volta fica onde o mouse chega
    extra=$'autohide = 1\nautohide_show_timeout = 0\nautohide_hide_timeout = 1.0\nautohide_height = 6\n'
    dmargin="0 0"
  fi
  local ga=$CREAM gb=$MINT ta=$CREAM tb=$ACCENT_LIGHT
  [ "$MODE" = night ] && { ga=$MINT; gb=$NOTE_GREEN; ta=$ACCENT_LIGHT; tb=$NOTE_YELLOW; }

  cat > "$HOME/.config/tint2/dock.tint2rc" <<EOF
# gradientes (caixa e ladrilhos) — dão o relevo do protótipo
gradient = vertical
start_color = $ga 100
end_color = $gb 100

gradient = vertical
start_color = $ta 100
end_color = $tb 100

# fundo 1: caixa do dock (canto reto: sem compositor o canto arredondado ficaria preto)
rounded = 0
border_width = 1
border_sides = TBLR
background_color = $MINT 100
border_color = $LINE 100
gradient_id = 1

# fundo 2: ladrilho de cada ícone
rounded = 10
border_width = 1
border_sides = TBLR
background_color = $ACCENT_LIGHT 100
border_color = $ACCENT_DARK 100
gradient_id = 2

# fundo 3: app aberto e ativo
rounded = 10
border_width = 1
border_sides = TBLR
background_color = $ACCENT 100
border_color = $ACCENT_DARK 100

panel_items = LT
panel_size = $dsize
panel_shrink = 1
panel_position = $dpos
panel_margin = $dmargin
panel_padding = 14 8 12
panel_layer = top
panel_background_id = 1
panel_window_name = rb-dock
strut_policy = follow_size
wm_menu = 0
mouse_effects = 0
$extra
launcher_padding = 4 2 10
launcher_background_id = 0
launcher_icon_background_id = 2
launcher_icon_size = $DOCK_ICON_SIZE
launcher_icon_theme = $ICON_THEME
launcher_icon_asb = 100 0 0
launcher_tooltip = 1
startup_notifications = 0

# apps abertos aparecem no dock, só com o ícone (a barra de cima fica só com a data)
taskbar_mode = single_desktop
taskbar_padding = 0 0 10
taskbar_background_id = 0
taskbar_active_background_id = 0
task_text = 0
task_icon = 1
task_centered = 1
task_maximum_size = $((DOCK_ICON_SIZE+12)) $((DOCK_ICON_SIZE+12))
task_padding = 6 6 0
task_background_id = 2
task_active_background_id = 3
task_tooltip = 1
$items
EOF

  if session_alive; then
    pkill -USR1 -x tint2 2>/dev/null
    local dock_running=0
    pgrep -f 'tint2 -c .*dock.tint2rc' >/dev/null && dock_running=1
    if [ "$DOCK_ENABLED" = yes ] && [ "$dock_running" = 0 ]; then
      tint2 -c "$HOME/.config/tint2/dock.tint2rc" >/dev/null 2>&1 &
    elif [ "$DOCK_ENABLED" != yes ] && [ "$dock_running" = 1 ]; then
      pkill -f 'tint2 -c .*dock.tint2rc'
    fi
    # garante que a barra superior exista (o supervisor a recria se ela morrer)
    pgrep -f 'rb-keep tint2' >/dev/null || start_topbar
  fi
  return 0
}

start_topbar() {
  LC_TIME="$DATE_LOCALE" nohup "$BIN/rb-keep" tint2 -c "$HOME/.config/tint2/bar.tint2rc" >/dev/null 2>&1 &
}

start_bars() {
  pkill -f 'bin/rb-keep' 2>/dev/null     # primeiro o supervisor, depois o tint2
  pkill -x tint2 2>/dev/null; sleep 0.3
  start_topbar
  if [ "$DOCK_ENABLED" = yes ]; then
    tint2 -c "$HOME/.config/tint2/dock.tint2rc" >/dev/null 2>&1 &
  fi
}

# ================================================================ sombras duras (picom) — config enxuta
apply_picom() {
  cat > "$HOME/.config/picom/picom.conf" <<EOF
# configuração mínima para Atom/2 GB: sem blur, sem fade, sem transparência, sem animações
backend = "xrender";
vsync = false;
use-damage = true;
fading = false;
unredir-if-possible = true;
detect-client-opacity = false;
detect-rounded-corners = false;
detect-transient = false;
detect-client-leader = false;
mark-wmwin-focused = false;
mark-ovredir-focused = false;
log-level = "warn";

shadow = true;
shadow-radius = 0;
shadow-offset-x = $SHADOW_OFFSET;
shadow-offset-y = $SHADOW_OFFSET;
shadow-opacity = 1.0;
shadow-red = $(chan "$SHADOW" 0);
shadow-green = $(chan "$SHADOW" 2);
shadow-blue = $(chan "$SHADOW" 4);
shadow-color = "$SHADOW";
shadow-exclude = [ "_GTK_FRAME_EXTENTS@:c", "name = 'rb-topbar'" ];

wintypes: {
  dock    = { shadow = true; };
  desktop = { shadow = false; };
  tooltip = { shadow = false; };
  dnd     = { shadow = false; };
};
EOF
  session_alive || return 0
  if [ "$COMPOSITOR" = yes ]; then
    pkill -x picom 2>/dev/null && sleep 0.3
    picom -b --config "$HOME/.config/picom/picom.conf"
  else
    pkill -x picom 2>/dev/null   # sem compositor = menos CPU e RAM (sem sombras)
  fi
  return 0
}

# ================================================================ resolução, wallpaper e ícones do desktop
apply_resolution() {
  [ "$SCREEN_RES" = auto ] && return 0
  session_alive || return 0
  local out; out=$(primary_output)
  [ -n "$out" ] && xrandr --output "$out" --mode "$SCREEN_RES" 2>/dev/null
  return 0
}

cmd_resolution() {  # sem argumento: lista os modos; com argumento: aplica
  if [ -n "${1:-}" ]; then cmd_set SCREEN_RES "$1"; return; fi
  local out; out=$(primary_output)
  xrandr | awk -v o="$out" '$1 == o { f = 1; next } f && /^ / { print $1 } f && !/^ / { exit }' | awk '!s[$0]++'
}

apply_desktop() {
  local res w h wp x y f s conf="$HOME/.config/pcmanfm/default/desktop-items-0.conf"
  local pc="$HOME/.config/pcmanfm/default/pcmanfm.conf"
  res=$(screen_res); w=${res%x*}; h=${res#*x}
  mkdir -p "$DATA" "$(dirname "$conf")"
  if [ "$DESKTOP_WALLPAPER" = "auto-floral" ]; then
    wp="$DATA/desktop_floral.png"; gen_floral "$wp" "$w" "$h"
  elif [ "$DESKTOP_WALLPAPER" = "auto-gingham" ] || [ ! -f "$DESKTOP_WALLPAPER" ]; then
    wp="$DATA/gingham.png"
    { [ -f "$wp" ] && [ ! "$CONF" -nt "$wp" ]; } || gen_gingham "$wp"
  else
    wp="$DESKTOP_WALLPAPER"
  fi
  if [ "$DESKTOP_FRAME" = yes ] && gen_frame "$wp" "$DATA/desktop_framed.png" "$w" "$h"; then
    wp="$DATA/desktop_framed.png"
  fi
  cat > "$conf" <<EOF
[*]
wallpaper_mode=crop
wallpaper_common=1
wallpaper=$wp
desktop_bg=$DESK_BG
desktop_fg=$INK
desktop_shadow=$CREAM
desktop_font=$FONT 9
show_wm_menu=0
sort=name;ascending;
show_documents=0
show_trash=0
show_mounts=0

EOF
  s=$((DESKTOP_ICON_SIZE+48)); x=$((w-DESKTOP_ICON_SIZE-48)); y=48
  for f in Desktop Downloads Internet Trash; do
    printf '[%s.desktop]\nx=%d\ny=%d\n\n' "$f" "$x" "$y" >> "$conf"
    y=$((y+s))
  done
  if [ ! -f "$pc" ]; then
    printf '[ui]\nbig_icon_size=%s\n' "$DESKTOP_ICON_SIZE" > "$pc"
  elif grep -q '^big_icon_size=' "$pc"; then
    sed -i "s/^big_icon_size=.*/big_icon_size=$DESKTOP_ICON_SIZE/" "$pc"
  else
    printf '\n[ui]\nbig_icon_size=%s\n' "$DESKTOP_ICON_SIZE" >> "$pc"
  fi
  if session_alive; then
    echo "$res" > "$DATA/last_res"
    pgrep -x pcmanfm >/dev/null && pcmanfm --set-wallpaper="$wp" --wallpaper-mode=crop 2>/dev/null
  fi
  return 0
}

# ================================================================ tela de bloqueio
publish_lock() {  # arquivo [nome-no-destino]
  local name=${2:-lock.png}
  if [ -w "$LOCKDIR" ]; then
    install -m 644 "$1" "$LOCKDIR/$name"
  elif has_tty; then
    sudo install -D -m 644 "$1" "$LOCKDIR/$name"
  else
    return 1
  fi
}

# Painel do relógio ao vivo da tela inicial: o rb-greeter-clock (roda com o LightDM)
# lê estes valores e desenha a hora por cima do painel, no mesmo lugar e nas mesmas cores.
publish_clock_conf() {  # x0 y0 x1 y1 faixa u
  local t; t=$(mktemp)
  {
    printf 'X0=%s\nY0=%s\nX1=%s\nY1=%s\nBH=%s\nU=%s\n' "$1" "$2" "$3" "$4" "$5" "$6"
    printf 'CREAM=%s\nINK=%s\nMUTED=%s\nLINE=%s\nBAND=%s\n' "$CREAM" "$INK" "$MUTED" "$LINE" "$BAND"
    printf 'FONT=%s\nCLOCK_FORMAT=%s\n' "$FONT" "$LOCK_CLOCK_FORMAT"
  } > "$t"
  publish_lock "$t" clock.conf
  rm -f "$t"
}

# painel estilo janela Sweet Pea: borda fina, faixa de título (BAND) e cantos suaves
lock_panel() {  # array x0 y0 x1 y1 altura-da-faixa u
  local -n _o=$1
  local x0=$2 y0=$3 x1=$4 y1=$5 bh=$6 u=$7
  _o+=(-stroke "$LINE" -strokewidth "$u" -fill "$CREAM"
       -draw "roundrectangle $x0,$y0 $x1,$y1 $((u*5)),$((u*5))"
       -stroke none -fill "$BAND"
       -draw "roundrectangle $((x0+u)),$((y0+u)) $((x1-u)),$((y0+bh+u*5)) $((u*4)),$((u*4))"
       -fill "$CREAM" -draw "rectangle $((x0+u)),$((y0+bh)) $((x1-u)),$((y0+bh+u*6))"
       -stroke "$LINE" -strokewidth "$u" -draw "line $x0,$((y0+bh)) $x1,$((y0+bh))")
}

# Tela de login própria: só o fundo (xadrez ou o seu) com a moldura; o painel, a hora
# e a caixa "entrar" são desenhados ao vivo pelo rb-greeter, nas cores deste arquivo.
publish_greeter_conf() {
  local t dot="#B9CC8E"; t=$(mktemp)
  [ "$MODE" = night ] && dot="#8A5F6E"
  {
    local k
    for k in CREAM INK MUTED LINE BAND ACCENT ACCENT_LIGHT ACCENT_DARK HL SHADOW FIELD_BG WIDGET_BG; do
      printf '%s=%s\n' "$k" "${!k}"
    done
    printf 'DOT=%s\nFONT=%s\nCLOCK_FORMAT=%s\nMODE=%s\n' "$dot" "$FONT" "$LOCK_CLOCK_FORMAT" "$MODE"
  } > "$t"
  publish_lock "$t" greeter.conf
  rm -f "$t"
}

render_lock_rb() {
  local res w h base tmp
  res=$(screen_res); w=${res%x*}; h=${res#*x}
  mkdir -p "$DATA"
  if [ "$LOCK_WALLPAPER" = "auto-gingham" ] || [ ! -f "$LOCK_WALLPAPER" ]; then
    base="$DATA/gingham.png"
    { [ -f "$base" ] && [ ! "$CONF" -nt "$base" ]; } || gen_gingham "$base"
  else
    base="$LOCK_WALLPAPER"
  fi
  tmp=$(mktemp --suffix=.png)
  if [ "$DESKTOP_FRAME" = yes ]; then
    gen_frame "$base" "$tmp" "$w" "$h"
  else
    im_run "$base" -resize "${w}x${h}^" -gravity center -extent "${w}x${h}" "$tmp"
  fi && publish_lock "$tmp"
  rm -f "$tmp"
  publish_greeter_conf
}

render_lock() {   # modo: clean (tela de login, sem dados que envelhecem) | bake (bloqueio: relógio, data e música)
  local mode=${1:-clean}
  if [ "$GREETER" = rb ]; then render_lock_rb; return; fi
  local res w h base tmp fb fit fr
  res=$(screen_res); w=${res%x*}; h=${res#*x}
  mkdir -p "$DATA"
  if [ "$LOCK_WALLPAPER" = "auto-gingham" ] || [ ! -f "$LOCK_WALLPAPER" ]; then
    base="$DATA/gingham.png"
    { [ -f "$base" ] && [ ! "$CONF" -nt "$base" ]; } || gen_gingham "$base"
  else
    base="$LOCK_WALLPAPER"
  fi
  tmp=$(mktemp --suffix=.png)
  local a=("$base" -resize "${w}x${h}^" -gravity center -extent "${w}x${h}")

  if [ "$LOCK_BAKE_INFO" = yes ]; then
    fb=$(fc-match -f '%{file}' "$FONT:bold:italic"); fit=$(fc-match -f '%{file}' "$FONT:italic"); fr=$(fc-match -f '%{file}' "$FONT")
    local u=$((h/240)); [ "$u" -lt 1 ] && u=1
    # ---- painel de cima (a caixa de login do LightDM fica logo abaixo, em ~56% da altura)
    local pw=$((w*40/100)) ph=$((h*26/100)); [ "$pw" -lt 340 ] && pw=340
    local px0=$(((w-pw)/2)) py0=$((h*4/100)); local px1=$((px0+pw)) py1=$((py0+ph))
    local bh=$((ph*16/100)) pad=$((u*4)) fs=$((ph*29/100)) ds=$((ph*11/100)) gs=$((ph*8/100)); [ "$gs" -lt 11 ] && gs=11
    lock_panel a "$px0" "$py0" "$px1" "$py1" "$bh" "$u"
    publish_clock_conf "$px0" "$py0" "$px1" "$py1" "$bh" "$u"

    # cadeadinho na faixa
    local lx=$((px0+pad*2)) lt=$((py0+(bh-9*u)/2)); local bt=$((lt+4*u)) mid=$((lt+5*u/2))
    a+=(-stroke "$INK" -strokewidth "$u" -fill "$INK"
        -draw "roundrectangle $lx,$bt $((lx+7*u)),$((bt+5*u)) $u,$u"
        -fill none -draw "arc $((lx+u)),$lt $((lx+6*u)),$((lt+5*u)) 180,360"
        -draw "line $((lx+u)),$mid $((lx+u)),$bt" -draw "line $((lx+6*u)),$mid $((lx+6*u)),$bt")

    local hour title big small
    hour=$((10#$(date +%H)))
    if [ "$mode" = bake ]; then
      if [ "$hour" -lt 12 ]; then title="bom dia"; elif [ "$hour" -lt 18 ]; then title="boa tarde"; else title="boa noite"; fi
      big=$(LC_TIME=$DATE_LOCALE date +"$LOCK_CLOCK_FORMAT")
      small=$(LC_TIME=$DATE_LOCALE date +"$LOCK_DATE_FORMAT"); small=${small,,}
    else
      # reserva: o relógio ao vivo cobre este painel; se ele não abrir, fica só a data
      title="tela inicial"; big=""
      small=$(LC_TIME=$DATE_LOCALE date +"$LOCK_DATE_FORMAT"); small=${small,,}
    fi
    a+=(+stroke -fill "$INK" -gravity NorthEast -font "$fit" -pointsize "$gs"
        -annotate "+$((w-px1+pad))+$((py0+(bh-gs)/2-u))" "$title"
        -gravity North -font "$fb" -pointsize "$fs"
        -annotate "+0+$((py0+bh+ph*7/100))" "$(esc "$big")"
        -fill "$MUTED" -font "$fit" -pointsize "$ds"
        -annotate "+0+$((py0+bh+ph*7/100+fs*13/10))" "$(esc "$small")")

    # ---- cartão de música (só no bloqueio)
    if [ "$mode" = bake ]; then
      local m=$((h/20)) cw=$((w*32/100)) ch=$((h*18/100))
      [ "$cw" -lt 280 ] && cw=280
      [ "$ch" -lt 90 ] && ch=90
      local x0=$m x1=$((m+cw)) y1=$((h-m)); local y0=$((y1-ch))
      local mbh=$((ch*24/100)) mp=$((ch/10)) tsz=$((ch/8)); [ "$tsz" -lt 10 ] && tsz=10
      local art=$((ch-mbh-2*mp)) tx mc artist mtitle
      tx=$((x0+mp+art+mp)); mc=$(( (x1-mp-tx)*10/(tsz*6) ))
      [ "$mc" -lt 4 ] && mc=4
      if playerctl status >/dev/null 2>&1; then
        artist=$(playerctl metadata artist 2>/dev/null); mtitle=$(playerctl metadata title 2>/dev/null)
      else
        artist="sem mídia ativa"; mtitle=""
      fi
      lock_panel a "$x0" "$y0" "$x1" "$y1" "$mbh" "$u"
      a+=(-stroke "$LINE" -strokewidth "$u" -fill "$ACCENT"
          -draw "roundrectangle $((x0+mp)),$((y0+mbh+mp)) $((x0+mp+art)),$((y0+mbh+mp+art)) $((u*3)),$((u*3))"
          +stroke -fill "$INK" -gravity NorthEast -font "$fit" -pointsize "$gs"
          -annotate "+$((w-x1+mp))+$((y0+(mbh-gs)/2-u))" "agora tocando"
          -gravity NorthWest -font "$fb" -pointsize "$tsz"
          -annotate "+${tx}+$((y0+mbh+mp+art/6))" "$(esc "${artist:0:$mc}")"
          -fill "$MUTED" -font "$fit"
          -annotate "+${tx}+$((y0+mbh+mp+art/6+tsz*3/2))" "$(esc "${mtitle:0:$mc}")")
    fi
  fi

  if [ "$LOCK_BAKE_INFO" != yes ] && [ -w "$LOCKDIR" ]; then
    rm -f "$LOCKDIR/clock.conf"        # sem painel: o relógio ao vivo não abre
  fi
  im_run "${a[@]}" "$tmp" && publish_lock "$tmp"
  rm -f "$tmp"
}

apply_greeter() {
  sys_copy_dir "$HOME/.themes/RetroBrutal" /usr/share/themes/RetroBrutal
  sys_copy_dir "$HOME/.local/share/icons/RetroBrutal" /usr/share/icons/RetroBrutal
  local content
  content=$(cat <<EOF
[greeter]
background=$LOCKDIR/lock.png
user-background=false
theme-name=RetroBrutal
icon-theme-name=$ICON_THEME
font-name=$FONT 10
indicators=~spacer;~power
clock-format=$BAR_CLOCK_FORMAT
position=50%,center 56%,center
hide-user-image=true
default-user-image=#avatar-default
EOF
)
  printf '%s\n' "$content" | priv_write /etc/lightdm/lightdm-gtk-greeter.conf
}

# ================================================================ presets e modo noturno
preset_vals() {  # ordem: PAL_KEYS
  case "$1" in
    #        CREAM    INK      MUTED    ACCENT   ACC_LGT  ACC_DRK  DESK_BG  N_YELLOW N_GREEN  SHADOW   FIELD_BG LINE     BAND     HL       MINT
    sweetpea) echo "#FFFCFB #5F4F53 #7A6A6E #F6CFD6 #FDECEF #C98B99 #FBE4E7 #FBF0C6 #E5EFCD #B9A6A8 #FFFFFF #CDBFBF #D3E6EE #F1A9B8 #DFE9CF" ;;
    matcha)   echo "#FBFCF4 #3F4A35 #66705A #DCE8C6 #EEF4DF #6F8F5A #E4ECD2 #FBF0C6 #E5EFCD #B9C79A #FFFFFF #B9C79A #E1EDD2 #9DBB84 #E9F0D6" ;;
    # Noite: só pretos e rosas (faixas grafite, xadrez preto e rosa antigo, moldura e dock rosados)
    noite)    echo "#161416 #ECE4E6 #9D9296 #5D4450 #3F3036 #C9A0AE #1F1D1F #2E2328 #33252C #0B0A0B #121012 #3C373A #2A272A #C9A0AE #3A2830" ;;
    *) return 1 ;;
  esac
}

apply_preset_vals() {
  local str vals=() i=0 k
  str=$(preset_vals "$1") || return 1
  read -r -a vals <<< "$str"
  for k in $PAL_KEYS; do set_key "$k" "${vals[$i]}"; i=$((i+1)); done
}

night_on() {
  load
  if [ "$MODE" != night ]; then   # guarda a paleta do dia para voltar depois
    : > "$DAYPAL"
    local k; for k in $PAL_KEYS; do printf '%s="%s"\n' "$k" "${!k}" >> "$DAYPAL"; done
  fi
  apply_preset_vals noite
  set_key MODE night
  set_key WIDGET_BG ""; set_key STATS_NUM ""
}

night_off() {
  local k v
  if [ -f "$DAYPAL" ]; then
    while IFS== read -r k v; do
      v=${v//\"/}
      [ -n "$k" ] && set_key "$k" "$v"
    done < "$DAYPAL"
  else
    apply_preset_vals sweetpea
  fi
  set_key MODE day
  set_key WIDGET_BG ""; set_key STATS_NUM ""
}

cmd_night() {
  load
  case "${1:-toggle}" in
    on)     night_on ;;
    off)    night_off ;;
    toggle) if [ "$MODE" = night ]; then night_off; else night_on; fi ;;
    *) echo 'uso: retrobrutal night on|off|toggle'; exit 1 ;;
  esac
  load; cmd_apply
}

cmd_preset() {
  case "${1:-}" in
    noite) night_on ;;
    sweetpea|matcha) apply_preset_vals "$1"; set_key MODE day; rm -f "$DAYPAL" ;;
    *) echo 'presets: sweetpea | matcha | noite'; exit 1 ;;
  esac
  load; cmd_apply
}

auto_night() {
  [ "$NIGHT_AUTO" = yes ] || return 0
  local h f t want=day
  h=$((10#$(date +%H))); f=$((10#$NIGHT_FROM)); t=$((10#$NIGHT_TO))
  if [ "$f" -le "$t" ]; then
    if [ "$h" -ge "$f" ] && [ "$h" -lt "$t" ]; then want=night; fi
  else
    if [ "$h" -ge "$f" ] || [ "$h" -lt "$t" ]; then want=night; fi
  fi
  if [ "$want" != "$MODE" ]; then
    if [ "$want" = night ]; then night_on; else night_off; fi
    load; cmd_apply
  fi
}

# ================================================================ comandos
cmd_apply() {
  load; mkdir -p "$DATA" "$HOME/.cache"
  apply_rc; apply_openbox; apply_icons; apply_gtk; apply_xterm
  apply_tint2; apply_picom; apply_desktop; apply_mouse
  apply_greeter
  render_lock clean
  session_alive && openbox --reconfigure
  echo "Visual aplicado."
}

cmd_part() {  # aplicação parcial (usada pela interface gráfica)
  case "${1:-all}" in
    bars)    apply_tint2 ;;
    shadow)  apply_picom ;;
    desktop) apply_desktop ;;
    mouse)   apply_mouse ;;
    lock)    render_lock clean ;;
    all)     cmd_apply ;;
    *) echo 'partes: bars | shadow | desktop | mouse | lock | all'; exit 1 ;;
  esac
}

cmd_widgets() {
  pkill -f 'bin/rb-widgets' 2>/dev/null; sleep 0.3
  if session_alive; then "$BIN/rb-widgets" >> "$LOG" 2>&1 & fi
}

cmd_session() {   # a cada login, antes de abrir barras e widgets
  mkdir -p "$DATA"
  auto_night
  apply_resolution
  xrdb -merge "$HOME/.Xresources" 2>/dev/null
  apply_mouse
  local res; res=$(screen_res)
  if [ "$(cat "$DATA/last_res" 2>/dev/null)" != "$res" ]; then
    apply_desktop; render_lock clean
  fi
}

cmd_start() {
  mkdir -p "$HOME/.cache"
  # log com teto de ~200 KB (não cresce para sempre)
  [ "$(stat -c %s "$LOG" 2>/dev/null || echo 0)" -gt 204800 ] && : > "$LOG"
  echo "== start $(date '+%F %T')"
  cmd_session
  if [ "$COMPOSITOR" = yes ]; then
    pgrep -x picom >/dev/null || picom -b --config "$HOME/.config/picom/picom.conf"
  fi
  pgrep -x pcmanfm >/dev/null || { pcmanfm --desktop >/dev/null 2>&1 & }
  start_bars
  sleep 1
  pgrep -x nm-applet >/dev/null || { nm-applet >/dev/null 2>&1 & }
  cmd_widgets
}

cmd_restart() {   # use quando algo travar ou ficar com defeito visual
  pkill -f 'bin/rb-widgets' 2>/dev/null; pkill -f 'bin/rb-keep' 2>/dev/null
  pkill -x tint2 2>/dev/null
  pkill -x picom 2>/dev/null; pkill -x nm-applet 2>/dev/null
  sleep 0.6
  cmd_start
}

cmd_lock() {
  render_lock bake
  if command -v dm-tool >/dev/null 2>&1 && pgrep -x lightdm >/dev/null; then
    dm-tool lock
  elif command -v light-locker-command >/dev/null 2>&1; then
    light-locker-command -l
  else
    loginctl lock-session
  fi
  setsid sh -c "sleep 10; '$0' _lock_clean" >/dev/null 2>&1 &
}

cmd_set() {
  [ $# -eq 2 ] || { echo 'uso: retrobrutal set CHAVE VALOR'; exit 1; }
  set_key "$1" "$2"; load
  case "$1" in
    DESKTOP_WALLPAPER) apply_desktop ;;
    DESKTOP_FRAME) cmd_apply ;;
    WIDGET_BG|STATS_NUM) render_lock clean ;;
    LOCK_*|DATE_LOCALE) render_lock clean ;;
    SCREEN_RES)
      if [ "$SCREEN_RES" = auto ]; then xrandr --output "$(primary_output)" --auto; else apply_resolution; fi
      sleep 1; apply_desktop; render_lock clean; cmd_restart ;;
    DOCK_*|BAR_*) apply_tint2 ;;
    SHADOW_OFFSET|COMPOSITOR) apply_picom ;;
    MOUSE_SPEED) apply_mouse ;;
    *) cmd_apply ;;
  esac
}

cmd_wallpaper() {
  local which=${1:-} img=${2:-}
  case "$which" in desktop|lock) ;; *) echo 'uso: retrobrutal wallpaper desktop|lock [arquivo|auto]'; exit 1 ;; esac
  if [ -z "$img" ]; then
    img=$(zenity --file-selection --title="Escolha a imagem" \
          --file-filter='Imagens | *.png *.jpg *.jpeg *.webp') || exit 0
  fi
  if [ "$img" = auto ]; then
    img=auto-gingham
  else
    img=$(realpath "$img")
    [ -f "$img" ] || { echo "arquivo não encontrado: $img"; exit 1; }
  fi
  if [ "$which" = desktop ]; then cmd_set DESKTOP_WALLPAPER "$img"; else cmd_set LOCK_WALLPAPER "$img"; fi
}

cmd_doctor() {
  local c bad=0
  echo "--- programas ---"
  for c in openbox tint2 picom pcmanfm "$IM" zenity playerctl xrandr xset xinput xdotool \
           fc-match gawk scrot xterm firefox python3; do
    if command -v "$c" >/dev/null; then printf '  ok     %s\n' "$c"; else printf '  FALTA  %s\n' "$c"; bad=1; fi
  done
  python3 -c 'import gi; gi.require_version("Gtk","3.0"); from gi.repository import Gtk' 2>/dev/null \
    && echo '  ok     python-gobject / GTK3' || { echo '  FALTA  python-gobject / GTK3'; bad=1; }
  fc-list 2>/dev/null | grep -qi "$FONT" && echo "  ok     fonte $FONT" || { echo "  FALTA  fonte $FONT"; bad=1; }
  fc-list 2>/dev/null | grep -qi "$MONO_FONT" && echo "  ok     fonte do terminal $MONO_FONT" || { echo "  FALTA  fonte do terminal $MONO_FONT"; bad=1; }
  echo "--- arquivos ---"
  for c in "$CONF" "$HOME/.config/tint2/bar.tint2rc" "$HOME/.config/tint2/dock.tint2rc" \
           "$HOME/.config/picom/picom.conf" "$HOME/.local/share/icons/RetroBrutal/index.theme" \
           "$DATA/lib/rbcommon.py" "$DATA/widgets.json" "$LOCKDIR/lock.png" "$BIN/rb-keep"; do
    if [ -e "$c" ]; then printf '  ok     %s\n' "$c"; else printf '  FALTA  %s\n' "$c"; bad=1; fi
  done
  for c in "$LOCKDIR" /usr/share/themes/RetroBrutal /etc/lightdm/lightdm-gtk-greeter.conf; do
    [ -w "$c" ] && printf '  ok     gravável: %s\n' "$c" || { printf '  AVISO  sem escrita: %s (rode o instalador de novo)\n' "$c"; bad=1; }
  done
  echo "--- processos ---"
  for c in picom pcmanfm tint2 nm-applet; do
    pgrep -x "$c" >/dev/null && printf '  rodando %s\n' "$c" || printf '  parado  %s\n' "$c"
  done
  pgrep -f 'bin/rb-widgets' >/dev/null && echo '  rodando rb-widgets' || echo '  parado  rb-widgets'
  pgrep -f 'rb-keep tint2' >/dev/null && echo '  rodando supervisor da barra superior' || echo '  parado  supervisor da barra superior'
  echo "--- últimas linhas do log ($LOG) ---"
  tail -n 20 "$LOG" 2>/dev/null
  [ "$bad" = 0 ] && echo "Tudo certo." || echo "Há itens para revisar acima."
}

lightdm_set() {  # chave valor — define (ou troca) a chave na seção [Seat:*] do lightdm.conf
  [ -f /etc/lightdm/lightdm.conf ] || { sudo mkdir -p /etc/lightdm; printf '[Seat:*]\n' | sudo tee /etc/lightdm/lightdm.conf >/dev/null; }
  sudo awk -v k="$1" -v v="$2" '
    /^\[/ { if (inseat && !done) { print k "=" v; done = 1 }
            inseat = ($0 == "[Seat:*]"); print; next }
    inseat && $0 ~ ("^#?" k "=") { if (!done) { print k "=" v; done = 1 }; next }
    { print }
    END { if (!done) { if (!inseat) print "[Seat:*]"; print k "=" v } }' /etc/lightdm/lightdm.conf \
    | sudo tee /etc/lightdm/lightdm.conf.rb >/dev/null && sudo mv /etc/lightdm/lightdm.conf.rb /etc/lightdm/lightdm.conf
}

cmd_greeter() {   # rb = tela própria do RetroBrutal | gtk = tela padrão do LightDM
  local g=${1:-} gs
  case "$g" in
    rb)  gs=rb-greeter
         [ -x /usr/local/lib/retrobrutal/rb-greeter-launch ] || { echo "a tela própria não está instalada: rode o instalador de novo"; exit 1; } ;;
    gtk) gs=lightdm-gtk-greeter ;;
    *)   echo "uso: retrobrutal greeter rb|gtk   (agora: $GREETER)"; exit 1 ;;
  esac
  lightdm_set greeter-session "$gs"
  set_key GREETER "$g"; load
  render_lock clean
  [ "$g" = gtk ] && apply_greeter
  echo "tela de login: $g (vale a partir do próximo login ou bloqueio)"
}

cmd_migrate11() {  # usado pelo instalador: leva uma instalação antiga para o visual da v11
  load
  [ "$DESKTOP_WALLPAPER" = auto-floral ] && set_key DESKTOP_WALLPAPER auto-gingham
  set_key DOCK_AUTOHIDE no
  [ "${DOCK_MARGIN:-12}" -lt 26 ] 2>/dev/null && set_key DOCK_MARGIN 26
  case "$BAR_CLOCK_FORMAT" in "%a %b %d %I:%M %p"|"") set_key BAR_CLOCK_FORMAT "%A, %d de %B · %H:%M" ;; esac
  case "$LOCK_CLOCK_FORMAT" in "%I:%M %p"|"") set_key LOCK_CLOCK_FORMAT "%H:%M" ;; esac
  [ "$DATE_LOCALE" = C ] && set_key DATE_LOCALE pt_BR.UTF-8
  grep -q '^GREETER=' "$CONF" || set_key GREETER rb
  grep -q '^DESKTOP_FRAME=' "$CONF" || set_key DESKTOP_FRAME yes
  grep -q '^WIDGET_BG=' "$CONF" || set_key WIDGET_BG ""
  grep -q '^STATS_NUM=' "$CONF" || set_key STATS_NUM ""
  if [ "$MODE" = night ]; then
    apply_preset_vals noite
    [ -f "$DAYPAL" ] && sed -i 's/^SHADOW="#CDBFBF"/SHADOW="#B9A6A8"/' "$DAYPAL"
  elif [ "$SHADOW" = "#CDBFBF" ]; then
    set_key SHADOW "#B9A6A8"
  fi
  set_key RB_VERSION 11
}

cmd_migrate() {   # usado pelo instalador: converte um tema antigo para o Sweet Pea sem reaplicar
  apply_preset_vals sweetpea
  set_key MODE day; rm -f "$DAYPAL"
  set_key FONT "Noto Serif"; set_key MONO_FONT "JetBrains Mono"
  set_key SHADOW_OFFSET 0; set_key COMPOSITOR no
}

usage() {
  cat <<EOF
retrobrutal — estética do sistema

  gui                              Central gráfica (temas, widgets, dock, tela, mouse) — salva sozinha
  apply                            regenera todo o visual a partir do theme.conf
  restart                          reinicia barras, dock, widgets e compositor
  doctor                           verifica dependências, permissões e processos
  night on|off|toggle              modo noturno preto e rosa (guarda a paleta do dia)
  greeter rb|gtk                   tela de login: própria (rb) ou a padrão do LightDM (gtk)
  preset sweetpea|matcha|noite
  wallpaper desktop|lock [arquivo|auto]
  resolution [WxH|auto]            sem argumento lista os modos disponíveis
  set CHAVE VALOR                  ex.: retrobrutal set DOCK_ICON_SIZE 56
                                   ex.: retrobrutal set MOUSE_SPEED 0.4   (-1.0 lento ... 1.0 rápido)
                                   ex.: retrobrutal set COMPOSITOR no     (desliga sombras, poupa CPU/RAM)
  widgets                          reinicia os widgets
  edit                             abre o theme.conf e reaplica
  lock                             bloqueia a tela (Super+L)

Configuração: $CONF
Log:          $LOG
EOF
}

load
case "${1:-help}" in
  gui|menu)    exec "$BIN/retrobrutal-gui" ;;
  apply)       cmd_apply ;;
  part)        shift; cmd_part "$@" ;;
  start)       cmd_start ;;
  restart)     cmd_restart ;;
  session)     cmd_session ;;
  doctor)      cmd_doctor ;;
  night)       shift; cmd_night "$@" ;;
  preset)      shift; cmd_preset "$@" ;;
  wallpaper)   shift; cmd_wallpaper "$@" ;;
  resolution)  shift; cmd_resolution "$@" ;;
  set)         shift; cmd_set "$@" ;;
  widgets)     cmd_widgets ;;
  lock)        cmd_lock ;;
  migrate)     cmd_migrate ;;
  migrate11)   cmd_migrate11 ;;
  greeter)     shift; cmd_greeter "$@" ;;
  _lock_clean) render_lock clean ;;
  edit)        ${EDITOR:-nano} "$CONF"; cmd_apply ;;
  *)           usage ;;
esac
RBEOF

chmod +x "$BIN"/rb-shot "$BIN"/rb-keep "$BIN"/rb-widgets "$BIN"/retrobrutal-gui "$BIN"/retrobrutal

echo "==> 7. Arquivo de tema (se ainda não existir)..."
if [ ! -f "$CFG/theme.conf" ]; then
cat > "$CFG/theme.conf" <<'EOF'
# ===================== RetroBrutal — tema Sweet Pea =====================
# A interface gráfica (retrobrutal gui) edita este arquivo sozinha.
# Se editar à mão, rode:  retrobrutal apply

# --- Modo e paleta (claro = Sweet Pea; escuro = Noite preto e rosa antigo: retrobrutal night toggle) ---
MODE="day"               # day | night
NIGHT_AUTO="no"          # yes = troca sozinho no login (19h–6h)
NIGHT_FROM="19"
NIGHT_TO="6"
CREAM="#FFFCFB"          # fundo de janelas, barras e widgets
INK="#5F4F53"            # texto e traço dos ícones
MUTED="#7A6A6E"
ACCENT="#F6CFD6"         # rosa: seleção, título ativo, botão Sistema
ACCENT_LIGHT="#FDECEF"   # rosa claro: hover e ladrilho dos ícones
ACCENT_DARK="#C98B99"    # rosa médio: bordas de destaque
DESK_BG="#FBE4E7"
NOTE_YELLOW="#FBF0C6"
NOTE_GREEN="#E5EFCD"
SHADOW="#CDBFBF"
FIELD_BG="#FFFFFF"
LINE="#CDBFBF"           # bordas finas
BAND="#D3E6EE"           # faixa azul dos títulos
HL="#F1A9B8"             # barras de progresso, sliders e switches
MINT="#DFE9CF"           # verde claro: dock e wallpaper
SHADOW_OFFSET="0"        # sombra das janelas (só com compositor; 0 = sem sombra)

# --- Desempenho ---
COMPOSITOR="no"          # no = sem picom: menos CPU e RAM (o Sweet Pea não precisa de sombras)

# --- Tela ---
SCREEN_RES="auto"        # auto ou ex.: 1280x720
UI_DPI="96"
DESKTOP_ICON_SIZE="48"

# --- Mouse ---
MOUSE_SPEED="0"          # -1.0 (lento) ... 0 (padrão) ... 1.0 (rápido); use o slider da Central

# --- Fontes e ícones ---
FONT="Noto Serif"        # serifada, vem com o pacote noto-fonts (pode trocar por "Lora" se instalar)
MONO_FONT="JetBrains Mono"   # só o terminal
FONT_SIZE="9"
ICON_THEME="RetroBrutal" # ou "breeze"

# --- Wallpapers ---
DESKTOP_WALLPAPER="auto-gingham"  # auto-gingham (xadrez) | auto-floral | caminho
DESKTOP_FRAME="yes"          # moldura ao redor de todo o sistema (yes/no)
WIDGET_BG=""                 # fundo dos widgets (vazio = automático)
STATS_NUM=""                 # cor dos números do bloco sistema (vazio = automático)
GREETER="rb"                 # tela de login: rb (própria) | gtk (padrão)
RB_VERSION="11"
LOCK_WALLPAPER="auto-gingham"

# --- Tela de bloqueio ---
LOCK_BAKE_INFO="yes"
LOCK_CLOCK_FORMAT="%H:%M"
LOCK_DATE_FORMAT="%a, %b %d"
DATE_LOCALE="pt_BR.UTF-8"

# --- Barra superior (sempre fixa, sem autohide) ---
BAR_CLOCK_FORMAT="%A, %d de %B · %H:%M"
BAR_POSITION="top"
BAR_HEIGHT="30"

# --- Dock ---
DOCK_ENABLED="yes"       # no = poupa ~8 MB de RAM (um processo tint2 a menos)
DOCK_POSITION="bottom"
DOCK_ICON_SIZE="44"
DOCK_MARGIN="26"
DOCK_AUTOHIDE="no"
DOCK_ITEMS="trash computer camera folder music settings"
EOF
else
  # instalação existente: acrescenta só o que falta e converte o visual para o Sweet Pea
  grep -q '^MOUSE_SPEED=' "$CFG/theme.conf" || printf '\nMOUSE_SPEED="0"\n' >> "$CFG/theme.conf"
  grep -q '^COMPOSITOR='  "$CFG/theme.conf" || printf 'COMPOSITOR="no"\n'  >> "$CFG/theme.conf"
  grep -q '^LINE=' "$CFG/theme.conf" || "$BIN/retrobrutal" migrate
  grep -q '^RB_VERSION="11"' "$CFG/theme.conf" || "$BIN/retrobrutal" migrate11
fi

echo "==> 8. Ícones do desktop e lançadores do dock..."
rm -f "$HOME/Desktop/Arquivos.desktop" "$HOME/Desktop/Lixeira.desktop"
mk_desktop() {  # nome exec icone
  cat > "$HOME/Desktop/$1.desktop" <<EOF
[Desktop Entry]
Type=Application
Name=$1
Exec=$2
Icon=$3
EOF
  chmod +x "$HOME/Desktop/$1.desktop"     # o pcmanfm só confia em atalhos executáveis
  gio set "$HOME/Desktop/$1.desktop" metadata::trusted true 2>/dev/null || true
  gio set "$HOME/Desktop/$1.desktop" metadata::trust true 2>/dev/null || true
}
mk_desktop Desktop   "pcmanfm $HOME"           rb-desktop
mk_desktop Downloads "pcmanfm $HOME/Downloads" rb-downloads
mk_desktop Internet  "firefox"                 rb-internet
mk_desktop Trash     "pcmanfm trash:///"       rb-trash
chmod +x "$HOME"/Desktop/*.desktop

mk_app() {  # id nome exec icone
  cat > "$HOME/.local/share/applications/rb-$1.desktop" <<EOF
[Desktop Entry]
Type=Application
Name=$2
Exec=$3
Icon=$4
Terminal=false
Categories=Utility;
EOF
}
mk_app trash    Lixeira      "pcmanfm trash:///"      rb-trash
mk_app computer Computador   "pcmanfm /"              rb-computer
mk_app camera   Captura      "$BIN/rb-shot"           rb-camera
mk_app folder   Arquivos     "pcmanfm $HOME"          rb-folder
mk_app music    Música       "sh -c \"command -v spotify-launcher >/dev/null && exec spotify-launcher || exec playerctl play-pause\"" rb-music
mk_app settings Personalizar "$BIN/retrobrutal gui"   rb-settings
mk_app terminal Terminal     "xterm"                  rb-terminal
mk_app internet Internet     "firefox"                rb-internet

echo "==> 9. Openbox (Super+L), autostart e xinitrc..."
RC="$HOME/.config/openbox/rc.xml"
[ -f "$RC" ] || cp /etc/xdg/openbox/rc.xml "$RC"
sed -i "s|<command>dm-tool lock</command>|<command>$BIN/retrobrutal lock</command>|" "$RC"
if ! grep -q "retrobrutal lock" "$RC"; then
  sed -i "s|</keyboard>|  <keybind key=\"W-l\"><action name=\"Execute\"><command>$BIN/retrobrutal lock</command></action></keybind>\n</keyboard>|" "$RC"
fi

cat > "$HOME/.config/openbox/autostart" <<'EOF'
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
export PATH="$HOME/.local/bin:$PATH"
mkdir -p "$HOME/.cache"
retrobrutal start >> "$HOME/.cache/retrobrutal.log" 2>&1 &
EOF

cat > "$HOME/.xinitrc" <<'EOF'
export XDG_SESSION_TYPE=x11
export PATH="$HOME/.local/bin:$PATH"
exec openbox-session
EOF

grep -qs '\.local/bin' "$HOME/.profile" 2>/dev/null || echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.profile"

echo "==> 10. LightDM e permissões (a tela de login é atualizada sem pedir senha depois)..."
if [ -f /etc/lightdm/lightdm.conf ]; then
  sudo sed -i 's/^#*user-session=.*/user-session=openbox/' /etc/lightdm/lightdm.conf
  sudo sed -i 's/^#*greeter-session=.*/greeter-session=lightdm-gtk-greeter/' /etc/lightdm/lightdm.conf
else
  sudo mkdir -p /etc/lightdm
  printf '[Seat:*]\nuser-session=openbox\ngreeter-session=lightdm-gtk-greeter\n' | sudo tee /etc/lightdm/lightdm.conf >/dev/null
fi
sudo mkdir -p "$LOCKDIR" /usr/share/themes/RetroBrutal /usr/share/icons/RetroBrutal
sudo touch /etc/lightdm/lightdm-gtk-greeter.conf
sudo chown -R "$(id -un)": "$LOCKDIR" /usr/share/themes/RetroBrutal /usr/share/icons/RetroBrutal /etc/lightdm/lightdm-gtk-greeter.conf
sudo chmod 755 "$LOCKDIR" /usr/share/themes/RetroBrutal /usr/share/icons/RetroBrutal
sudo chmod 644 /etc/lightdm/lightdm-gtk-greeter.conf
sudo systemctl enable lightdm || echo "Aviso: não consegui ativar o lightdm (no Lubuntu o SDDM pode estar ativo; a sessão Openbox continua disponível na tela de login)."

echo "==> 10c. Tela de login própria (caixa 'entrar' em janela e relógio ao vivo)..."
sudo mkdir -p /usr/local/lib/retrobrutal /usr/share/xgreeters
sudo tee /usr/local/lib/retrobrutal/rb-greeter >/dev/null <<'RGREETEOF'
#!/usr/bin/env python3
# Tela de login do RetroBrutal (greeter do LightDM), no estilo Sweet Pea.
# Desenha o papel de parede com moldura, o painel com a hora ao vivo e a caixa
# "entrar" em forma de janela. Só existe enquanto a tela de login/bloqueio está aberta.
# Sai com código 3 se não puder abrir: o lançador então chama a tela de login padrão.
import datetime
import math
import os
import re
import sys
import traceback

DIR = "/usr/share/backgrounds/retrobrutal"
DEMO = os.environ.get("RB_GREETER_DEMO") == "1"      # teste sem LightDM (só mostra a tela)
DIAS = ("segunda-feira", "terça-feira", "quarta-feira", "quinta-feira", "sexta-feira", "sábado", "domingo")
MESES = ("janeiro", "fevereiro", "março", "abril", "maio", "junho", "julho", "agosto",
         "setembro", "outubro", "novembro", "dezembro")

try:
    import gi
    import cairo  # noqa: F401  (desenho; no Arch vem do pacote python-cairo)
    gi.require_version("Gtk", "3.0")
    gi.require_version("Gdk", "3.0")
    gi.require_version("PangoCairo", "1.0")
    from gi.repository import Gdk, GdkPixbuf, GLib, Gtk, Pango, PangoCairo
    if not DEMO:
        gi.require_version("LightDM", "1")
        from gi.repository import LightDM
except Exception:
    traceback.print_exc()
    sys.exit(3)

DEFAULTS = {"CREAM": "#FFFCFB", "INK": "#5F4F53", "MUTED": "#7A6A6E", "LINE": "#CDBFBF", "BAND": "#D3E6EE",
            "ACCENT": "#F6CFD6", "ACCENT_LIGHT": "#FDECEF", "ACCENT_DARK": "#C98B99", "HL": "#F1A9B8",
            "SHADOW": "#B9A6A8", "FIELD_BG": "#FFFFFF", "DOT": "#B9CC8E", "WIDGET_BG": ""}


def read_conf():
    c = dict(DEFAULTS, FONT="Noto Serif", CLOCK_FORMAT="%H:%M", MODE="day")
    try:
        with open(os.path.join(os.environ.get("RB_GREETER_DIR", DIR), "greeter.conf"), encoding="utf-8") as f:
            for ln in f:
                if "=" in ln:
                    k, v = ln.rstrip("\n").split("=", 1)
                    k, v = k.strip(), v[:200]
                    if k in DEFAULTS:
                        if re.fullmatch(r"#[0-9A-Fa-f]{6}", v) or (k == "WIDGET_BG" and v == ""):
                            c[k] = v
                    elif k in ("FONT", "CLOCK_FORMAT", "MODE"):
                        c[k] = v
    except OSError:
        pass
    if not c["WIDGET_BG"]:
        c["WIDGET_BG"] = c["CREAM"]
    c["FONT"] = re.sub(r"[^\w \-]", "", c["FONT"]) or "serif"
    return c


def rgb(hexc):
    return tuple(int(hexc[i:i + 2], 16) / 255 for i in (1, 3, 5))


def rrect(cr, x0, y0, x1, y1, r):
    cr.new_sub_path()
    cr.arc(x1 - r, y0 + r, r, -math.pi / 2, 0)
    cr.arc(x1 - r, y1 - r, r, 0, math.pi / 2)
    cr.arc(x0 + r, y1 - r, r, math.pi / 2, math.pi)
    cr.arc(x0 + r, y0 + r, r, math.pi, 3 * math.pi / 2)
    cr.close_path()


def battery():
    """(porcentagem, estado) da bateria, ou None se não houver. Lê 2 arquivos do kernel: custo zero."""
    import glob
    for d in sorted(glob.glob("/sys/class/power_supply/BAT*")):
        try:
            with open(os.path.join(d, "capacity")) as f:
                pct = max(0, min(100, int(f.read().strip())))
            try:
                with open(os.path.join(d, "status")) as f:
                    st = f.read().strip()
            except OSError:
                st = ""
            return pct, st
        except (OSError, ValueError):
            continue
    return None


def battery_text():
    b = battery()
    if b is None:
        return None, False
    pct, st = b
    if st == "Charging":
        return f"⚡ carregando {pct}%", False
    if st in ("Full", "Not charging"):
        return f"⚡ na tomada {pct}%", False
    return f"bateria {pct}%", pct <= 15


def log(msg):
    print(f"rb-greeter: {msg}", file=sys.stderr, flush=True)


class Greeter(Gtk.Window):
    def __init__(self, conf):
        super().__init__()
        self.c = conf
        self.set_decorated(False)
        disp = Gdk.Display.get_default()
        geo = (disp.get_primary_monitor() or disp.get_monitor(0)).get_geometry()
        self.W, self.H = geo.width, geo.height
        self.move(geo.x, geo.y)
        self.set_default_size(self.W, self.H)
        self.set_app_paintable(True)
        self.bg = None
        try:
            pb = GdkPixbuf.Pixbuf.new_from_file(os.path.join(os.environ.get("RB_GREETER_DIR", DIR), "lock.png"))
            sc = max(self.W / pb.get_width(), self.H / pb.get_height())
            nw, nh = max(1, round(pb.get_width() * sc)), max(1, round(pb.get_height() * sc))
            pb = pb.scale_simple(nw, nh, GdkPixbuf.InterpType.BILINEAR)
            self.bg = pb.new_subpixbuf((nw - self.W) // 2, (nh - self.H) // 2, self.W, self.H).copy()
        except Exception as e:
            log(f"sem papel de parede: {e}")

        self.greeter = None
        self.awaiting = False          # o LightDM pediu a senha e está esperando
        self.pending = None            # senha digitada antes do pedido chegar
        self.cancelling = False
        self.user = None

        self.load_css()
        ov = Gtk.Overlay()
        self.add(ov)
        self.da = Gtk.DrawingArea()
        self.da.connect("draw", self.draw)
        ov.add(self.da)

        ov.add_overlay(self.build_login())
        ov.add_overlay(self.build_power())
        self.connect("realize", self.on_realize)
        self.tick()
        if battery() is not None:                        # bateria: olha de novo a cada 20 s
            GLib.timeout_add_seconds(20, self.bat_tick)

    # ------------------------------------------------------------------ aparência
    def load_css(self):
        c = self.c
        css = f"""
        * {{ font-family: '{c["FONT"]}', serif; color: {c["INK"]}; text-shadow: none; -gtk-icon-shadow: none; }}
        #rb-login {{ background-color: {c["WIDGET_BG"]}; border: 1px solid {c["LINE"]};
                     border-right: 2px solid {c["SHADOW"]}; border-bottom: 3px solid {c["SHADOW"]}; border-radius: 8px; }}
        #rb-head {{ background-color: {c["ACCENT"]}; border-bottom: 1px solid {c["ACCENT_DARK"]};
                    border-radius: 7px 7px 0 0; padding: 4px 10px; }}
        #rb-head label {{ font-style: italic; }}
        #rb-dot {{ color: {c["DOT"]}; font-size: 8pt; }}
        #rb-user, #rb-user button, #rb-user-entry {{ background-image: linear-gradient({c["ACCENT_LIGHT"]}, {c["ACCENT"]});
                    background-color: {c["ACCENT"]}; border: 1px solid {c["ACCENT_DARK"]}; border-radius: 14px;
                    box-shadow: none; font-weight: bold; min-height: 26px; padding: 0 10px; }}
        #rb-user {{ background-image: none; background-color: transparent; border: none; padding: 0; }}
        #rb-pass {{ background-color: {c["FIELD_BG"]}; background-image: none; border: 1px solid {c["LINE"]};
                    border-radius: 6px; box-shadow: none; min-height: 26px; padding: 0 10px; caret-color: {c["INK"]}; }}
        #rb-pass:focus {{ border-color: {c["ACCENT_DARK"]}; }}
        #rb-go, #rb-power {{ background-image: linear-gradient({c["ACCENT_LIGHT"]}, {c["ACCENT"]}); background-color: {c["ACCENT"]};
                    border: 1px solid {c["ACCENT_DARK"]}; border-radius: 12px; box-shadow: none; padding: 2px 14px; min-height: 0; }}
        #rb-power {{ border-radius: 14px; padding: 0; min-width: 26px; min-height: 26px; }}
        #rb-msg {{ color: {c["ACCENT_DARK"]}; font-style: italic; }}
        menu, .menu {{ background-color: {c["WIDGET_BG"]}; border: 1px solid {c["LINE"]}; }}
        menuitem:hover {{ background-color: {c["ACCENT"]}; }}
        """
        prov = Gtk.CssProvider()
        prov.load_from_data(css.encode("utf-8"))
        Gtk.StyleContext.add_provider_for_screen(Gdk.Screen.get_default(), prov,
                                                 Gtk.STYLE_PROVIDER_PRIORITY_APPLICATION + 10)

    def build_login(self):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL)
        box.set_name("rb-login")
        box.set_halign(Gtk.Align.CENTER)
        box.set_valign(Gtk.Align.START)
        box.set_margin_top(self.H * 270 // 600)
        box.set_size_request(330, -1)

        head = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL)
        head.set_name("rb-head")
        dot = Gtk.Label(label="●")
        dot.set_name("rb-dot")
        head.pack_start(dot, False, False, 0)
        self.head_lbl = Gtk.Label(label="entrar")
        self.head_lbl.set_xalign(1.0)
        head.pack_start(self.head_lbl, True, True, 0)
        box.pack_start(head, False, False, 0)

        body = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=10)
        for m in ("top", "bottom", "start", "end"):
            getattr(body, f"set_margin_{m}")(14 if m in ("top", "bottom") else 18)
        box.pack_start(body, True, True, 0)

        self.users = self.list_users()
        if self.users:
            self.user_cb = Gtk.ComboBoxText()
            self.user_cb.set_name("rb-user")
            for name, label in self.users:
                self.user_cb.append(name, label)
            self.user_cb.connect("changed", self.on_user_changed)
            body.pack_start(self.user_cb, False, False, 0)
            self.user_entry = None
        else:
            self.user_cb = None
            self.user_entry = Gtk.Entry(placeholder_text="usuário")
            self.user_entry.set_name("rb-user-entry")
            self.user_entry.connect("activate", lambda _e: self.pass_entry.grab_focus())
            self.user_entry.connect("changed", lambda _e: self.reset_auth())
            body.pack_start(self.user_entry, False, False, 0)

        self.pass_entry = Gtk.Entry(placeholder_text="senha")
        self.pass_entry.set_name("rb-pass")
        self.pass_entry.set_visibility(False)
        self.pass_entry.connect("activate", self.on_submit)
        body.pack_start(self.pass_entry, False, False, 0)

        row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=8)
        self.msg = Gtk.Label(label="")
        self.msg.set_name("rb-msg")
        self.msg.set_xalign(0.0)
        self.msg.set_line_wrap(True)
        row.pack_start(self.msg, True, True, 0)
        go = Gtk.Button(label="entrar")
        go.set_name("rb-go")
        go.connect("clicked", self.on_submit)
        row.pack_end(go, False, False, 0)
        body.pack_start(row, False, False, 0)
        return box

    def build_power(self):
        b = Gtk.Button(label="⏻")
        b.set_name("rb-power")
        b.set_tooltip_text("desligar, reiniciar ou suspender")
        b.set_halign(Gtk.Align.END)
        b.set_valign(Gtk.Align.START)
        b.set_margin_top(30)
        b.set_margin_end(30)
        self.menu = Gtk.Menu()
        for label, fn, can in (("suspender", "suspend", "get_can_suspend"),
                               ("reiniciar", "restart", "get_can_restart"),
                               ("desligar", "shutdown", "get_can_shutdown")):
            it = Gtk.MenuItem(label=label)
            ok = DEMO or getattr(LightDM, can)()
            it.set_sensitive(bool(ok))
            it.connect("activate", lambda _i, f=fn: self.power(f))
            self.menu.append(it)
        self.menu.show_all()
        b.connect("clicked", lambda w: self.menu.popup_at_widget(w, Gdk.Gravity.SOUTH_EAST, Gdk.Gravity.NORTH_EAST, None))
        return b

    def power(self, fn):
        if DEMO:
            return
        try:
            getattr(LightDM, fn)()
        except Exception as e:
            self.show_msg(f"não consegui: {e}")

    def draw(self, _w, cr):
        c, W, H = self.c, self.W, self.H
        if self.bg:
            Gdk.cairo_set_source_pixbuf(cr, self.bg, 0, 0)
        else:
            cr.set_source_rgb(*rgb(c["CREAM"]))
        cr.paint()
        # ---- painel do relógio (faixa com cadeado e saudação, hora grande, data)
        pw = max(340, W * 40 // 100)
        x0 = (W - pw) // 2
        y0 = H * 48 // 600
        ph = max(124, H * 23 // 100)
        x1, y1, bh, r = x0 + pw, y0 + ph, 26, 8
        cr.set_source_rgb(*rgb(c["SHADOW"]))                     # profundidade: borda grossa embaixo/à direita
        rrect(cr, x0, y0, x1 + 2, y1 + 3, r)
        cr.fill()
        rrect(cr, x0, y0, x1, y1, r)
        cr.set_source_rgb(*rgb(c["WIDGET_BG"]))
        cr.fill()
        cr.save()
        rrect(cr, x0, y0, x1, y1, r)
        cr.clip()
        cr.rectangle(x0, y0, pw, bh)
        cr.set_source_rgb(*rgb(c["BAND"]))
        cr.fill()
        cr.restore()
        cr.set_line_width(1)
        cr.set_source_rgb(*rgb(c["LINE"]))
        cr.set_dash([1, 2])
        cr.move_to(x0, y0 + bh + 0.5)
        cr.line_to(x1, y0 + bh + 0.5)
        cr.stroke()
        cr.set_dash([])
        rrect(cr, x0 + 0.5, y0 + 0.5, x1 - 0.5, y1 - 0.5, r)
        cr.stroke()
        # cadeado
        lx, lt = x0 + 12, y0 + 6
        cr.set_source_rgb(*rgb(c["INK"]))
        rrect(cr, lx, lt + 6, lx + 12, lt + 14, 2)
        cr.fill()
        cr.set_line_width(2.2)
        cr.arc(lx + 6, lt + 5, 3.6, math.pi, 2 * math.pi)
        cr.move_to(lx + 2.4, lt + 5)
        cr.line_to(lx + 2.4, lt + 7)
        cr.move_to(lx + 9.6, lt + 5)
        cr.line_to(lx + 9.6, lt + 7)
        cr.stroke()

        now = datetime.datetime.now()
        greet = "bom dia" if now.hour < 12 else ("boa tarde" if now.hour < 18 else "boa noite")
        self.text(cr, greet, 12, False, True, c["INK"], x1 - 12, y0 + (bh - 16) / 2, "right")
        btxt, low = battery_text()                       # carregando / na tomada / bateria NN%
        if btxt:
            self.text(cr, btxt, 12, low, True, c["ACCENT_DARK"] if low else c["INK"], x0 + 34, y0 + (bh - 16) / 2, "left")
        try:
            clock = now.strftime(c["CLOCK_FORMAT"]) or now.strftime("%H:%M")
        except ValueError:
            clock = now.strftime("%H:%M")
        date = f"{DIAS[now.weekday()]}, {now.day} de {MESES[now.month - 1]}"
        fs = max(28, ph * 42 // 100)
        while fs > 14 and self.measure(cr, clock, fs, True)[0] > pw - 30:
            fs -= 2
        ch = self.measure(cr, clock, fs, True)[1]
        dh = self.measure(cr, date, 15, False)[1]
        top = y0 + bh + max(0, (ph - bh - ch - dh) / 2)
        self.text(cr, clock, fs, True, True, c["INK"], (x0 + x1) / 2, top, "center")
        self.text(cr, date, 15, False, True, c["MUTED"], (x0 + x1) / 2, top + ch, "center")
        return False

    def layout(self, cr, txt, px, bold, italic=True):
        lay = PangoCairo.create_layout(cr)
        fd = Pango.FontDescription.from_string(self.c["FONT"])
        fd.set_style(Pango.Style.ITALIC if italic else Pango.Style.NORMAL)
        fd.set_weight(Pango.Weight.BOLD if bold else Pango.Weight.NORMAL)
        fd.set_absolute_size(px * Pango.SCALE)
        lay.set_font_description(fd)
        lay.set_text(txt, -1)
        return lay

    def measure(self, cr, txt, px, bold):
        return self.layout(cr, txt, px, bold).get_pixel_size()

    def text(self, cr, txt, px, bold, italic, col, x, y, anchor):
        lay = self.layout(cr, txt, px, bold, italic)
        w, _h = lay.get_pixel_size()
        if anchor == "center":
            x -= w / 2
        elif anchor == "right":
            x -= w
        cr.set_source_rgb(*rgb(col))
        cr.move_to(x, y)
        PangoCairo.show_layout(cr, lay)

    def bat_tick(self):
        txt = battery_text()
        if txt != getattr(self, "_last_bat", None):      # só redesenha se mudou
            self._last_bat = txt
            self.da.queue_draw()
        return True

    def tick(self):
        self.da.queue_draw()
        now = datetime.datetime.now()
        GLib.timeout_add(int((60 - now.second) * 1000 - now.microsecond / 1000) + 150, self.tick)
        return False

    # ------------------------------------------------------------------ login (LightDM)
    def list_users(self):
        if DEMO:
            return [("pitt", "pitt")]
        try:
            return [(u.get_name(), u.get_display_name() or u.get_name())
                    for u in LightDM.UserList.get_instance().get_users()]
        except Exception as e:
            log(f"lista de usuários: {e}")
            return []

    def start(self):
        if DEMO:
            if self.user_cb:
                self.user_cb.set_active(0)
            return True
        self.greeter = LightDM.Greeter()
        self.greeter.connect("show-prompt", self.on_prompt)
        self.greeter.connect("show-message", self.on_message)
        self.greeter.connect("authentication-complete", self.on_auth_complete)
        if not self.greeter.connect_to_daemon_sync():
            return False
        if self.greeter.get_lock_hint():
            self.head_lbl.set_text("desbloquear")
        hint = self.greeter.get_select_user_hint()
        if self.user_cb:
            names = [n for n, _l in self.users]
            self.user_cb.set_active_id(hint if hint in names else names[0])   # dispara on_user_changed
        return True

    def on_realize(self, _w):
        win = self.get_window()
        disp = Gdk.Display.get_default()
        cur = Gdk.Cursor.new_for_display(disp, Gdk.CursorType.LEFT_PTR)
        win.set_cursor(cur)
        Gdk.get_default_root_window().set_cursor(cur)
        GLib.timeout_add(300, self.focus_pass)

    def focus_pass(self):
        win = self.get_window()
        if win:
            win.focus(Gdk.CURRENT_TIME)
        (self.pass_entry if (self.user_cb or self.user_entry.get_text()) else self.user_entry).grab_focus()
        return False

    def current_user(self):
        if self.user_cb:
            return self.user_cb.get_active_id()
        return self.user_entry.get_text().strip() or None

    def on_user_changed(self, _cb):
        self.reset_auth()
        self.pass_entry.grab_focus()

    def reset_auth(self):
        self.awaiting = False
        self.pending = None
        self.user = None
        if self.greeter and self.greeter.get_in_authentication():
            self.cancelling = True               # a nova autenticação começa quando o cancelamento terminar
            self.greeter.cancel_authentication()
            return
        if self.user_cb:
            self.begin_auth()

    def begin_auth(self):
        user = self.current_user()
        if not user or not self.greeter:
            return
        self.user = user
        try:
            self.greeter.authenticate(user)
        except Exception as e:
            self.show_msg(f"erro: {e}")

    def on_submit(self, _w):
        pw = self.pass_entry.get_text()
        if DEMO:
            self.show_msg("(teste) senha recebida")
            return
        if self.cancelling:                      # a troca de usuário ainda está terminando
            self.pending = pw
            self.show_msg("entrando…")
            return
        if not self.user:
            self.begin_auth()
        if self.awaiting:
            self.awaiting = False
            self.greeter.respond(pw)
        else:
            self.pending = pw
        self.show_msg("entrando…")

    def on_prompt(self, _g, text, ptype):
        if ptype == LightDM.PromptType.SECRET:
            if self.pending is not None:
                pw, self.pending = self.pending, None
                self.greeter.respond(pw)
            else:
                self.awaiting = True
        else:                                    # pergunta comum (raro): usa o texto como dica
            self.show_msg(text)
            self.awaiting = True

    def on_message(self, _g, text, _mtype):
        self.show_msg(text)

    def on_auth_complete(self, _g):
        if self.cancelling:
            self.cancelling = False
            self.begin_auth()
            return
        if self.greeter.get_is_authenticated():
            try:
                if self.greeter.start_session_sync(None):
                    Gtk.main_quit()
                    return
                self.show_msg("não consegui abrir a sessão")
            except Exception as e:
                self.show_msg(f"não consegui abrir a sessão: {e}")
        else:
            self.show_msg("senha incorreta")
        self.pass_entry.set_text("")
        self.awaiting = False
        self.user = None
        self.begin_auth()

    def show_msg(self, text):
        self.msg.set_text(text or "")


def main():
    if Gdk.Display.get_default() is None:
        sys.exit(3)
    settings = Gtk.Settings.get_default()
    try:
        settings.set_property("gtk-theme-name", "Adwaita")
    except Exception:
        pass
    g = Greeter(read_conf())
    try:
        ok = g.start()
    except Exception:
        traceback.print_exc()
        ok = False
    if not ok:
        log("não consegui falar com o LightDM")
        sys.exit(3)
    g.show_all()
    g.present()
    Gtk.main()


if __name__ == "__main__":
    main()
RGREETEOF

# Lançador: roda a tela própria; se ela não abrir (erro, pacote faltando), abre a tela padrão.
# Assim você nunca fica sem conseguir entrar. Erros ficam em /var/lib/lightdm/rb-greeter.log
sudo tee /usr/local/lib/retrobrutal/rb-greeter-launch >/dev/null <<'RGLEOF'
#!/bin/sh
LOG=/var/lib/lightdm/rb-greeter.log
[ -w "$LOG" ] || LOG=/tmp/rb-greeter.log
{ echo "--- $(date '+%F %T')"; } >>"$LOG" 2>/dev/null
/usr/bin/python3 -I /usr/local/lib/retrobrutal/rb-greeter 2>>"$LOG" &
PID=$!
trap 'kill "$PID" 2>/dev/null; exit 0' TERM INT HUP
wait "$PID"
rc=$?
if [ "$rc" -ne 0 ] && command -v lightdm-gtk-greeter >/dev/null 2>&1; then
  echo "rb-greeter saiu com $rc: abrindo a tela padrão" >>"$LOG" 2>/dev/null
  exec lightdm-gtk-greeter
fi
exit "$rc"
RGLEOF
printf '[Desktop Entry]\nName=RetroBrutal\nComment=Tela de login Sweet Pea\nExec=/usr/local/lib/retrobrutal/rb-greeter-launch\nType=Application\n' \
  | sudo tee /usr/share/xgreeters/rb-greeter.desktop >/dev/null
sudo chown root:root /usr/local/lib/retrobrutal/rb-greeter /usr/local/lib/retrobrutal/rb-greeter-launch
sudo chmod 755 /usr/local/lib/retrobrutal/rb-greeter /usr/local/lib/retrobrutal/rb-greeter-launch
sudo touch /var/lib/lightdm/rb-greeter.log 2>/dev/null && sudo chown lightdm: /var/lib/lightdm/rb-greeter.log 2>/dev/null
# o relógio separado da v9/v10 não é mais usado
sudo rm -f /usr/local/lib/retrobrutal/rb-greeter-clock /usr/local/lib/retrobrutal/greeter-setup /usr/local/lib/retrobrutal/session-setup
"$BIN/retrobrutal" migrate11 >/dev/null 2>&1 || true
sudo awk '!/^greeter-setup-script=\/usr\/local\/lib\/retrobrutal\/greeter-setup$/ && !/^session-setup-script=\/usr\/local\/lib\/retrobrutal\/session-setup$/' \
  /etc/lightdm/lightdm.conf | sudo tee /etc/lightdm/lightdm.conf.rb >/dev/null && sudo mv /etc/lightdm/lightdm.conf.rb /etc/lightdm/lightdm.conf
if grep -q '^GREETER="gtk"' "$CFG/theme.conf" 2>/dev/null; then
  "$BIN/retrobrutal" greeter gtk
else
  "$BIN/retrobrutal" greeter rb
fi

echo "==> 10d. Data em português na barra (quinta-feira, 17 de dezembro)..."
if ! locale -a 2>/dev/null | grep -qi '^pt_BR\.utf-\?8$'; then
  if [ -f /etc/locale.gen ]; then
    sudo sed -i 's/^#[[:space:]]*\(pt_BR\.UTF-8 UTF-8\)/\1/' /etc/locale.gen
    grep -q '^pt_BR.UTF-8 UTF-8' /etc/locale.gen || echo 'pt_BR.UTF-8 UTF-8' | sudo tee -a /etc/locale.gen >/dev/null
    sudo locale-gen >/dev/null || echo "    Aviso: não consegui gerar o idioma pt_BR (a data fica em inglês)."
  else
    sudo locale-gen pt_BR.UTF-8 >/dev/null 2>&1 || echo "    Aviso: não consegui gerar o idioma pt_BR (a data fica em inglês)."
  fi
fi

echo "==> 10b. Rede (NetworkManager, usado pela aba Sistema > Rede)..."
if command -v nmcli >/dev/null 2>&1; then
  other=""
  for svc in systemd-networkd dhcpcd iwd connman wicd; do
    systemctl is-enabled "$svc" >/dev/null 2>&1 && other="$svc"
  done
  if systemctl is-enabled NetworkManager >/dev/null 2>&1; then
    echo "    NetworkManager já está ativo."
  elif [ -n "$other" ]; then
    echo "    Aviso: '$other' já gerencia a sua rede, então NÃO mexi nela."
    echo "    Para usar a aba Rede da Central: sudo systemctl disable --now $other && sudo systemctl enable --now NetworkManager"
  else
    sudo systemctl enable NetworkManager || echo "    Aviso: não consegui ativar o NetworkManager."
  fi
fi

echo "==> 11. Aplicando o tema inicial..."
"$BIN/retrobrutal" apply

echo
echo "==> Concluído! Rode 'sudo reboot' para entrar no desktop."
echo "    Botão 'Sistema' na barra (ou 'retrobrutal gui') abre a Central de personalização."
echo "    Mouse: Central > aba 'Mouse' (slider)  |  Modo noite: 'retrobrutal night toggle'"
echo "    Rede: Central > Sistema (Wi-Fi, conectar)  |  Ícones: Central > 'Apps & ícones'"
echo "    Se algo ficar estranho: 'retrobrutal doctor' e 'retrobrutal restart'."
