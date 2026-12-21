# Guía de uso con agentes de IA

Esta metodología utiliza archivos Markdown estándar. No depende de comandos propietarios ni de extensiones externas obligatorias.

## Antigravity

- Guarda los prompts de `prompts/` o la metodología como skills locales en `.agents/skills/<nombre>/SKILL.md` si deseas reutilizarlos por proyecto.
- Incluye `roadmap/` en la raíz del repositorio para que el agente pueda consultar contexto antes de editar.

## Codex

- Referencia `REGLAS.md`, `METODOLOGIA.md` y el prompt correspondiente al iniciar la tarea.
- Mantén las instrucciones de alcance y verificación en el mensaje de trabajo.

## Claude Code

- Puedes referenciar `REGLAS.md`, `METODOLOGIA.md` y `roadmap/` directamente desde tu sesión o desde el archivo de instrucciones del proyecto si utilizas uno.

## Nota de compatibilidad

No se asumen plugins, APIs internas ni automatizaciones específicas de ninguna versión. Todo el flujo funciona copiando y pegando los Markdown provistos.
