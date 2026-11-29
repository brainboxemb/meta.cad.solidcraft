# CAD repository overview

A compact map of the BrainboxEmb SolidCraft/CAD family. Follow the repository that owns the requested change. This is a responsibility map, not a live release or dependency status page.

**Start here:** model design → [Model development 03](https://github.com/brainboxemb/2026-011-03.cad.solidcraft-model-dev); qualified models → [Catalog 02](https://github.com/brainboxemb/2026-011-02.cad.solidcraft); modeling API → [Forge](https://github.com/brainboxemb/lib.py.solidcraft.forge); analysis → [Analyzer](https://github.com/brainboxemb/tool.cad.analyzer).

## Model projects

| Repository | Responsibility |
| --- | --- |
| [`2026-011-02.cad.solidcraft`](https://github.com/brainboxemb/2026-011-02.cad.solidcraft) † | Qualified, reusable CAD model catalog. |
| [`2026-011-03.cad.solidcraft-model-dev`](https://github.com/brainboxemb/2026-011-03.cad.solidcraft-model-dev) | Individual model development, native revision history, analysis and reconstruction. |
| [`2026-011-01.cad.model-archive`](https://github.com/brainboxemb/2026-011-01.cad.model-archive) | Independent small OpenSCAD models with retained source versions. |

## CAD libraries and runtime

| Repository | Responsibility |
| --- | --- |
| [`lib.py.solidcraft.forge`](https://github.com/brainboxemb/lib.py.solidcraft.forge) † | Public SCPF Python modeling API and compiler. |
| [`lib.py.solidcraft.cmd`](https://github.com/brainboxemb/lib.py.solidcraft.cmd) † | Thin Python facade for native SolidCraft commands. |
| [`lib.py.cad.verification`](https://github.com/brainboxemb/lib.py.cad.verification) † | Reusable CAD verification contracts and adapters. |
| [`docker.cad.solidcraft`](https://github.com/brainboxemb/docker.cad.solidcraft) † | Versioned SolidCraft and reference runtime images. |

## Analysis, reference and local development

| Repository | Responsibility |
| --- | --- |
| [`tool.cad.analyzer`](https://github.com/brainboxemb/tool.cad.analyzer) | Native CAD inspection, revision differences, construction reports and timeline images. |
| [`tool.cad.reference`](https://github.com/brainboxemb/tool.cad.reference) | Independent versioned SolidCraft and Mitcad API reference and command evidence. |
| [`tool.cad.mcp.forge`](https://github.com/brainboxemb/tool.cad.mcp.forge) | Local MCP server for AI-assisted Forge modeling and SolidCraft inspection. |
| [`workspace.cad.mcp.models`](https://github.com/brainboxemb/workspace.cad.mcp.models) | Concrete local CAD assistant workspace; pins tools and selects the active model. |
| [`tool.cad.git-project`](https://github.com/brainboxemb/tool.cad.git-project) † | Safe local Git/GitHub workflow for CAD and Forge development. |

## Build and release infrastructure

| Repository | Responsibility |
| --- | --- |
| [`lib.py.cad.ci`](https://github.com/brainboxemb/lib.py.cad.ci) † | Reusable CAD-CI build engine and logic. |
| [`tool.cad.ci`](https://github.com/brainboxemb/tool.cad.ci) † | Thin CAD-CI command and reusable workflow adapter. |
| [`tool.cad.ci.test`](https://github.com/brainboxemb/tool.cad.ci.test) † | External acceptance tests for released CAD-CI. |
| [`tool.py.lib.ci`](https://github.com/brainboxemb/tool.py.lib.ci) † | Generic Python library CI and release tooling. |
| [`tool.py.lib.ci.test`](https://github.com/brainboxemb/tool.py.lib.ci.test) † | External acceptance tests for generic Python library CI. |

## Repository templates and conventions

| Repository | Responsibility |
| --- | --- |
| [`meta.cad.solidcraft`](https://github.com/brainboxemb/meta.cad.solidcraft) | Shared documentation conventions, repository models and ownership overview. |
| [`template.cad.library`](https://github.com/brainboxemb/template.cad.library) | Integrated library project template, including Forge infrastructure. |
| [`template.cad.model-project`](https://github.com/brainboxemb/template.cad.model-project) | Template for qualified CAD model projects and catalogs. |
| [`template.cad.analysis-project`](https://github.com/brainboxemb/template.cad.analysis-project) | Template for native model development, revision analysis and report publication. |
| [`template.cad.mcp.workspace`](https://github.com/brainboxemb/template.cad.mcp.workspace) | Template for a local MCP/Forge CAD workspace with pinned externals. |
| [`template.cad.tool-project`](https://github.com/brainboxemb/template.cad.tool-project) | Lightweight main-only template for small CAD tools. |

## Related experiments and earlier projects

| Repository | Responsibility |
| --- | --- |
| [`exp.2026-013.solidcraft.guide`](https://github.com/brainboxemb/exp.2026-013.solidcraft.guide) | Experiment for producing SolidCraft UI tutorials and reproducible screenshots. |
| [`exp.2026-014.cad-runtime-performance`](https://github.com/brainboxemb/exp.2026-014.cad-runtime-performance) | Controlled CAD runtime startup and reuse benchmarks. |
| [`exp.2026-015.hugo-cad-site`](https://github.com/brainboxemb/exp.2026-015.hugo-cad-site) | Isolated Hugo/Hextra presentation proof for CAD and Forge. |
| [`2026-009-01.cad.HUB75-display-frame`](https://github.com/brainboxemb/2026-009-01.cad.HUB75-display-frame) | Earlier OpenSCAD HUB75 frame project. |
| [`2026-009-02.cad.hub75-component-lab`](https://github.com/brainboxemb/2026-009-02.cad.hub75-component-lab) | Retained HUB75 component experiment and verification evidence. |
| [`lib.py.solidcraft.forge.OLD`](https://github.com/brainboxemb/lib.py.solidcraft.forge.OLD) | Archived predecessor of the current Forge repository. |
| [`2026-011-02.cad.solidcraft.OLD`](https://github.com/brainboxemb/2026-011-02.cad.solidcraft.OLD) | Archived predecessor of the current CAD catalog. |

## Maintenance

† The eleven marked repositories are the existing explicit scope of meta's shared documentation conventions. The other entries are navigation links, not an expansion of that governance scope. Unrelated BrainboxEmb projects and general OpenSCAD infrastructure are outside this compact map. Keep each responsibility to one sentence; update this page when a CAD-family repository is created, replaced or retired. Versions, live status and implementation details remain in their owners.
