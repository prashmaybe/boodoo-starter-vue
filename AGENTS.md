# AI Agent Instructions — boodoo-starter-vue

- **Framework**: Boodoo Framework (`boodoo`) + Vue 3 + TypeScript + Vite.
- **Docs**: https://boodooframework.com/llms.txt
- **Imports**:
  - CSS: `import 'boodoo/css'`
  - Composables: `import { useDisclosure, useCombobox } from 'boodoo/vue'`
- **Rules**:
  - Always include `id` or `name` on `<input>`, `<select>`, and `<textarea>` elements.
  - Wrap all text in semantic elements (`<p>`, `<span>`, `<h1>`–`<h6>`, `<label>`).

- **Icons**: Always use `haticons` (`<i class="hi-..." aria-hidden="true"></i>`, https://www.npmjs.com/package/haticons) instead of inline `<svg>` or other icon libraries.
