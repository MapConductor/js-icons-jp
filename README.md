# @mapconductor/js-icons-jp

Japan map glyphs for MapConductor, framework-independent. Use them with the
containers of `@mapconductor/js-icons`. Vue apps import this package directly;
`react-icons-jp` re-exports it.

Moved out of react-icons-jp without changes, except that it imports
`@mapconductor/js-icons` instead of `@mapconductor/react-icons`.

```ts
import { PinGlyphIcon } from '@mapconductor/js-icons';
import { JapanMapIcons } from '@mapconductor/js-icons-jp';

const marker = new PinGlyphIcon(JapanMapIcons.postOffice, { fillColor: '#e53935', glyphColor: '#ffffff' });
```
