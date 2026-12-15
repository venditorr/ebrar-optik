# AGENTS.md

## Standard examples

Copy these when adding something of the same kind:

- `src/app/kirikkale-optik/page.tsx`: a service page. The page stays thin; content lives in `src/lib/service-pages.ts`, layout in `ServicePageLayout`, metadata from `buildPageMetadata` in `src/lib/seo.ts`.
- `src/lib/service-pages.ts` and `src/lib/schema.ts`: page content and FAQ data live in `service-pages.ts`; JSON-LD builders live in `schema.ts`, and pages or `ServicePageLayout` call them.
- `scripts/check-seo.mjs`: a check that runs plain node asserts against the static export in `dist/` (`npm run build` first).

Old plans and task notes are listed in `.ignore`, so search skips them; they are still in the repo and in git history.
