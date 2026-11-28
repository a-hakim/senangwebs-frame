---
name: senangwebs-frame
description: Touch-friendly responsive carousel/slider with smooth transitions, multi-item view, autoplay, and breakpoints.
version: 1.2.6
package: senangwebs-frame
---

# SenangWebs Frame (SWF)

## Quick Reference

- **Purpose**: Responsive slider/carousel with touch navigation and autoplay
- **Entry**: `src/js/swf.js` → `dist/swf.js` (main), `dist/swf.min.js` (CDN), `dist/swf.css`, `dist/swf.min.css`
- **Global**: `SWF`
- **Dependencies**: none
- **Scripts**: `npm run build`, `npm run dev`, `npm run prepack`, `npm test`

## Workflow

Work from the repository root. Read `README.md`, `package.json`, and the source files you will touch before editing. Match existing patterns and the `swf-` CSS prefix.

## HTML Data Attributes

| Attribute | Values | Description |
|---|---|---|
| `data-swf` | flag | Slider container |
| `data-swf-items` | flag | Container for slider items and configuration |
| `data-swf-item` | flag | A slide |
| `data-swf-controls` | flag | Container where default arrows are generated |
| `data-swf-prev` | flag | Custom previous button |
| `data-swf-next` | flag | Custom next button |
| `data-swf-pause` | flag | Custom autoplay pause/play toggle button |
| `data-swf-indicators` | flag | Container where indicator buttons are generated |
| `data-swf-autoplay` | `true`/`false` | Enable autoplay |
| `data-swf-autoplay-delay` | ms | Autoplay interval |
| `data-swf-animation-speed` | ms | Slide transition duration |
| `data-swf-infinite` | `true`/`false` | Rewind at the first and last positions |
| `data-swf-infinity-loop` | `true`/`false` | Use cloned slides for seamless looping |
| `data-swf-start-index` | number | Initial zero-based slide index |
| `data-swf-responsive` | JSON | Responsive breakpoint configuration |

## JavaScript API

```js
const slider = new SWF(element, options);
// options: autoplay, autoplayDelay, animationSpeed, infinite,
// infinityLoop, startIndex, responsive
```

### Methods

- `next()`, `prev()`, `goToSlide(index)`
- `startAutoplay()`, `pauseAutoplay()`
- `destroy()`

### Events

- `swf:change` - fired after a slide transition with `{ index, slide }`

## Focus Areas

- Multi-slide layout calculation at each breakpoint
- Touch/swipe gesture detection with threshold
- Autoplay pause during touch and document visibility changes
- Infinite loop: seamless clone approach vs rewind approach
- Responsive breakpoints: dynamic item count and spacing per width
- Package entry-point compatibility for npm and browser bundlers

## Implementation Guidance

- Preserve backward compatibility for all attributes and event names
- Test touch behavior on actual mobile devices
- Verify breakpoint transitions without layout jumps
- Ensure infinite loop does not create duplicate DOM indefinitely
- Keep `package.json` entry fields aligned with generated files in `dist`
- Listeners are registered with an AbortController signal; destroy() aborts them all — do not reintroduce unbound removals
- Generated buttons must use `type="button"` so they never submit enclosing forms
- Clone slides (seamless loop) must stay `aria-hidden`, `inert`, and stripped of `id`/`name` attributes
- Keep the src header version comment and the version returned in `src/js/swf.js` in sync with `package.json` (checked by `scripts/verify-package.js`)

## Validation

```bash
npm run build
npm test          # node scripts/verify-package.js
npm pack --dry-run
```

Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.
