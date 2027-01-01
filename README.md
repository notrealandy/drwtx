# drwtx

- 3D support will be added soon as well as linux and windows support

GPU-accelerated 2D drawing library for Tox, backed by **Metal** on macOS (`CAMetalLayer` + runtime-compiled SDF shaders, zero external `.metallib` build step).

Pairs directly with `wintx`.

---

## Quick Start

```tox
import std:time
import @toxlibs::wintx
import @toxlibs::drwtx

pub fun main()
  let win Window = wintx:new()
    :title("drwtx app")
    :width(900.0)
    :height(600.0)
    :centered()
    :blur(BLUR_SIDEBAR)
    :titlebar(TITLEBAR_SEAMLESS)
    :dark_mode(true)
    :create()

  let r Renderer = drwtx:new(win:native_view(), win.width, win.height, win:backing_scale())
  r:set_font("HelveticaNeue-Bold")
  win:show()

  let ev Event = Event(EVENT_NONE, KEY_UNKNOWN, 0, MOUSE_NONE, 0.0, 0.0, 0.0, 0.0)

  while win:is_open() do
    let frame_t0 int64 = time:now_ms()

    while win:next_event(mut ev) do
      if ev.kind == EVENT_KEY_DOWN &&
         ev.key == KEY_ESCAPE then
        win:close()
      else if ev.kind == EVENT_RESIZE then
        r:resize(win.width, win.height, win:backing_scale())
      end
    end

    if !win:is_open() then
      break
    end

    if r:begin(0.06, 0.07, 0.10, 0.72) then
      let card Rect = Rect(60.0, 60.0, 280.0, 140.0)
      r:shadow_box(Rect(60.0, 66.0, 280.0, 140.0), 18.0, 16.0, drwtx:color_rgba(0, 0, 0, 0.45))
      r:panel(card, 18.0, drwtx:hex("#1F2633"), 1.5, drwtx:hexa("#6699FF", 0.55))
      r:text_centered("Hello drwtx!", 200.0, 130.0, 22.0, drwtx:color_white())
      r:end_frame()
    end

    /* Cap to ~60 Hz so the loop doesn't burn 30–50W spinning uncapped */
    let elapsed int64 = time:now_ms() - frame_t0
    if elapsed < 16 then
      time:sleep_ms(16 - elapsed)
    end
  end

  drwtx:destroy(move r)
  wintx:destroy(move win)
end
```

---

## Types & Colors

```tox
Color(r, g, b, a)
Vec2(x, y)
Rect(x, y, w, h)

drwtx:color_rgb(59, 130, 246)          /* CSS style: 0..255 */
drwtx:color_rgba(59, 130, 246, 0.85)   /* CSS style: 0..255, alpha 0.0..1.0 */
drwtx:color_rgbf(0.23, 0.51, 0.96, 1.0)
drwtx:hex("#3B82F6")
drwtx:hexa("#3B82F6", 0.85)
drwtx:color_white()
drwtx:color_black()
drwtx:color_transparent()
```

---

## Drawing API (`Color` / `Rect` Ergonomic Helpers)

```tox
/* Rects, panels, shadows & gradients */
r:fill_rect(box, col)
r:fill_round_rect(box, radius, col)
r:panel(box, radius, fill, border_w, border)
r:grad_box(box, radius, c1, c2, dir_x, dir_y)
r:shadow_box(box, radius, blur, col)

/* Circles, ellipses, arcs, pie slices, polygons, stars, triangles */
r:fill_circle(cx, cy, radius, col)
r:stroke_circle(cx, cy, radius, fill, border_w, border)
r:fill_ellipse(cx, cy, rx, ry, col)
r:stroke_ellipse(cx, cy, rx, ry, fill, border_w, border)
r:draw_arc(cx, cy, radius, thickness, start_rad, end_rad, col)
r:draw_pie(cx, cy, radius, start_rad, end_rad, col)
r:draw_triangle(x0, y0, x1, y1, x2, y2, col)
r:draw_polygon(cx, cy, radius, sides, rot_rad, col)
r:draw_star(cx, cy, outer_r, inner_r, points, rot_rad, col)

/* Lines, curves & dashed borders */
r:draw_line(x1, y1, x2, y2, thickness, col)
r:draw_dashed_line(x1, y1, x2, y2, thickness, dash_len, gap_len, col)
r:draw_dashed_rect(box, thickness, dash_len, gap_len, col)
r:draw_bezier(x0, y0, x1, y1, x2, y2, thickness, col)
r:draw_cubic_bezier(x0, y0, x1, y1, x2, y2, x3, y3, thickness, col)
```

