# Consultora Publicitaria IDC — Experiencia DUA

Aplicación web interactiva de una sola página (*single-page application*) diseñada como experiencia de aprendizaje experiencial bajo el marco del **Diseño Universal para el Aprendizaje (DUA)**. Está orientada a estudiantes y profesionales que desean desarrollar competencias en consultoría publicitaria a través de un recorrido gamificado de cinco estaciones.

---

## Descripción general

El recurso simula el proceso de una consultoría publicitaria real: desde el registro del equipo hasta la presentación de un *pitch* final con autoevaluación. Cada estación activa un momento distinto del ciclo experiencial (Kolb), promoviendo la reflexión, conceptualización, experimentación y aplicación concreta.

El diseño visual sigue una paleta orgánica (musgo, terracota, taupe, lino, crema) con tipografías Cormorant Garamond y Nunito Sans, decoración botánica SVG animada y partículas de fondo, lo que refuerza una estética cálida y accesible.

---

## Estructura de estaciones

| N.º | Estación | Tipo de actividad | Momento experiencial |
|-----|----------|-------------------|----------------------|
| 0 | Registro | Formulario individual o grupal | — |
| 1 | Simulador de diagnóstico | Quiz de opción múltiple con retroalimentación | Experiencia concreta (EC) |
| 2 | Conceptos clave | Tarjetas *flip* interactivas | Observación reflexiva (OR) |
| 3 | Anagrama publicitario | Juego de letras con tres términos (PUBLICIDAD, SEMIOTICA, SOSTENIBLE) | Conceptualización abstracta (CA) |
| 4 | Árbol de problemas y Matriz de priorización | Clasificación de nodos + selección Q2 (Impacto × Viabilidad) | Experimentación activa (EA) |
| 5 | Pitch de consultoría + Autoevaluación | Formulario estructurado + rúbrica de estrellas | Orquestación del resultado (OR) |

---

## Características técnicas

- **Tecnología**: HTML5 + CSS3 (variables CSS) + JavaScript vanilla (ES6+)
- **Sin dependencias externas de JS**: toda la lógica es nativa; solo se consume una fuente tipográfica vía Google Fonts
- **Responsive**: adaptación para pantallas menores de 640 px; soporte para `prefers-reduced-motion`
- **Accesibilidad**: roles ARIA en controles interactivos, etiquetas `aria-label`, `aria-live` en retroalimentación dinámica, mínimo de 44 × 44 px en áreas táctiles
- **Audio narrativo**: botones de guía por estación (síntesis de voz vía Web Speech API)
- **Impresión**: hoja de estilos `@media print` que oculta controles y preserva contenido académico
- **Barra de progreso sticky**: indica el avance entre estaciones
- **Glosario flotante**: panel deslizable con términos clave del ámbito publicitario
- **Modal de cierre**: resumen con puntaje promedio de autoevaluación y opción de imprimir el dossier

---

## Uso

1. Abrir el archivo `Consultoria_Publicitaria_IDC_mejorada.html` directamente en cualquier navegador moderno (Chrome, Firefox, Edge, Safari).
2. No requiere servidor web ni instalación de dependencias.
3. Completar el **registro** (Estación 0) indicando modalidad individual o grupal y los datos del participante.
4. Navegar por las estaciones usando los botones **Siguiente / Anterior**.
5. Al finalizar la Estación 5, pulsar **Finalizar y ver resumen** para obtener el puntaje de autoevaluación.
6. Usar el botón **Imprimir dossier** para generar un PDF imprimible del recorrido completo.

---

## Líneas de investigación IDC alineadas

El contenido temático se articula con las siguientes líneas de investigación del IDC:

- **Estrategias de publicidad digital**: análisis de canales, audiencias y métricas digitales
- **Innovación en publicidad interactiva**: formatos emergentes (QR, AR, contenido generativo)
- **Semiótica y comunicación visual**: estudio del signo en mensajes publicitarios
- **Sostenibilidad en comunicación**: publicidad responsable y prevención del *greenwashing*

---

## Contenido pedagógico destacado

- **Caso central**: agencia publicitaria tradicional que pierde relevancia por no investigar los canales digitales que usa su audiencia objetivo.
- **Árbol de problemas**: distinción entre ramas (efectos visibles) y raíces (causas profundas) con ejemplo mnemotécnico de la panadería.
- **Matriz de priorización**: cuadrantes Q1–Q4 según Impacto × Viabilidad para selección estratégica de iniciativas.
- **Elevator pitch**: modelo de 4 campos (público, problema, solución, beneficio medible) con ejemplos guía.
- **Autoevaluación**: rúbrica de 4 criterios — claridad del diagnóstico, alineación IDC, medibilidad del beneficio, persuasión y estructura.

---

## Identidad visual

| Token CSS | Valor hex | Uso principal |
|-----------|-----------|---------------|
| `--musgo` | `#6B8F5E` | Encabezado, botones primarios, nodos árbol |
| `--terracota` | `#C4753B` | Acentos, botones de pista, estrellas activas |
| `--taupe` | `#5C4F42` | Texto de cuerpo, fondos secundarios |
| `--lino` | `#F4F1EA` | Fondo base de la página |
| `--crema` | `#FFFDF8` | Tarjetas y superficies elevadas |

---

## Créditos

Desarrollado para el **IDC — Instituto de Diseño y Comunicación** como recurso educativo digital alineado con el marco DUA.  
Logo creado en Adobe Illustrator (2026). Tipografías: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) y [Nunito Sans](https://fonts.google.com/specimen/Nunito+Sans) vía Google Fonts.

---

## Licencia

Recurso de uso educativo interno del IDC. Para redistribución o adaptación, consultar con el equipo responsable del proyecto.
