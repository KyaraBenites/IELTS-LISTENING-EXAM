# Listening Studio V10 — KYA FAVORITOS

Colección nueva: 20 simulacros independientes KYA (lab-33 a lab-52), 40 preguntas por examen, cuatro partes, 800 preguntas y 80 MP3 nuevos. Se conservan los 32 mocks anteriores, las secciones aportadas, el material auténtico y el catálogo previo. Total: 52 mocks, 2.080 preguntas propias y 208 grabaciones sintéticas. Abre index.html y selecciona KYA FAVORITOS. Cada mock tiene tutor en español, transcripción, clave, fragmentos de audio y corrección. Los KYA usan formularios, selección múltiple, matching académico, notas y algunos ejercicios con disposición en tabla o resumen. Son prácticas abreviadas (aprox. 9,6–10,1 minutos de audio por nuevo mock); no son un examen oficial ni una dificultad Band 9 certificada. El formato oficial dura aproximadamente 30 minutos. El uso de voces sintéticas eSpeak limita el entrenamiento de acentos naturales. No es una garantía de nota.

## Instalación con todos los MP3 (edición completa)
Descomprime y abre index.html. No abras directamente el archivo dentro del ZIP. Mantén la carpeta audio junto a bank.js, audio-meta.js y mock.html. En GitHub Pages, sube todos los archivos y carpetas; utiliza Deploy from a branch → main → /(root) o el workflow de Actions, que detecta los 208 MP3 existentes. Recarga Ctrl+F5. No se requiere generar audio de nuevo. Cada parte cuenta con Abrir MP3 y Audios directos abre el archivo exacto. Si el navegador no permite reproducción local, sirve los archivos con `python -m http.server 8000` y abre http://localhost:8000. Puedes usar la voz de respaldo si tu navegador tiene instalada una voz inglesa.

## Edición nube ligera
1. Descomprime y sube el contenido a tu repositorio, incluida la carpeta oculta .github, tools y bank.json. Comprueba que existe .github/workflows/pages.yml; si el navegador oculta la carpeta, crea el archivo con Add file → Create new file y pega su contenido.
2. Settings → Pages → Source: GitHub Actions (NO Deploy from a branch para la edición ligera).
3. Actions → Listening Studio V10 - build audio and deploy → Run workflow. El flujo instala eSpeak y FFmpeg, genera los 208 MP3 e índices, verifica la integridad y publica todo. Solo se incluye una pista de muestra en la edición ligera; no podrás reproducir el resto hasta que el flujo haya terminado correctamente. El flujo no se ha ejecutado en la cuenta del usuario.
4. Abre la URL de Pages. Usa Audios directos para probar una grabación y el botón Abrir MP3 para abrir la ruta exacta. Si devuelve 404, verifica el despliegue y el número de archivos. No se han subido archivos desde ChatGPT a una nube externa; se generan y publican desde tu repositorio.
5. GitHub Pages puede ser público. No publiques material protegido sin autorización. Para estudio privado usa la edición completa localmente o alojamiento con autenticación.

## Estrategia KYA
- Part 1: lee qué unidad o dato exige cada hueco. No confundas una cotización inicial con la definitiva; escucha autocorrecciones, deletreo y referencias.
- Part 2: distingue finalidad, motivo y condición. En los apuntes usa el dato exacto sin repetir palabras impresas.
- Part 3: las opciones son posibles enfoques de investigación. Busca la razón del tutor; no basta con oír una palabra. Matching 26–30: identifica si una tarea está lista, requiere cambios, está descartada o depende de otra persona. Las letras pueden repetirse.
- Part 4: usa el contexto de la exposición para prever la categoría gramatical. Las introducciones y transiciones contienen información contextual que no necesariamente responde a ningún hueco. Sigue el orden de las preguntas.
- Practice: intenta sin pistas, corrige, escucha el fragmento y repite los errores. Exam mode: sin ayudas y una reproducción. El progreso anterior se conserva si usas el mismo origen web del navegador, salvo que se borren los datos locales. Los nuevos IDs no sustituyen a los anteriores.
- Las mayúsculas no son obligatorias. Se aceptan variantes registradas, no coincidencias aproximadas. El Band Score es orientativo.

## Fuentes de referencia para el diseño (no son los mocks inventados)
- Formato oficial: https://ielts.org/take-a-test/test-types/ielts-academic-test/ielts-academic-format-listening
- Cuadernillo de 33 páginas, matching pp. 18 y 22, plano p. 26: https://ielts.org/cdn/Sample-tests/ielts-listening-sample-tasks-2023.pdf
- Transcripción académica de selección múltiple: https://takeielts.britishcouncil.org/sites/default/files/%5Bdownloads%5D/ielts-listening-computer-delivered-multiple-choice-one-answer-transcript.pdf
- Transcripción de conferencia sobre learner persistence: https://takeielts.britishcouncil.org/sites/default/files/%5Bdownloads%5D/ielts-listening-computer-delivered-table-completion-transcript.pdf
- Práctica oficial: https://takeielts.britishcouncil.org/prepare/ielts-free-practice-mock-tests/academic/listening

## Verificación
`python tools/verify.py` comprueba 52 tests, 208 partes, 2.080 preguntas, claves, rutas e índices temporales. Se comprobó que los 32 mocks originales son idénticos en el banco. Pruebas Chromium con MP3 incrustados comprobaron reproducción y corrección de las cuatro partes del KYA 01, fragmentos y vista móvil. El despliegue real en GitHub no se ha probado; las fuentes de audio auténticas remotas conservan sus limitaciones anteriores.
