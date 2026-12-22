# 01blue.org Landing Page

The front door of [01blue.org](https://01blue.org): a single page that lists my projects and where to find them.

## Design
The name comes from Hatsune Miku's shoulder number, 01.

- **Themes**: *Miku* (dark): deep navy, Miku teal, and the red of her "01". *Teto* (light): soft rose with Teto red and teal. It follows the system theme until the toggle is used, then remembers the choice.
- **Type**: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque), condensed for the wordmark, with [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) for addresses.
- **Motion** ([anime.js](https://animejs.com) v4):
  - one entrance sequence on load;
  - a music-visualiser bar under the wordmark;
  - clicking the wordmark plays a short synth tune (Web Audio, only on click);
  - wordmark letters stretch under the pointer;
  - frosted glass cards that tilt toward the mouse with a spotlight;
  - a living background of drifting motes and music notes over a perspective grid;
  - blinds in the other singer's colour when the theme changes.

  All of it is off under *reduce motion*, and the page still works if anime.js can't load.
- Plain HTML, CSS and JS. No build step.

## Links
**On 01blue.org**
- [Portfolio](https://manifest.01blue.org/)
- [Legion Control](https://legion.01blue.org/)
- [Mega Kit Pinouts](https://pinouts.01blue.org/)
- [Cursorport](https://cursorport.01blue.org/)

**For BeamNG.drive**
- [BeamDeck](https://github.com/Eagle10021/BeamDeck)
- [Voltessa](https://eagle10021.github.io/Voltessa/)
- [BeamNG Livery Maker](https://eagle10021.github.io/BeamNG-Livery-Maker/)

**Android apps**
- [Pinscope](https://github.com/Eagle10021/Pinscope)
- [Longarm](https://github.com/Eagle10021/Longarm)
- [CMF Bridge](https://github.com/Eagle10021/CMF-Bridge)

**More on GitHub**
- [Arona SDDM Login](https://github.com/Eagle10021/Arona-SDDM-Login)
- [Sticker Desk](https://github.com/Eagle10021/sticker-desk)
- [Algonquin Printing on Linux](https://github.com/Eagle10021/AC-Print-Guide-Linux)

To add a project, copy one `<a class="card">` in `index.html` and change its link, name, description and address.

**When you change `styles.css` or `script.js`**, bump the `?v=` number on its link in `index.html`. Cloudflare caches those files for hours, and the new number makes visitors fetch the new version straight away.
