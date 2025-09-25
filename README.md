# CS 501 Individual Assignment 3 Question 2

## Explanation
- Demonstrates a gray circular profile picture with an overlaid **notification badge** using a `Box`.
- The badge is positioned at the **bottom-end** of the picture via `Modifier.align(Alignment.BottomEnd)`.
- A toggle button shows or hides the badge.

## How to Use
1. Run the app on an emulator/device (or use the `@Preview`).
2. See the gray circular profile picture with the text **“CS 501”** in the center.
3. A red badge with the number **3** appears in the bottom-right corner.
4. Tap the button to **show/hide** the badge.

## Implementation (brief)
- Profile picture: gray circular `Box` (`CircleShape`, `.background(Color(0xFF636363))`) with centered text.
- Badge: small circular `Box` aligned with `.align(Alignment.BottomEnd)`, red background, white border, and number “3”.
- State: `var showBadge by remember { mutableStateOf(true) }` toggled by a `Button`.
