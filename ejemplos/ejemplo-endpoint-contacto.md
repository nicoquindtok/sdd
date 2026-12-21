# Ejemplo original: endpoint de formulario de contacto

## 1. Especificación breve
- **Objetivo:** recibir mensajes de contacto y responder con confirmación JSON.
- **Entrada:** `{ nombre, email, mensaje }` (todos obligatorios, longitudes acotadas).
- **Salida exitosa:** `201 Created` `{ ok: true }`.
- **Errores:** `400` si faltan campos o email inválido; `429` si excede límite de tasa.
- **Criterios de aceptación:** no almacena HTML ejecutable, no expone errores internos y respeta rate limiting.

## 2. Tareas
- [ ] Reutilizar validador y limitador de tasa existentes.
- [ ] Implementar controlador `POST /api/contacto`.
- [ ] Probar caso válido, campo faltante y límite de tasa.

## 3. Verificación
- Revisar `git diff`, probar las 3 respuestas (`201`, `400`, `429`) y actualizar `roadmap/Estado.md`.
