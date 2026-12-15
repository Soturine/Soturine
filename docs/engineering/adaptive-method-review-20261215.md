# Adaptive engineering and evaluation review — Soturine

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit. No change to existing release/requirements.

## Observed baseline
README.md: public GitHub profile/portfolio; describes delivered work separately from research and links to projects.

## Method selection and rationale
Use evidence-led editorial review, content inventory, accessibility and link/provenance verification. No application-development ritual or TDD requirement for profile prose; use deterministic checks only for URLs, metadata and rendering where useful.

## Candidate qualification scenarios
Verify a released version claim against the public tag/artifact; mark planned work as planned; preserve accurate description without requiring exact wording. Check mobile rendering, image alternative text, public-only links and no disclosure of private/employer materials.

## Boundaries and next evidence
Do not change personal information, employer details or publish restricted links/data. No automated profile rewriting, no invented metrics or live deployment. Document only; approval required for any actual profile update.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://www.w3.org/WAI/test-evaluate/
- https://csrc.nist.gov/Projects/ssdf

## Portfolio evidence review (NOT_RUN)

Treat profile claims as publication claims, not implementation tests. For one representative project link, independently inspect the intended public release/tag and compare status text with its actual artifact. A linked repository with planned functionality must not be described as delivered; private or unavailable evidence is not proof of public capability. Accept different accurate wording, inspect rendered links, headings, mobile/keyboard reading order and accessible alternatives, and retain known limitations. Compare current presentation with a small correction instead of introducing a workflow. No personal data, private links, public profile claims or deployment changed by this review. [W3C WAI](https://www.w3.org/WAI/test-evaluate/).

### Auditoria de portfólio e atualização de evidência (2026-12-15)

Baseline `f8f0394be4ff5336ed67e71821bdbbb0d762b87e`, 3 blobs. [README.md](https://github.com/Soturine/Soturine/blob/f8f0394be4ff5336ed67e71821bdbbb0d762b87e/README.md) é perfil/portfólio com projetos, links, badges e menções a releases, não runtime. O documento já diferencia várias áreas do ecossistema, porém referências de versão explícitas podem envelhecer independentemente dos badges. Não copiar conteúdo privado nem transformar esta auditoria em atualização automática de perfil.

Proposta: revisão editorial baseada na autoridade de cada repo público, confrontando descrição de capacidade, versão, links e evidência; separar planejado, implementado, publicado e validado. Validar links internos/localmente, confirmar destinos públicos antes de eventual alteração, preservar privacidade/consentimento e acessibilidade. Exemplo: badge de release e link de demonstração não bastam para alegar execução real de hardware; descrição de skill deve corresponder ao release citado, não a uma PR aberta. Revisão humana de clareza/precisão é mais útil que impor TDD ou teste de software a perfil. Sem alteração de informações pessoais ou conteúdo público nesta rodada, apenas proposta. NOT_RUN.
