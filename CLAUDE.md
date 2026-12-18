# CLAUDE.md — farmaos-landing

## Verificación obligatoria — sin atajos silenciosos

- Nunca declares una tarea terminada sin prueba ejecutable: pruebas, build o comando corrido, mostrando el resultado.
- Nunca simplifiques una tarea, ni quites un caso, una validación o una prueba para "hacerlo pasar".
- Si una prueba falla, dilo claramente. No digas que ya quedó.
- Muestra el diff real y qué se verificó, no solo un resumen.
- No cambies comportamiento existente sin decirlo explícitamente.
- Si una instrucción es ambigua, pregunta antes de adivinar.
- "Listo" solo después de verificarlo en producción; si se pegó SQL, probar login y carga de perfil.

## Memoria entre sesiones

- Sesión sin la memoria del proyecto cargada (CLI local, Remote Control, subagente): lee este archivo completo antes de empezar. El estado reciente del proyecto (docs `claude/NN`) vive en el repo Farmapperpsystem, no aquí; si lo necesitas, pide el doc de número más alto al hilo del proyecto.
- Un resumen de contexto comprimido (compactación) no sustituye volver a leer este archivo tras una sesión larga: puede perder instrucciones precisas.
- De vez en cuando corre `/doctor prompt-audit` sobre este archivo para detectar reglas obsoletas o contradictorias.
