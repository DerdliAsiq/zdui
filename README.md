# zdui

ZDL için tkinter tabanlı pencere ve çizim paketi (`.zdlib`).

## Gereksinimler

- ZDL >= 0.6.0 (`import gui` köprüsü)
- Python `tkinter` + görüntü (display): CPython ve PyInstaller tek dosya paketinde çalışır;
  PyPy tabanlı `zdl-fast` paketinde `_tkinter` olmadığı için kullanılamaz.

## Kurulum

```bash
zdl add github:<kullanici>/zdl-ui@0.1.0
```

Veya `zdl.toml` içine ekleyip `zdl install`:

```toml
[dependencies]
zdui = "0.1.0"

[sources]
zdui = "github:<kullanici>/zdl-ui"
```

## Kullanım

```zdl
import zdui

var say = 0
fn tikla():
    say += 1
    pencere.title("Tıklama: {say}")

let pencere = zdui.app("İlk Pencere", 400, 300)
let tuval = pencere.canvas()
zdui.draw_grid(tuval, 400, 300, step=50)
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
| `Canvas` | `line`, `rectangle`, `oval`, `text`, `clear`, `config`, `pack`, `grid`, `destroy` |
| `Button` | `text`, `set_text`, `invoke`, `config`, `pack`, `grid`, `destroy` |
| `Label` | `text`, `set_text`, `config`, `pack`, `grid`, `destroy` |
| `Entry` | `value`, `set_value`, `config`, `pack`, `grid`, `destroy` |
| `draw_grid` | `draw_grid(canvas, width, height, step, color)` → ızgara çizer |
| `run_window` | `run_window(title, width, height, setup)` → kurar ve olay döngüsünü başlatır |

## Örnekler

- `examples/hello.zd` — temel pencere, tuval ve buton
- `examples/calculator.zd` — **hesap makinesi**: güvenli ifade değerlendirici (`eval` kullanmaz), ızgara yerleşimli tuşlar, `C`/`⌫`/parantezler; `ZDL_GUI_TEST=1` ile tuşları otomatik deneyip kapanır

## Paketleme

```bash
zdl pack .
# zdui-0.1.0.zdlib + zdui-0.1.0.zdlib.sha256
```

## İndirme doğrulaması

Her `.zdlib` arşivinin içinde `SHA256SUMS` (dosyaların özetleri) ve yanında
`zdui-0.1.0.zdlib.sha256` (arşivin özeti) bulunur:

```bash
sha256sum -c zdui-0.1.0.zdlib.sha256
```

`zdl add` / `zdl install` kurulumda iç `SHA256SUMS`'u, GitHub release'inde
`.zdlib.sha256` asset'i varsa arşiv özetini otomatik doğrular; uyuşmazsa reddeder.
