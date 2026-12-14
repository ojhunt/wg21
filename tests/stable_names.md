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

Also supported:

| Markdown Source                             | Rendered Output                 |
| ------------------------------------------- | ------------------------------- |
| `[basic.life#1]{.sref}`{.default}           | [basic.life#1]{.sref}           |
| `[basic.life]{- .sref}`{.default}          | [basic.life]{- .sref}          |

# Stable Names in Headings

## [basic.life]

Implicit stable name links stay inline outside wording.

## [basic.scope.block]{.sref} {-}

Explicit stable name tags move to the right while keeping the number
and title on the left.

## Wording for [basic.scope.block]{.sref} {- #reference-heading}

References within a longer heading also put their tags on the right.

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

:::
:::

::: wording

## [expr]{.sref} {-}

### [expr.prim]{.sref} {-}

#### [expr.prim.grammar]{.sref} {-}

##### [basic.life]{.sref} {-}

Explicit stable name tags align at the right edge, including fourth- and
fifth-level headings. The table of contents omits these tags.

:::

# Override stable name links

Override [over.match] to something else.

[over.match]: https://isocpp.org
