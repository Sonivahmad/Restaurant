# Gourmet Grub Hub — Responsive update

This project was updated to be responsive across modern devices while keeping all GSAP animations intact.

## Summary of changes
- Made the site mobile-first and added responsive CSS for layout, spacing, fonts and cards.
- Implemented a mobile hamburger menu (accessible) while preserving the original nav style on larger screens.
- Added `loading="lazy"` and descriptive `alt` for images to improve performance and accessibility.
- Replaced a few Tailwind-like class usages with lightweight utility styles (text-2xl, text-3xl, etc.).
- Preserved and validated all GSAP animations and plugins (SplitText, ScrollTrigger, ScrollToPlugin, Observer).
 - Preserved and validated all GSAP animations and plugins (SplitText, ScrollTrigger, ScrollToPlugin, Observer).
 - Fixed a ScrollTrigger replay issue so split-title and card reveal animations replay correctly when scrolling back up (toggleActions updated).

Files updated:
- `index.html` — (CSS, structure, small JS improvements for menu)
 - `index.html` — (CSS, structure, small JS improvements, cart persistence)
 - `menu.html` — new filterable products page, add-to-cart + WhatsApp send

Additional updates:
- Added WhatsApp floating button and a send-order flow so customers can send cart contents directly to WhatsApp (see `businessNumber` variable in the script).

How WhatsApp integration works
- The site now collects cart items with quantities client-side and displays a small cart count on the header and the WhatsApp button.
- Clicking the WhatsApp floating button opens WhatsApp (web or mobile) with a pre-filled message of the current cart contents.
- To send to a specific business number automatically, edit the `businessNumber` variable in `index.html` (script near the bottom) and put your number in international format, e.g. `15551234567` (no + or dashes). If left blank, the app uses the generic wa.me chat URL and opens the chat composer.

## How to test locally
1. Open `index.html` in your browser (double-click or "Open File").
2. Or run a simple local server (recommended) and view in a browser:

PowerShell (Windows):
```
# Serve current directory on port 8000
python -m http.server 8000; # then open http://localhost:8000
```

VS Code Live Server: Install "Live Server" extension and press "Go Live".

3. Use browser DevTools (F12) to test multiple device widths and orientations.
4. Check the following interactions:
   - Hero title and split animations scroll in (SplitText-based). 
   - Card reveals animate when scrolled into view and replay when you scroll back up.
   - The floating hero image has a gentle loop animation.
   - Mobile menu opens/closes and links smoothly scroll to sections.
    - Mobile menu opens/closes and links smoothly scroll to sections.
    - WhatsApp floating button opens WhatsApp with a pre-filled message of the order (if items are in the cart); cart items are now stored with quantities.
   - Add-to-cart updates the cart counter with GSAP feedback.

## Notes / follow-ups
- If you want richer mobile menu visuals (overlay, full-screen nav) I can expand it further.
- Consider optimizing remote images or adding srcset for multiple device pixel densities.

If you'd like, I can now iterate on additional accessibility improvements, add tests/screenshots, or implement srcset for each image for better network performance. — ready for the next step!