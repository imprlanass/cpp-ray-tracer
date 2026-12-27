# Ray Tracing in One Weekend — Log

First ***/src*** compilation done with `g++ -std=c++20 -Wall -Wextra -O2 main.cpp -o main`
**Notice:** -O2 is not -02 (Capital O not zero-0)
Then rendered `image.ppm` with `feh`

![[Untitled.png]]


---
***Trial and Error:***
*(the reversed image code.)*
**Off-by-one PPM failure:** `j = image_height` outputs `height + 1` rows; header/body mismatch breaks `feh`.
**Fix:** `for (int j = image_height - 1; j >= 0; j--)` (exact `256` rows, `255` down to `0`).

**Adding a progress bar** 
```
std::clog << "\rScanlines remaining: " << (image_height - j) << ' ' << std::flush;
```

`\r` : overwrites whatever was previously on that same line.

Vec3 is both geometry and colors.

**Thu 24 Dec,** 

---


```
inline vec3 operator+(const vec3& u, const vec3& v) {
    return vec3(u.e[0] + v.e[0], u.e[1] + v.e[1], u.e[2] + v.e[2]);
}
```
The weird `operator` stuff is just teaching C++ what `+`, `-`, `*` mean for your own type. It doesn't know how to add two vectors until you tell it.

It says "when I write `a + b`, add x to x, y to y, z to z". Subtract and multiply are the same pattern.

As for the other symbols:

- `const vec3& v` means "let me look at the original without copying it, and I promise not to change it".
- `double x() const` is a function that reads x without modifying the vector.
- `vec3() : e{0,0,0} {}` makes a new vector filled with zeros.
- `length()` is the Pythagorean theorem with three numbers.
- `unit_vector` shrinks or stretches an arrow to length 1, keeping its direction.