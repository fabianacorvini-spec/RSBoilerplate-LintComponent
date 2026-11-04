# Rootstrap Boilerplate: Figma Component Lint

`figma-lint.js` is the adoption and component lint we use to keep the Rootstrap UI + DS boilerplate (on Figma Community) free of foreign bindings and dead component properties.

Current version: **v2.9** (2026-11-04)

Raw URL (this is the one to use):

```
https://raw.githubusercontent.com/fabianacorvini-spec/RSBoilerplate-Figma-Lint/main/figma-lint.js
```

---

## What problem this solves

A design system only holds together if every paint, radius and spacing value in every component resolves to that file's own variables and text styles.

The fastest way to break that is to paste a component in from another kit. It looks correct, and it silently drags along bindings to variables that live in some other file. Rebrand the primitives and those pasted parts don't follow. Nothing in Figma warns you.

This script finds them.

## What it checks

**A. Base property lint (component masters on ❖ Components).** Bindings outside the Semantic and Component tiers, raw paints, unbound corner radii and spacing, text with no text style, and effects with no effect style. Off-scale spacing values have a documented exception path, so intentional one-offs don't produce permanent noise.

**B. Foreign-binding adoption lint (whole file, or one page at a time).** Every variable binding that doesn't resolve to the file's own collections (`Primitives`, `Semantic`, `Component`, `Responsive`), every style ref that isn't a local style, and every non-nested instance of a remote component. This is the check that catches pasted components.

**C. Property binding parity and the defaults trap.** Component properties that are wired on some variants of a set but dead on others, and subtrees that can never render on a fresh instance. Added in v2.6 after three live defects survived a clean run of the previous version. None of them touched a paint or a binding, so A and B couldn't see them.

## How to run it

The script runs inside Figma's plugin context, so it needs a bridge between an agent and your file. We use Figma Console MCP.

1. Open your file in Figma Desktop.
2. Open the Figma Desktop Bridge plugin.
3. Ask your agent to fetch the raw URL above and run it.

Don't sweep a large file in one pass. It outlasts the bridge and drops the connection. Run the base lint with `SCOPE: 'masters'`, then the adoption pass one page at a time with `ONLY_PAGE`. Raise the execution timeout to 30 seconds.

Run it:

- in the boilerplate before every publish, and
- in any project copy after pasting anything in from outside.

## Two modes

**Report mode is read-only.** It changes nothing. Start here, always.

**Fix mode rebinds only value-identical matches.** If a foreign binding resolves to exactly the same value as one local token, it's swapped for that token. Anything ambiguous or different in value is reported and left alone, because a value change is a design decision and not the script's call. Fix mode never touches spacing, remote styles or remote components.

Read the report before running fix mode. A clean report means there's nothing for fix mode to do.

## Before you trust a clean run

The allowlists near the top of the file are **Rootstrap-specific**:

- `SANCTIONED_VAR_KEYS`, `SANCTIONED_STYLE_KEYS` and `SANCTIONED_COMPONENT_KEYS` suppress known bindings and instances from our own doc-chrome library.
- `SPACING_EXCEPTIONS` and `PARITY_EXCEPTIONS` match our component names.

On your own file, those entries do nothing useful, and one of them may suppress something you want to see. Since v2.7, an exception that matches nothing is reported as stale, so in a fresh project you'll see our entries flagged until you delete them. Read the comments, delete what doesn't apply to you, and add your own.

An allowlist entry suppresses a report. It doesn't fix a file.

## Known limits

- The base lint only walks component masters. Doc and scaffolding pages are never checked for primitive-tier bindings. That's deliberate in our file: doc chrome, swatches and doc mocks may use primitives.
- Raw paints inside instances aren't reachable, so "raw paints: 0" means zero reachable, not zero in the file.

## Version notes

- **v2.9** (2026-11-04): one allowlist entry for our cover chrome, no logic changes.
- **v2.8** (2026-11-04): fixed composed colors (alias plus opacity). The script resolved them all to one broken value, so fix mode could rebind any foreign composed color, at any opacity, to the same local token. **Fix mode is unsafe before v2.8 in any file with composed colors.** Report mode was unaffected, so earlier reports stay valid.
- **v2.7** (2026-10-30): collection names lost their numeric prefix (`Primitives`, `Semantic`, `Component`), and old prefixed names still resolve. Allowlist entries updated for renamed components. Added the stale-allowlist detector.
- **v2.6** (2026-08-14): added check C.
- **v2.5** (2026-08-14): four resolution and traversal fixes, no new checks.

If you're on anything below v2.8, update before running fix mode.

## Feedback

Open an issue, or comment on the Figma Community file. Both get read.

---

Maintained by [Rootstrap](https://www.rootstrap.com).
