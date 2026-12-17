# Source QA — khatimat-al-mustadrik (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 2505 |
| blocks | 29029 |
| source → extracted chars | 3,396,142 → 3,396,225 (0.0% lost) |
| print page markers | 4021 |
| footnote refs / bodies | 21719 / 21714 |

## Blocking (0)

- none

## Warnings (8)

- duplicate chapter title x2: المقدمة
- duplicate chapter title x9: تعريف مرکز
- duplicate chapter title x2: الثاني:
- duplicate chapter title x2: باب الميم
- 226 paragraph(s) shorter than 12 chars — check for fragments
- 1247 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 5 footnote reference(s) with no body (first: ch-049: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
