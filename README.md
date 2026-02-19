# Training - deagentic

**Seguimiento de formación y desarrollo profesional del equipo.**

Cada miembro del equipo tiene su propia carpeta en `team/` donde gestiona su roadmap de aprendizaje, checklists de tareas y logs de progreso.

---

## Estructura del Repositorio

```
training/
├── README.md
├── templates/
│   ├── ROADMAP_TEMPLATE.md    # Template para armar tu plan de formación
│   └── WEEKLY_LOG_TEMPLATE.md # Template para registro semanal de avance
└── team/
    └── <tu-nombre>/
        └── roadmap.md          # Tu roadmap personal
```

## Cómo Empezar

### 1. Crea tu carpeta

```bash
mkdir -p team/<tu-nombre>
```

### 2. Copia el template de roadmap

```bash
cp templates/ROADMAP_TEMPLATE.md team/<tu-nombre>/roadmap.md
```

### 3. Personaliza tu roadmap

Abre `team/<tu-nombre>/roadmap.md` y:
- Define tus objetivos de formación
- Arma tus módulos con temas y recursos
- Marca el checklist conforme avances

### 4. (Opcional) Registra tu avance semanal

```bash
cp templates/WEEKLY_LOG_TEMPLATE.md team/<tu-nombre>/semana-01.md
```

---

## Convenciones

- **Un PR por semana** con tus actualizaciones de progreso
- Usa los checkboxes `- [x]` para marcar tareas completadas
- Los roadmaps son personales: cada quien define sus prioridades con apoyo de su líder
- Los logs semanales son opcionales pero recomendados

## Equipo Actual

| Nombre | Carpeta | Estado |
|--------|---------|--------|
| Laura | [team/laura/](team/laura/) | En formación |

---

> Parte del ecosistema [deagentic](https://github.com/deagentic). Lee el [knowledge-base](https://github.com/deagentic/knowledge-base) para contexto completo del equipo.
