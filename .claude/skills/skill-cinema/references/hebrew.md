# Hebrew and mixed-direction lines

Local addition, not part of upstream Cinetic.

`lettering.shape()` takes one direction per call. Pure Hebrew is correct. A Hebrew line that also holds digits or Latin text renders **silently reversed** (`2026` becomes `6202`, `Claude` becomes `edualC`). `caption()` and every tool that shapes text through `lettering` share this limit.

Shape each run on its own and place the runs from right to left:

```python
def hebrew_line(font, runs, size, right, y):
    """Runs in reading order. Keep the spaces between runs inside the Hebrew runs."""
    placed = []
    for text in runs:
        line = lt.shape(font, text)
        right -= line.width(size)
        placed.append(line.place(size, right, y))
    return placed

hebrew_line(font, ["סרטון ", "2026", " עם ", "Claude Code"], 64, 1000, 200)
```

- Keep numbers such as `50%`, `1,250` or `12:30` in one left-to-right run. Put sentence punctuation in a Hebrew run.
- In a browser Canvas, set `ctx.direction = "rtl"` and draw the whole line. The browser orders mixed text itself.
- Use a sans font that contains Hebrew, such as Heebo, Assistant or Rubik.
- Reverse the reading direction of the composition as well: entrances, word reveals and masks start at the right.
- Before the full render, export a still of every mixed line and read it.
