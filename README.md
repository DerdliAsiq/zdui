# zdl_gui

ZDL için tkinter tabanlı pencere ve çizim paketi (`.zdlib`).

## Gereksinimler

- ZDL >= 0.6.0 (`import gui` köprüsü)
- Python `tkinter` + görüntü (display): CPython ve PyInstaller tek dosya paketinde çalışır;
  PyPy tabanlı `zdl-fast` paketinde `_tkinter` olmadığı için kullanılamaz.

## Kurulum

```bash
zdl add github:<kullanici>/zdl-gui@0.1.0
```

Veya `zdl.toml` içine ekleyip `zdl install`:

```toml
[dependencies]
zdl_gui = "0.1.0"

[sources]
zdl_gui = "github:<kullanici>/zdl-gui"
```

## Kullanım

```zdl
import zdl_gui

var say = 0
fn tikla():
    say += 1
    pencere.title("Tıklama: {say}")

let pencere = zdl_gui.app("İlk Pencere", 400, 300)
let tuval = pencere.canvas()
zdl_gui.draw_grid(tuval, 400, 300, step=50)
tuval.rectangle(40, 40, 140, 120, fill="skyblue", outline="navy")
tuval.text(60, 160, "Merhaba ZDL!")
pencere.label("Butona bas")
pencere.button("Bas", on_click=tikla)
pencere.run()
```

## İçindekiler

| Ad | Açıklama |
|---|---|
| `VERSION` | Paket sürümü (`"0.1.0"`) |
| `app` | `app(title, width, height)` → yeni `Window` |
| `Window` | `title`, `size`, `canvas`, `label`, `button`, `entry`, `after`, `update`, `run`, `close` |
| `Canvas` | `line`, `rectangle`, `oval`, `text`, `clear` |
| `Button` | `text`, `set_text`, `invoke`, `config`, `destroy` |
| `Label` | `text`, `set_text`, `config`, `destroy` |
| `Entry` | `value`, `set_value`, `config`, `destroy` |
| `draw_grid` | `draw_grid(canvas, width, height, step, color)` → ızgara çizer |
| `run_window` | `run_window(title, width, height, setup)` → kurar ve olay döngüsünü başlatır |

## Paketleme

```bash
zdl pack .
# zdl_gui-0.1.0.zdlib + sha256
```
