# Full Stack Engineer Portfolio — Solid edition

The **Solid.js edition** of a multi-engine portfolio: the same design, content and themes are built in three engines (Astro, Solid, Vanilla TypeScript) and measured side by side on a live metrics dashboard.

> Status: planning. Development happens in the private monorepo (`apps/solid`); this repository is the public home of the Solid edition and will mirror it once the monorepo goes public.

## What changed since the first plan

| Before | Now | Why |
|---|---|---|
| TanStack Start (SSR) | `solid-js` + build-time **prerender** of every route to static HTML | Dependency budget: `solid-js` is the only runtime dependency allowed; static HTML keeps SEO and LCP at their best |
| SCSS | Modern CSS only (nesting, `@layer`, `@property`, custom properties) | No Sass toolchain; shared design tokens across all three engines |
| Lucide icons | Hand-made inline SVG | Zero icon dependencies |
| One theme + dark mode | 5 theme settings × light/dark = 10 themes | Shared token contract, runtime switch without layout shift |

Build tooling for Solid's JSX compiler (e.g. `vite-plugin-solid`) needs its own architecture decision record because of its transitive dependency count.

## Features (shared with the other editions)

- Bento-grid home with a cursor-reveal hero (masked layer follows the pointer; off on touch and under reduced motion).
- Projects as case studies, and scrollytelling articles in Ukrainian and English.
- Cross-document View Transitions and scroll-driven animations, with `prefers-reduced-motion` alternatives.
- Reading progress and end-of-article achievements (stored locally, announced to screen readers).
- Cooperation request form with GDPR-grade consent; first-party, cookieless analytics.

## Quality bar

- WCAG 2.2 AA: zero serious or critical axe violations in every theme.
- Lighthouse (mobile): Performance ≥ 90 (target 95), Accessibility 100, SEO 100.
- Core Web Vitals "good": LCP ≤ 2.5 s, CLS ≤ 0.1, INP ≤ 200 ms. JS ≤ 30 KB gzip per page.

## License

Proprietary — see [LICENSE.md](LICENSE.md).
