# Cervixa Sleep design system and website redesign

Source files of the "Myvero Store Design System" canvas, built with Claude Design.

The `.dc.html` files in `project/` are canvas artboards. They render inside the Claude Design canvas, not as standalone web pages. `project/canvas.json` holds the board layout. Images referenced as `/_blob/<id>` are in `assets/` under the same id.

## Design system

| Board | File |
| :-- | :-- |
| 01 Brand & Color | `project/Main.dc.html` |
| 02 Type & Shape | `project/Type.dc.html` |
| 03 Components | `project/Components.dc.html` |
| 04 Patterns | `project/Patterns.dc.html` |

## Website redesign

| Board | File |
| :-- | :-- |
| Product page (Italiano, Español, Português) | `project/ProductIT.dc.html`, `ProductES.dc.html`, `ProductPT.dc.html` |
| Cart (Italiano, Español, Português) | `project/CartIT.dc.html`, `CartES.dc.html`, `CartPT.dc.html` |
| Checkout, España (exploration) | `project/CheckoutES.dc.html` |
| Test product page: Estirador cervical | `project/NeckES.dc.html` |

The ES and PT product pages and all cart boards import `ProductIT.dc.html` with a different language.

## Meta ads for the Estirador cervical test

| Board | File |
| :-- | :-- |
| Rutina 4:5 | `project/AdRutina.dc.html` |
| Diseño 4:5 | `project/AdDiseno.dc.html` |
| Pausa 4:5 | `project/AdPausa.dc.html` |
| Story 9:16 | `project/AdStory.dc.html` |
| Ad copy | `project/AdsCopy.dc.html` |
| Static 1:1 "Libérate del estrés" | `project/Infografia.dc.html` |

The photo used by the 1:1 static (`/_blob/4a27ce19e832118fd4ce6fbcfcbb0e2a`) is not included in `assets/`.
