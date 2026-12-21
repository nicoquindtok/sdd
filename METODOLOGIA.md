# Metodología SDD — Nicolás Quindt

## Ciclo de trabajo

1. **Objetivo y requisitos:** definir qué problema se resuelve y para quién.
2. **Alcance y exclusiones:** listar explícitamente qué archivos/módulos se pueden tocar y qué queda prohibido.
3. **Especificación y contratos:** documentar entradas, salidas, estados, validaciones y errores esperados.
4. **Criterios de aceptación:** definir cómo se comprobará que el resultado es correcto.
5. **Plan de implementación:** dividir en tareas pequeñas, ordenadas y reversibles.
6. **Implementación por tareas:** ejecutar una tarea verificable a la vez, reutilizando el código existente.
7. **Revisión de pruebas y riesgos:** comprobar casos felices, errores, seguridad y compatibilidad.
8. **Actualización del roadmap:** reflejar estado real, nuevas decisiones y riesgos pendientes.
9. **Publicación autorizada:** revisar `git diff`, crear commit descriptivo y publicar solo si fue autorizado.

## Principio de parada

Si aparece una ambigüedad de negocio, un secreto expuesto o un bloqueo externo, detener la operación afectada e informar antes de continuar.
