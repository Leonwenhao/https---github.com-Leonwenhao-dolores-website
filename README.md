# Dolores Research Website

A minimal, cinematic landing page for Dolores Research featuring an elegant animated text display with a campfire-inspired aesthetic.

## Setup

1. Replace `your_image_file.jpg` in `index.html` with your actual background image
   - The image should be placed in the same directory as `index.html`
   - Update both occurrences in the HTML (line ~45 and line ~167)
   - Recommended: A campfire or warm, atmospheric image that fits the theme

2. Open `index.html` in a web browser to view the site

## Design Features

- Deep forest green background (#0E1612)
- Campfire gold text (#FCD0A1)
- Cinematic "cinema mode" background with blur effect
- Animated text that fades in sequentially
- Responsive design that works on mobile and desktop
- Film grain texture overlay
- Custom typography using Instrument Serif and Inter fonts

## Customization

To modify the text content, edit the `.line` elements in the `poem-wrapper` section:

```html
<span class="line">The hard work is over.</span>
<span class="line">The heavy lifting is done.</span>
<span class="line">All that remains is the art of being human.</span>
<span class="line">Come warm your hands by the new fire.</span>
```

To adjust animation timing, modify the `animation-delay` values in the CSS for each `.line:nth-child(n)` selector.
