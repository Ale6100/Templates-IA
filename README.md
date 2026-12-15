# templates-ia

Templates personales para trabajar con agentes de IA.

## Cómo usarlos

Copiar el template como `AGENTS.md` a la carpeta donde se va a trabajar y abrir ahí la sesión: la IA lo lee sola al empezar. No hay que completar nada a mano.

El `AGENTS.md` tiene solo reglas y no se edita, así que se actualiza reemplazándolo entero. Lo propio de cada carpeta va en un archivo aparte, que no se pisa al actualizar.

## Templates

| Template | Para qué | Archivo propio de cada carpeta |
|---|---|---|
| `AGENTS-template.md` | Proyectos de código | `AGENTS.proyecto.md` (opcional) |
| `AGENTS-apoyo-estudio.md` | Estudiar con material propio | `apoyo-estudio.md` |
| `AGENTS-memoria.md` | Conversar durante meses sobre ciertos temas | `memoria.md` |

- **`AGENTS-template.md`** — reglas de trabajo para agentes: verificar contra el código, mantener el README al día y conciso (recortando también el que ya tenga el proyecto), confirmar solo acciones con riesgo real y testear el comportamiento esperado (recortando también los tests de detalle que ya tenga), sin documentación, comentarios ni tests de relleno. Las reglas propias del proyecto van en `AGENTS.proyecto.md`, que la plantilla le pide leer; si se usa un `CLAUDE.md`, sumarle también `@AGENTS.proyecto.md`. Si existe un `pendiente.md` en la raíz, la IA lo mantiene como lista viva de lo que queda por hacer.
- **`AGENTS-apoyo-estudio.md`** — para consultas puntuales mientras se estudia por cuenta propia: la IA responde en base a las fuentes de la carpeta (PDFs, apuntes, código), citándolas, y avisa cuando recurre a información externa. En `apoyo-estudio.md`, que crea y mantiene ella, guarda el mapa de fuentes, las dudas recurrentes y las preferencias.
- **`AGENTS-memoria.md`** — para retomar una conversación en cualquier sesión sin volver a explicar todo. La IA recuerda solo los temas que uno elige, los guarda en `memoria.md`, que crea y mantiene ella, y avisa en una línea cada vez que lo cambia. Conviene usar git, para recuperar algo borrado de más, y un repositorio privado si hay datos personales.
