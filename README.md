# SDD — Nicolás Quindt

**Spec-Driven Development** original y reutilizable para desarrollar software asistido por inteligencia artificial con control humano, alcance explícito y verificación proporcional al riesgo.

## Qué es

SDD organiza el trabajo en fases documentadas antes de modificar código: definir objetivos, delimitar alcance, escribir especificaciones y contratos, establecer criterios de aceptación, planificar tareas verificables, implementar, revisar pruebas y riesgos, actualizar documentación y publicar solo cambios autorizados.

## Estructura del repositorio

```text
SDD/
  README.md
  LICENSE
  ATRIBUCION.md
  REGLAS.md
  METODOLOGIA.md
  GUIA_AGENTES.md
  prompts/
    01-especificar.md
    02-planificar.md
    03-implementar.md
    04-verificar.md
  roadmap/
    Arquitectura.md
    Backlog ejecutable.md
    Estado.md
    Deudas y riesgos.md
  ejemplos/
    ejemplo-endpoint-contacto.md
```

## Cuándo utilizar SDD

- Funcionalidades nuevas con múltiples archivos o capas.
- Proyectos con autenticación, permisos, pagos o datos personales.
- Cambios donde un error tiene impacto alto o costo de reversión elevado.
- Equipos o flujos que alternan entre distintos agentes de IA.

Para tareas pequeñas o exploratorias de bajo riesgo, consulta la metodología complementaria **ODD — Nicolás Quindt**.

## Inicio rápido

1. Copia la carpeta `roadmap/` a la raíz de tu proyecto.
2. Completa los cuatro documentos base con el estado real de tu aplicación.
3. Usa los prompts de `prompts/` en orden (`01-especificar` → `02-planificar` → `03-implementar` → `04-verificar`).
4. Consulta `GUIA_AGENTES.md` para adaptarlos a Antigravity, Codex o Claude Code.

## Licencia y atribución

Distribuido bajo licencia MIT (`LICENSE`). Referencias conceptuales documentadas en `ATRIBUCION.md`.
