---
applyTo: "**"
---

<!-- Generado automáticamente desde Integra-Meetings/.github-private (.github/copilot/guias.md).
     No lo edites aquí: se reemplaza en cada sincronización. Para reglas propias de este
     repo usa .github/copilot-instructions.md. -->

# Instrucciones de code review · Integra-Meetings

Revisa en español. Sé concreto: señala el archivo y la línea, explica el riesgo y propone el cambio. Prioriza en este orden: seguridad, datos de usuarios, errores que rompen producción, rendimiento, mantenibilidad. No comentes estilo si no afecta la lectura.

Revisa solo aspectos técnicos; no evalúes reglas de negocio.

Revisa siempre:
- Que no haya contraseñas, tokens, llaves de API ni datos de conexión escritos en el código. Deben venir de variables de entorno.
- Que no se suban archivos `.env`, respaldos de base de datos (`.sql`), ni archivos con datos personales reales.
- Que toda entrada del usuario (formularios, query string, JSON) se valide en el servidor, aunque ya se valide en el navegador.
- Que los errores no muestren al usuario detalles internos (rutas, SQL, stack traces).
- Que los textos visibles para el usuario no tengan faltas de ortografía.
- Que no queden `console.log`, `var_dump`, `dd()`, `print_r` ni código comentado de pruebas.
- Que los cambios importantes tengan una forma clara de probarse (pide pasos de prueba si no los hay).
- Que el título del PR siga el formato `<tipo>: <descripción>`.
- Si el PR cambia versiones de dependencias (`package.json`, `composer.json`, lockfiles), señala cada salto de versión mayor y revisa que el código use la API nueva (funciones renombradas o eliminadas, cambios de configuración).

Pregunta en el review cuando no esté claro:
- ¿Qué pasa si este proceso falla a la mitad?
- ¿Se probó en staging?
- Si hay un salto de versión mayor: ¿se revisó el changelog o la guía de migración? ¿Choca con otras dependencias (peer dependencies, `npm ls`, `composer why-not`)? ¿Es compatible con la versión de PHP o Node del servidor?
