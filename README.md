<p align="center">
  <img src="assets/banner-sdd.svg" alt="SDD — Nico Quindt: Spec-Driven Development" width="100%" />
</p>

# SDD — Nico Quindt

**Spec-Driven Development** original y reutilizable para desarrollar software asistido por inteligencia artificial con control humano, alcance explícito, contratos claros y validación proporcional al riesgo.

---

## El problema que resuelve

Cuando trabajas con agentes de IA sin estructura, aparecen cambios fuera de alcance, código duplicado, supuestos inventados y riesgos de seguridad que pasan desapercibidos. **SDD** ordena el ciclo completo mediante documentos Markdown breves y verificables antes de modificar el repositorio.

## Principales características

- **Control humano explícito:** tú decides objetivos, arquitectura crítica y publicación.
- **Alcance acotado:** cada tarea define qué archivos pueden tocarse y qué queda excluido.
- **Contratos y criterios de aceptación:** entradas, salidas, errores y validaciones claras antes de programar.
- **4 plantillas de Roadmap listas para usar** (`roadmap/`).
- **Prompts reutilizables por fase** (`prompts/`) compatibles con Markdown plano.
- **Sin dependencias ni CLI obligatorios:** funciona en cualquier proyecto nuevo o existente.

## Arquitectura de contexto

<p align="center">
  <img src="assets/arquitectura-sdd.svg" alt="Arquitectura de contexto SDD" width="100%" />
</p>

## Flujo de trabajo

<p align="center">
  <img src="assets/flujo-sdd.svg" alt="Flujo de trabajo SDD" width="100%" />
</p>

## Instalación y primeros pasos

### En un proyecto nuevo o existente

```bash
git clone https://github.com/nicoquindtok/sdd.git
```

1. Copia la carpeta `roadmap/` a la raíz de tu proyecto.
2. Completa los cuatro archivos con el estado real de tu aplicación (sin secretos ni datos privados).
3. Copia o referencia [REGLAS.md](REGLAS.md) y [METODOLOGIA.md](METODOLOGIA.md).
4. Ejecuta los prompts de `prompts/` en orden:
   - [01-especificar.md](prompts/01-especificar.md)
   - [02-planificar.md](prompts/02-planificar.md)
   - [03-implementar.md](prompts/03-implementar.md)
   - [04-verificar.md](prompts/04-verificar.md)

## Ejemplo real de utilización

Revisa el recorrido completo en [ejemplos/ejemplo-endpoint-contacto.md](ejemplos/ejemplo-endpoint-contacto.md), donde se especifica, planifica y verifica un endpoint `POST /api/contacto` con validaciones, rate limiting y actualización del estado.

## Compatibilidad con agentes de IA

SDD utiliza Markdown estándar sin plugins propietarios:

- **Antigravity:** puedes guardar las instrucciones en `.agents/skills/<nombre>/SKILL.md` o referenciar los archivos en tu conversación.
- **Codex:** referencia `REGLAS.md`, `METODOLOGIA.md` y el prompt de la fase actual.
- **Claude Code:** referencia los archivos Markdown desde tu sesión o desde el archivo de instrucciones del proyecto.

Consulta los detalles en [GUIA_AGENTES.md](GUIA_AGENTES.md).

## Estructura del repositorio

```text
sdd/
  assets/
    banner-sdd.svg
    arquitectura-sdd.svg
    flujo-sdd.svg
  ejemplos/
    ejemplo-endpoint-contacto.md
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
  ATRIBUCION.md
  GUIA_AGENTES.md
  LICENSE
  METODOLOGIA.md
  README.md
  REGLAS.md
```

## Documentación

- [METODOLOGIA.md](METODOLOGIA.md) — Ciclo completo de SDD.
- [REGLAS.md](REGLAS.md) — Diez reglas compartidas con ODD.
- [GUIA_AGENTES.md](GUIA_AGENTES.md) — Cómo usarlo con Antigravity, Codex y Claude Code.
- [ATRIBUCION.md](ATRIBUCION.md) — Referencias conceptuales y licencias.

## Autor y proyecto complementario

- **Autor:** Nicolás Quindt — [nicoquindt.com](https://nicoquindt.com)
- **Metodología complementaria (flujo adaptable):** [github.com/nicoquindtok/odd](https://github.com/nicoquindtok/odd)

Si este enfoque te resulta útil para ordenar tus proyectos con IA, considera **dejar una estrella (Star)** en este repositorio para apoyar su desarrollo.

## Licencia

Distribuido bajo licencia **MIT**. Consulta [LICENSE](LICENSE) y [ATRIBUCION.md](ATRIBUCION.md).
