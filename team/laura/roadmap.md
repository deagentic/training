# Roadmap de Formación: Laura

> **Inicio:** Febrero 2026
> **Objetivo:** Dominar el stack técnico de deagentic para contribuir de forma autónoma a los pipelines de modernización
> **Líder/Mentor:** _[Por asignar]_

---

## Resumen de Progreso

| Módulo | Estado | Avance |
|--------|--------|--------|
| Módulo 1: Fundamentos Python | `pendiente` | 0% |
| Módulo 2: Git & GitHub Workflow | `pendiente` | 0% |
| Módulo 3: Testing & BDD | `pendiente` | 0% |
| Módulo 4: Data Pipelines con Kedro | `pendiente` | 0% |
| Módulo 5: IA Agéntica & LLMs | `pendiente` | 0% |
| Módulo 6: Proyecto Integrador | `pendiente` | 0% |

> Estados: `pendiente` | `en progreso` | `completado`

---

## Módulo 1: Fundamentos Python

**Objetivo:** Escribir código Python limpio, tipado y documentado según los estándares de deagentic
**Duración estimada:** 2 semanas

### Temas

- [ ] 1.1 — Tipos de datos, estructuras y control de flujo
- [ ] 1.2 — Funciones, decoradores y manejo de errores
- [ ] 1.3 — Type Hints y validación con Pydantic
- [ ] 1.4 — Docstrings (Google Style) y documentación para agentes
- [ ] 1.5 — Entornos virtuales, pip y pyproject.toml
- [ ] 1.6 — Linting y formateo con Ruff

### Recursos

| Recurso | Tipo | Link |
|---------|------|------|
| Python Official Tutorial | Docs | https://docs.python.org/3/tutorial/ |
| Pydantic V2 Docs | Docs | https://docs.pydantic.dev/latest/ |
| Type Hints Cheat Sheet | Referencia | https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html |
| Real Python - Type Checking | Tutorial | https://realpython.com/python-type-checking/ |

### Entregable

- [ ] Script Python con funciones tipadas, validación Pydantic y docstrings Google Style. Debe pasar `mypy --strict` y `ruff check`.

---

## Módulo 2: Git & GitHub Workflow

**Objetivo:** Manejar el flujo de trabajo Git de deagentic: branching, commits convencionales, PRs y code review
**Duración estimada:** 1 semana

### Temas

- [ ] 2.1 — Git basics: init, add, commit, push, pull
- [ ] 2.2 — Branching strategy de deagentic (feature branches, naming)
- [ ] 2.3 — Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)
- [ ] 2.4 — Pull Requests: creación, review y merge
- [ ] 2.5 — Pre-commit hooks y CI básico
- [ ] 2.6 — Resolución de conflictos

### Recursos

| Recurso | Tipo | Link |
|---------|------|------|
| deagentic Git Strategy | Docs interno | https://github.com/deagentic/knowledge-base/blob/main/docs/git-strategy.md |
| deagentic GitHub Management | Docs interno | https://github.com/deagentic/knowledge-base/blob/main/docs/github-management.md |
| Learn Git Branching | Interactivo | https://learngitbranching.js.org/ |
| Conventional Commits | Spec | https://www.conventionalcommits.org/ |

### Entregable

- [ ] Abrir un PR en este mismo repo (`training`) con su log semanal, siguiendo conventional commits y la branch strategy del equipo.

---

## Módulo 3: Testing & BDD (The Deagentic Way)

**Objetivo:** Escribir features en Gherkin, implementar steps con Behave y seguir el ciclo BDD: Specify → Test → Code
**Duración estimada:** 2 semanas

### Temas

- [ ] 3.1 — Principios de testing: unit, integration, e2e
- [ ] 3.2 — pytest: fixtures, parametrize, markers
- [ ] 3.3 — BDD con Gherkin: Feature files y Scenarios
- [ ] 3.4 — Behave: step definitions y context
- [ ] 3.5 — Testar resultados, no implementación (filosofía deagentic)
- [ ] 3.6 — Documentación obligatoria en tests: HOW, WHAT, WHY
- [ ] 3.7 — Mocking de LLMs para tests unitarios

### Recursos

| Recurso | Tipo | Link |
|---------|------|------|
| deagentic Dev Guide | Docs interno | https://github.com/deagentic/knowledge-base/blob/main/docs/dev-guide.md |
| Behave Docs | Docs | https://behave.readthedocs.io/en/latest/ |
| pytest Docs | Docs | https://docs.pytest.org/ |
| BDD in Action (Manning) | Libro | https://www.manning.com/books/bdd-in-action |

