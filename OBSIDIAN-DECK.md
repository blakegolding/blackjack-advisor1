# Obsidian & Gold card artwork

The shared card renderer in `index.html` uses `obsidian-deck.webp`, a 3328 × 1920 pixel WebP atlas containing all 52 standard card faces, two jokers and a matching back. Each card is 256 × 384 pixels. The 13 columns are A, 2–10, J, Q, K; rows 1–4 are spades, hearts, diamonds and clubs. Row 5 starts with two jokers and the back. Jokers are excluded from blackjack play.

Both advisor and practice mode use this renderer. As before, the app tracks blackjack values rather than individual suits and ten-value court ranks; these remain illustrative. Original plain faces remain the fallback if the artwork cannot load. The service worker precaches the atlas for offline use. The artwork is optimised for small screens, and the game logic and odds engine are unchanged.
