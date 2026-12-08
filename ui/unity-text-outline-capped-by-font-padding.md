# Unity text outlines stop growing past a few pixels and fade to grey

## Context
You give UI text (UI Toolkit `-unity-text-outline-width`, or TextMeshPro's outline) a thick outline: a sticker-style
white ring around a number, or a double outline (black, then white) on a card stat.

## The insight
Unity draws text from a signed distance field (SDF): each letter is stored as "how far is this pixel from the edge".
That field only reaches a short way past the letters (the font asset's **padding**, set when the font is imported:
about 2–3 screen pixels for ~26 px text with the default font). An outline can't go past it:
- above a certain width, **raising the number changes nothing** (5, 6 and 7 px looked the same);
- at the limit the outline turns **semi-transparent**, so a white ring over a dark background **looks grey**.
Thin outlines (1–3 px) are fine; only thick ones hit the cap. Only one outline per text element is possible anyway.

## Fix / pattern
For a thick or second outline that works with any font, stack copies:
- Draw 8 copies of the text behind it, in the ring colour, each shifted 1–2 px (up, down, left, right, diagonals).
- Give each copy a small outline of the same colour (1–3 px, well under the cap) to fill the gaps.
- Keep the copies' text in sync with the real label (one `SetText` that writes all of them), and make them ignore clicks.
- Put the shifts in the stylesheet (`translate: 1px 0;` per copy class) so the ring's thickness is tunable there.

Alternative: make your own font asset with more padding (Font Asset Creator / font asset Generation Settings), then a
plain thick outline works. Worth it when you're choosing the game's font anyway.

## Common mistake
Raising the outline width again and again, or blaming the colour, when the font's distance field is the limit.
Test thick outlines at the size players see, over the real background.
