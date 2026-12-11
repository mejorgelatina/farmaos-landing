# CLAUDE.md — farmaos-landing

## Verificación obligatoria — sin atajos silenciosos

- Nunca declares una tarea terminada sin prueba ejecutable: pruebas, build o comando corrido, mostrando el resultado.
- Nunca simplifiques una tarea, ni quites un caso, una validación o una prueba para "hacerlo pasar".
- Si una prueba falla, dilo claramente. No digas que ya quedó.
- Muestra el diff real y qué se verificó, no solo un resumen.
- No cambies comportamiento existente sin decirlo explícitamente.
- Si una instrucción es ambigua, pregunta antes de adivinar.
- "Listo" solo después de verificarlo en producción; si se pegó SQL, probar login y carga de perfil.
