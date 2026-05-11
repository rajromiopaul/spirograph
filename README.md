# 🐢 Turtle Spirograph

A Python script that draws a colorful spirograph pattern using the built-in `turtle` graphics library.

## Preview

The script draws overlapping circles rotated at a fixed angle to each other, creating a spirograph geometric design in soft blue and purple tones.

## Requirements

- Python 3.x
- No external libraries needed — `turtle` and `random` are part of the Python standard library.

## How to Run

```bash
python spirograph.py
```

A window will open and the turtle will begin drawing the spirograph immediately.

## How It Works

```python
draw_spirograph(size_of_gap)
```

The `draw_spirograph` function accepts one argument:

| Parameter      | Type  | Description                                                                 |
|----------------|-------|-----------------------------------------------------------------------------|
| `size_of_gap`  | `int` | The angle (in degrees) between each circle. Smaller = more circles drawn.  |

**Example:** `draw_spirograph(5)` draws `360 / 5 = 72` circles, each rotated 5° from the last.

Each circle is drawn in a randomly chosen color from the palette, and the turtle's heading is incremented by `size_of_gap` degrees after each circle, creating the spirograph effect.

## Color Palette

| Color Name        | Preview         |
|-------------------|-----------------|
| LightSteelBlue    | Light blue-grey |
| CornflowerBlue    | Medium blue     |
| Thistle           | Pale purple     |
| MediumPurple      | Rich purple     |
| MediumSlateBlue   | Blue-purple     |

## Customization

- **Change the gap size:** Pass a different value to `draw_spirograph()`. Try `10` for a sparse pattern or `2` for a very dense one.
- **Change the circle size:** Modify the `tim.circle(100)` radius value.
- **Change colors:** Edit the `colors` list with any valid [turtle color names](https://cs111.wellesley.edu/labs/lab01/colors) or RGB tuples (since `colormode(255)` is enabled).
- **Change speed:** Adjust `tim.speed()` — valid values are `'slowest'`, `'slow'`, `'normal'`, `'fast'`, `'fastest'`.
