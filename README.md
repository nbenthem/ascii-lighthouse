# ascii-lighthouse

A single-file, dependency-free HTML page (`scene.html`) that renders an animated night scene of a lighthouse on a cliff over the sea, drawn entirely with ASCII characters.

**How it works:** a full-screen `<canvas>` is divided into a grid of character cells. For each cell, JavaScript computes a color and brightness procedurally (noise/fBm for the moon, clouds, rock and waves; math shapes for the tower, lantern and keeper's house). The brightness picks a glyph from a density ramp (`" .\`':,-~;=+*ixoe%#&@"`), and a rotating double light beam is blended on top. Static elements are precomputed on resize, while the sea, beam and stars are redrawn every frame.

**Usage:** open `scene.html` in a browser. Use **Pause** to freeze the animation and **Reset** to restart it.
