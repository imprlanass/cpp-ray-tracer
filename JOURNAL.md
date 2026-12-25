# Ray Tracing in One Weekend — Log

First ==🔴/src== compilation done with `g++ -std=c++20 -Wall -Wextra -O2 main.cpp -o main`
**Notice:** -O2 is not -02 (Capital O not zero-0)
Then rendered `image.ppm` with `feh`

![[Untitled.png]]


---
==🟡***Trial and Error:***==
*(the reversed image code.)*
**Off-by-one PPM failure:** `j = image_height` outputs `height + 1` rows; header/body mismatch breaks `feh`.
**Fix:** `for (int j = image_height - 1; j >= 0; j--)` (exact `256` rows, `255` down to `0`).

**Adding a progress bar** 
```
std::clog << "\rScanlines remaining: " << (image_height - j) << ' ' << std::flush;
```

`\r` : overwrites whatever was previously on that same line.

Vec3 is both geometry and colors.

> Thu 24 Dec, 
---
