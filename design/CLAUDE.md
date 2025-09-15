# design CSS Considerations
## animations
- Use lightweight, not too long animations with ease-in-out
- 0.377ms for everything. if it needs to be long, 5.77ms.
- opt for Gruvbox palette
- make it easy for me to change color palettes

## typerhythm

you must keep all typography on a gridlover system (modular scale + vertical rhythm). do not invent font sizes, line-heights, or spacing outside this system.

### canonical params
- base font size: 16px (override via `--gl-base`)
- line-height: 1.5 (override via `--gl-lh`)
- modular scale: 1.333 (perfect fourth) (override via `--gl-scale`)
- step(n): `base * scale^n`
- all vertical spacing = integer multiples of `line-height * base` (the baseline unit)

## hard rules
1. only use sizes from step(n), where n ∈ ℤ. no arbitrary px/rem.
2. line-height is constant site-wide. no per-element tweaks unless step change forces an integer baseline multiple.
3. all top/bottom margins and paddings are `k * var(--gl-baseline)`, k ∈ ℕ.
4. headings use fixed steps relative to body: h1:+4, h2:+3, h3:+2, h4:+1, h5:0, h6:-1 (tune steps but keep integer).
5. rhythm beats spacing scale. if a component needs space, snap to nearest baseline multiple.
6. never reset browser defaults without re-applying baseline snapping.

## /* palette & theming (contract) */
```css
:root {
  /* gruvbox dark (default) */
  --color-bg: #282828;
  --color-surface: #3c3836;
  --color-muted: #a89984;
  --color-fg: #ebdbb2;
  --color-accent: #d79921;
  --color-accent-2: #83a598;
  --color-danger: #fb4934;
  --color-success: #b8bb26;

  /* animations */
  --anim-duration-short: 0.377s;
  --anim-duration-long: 5.77s;
  --anim-easing: ease-in-out;
}

/* light variant */
:root[data-theme="light"] {
  --color-bg: #fbf1c7;     /* light bg */
  --color-surface: #f2e5bc; 
  --color-muted: #7c6f64;
  --color-fg: #3c3836;     /* dark text */
  --color-accent: #d79921;
  --color-accent-2: #458588;
  --color-danger: #cc241d;
  --color-success: #98971a;
}

/* explicit dark */
:root[data-theme="dark"] {
  --color-bg: #282828;
  --color-surface: #3c3836;
  --color-muted: #a89984;
  --color-fg: #ebdbb2;
  --color-accent: #d79921;
  --color-accent-2: #83a598;
  --color-danger: #fb4934;
  --color-success: #b8bb26;
}

/* system preference (only if no explicit data-theme) */
@media (prefers-color-scheme: light) {
  :root:not([data-theme]) {
    --color-bg: #fbf1c7;
    --color-surface: #f2e5bc;
    --color-muted: #7c6f64;
    --color-fg: #3c3836;
    --color-accent: #d79921;
    --color-accent-2: #458588;
    --color-danger: #cc241d;
    --color-success: #98971a;
  }
}

/* primitives (use only vars below in components) */
body {
  background: var(--color-bg);
  color: var(--color-fg);
}
.surface { background: var(--color-surface); }
.muted   { color: var(--color-muted); }
.accent  { color: var(--color-accent); }
.btn {
  transition: all var(--anim-duration-short) var(--anim-easing);
}
.btn--accent {
  background: var(--color-accent);
  color: var(--color-bg);
}
.btn--danger { background: var(--color-danger); color: var(--color-bg); }
.btn--ok     { background: var(--color-success); color: var(--color-bg); }
```
## typerhythm css contract (must exist; llms should edit these only)

```css
/* credits (gl prefix is gridlover): https://gridlover.net /*/
:root {
  --gl-base: 16px;
  --gl-lh: 1.5;
  --gl-scale: 1.333;
  --gl-baseline: calc(var(--gl-base) * var(--gl-lh));
}

:root {
  font-size: var(--gl-base);
  line-height: var(--gl-lh);
}

.gl-space-0 { block-size: 0 }
.gl-space-1 { block-size: calc(var(--gl-baseline) * 1) }
.gl-space-2 { block-size: calc(var(--gl-baseline) * 2) }
.gl-space-3 { block-size: calc(var(--gl-baseline) * 3) }

.gl-mt-1 { margin-block-start: calc(var(--gl-baseline) * 1) }
.gl-mb-1 { margin-block-end:   calc(var(--gl-baseline) * 1) }
.gl-mt-2 { margin-block-start: calc(var(--gl-baseline) * 2) }
.gl-mb-2 { margin-block-end:   calc(var(--gl-baseline) * 2) }

.gl-step--1 { font-size: calc(var(--gl-base) / var(--gl-scale)); }
.gl-step-0  { font-size: var(--gl-base); }
.gl-step-1  { font-size: calc(var(--gl-base) * var(--gl-scale)); }
.gl-step-2  { font-size: calc(var(--gl-base) * var(--gl-scale) * var(--gl-scale)); }
.gl-step-3  { font-size: calc(var(--gl-base) * pow(var(--gl-scale), 3)); }
