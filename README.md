# Elajah | Food & Travel ⚡️

Official website for Elajah - Food & Travel Creator.
Modern, cinematic, warm, and community-driven.

## Project Structure

- **index.html**: Homepage with hero section, latest reels (YouTube embeds), and email signup.
- **about.html**: Bio page ("Meet Elajah").
- **services.html**: FAQ and Offerings (Sponsorships, UGC, etc.).
- **book-me.html**: Booking page with embedded Google Form and contact info.
- **portfolio.html**: Masonry/Bento grid layout showcasing videos and photography.
- **shop.html**: Shop page featuring "Color Me Chicago" with Amazon/Etsy links.
- **blog.html**: Blog section with placeholder articles.
- **legal.html**: Privacy Policy and Terms of Service.
- **script.js**: Handles mobile menu toggling, navbar scroll effects, and AOS (animation) initialization.

## Assets
- **Images**: `logo.JPG`, `elajah.JPG`
- **Videos**: `vid1.MP4`, `vid2.MP4`, `vid3.MP4` (Used in Portfolio)

## External Libraries
- **Tailwind CSS** (via CDN): Styling framework.
- **AOS (Animate On Scroll)** (via CDN): Scroll animations.
- **Google Fonts**: Inter & Playfair Display.

## How to Run Locally

You can simply open any `.html` file in your browser, or run a local server:

### Using Python (if installed)
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### Using Node.js (if installed)
```bash
npx http-server
```
