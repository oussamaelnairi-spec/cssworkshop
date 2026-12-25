# AI review of my CSS

**Suggestion:** Use fluid heading sizes with `clamp()` instead of fixed pixel sizes repeated in several media queries.

**What I changed:** My headings used fixed sizes (56px, 44px and 38px for the main title) that I had to set again at each breakpoint, so the text jumped suddenly when the screen was resized. The AI suggested `clamp()`, so I created two variables, `--size-h1` and `--size-h2`, which set a minimum, a flexible and a maximum size. The headings now scale smoothly with the screen width, and I could delete three repeated rules from my media queries.
