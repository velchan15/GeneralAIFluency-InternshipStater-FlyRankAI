# Open It on Your Phone — Mobile Audit & Fix Log

**Name:** Evelyn Anastasia  
**Track:** General AI Fluency — Week 6  
**Live URL:** https://anstevelynnn.web.app/  
**Test Date:** 2026-11-27  
**Devices & Widths Tested:**
- Real phone: Android smartphone — Chrome (incognito / logged-out)
- Tablet width: 768px (DevTools check)
- Desktop width: 1440px (Chrome)

---

## 1. Before & After (Real Phone Screenshots)

| Before | After |
| :---: | :---: |
| ![Before - Mobile Hero](screenshots/before-hero.jpg) | ![After - Mobile Hero](screenshots/after-hero.jpg) |
| ![Before - Mobile Organization & Navbar](screenshots/before-org.jpg) | ![After - Mobile Organization & Navbar](screenshots/after-org.jpg) |

*(Note: Upload your before/after phone screenshots into a `screenshots/` folder in this repo and match the filenames above.)*

---

## 2. Fix Log (What Was Broken & What I Changed)

| # | Section / Area | What Was Broken (Before) | What I Changed (After) | Verified On |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Floating Navbar (`#main-nav`) | On a real phone, the rightmost visible tab (`Organization`) was cut off as `"Orga"` even when active, with no visual cue that the bar scrolls horizontally. | Added horizontal scroll-snap, subtle edge-fade `mask-image` as a scroll cue, larger mobile tap padding, and a `MutationObserver` script to auto-center the active tab (`scrollIntoView`). | Real phone, Desktop |
| 2 | Section Headings (`.section-title`) | In "Organization & Community", the trailing `🌸` emoji wrapped onto its own line on narrow mobile widths. | Applied `text-wrap: balance` and tuned mobile heading size (`1.48rem`) and line-height (`1.3`) so headings wrap cleanly. | Real phone, Tablet |
| 3 | Tap Targets (Hero, Carousel & Action Buttons) | Social chips (`Email`, `LinkedIn`, `GitHub`, `Instagram`), carousel arrows (`34x34px`), and `.btn-sm-*` buttons were too small/tight for thumb tapping on a phone. | Stacked hero CTA buttons full-width (`min-height: 46px`), enlarged social chips (`min-height: 40px`, wider gap), enlarged small action buttons (`min-height: 42px`), and increased carousel arrows to `44x44px`. | Real phone |
| 4 | Readability, Contrast & Skill Rows | Muted subtitles/metadata (`#94a3b8`) and `"↗ Tap to view certificate"` hints (`0.72rem`) were dim/small on dark cards; long skill labels sat right against their percentages. | Brightened `--text-muted` to `#aebbd0`, enlarged and brightened `.tap-hint` (`0.8rem`, bold `#ff85b3`), bumped mobile body text to `0.95rem`, and added `gap: 0.75rem` + `flex-shrink: 0` on skill percentages. | Real phone, Desktop |
| 5 | Broken Certificate Link (`#certs`) | The *Cloud Security Fundamentals — Palo Alto Networks* card called `openLightbox('assets/certificate/', ...)` pointing to an empty folder path instead of a file. | Removed the broken `onclick` handler and converted it to a non-broken static credential card (`cert-static`) until the exact certificate file is added. | Real phone, Desktop |
| 6 | Contact Form & Lightbox Modal | Form inputs used `0.9rem` (<16px), which triggers unwanted auto-zoom on mobile browsers, and `<label>` tags lacked `for` attributes. Lightbox close button was tight on small screens. | Set `.form-input` and `.form-textarea` to `1rem`, linked all `<label for="...">` attributes, added `aria-label` to icon buttons, and added `4.5rem` top clearance + `44px` close button height to `.lightbox` on mobile. | Real phone, Desktop |
| 7 | Mobile Page Load Performance | 9 gallery carousel photos and project thumbnails loaded eagerly, and embedded project videos lacked `preload="none"`. | Added `loading="lazy"` to below-the-fold images and `preload="none"` to project `<video>` elements to reduce initial mobile payload. | Real phone, Desktop |

---

## 3. Link & Asset Audit

Tested in an incognito / logged-out window:

- [x] **LinkedIn:** Working — `https://www.linkedin.com/in/anstevelynnn/`
- [x] **GitHub:** Working — `https://www.github.com/velchan15/`
- [x] **CV (Download & Preview):** Working — `assets/CV Evelyn Anastasia.pdf`
- [x] **Email & Socials:** Working — `mailto:anastasia20@upi.edu`, Instagram
- [x] **Certificates & Project Assets:** Fixed broken directory link on *Cloud Security Fundamentals*; remaining certificate/project files verified
- [x] **Images & Videos:** Crisp rendering, lazy-loaded below the fold, no horizontal overflow

---

## 4. Layout & Width Check

- **Mobile (real phone):** No horizontal page overflow, navbar auto-centers the active tab, all buttons and chips are thumb-friendly, and text is comfortable to read without zooming.
- **Tablet (~768px):** 2-column grids for skills and certificates stack cleanly without clipped labels.
- **Desktop (1440px):** Full multi-column layout, floating navbar, and glassmorphic cards remain balanced.

---

## 5. Short Reflection

Opening my own portfolio on a real phone immediately exposed small friction points I completely missed on a laptop — especially the clipped `"Orga"` tab in the navbar, the wrapping emoji on the Organization heading, and a broken certificate card path that only showed up once I actually tapped through everything. Fixing tap targets, contrast, and lazy loading took much less time than redesigning from scratch, and it made the site feel noticeably cleaner and more reliable on mobile.
