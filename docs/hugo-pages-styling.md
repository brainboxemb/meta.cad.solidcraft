# Hugo Pages styling

## Purpose and ownership

Use one recognizable visual family for SolidCraft/CAD engineering sites, without forcing a model catalog, an API reference and a guide into the same page layout. This is the shared descriptive style contract. Hextra and Hugo own the common documentation shell; executable CSS, layouts and publication remain with the appropriate template or site owner.

## Established baseline

The [Hextra experiment](https://github.com/brainboxemb/exp.2026-015.hugo-cad-site/blob/main/docs/plan.md) accepted Hugo + Hextra (proof with Hextra v0.13.0), including a CAD model page and Forge API documentation. The experiment is evidence, not a production dependency. Use pinned Hugo/Hextra versions in each owner, Markdown for content and Hugo for HTML. No additional frontend framework is required.

The approved CAD presentation is the visual baseline, not the entirety of its product-specific layout. The [library template CSS](https://github.com/brainboxemb/template.cad.library/blob/main/site/assets/css/custom.css) and [model-project template CSS](https://github.com/brainboxemb/template.cad.model-project/blob/main/site/assets/css/custom.css) already implement the same palette and shell. The [experiment stylesheet](https://github.com/brainboxemb/exp.2026-015.hugo-cad-site/blob/main/assets/css/custom.css) provides the original proof.

## Shared appearance

In light mode use a white, opaque navigation header, a subtle cool border below it, and a light blue-grey page background. Use white content surfaces for distinct panels, with a quiet blue accent and dark blue-grey text. Avoid a uniformly white page or a large saturated banner on every technical page.

| Role | Baseline |
| --- | --- |
| Header and panel surface | `#ffffff` |
| Page background | `#f6f8fb` |
| Primary text | `#182235` |
| Secondary text | `#526279` |
| Border / stronger border | `#dbe3ef` / `#c4cfdd` |
| Accent / stronger accent | `#195eb8` / `#0f4f96` |
| Secondary surfaces | `#eef5ff` / `#f6f9fd` |
| Header site title / navigation | `#17375e` / `#34445a` |
| Sans-serif font | Segoe UI, system-ui, platform fallback |
| Code font | Consolas, Courier New, monospace |

Use calm engineering typography: normal prose near 1rem, line height around 1.52–1.56, section headings normally weight 600, modest radii (8–12px), light borders and restrained shadows. Keep the header and content aligned. The existing model pages use a centered 1080px shell; wider API tables may use a wider aligned shell where useful. Do not copy model-specific widths into every page.

Dark mode remains supported using matching dark surfaces and readable contrast, not forced light-mode colors. Preserve keyboard focus, readable links, semantic headings, visible controls and mobile navigation. Do not communicate status by color alone.

## Page-specific presentation

- CAD catalog and model pages retain their cards, image previews, provenance and verification panels.
- Forge guides and API pages use the normal Hextra documentation shell where suitable.
- Versioned API references retain their own backend/version navigation, comparison tables and native schema detail.

The API presentation still needs deliberate refinement. Prefer compact, scannable tables, clear field/parameter names, sufficient space for descriptions and direct links to definitions. Keep short summaries visible; allow long text, schema JSON and detailed differences to expand in place or open a dedicated detail when appropriate. Do not hide essential metadata on mobile. Search must include complete parameter text, not just its preview. Preserve exact native data, Markdown and public machine routes; do not infer compatibility or runtime behavior from presentation.

## Adoption and verification

1. Reusable implementation belongs in the matching template first: `template.cad.library` and `template.cad.model-project`. Reuse or extract existing common styles only where that removes demonstrated drift; do not copy all CAD model CSS into an API site.
2. Consumer-specific presentation remains local. The reference site may use the established visual tokens and shell while keeping its specialized layouts. No new central runtime theme or publication service is required by this contract.
3. Review rendered desktop and mobile pages in light and dark mode. Check white header/light canvas in light mode, navigation alignment, contrast, density, overflow, disclosure and links; retain screenshots for representative catalog, model and API/reference pages. A successful Hugo build alone does not establish visual equivalence.
4. Keep publication and integration in the owning repository. This convention does not initiate a simultaneous migration of all sites.

## Reference sites

- [CAD catalog](https://brainboxemb.github.io/2026-011-02.cad.solidcraft/)
- [Forge](https://brainboxemb.github.io/lib.py.solidcraft.forge/)
- [CAD Reference](https://brainboxemb.github.io/tool.cad.reference/)
- [Accepted experiment](https://brainboxemb.github.io/exp.2026-015.hugo-cad-site/)

Shared Hugo decision: [meta #1](https://github.com/brainboxemb/meta.cad.solidcraft/issues/1). API layout details remain an owner-specific follow-up, not a completed visual qualification.
