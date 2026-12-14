---
title: "Stable Reference Tests"
document: D0000R1
source: https://github.com/mpark/wg21/blob/master/tests/stable_names.md?plain=1
date: 2026-01-01
audience:
  - Library Evolution
author:
  - name: Test Author
    email: <test@example.com>
toc: true
toc-depth: 5
---

# Stable Names

Stable names are written as `[basic.life]{.sref}`, and render as [basic.life]{.sref}.

Add `-` to omit the section number.

Examples:

| Markdown Source                             | Rendered Output                 |
| ------------------------------------------- | ------------------------------- |
| `[basic.life]`{.default}                    | [basic.life]                    |
| `[basic.life]/1`{.default}                  | [basic.life]/1                  |
| `[basic.life]/2.1`{.default}                | [basic.life]/2.1                |
| `[basic.life]{.sref}`{.default}             | [basic.life]{.sref}             |
| `[basic.life]{.sref}/1`{.default}           | [basic.life]{.sref}/1           |
| `[test.new.section]`{.default}              | [test.new.section]              |
| `[test.new.section]{.sref}`{.default}       | [test.new.section]{.sref}       |

Also supported:

| Markdown Source                             | Rendered Output                 |
| ------------------------------------------- | ------------------------------- |
| `[basic.life#1]{.sref}`{.default}           | [basic.life#1]{.sref}           |
| `[basic.life]{- .sref}`{.default}          | [basic.life]{- .sref}          |

# Stable Names in Headings

Forward references such as [test.new.section], [test.new.section]{.sref}, and
[expr.add] resolve to declarations later in the document.

## [basic.life]

Implicit stable name links stay inline outside wording.

## [basic.scope.block]{.sref} {-}

Explicit stable name tags move to the right while keeping the number
and title on the left.

## Wording for [basic.scope.block]{.sref} {- #reference-heading}

References within a longer heading also put their tags on the right.

## [test.new.section]{.sref} {- #local-reference-heading}

The reference links to the definition below and puts its tag on the right.

## test.new.section {- .sdef num=7.7 title="New section"}

Inline references such as [test.new.section] and [test.new.section]{.sref}
link to this heading.
The same title appears without a number in [test.new.section]{- .sref}.

An explicit link works too: [test.new.section](#test.new.section).
Escaped brackets stay literal: \[test.new.section\].
A custom destination stays unchanged: [test.new.section](https://example.com/custom).

Inline code can link to a custom heading ID:
`// See @[test.new.nested]{.sref}@.`{.cpp}.

```cpp
// See @[test.new.section]{.sref}@.
// See @[test.new.nested]{.sref}@.
```

An unmatched reference such as [test.new.secton]{.sref} produces a warning.

::: wording

## [basic.scope] {- .unlisted}

Implicit stable name links stay inline, even in wording headings.
Inline references such as [basic.life]{.sref} stay inline too.

## [basic.life]{- .sref}

Omitting the reference's section number retains automatic heading numbering
and keeps the tag on the right.

::: add

### [[basic.life]{.sref}]{.add} {- .unlisted}

References wrapped in `.add` retain their underline and right-aligned tags.

### test.new.nested {- #nested-section .unlisted .sdef num=7.8 title="Nested section"}

Local references such as [test.new.nested] and [test.new.nested]{.sref} respect
the heading's explicit identifier, including in nested wording content and
inline formatting.

:::
:::

## expr.add {- #local-additive-section .unlisted .sdef num=7.x title="Custom heading"}

Declarations stay local even when their names exist in the working draft.
Both explicit [expr.add]{.sref} and implicit [expr.add] references link here.

## test.duplicate {- .unlisted .sdef num=7.9 title="First declaration"}

## test.duplicate {- .unlisted .sdef num=7.10 title="Second declaration"}

Duplicate declarations warn. References such as [test.duplicate] and
[test.duplicate]{.sref} use the first declaration.

::: wording

## [expr]{.sref} {-}

### [expr.prim]{.sref} {-}

#### [expr.prim.grammar]{.sref} {-}

##### [basic.life]{.sref} {-}

##### test.new.grammar {- .sdef num=7.5.1.1 title="Additional grammar"}

##### [[test.new.grammar]{.sref}]{.add} {- .unlisted}

Explicit stable name tags align at the right edge, including fourth- and
fifth-level headings. The table of contents omits these tags.

:::

# Override stable name links

Override [over.match] to something else.

[over.match]: https://isocpp.org