### Entregable

- [ ] Mini-proyecto con al menos 2 feature files en Gherkin, steps implementados en Behave, y tests unitarios con pytest. Los tests deben seguir la convención HOW/WHAT/WHY en docstrings.

---

## Módulo 4: Data Pipelines con Kedro

**Objetivo:** Construir pipelines de datos reproducibles usando Kedro, siguiendo los estándares de cookiecutter de deagentic
**Duración estimada:** 2 semanas

### Temas

- [ ] 4.1 — Qué es Kedro y por qué lo usamos
- [ ] 4.2 — Estructura de un proyecto Kedro (catalog, pipelines, nodes)
- [ ] 4.3 — Data Catalog: datasets, versioning, credentials
- [ ] 4.4 — Crear pipelines y nodes con tipado estricto
- [ ] 4.5 — Kedro Viz para visualización de pipelines
- [ ] 4.6 — Cookiecutter standards de deagentic
- [ ] 4.7 — Testing de pipelines Kedro

### Recursos

| Recurso | Tipo | Link |
|---------|------|------|
| Kedro Docs | Docs | https://docs.kedro.org/en/stable/ |
| Kedro Spaceflights Tutorial | Tutorial | https://docs.kedro.org/en/stable/tutorial/spaceflights_tutorial.html |
| deagentic Cookiecutter Standards | Docs interno | https://github.com/deagentic/knowledge-base/blob/main/docs/cookiecutter-standards.md |
| deagentic Create Project Skill | Skill | https://github.com/deagentic/Skills/blob/main/SKILL_CREATE_PROJECT.md |

### Entregable

- [ ] Proyecto Kedro funcional creado con el cookiecutter de deagentic. Mínimo 1 pipeline con 3 nodes, data catalog configurado, y tests pasando.

---

## Módulo 5: IA Agéntica & LLMs

**Objetivo:** Entender la arquitectura de agentes AI, cómo integrar LLMs y cómo testear sistemas probabilísticos
**Duración estimada:** 2 semanas

### Temas

- [ ] 5.1 — Fundamentos de LLMs: prompting, tokens, contexto
- [ ] 5.2 — APIs de LLMs: OpenAI, Anthropic (Claude)
- [ ] 5.3 — Agentes: tool use, ReAct pattern, loops agénticos
- [ ] 5.4 — Los 4 pipelines de deagentic (Archaeology, Docs, Architecture, Re-implementation)
- [ ] 5.5 — Testing de agentes: plumbing (unit) vs intelligence (evals)
- [ ] 5.6 — LLM-as-a-Judge para evaluaciones

### Recursos

| Recurso | Tipo | Link |
|---------|------|------|
| deagentic Mission | Docs interno | https://github.com/deagentic/knowledge-base/blob/main/docs/mission.md |
| Anthropic Docs - Tool Use | Docs | https://docs.anthropic.com/en/docs/build-with-claude/tool-use |
| DeepLearning.AI - Building Agentic Systems | Curso | https://www.deeplearning.ai/ |
| Prompt Engineering Guide | Referencia | https://www.promptingguide.ai/ |

### Entregable

- [ ] Agente simple que use al menos 1 tool, con tests unitarios (mock del LLM) y un eval básico con LLM-as-a-Judge.

---

## Módulo 6: Proyecto Integrador

**Objetivo:** Aplicar todo lo aprendido en un proyecto real que contribuya a uno de los 4 pipelines de deagentic
**Duración estimada:** 2-3 semanas

### Temas

- [ ] 6.1 — Seleccionar un pipeline de deagentic para contribuir
- [ ] 6.2 — Escribir features BDD antes de codificar
- [ ] 6.3 — Implementar con Kedro, Python tipado y documentado
- [ ] 6.4 — Tests completos (unit + BDD + evals si aplica)
- [ ] 6.5 — PR completo con code review del equipo
- [ ] 6.6 — Presentación de resultados al equipo

### Recursos

| Recurso | Tipo | Link |
|---------|------|------|
| Todos los docs de knowledge-base | Docs interno | https://github.com/deagentic/knowledge-base |
| Repos activos de deagentic | Código | https://github.com/deagentic |

### Entregable

- [ ] PR mergeado en un repositorio de deagentic con feature completa: BDD specs, código tipado, tests pasando, documentación. Presentación al equipo completada.

---

## Notas y Reflexiones

> _Espacio para anotar aprendizajes clave, dudas pendientes o ideas._

---
