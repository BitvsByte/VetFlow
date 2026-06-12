# VetFlow — Documentación del Proyecto

## Descripción
VetFlow es el sistema de gestión veterinaria desarrollado en este repositorio. Este documento sirve como referencia central del proyecto, sus normas de trabajo y el registro de sesiones.

---

## Normas Irrompibles

### Norma 1 — Seguridad de Variables de Entorno
**Jamás se expondrán las variables de entorno.**
- Ninguna variable de entorno (API keys, contraseñas, tokens, URLs privadas, etc.) debe aparecer en el código del frontend ni ser subida a GitHub.
- Toda variable sensible irá en archivos `.env` que estarán listados en `.gitignore`.
- Si se necesita una variable en el cliente, debe ser pública por diseño y estar documentada explícitamente como tal.

### Norma 2 — Registro de Sesiones
**Cada proyecto mantendrá un archivo `Documentacion_nombre_proyecto.md`.**
- En este archivo se registrará todo lo que se realice durante la sesión del día: funcionalidades implementadas, decisiones tomadas, bugs encontrados, cómo se resolvieron y el estado al cierre.
- Al terminar cada sesión de trabajo, **sin excepción**, se guardará y actualizará este archivo antes de cerrar.
- De este modo se lleva un registro minucioso y trazable de la evolución del proyecto.

### Norma 3 — Registro Inmediato de Bugs Importantes
**Al resolver un bug relevante, preguntar si guardarlo en el archivo de documentación.**
- Un bug se considera relevante si es crítico, afecta datos, produce comportamiento inesperado grave o costó tiempo significativo resolver.
- Claude preguntará: "¿Guardamos este bug y su solución en el archivo de documentación?"
- Solo se escribe tras confirmación del usuario.

---

## Registro de Sesiones

| Fecha | Resumen |
|-------|---------|
| 2026-06-12 | Creación del repositorio en GitHub. Definición de las normas irrompibles del proyecto. |
