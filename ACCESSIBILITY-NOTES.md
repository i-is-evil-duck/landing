# Accessibility notes (from Lighthouse, Jan 2026)

Lighthouse scored accessibility **95** on the home page (desktop and mobile). The only failing audit was **color contrast** in the light theme. Dark mode passed. These were left as-is for now.

## What failed

All failures are foreground/background contrast in the light theme:

- `--pink-deep: #f078b0` on `--bg: #fff6fb` = **2.47:1**
  - `.hero__title .accent` ("femboys", 64px bold): needs 3:1 for large text, currently fails.
  - `.footer-col h4` ("Explore", "Resources", "Legal"): **2.55:1**, needs 4.5:1 for normal text.
- `--text-soft: #9b8593` on `--bg: #fff6fb` = **3.21:1**, and about **3.31:1** over the footer background. Needs 4.5:1 for normal text.
  - `.hero__tagline` ("Abuncha cool tools! alo we hav games :3")
  - `.hero__scroll` ("scroll down :D")
  - `.section-subtitle` ("Links to abuncha cool stuff :P")
  - Footer brand text ("MEOW :)")
  - Footer links: Home, Quick Links, Tools, Games, All Links, Support, Contact, Privacy & Cookies
  - `.footer-bottom` ("nya", copyright text)

## Suggested fixes for later

1. Darken the light-theme tokens in `css/style.css` `:root`:
   - `--pink-deep: #b83778` gives about **5.1:1** on `#fff6fb` and passes the footer heading/link checks too.
   - `--text-soft: #786270` gives about **5.25:1** on `#fff6fb` and passes the footer text checks.
   - Keep the current lighter pink/lilac values for decorative gradients and backgrounds if you want the softer look there.
2. If you want to keep the bright pink accent in the hero, add a darker override only for `.footer-col h4` and `.footer-col a` in light mode instead.
3. Re-run Lighthouse on the home page after changing the colors to confirm accessibility reaches 100.
