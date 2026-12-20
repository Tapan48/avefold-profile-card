# Tapan Garasangi · Developer profile

[View the live portfolio](https://tapan48.github.io/avefold-profile-card/) · [Read the complete source](https://github.com/Tapan48/avefold-profile-card/blob/main/index.html)

I built this responsive profile card for the AveFold Software Engineer assignment. It brings my Python, Django and React work, education and career timeline together in one self-contained HTML file.

## Run locally

Open `index.html` in a browser. The page, portrait, theme switch and timeline work offline. Visiting external profiles and repositories requires an internet connection.

For consistent browser storage across reloads, serve the page from this directory and visit [localhost:8000](http://localhost:8000).

```sh
python3 -m http.server 8000
```

## Explore the card

- Toggle the theme to change the palette, portrait frame and caption. The page follows the system setting until you make a choice. It saves that choice in localStorage when available and synchronizes it across tabs.
- Choose **Explore My Journey** to see my degree at IIIT Dharwad, work at DiligenceAI and PointCross Life Sciences, and links to [RAG Document Q&A](https://github.com/Tapan48/rag-document-qa) and [AI Resume Parser & Job Matcher](https://github.com/Tapan48/AI-resume-parser).
- Use Tab to move between controls and Enter or Space to activate buttons. Press Escape inside the timeline to close it and return focus to the button.

## Implementation

All markup, styles and JavaScript live in `index.html`. A 512 × 512 WebP portrait is embedded directly in the page, keeping the complete file under 75 KB and readable on GitHub. The Python and Django badges use inline SVGs from [Simple Icons](https://simpleicons.org/). The career details come from [my full portfolio](https://portfolio-website-qsyq.vercel.app/).

CSS custom properties define both palettes. Flexbox and Grid adapt the layout at 760px and 480px. The timeline animates between zero and its natural height so resizing or reversing an animation does not require measuring content in JavaScript.

The theme script reads the saved preference before first paint. If storage is blocked, the theme still works for the current visit. The disclosure keeps `aria-expanded`, `aria-hidden` and `inert` synchronized so collapsed project links leave the tab order. With JavaScript disabled, the full timeline stays visible. Reduced motion disables transitions.

## Verification

During development, I tested the page in Chromium with Playwright and axe.

- Checked both themes and both timeline states at widths of 320, 375, 768, 1024 and 1440 pixels. Automated accessibility checks reported no violations in these combinations.
- Verified theme persistence, cross-tab updates, blocked storage, offline use, keyboard navigation, rapid toggles, reduced motion and the fallback without JavaScript.
- Checked the five external link destinations and new-tab behavior. Confirmed both project repositories on GitHub.
- Inspected screenshots at desktop and mobile sizes and at 200% CSS scaling. Fixed extra space below the collapsed timeline and text wrapping at high zoom. Checked the circular portrait and theme captions at seven widths, including both sides of the 480px breakpoint.

Testing used emulated viewports in desktop Chromium. Safari, Firefox, physical devices and screen readers remain untested.