*(Low-level float-argument variants such as `rect`, `rounded_rect_bordered`, `circle`, `line`, `gradient_rect`, and `radial_gradient_circle` remain available too.)*

---

## Text & Custom Fonts (CoreText, Cached & DPI-Aware)

```tox
drwtx:load_font("assets/fonts/Inter-Regular.ttf")  /* .ttf, .otf, .ttc */
r:set_font("Inter-Regular")

r:text("Left aligned", 40.0, 40.0, 16.0, drwtx:color_white())
r:text_centered("Exact center!", 200.0, 130.0, 16.0, drwtx:color_white())
r:draw_text_wrapped("Multi-line wrapped paragraph...", 40.0, 80.0, 320.0, 4.0, 14.0, "Inter-Regular", 1.0, 1.0, 1.0, 0.95)

let w float = 0.0
let h float = 0.0
r:text_size("Measure me", 16.0, mut w, mut h)  /* cached */
```

- Uses real CoreText `CTFontGetAscent` + `CTFontGetDescent` metrics so `text_centered` aligns cleanly with zero manual baseline nudges.
- Internal text and wrap caches invalidate automatically when display backing scale changes.

---

## Images, SVG, UV Sub-Rects & 9-Slice

Supports **PNG, JPG/JPEG, WebP, ICNS, GIF, TIFF, BMP, HEIC, and SVG** (resolves both cwd and `.app` `Contents/Resources/`):

```tox
let img Texture = r:load_image("assets/icon.png")
let svg Texture = r:load_svg("assets/logo.svg", 256)

r:draw_texture(&img, 40.0, 40.0, 96.0, 96.0, 16.0, 1.0, 1.0, 1.0, 1.0)
r:draw_texture_region(&img, 160.0, 40.0, 96.0, 96.0, 12.0, 0.0, 0.0, 0.5, 0.5, 1.0, 1.0, 1.0, 1.0)
r:draw_nine_slice(&img, 280.0, 40.0, 180.0, 96.0, 24.0, 1.0, 1.0, 1.0, 1.0)

drwtx:destroy_texture(move svg)
drwtx:destroy_texture(move img)
```

---

## Clipping, GPU Transforms & Offscreen Targets

```tox
/* Clipping (auto-intersecting stack) */
r:push_clip(0.0, 100.0, 400.0, 300.0)
r:push_rounded_clip(20.0, 120.0, 200.0, 160.0, 20.0)
r:pop_clip()

/* GPU 2D transforms (applied in vertex shader to every primitive, image & text) */
r:push_transform(200.0, 200.0, -0.25, 1.0)
r:fill_round_rect(Rect(-50.0, -25.0, 100.0, 50.0), 10.0, drwtx:hex("#F43F5E"))
r:pop_transform()

/* Offscreen render target */
let rt Texture = r:create_target(240, 120)
if r:begin_target(&rt, 0.1, 0.12, 0.18, 0.95) then
  r:fill_round_rect(Rect(10.0, 10.0, 220.0, 100.0), 14.0, drwtx:hex("#3B82F6"))
  r:end_target(win.width, win.height)
end
```

---

## Layout

```text
drwtx/
├── LICENSE
├── README.md
├── tox.toml
└── src/
    ├── mod.tox          # Public drwtx API (Color, Rect, Vec2, Renderer, Texture, caches)
    └── macos/
        └── metal.tox    # Metal + CoreText + AppKit/ImageIO backend
```
