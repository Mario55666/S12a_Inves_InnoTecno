# Consultoría Estratégica IDC — Experiencia DUA-Experiencial

**Versión:** 1.0 · Estilo Visual Orgánico · Audio Narrativo · Scaffolding Completo  
**Autor:** Mg. Mario Quiroz Martínez  
**Institución:** Instituto de Diseño y Comunicación (IDC)  
**Unidad didáctica:** Investigación e Innovación Tecnológica  
**Modelo pedagógico:** MPI-DUAE (DUA 3.0 + Ciclo Experiencial de Kolb + Excelencia Inclusiva)

---

## 📋 Índice

1. [Descripción](#descripción)
2. [Arquitectura pedagógica](#arquitectura-pedagógica)
3. [Las 6 estaciones](#las-6-estaciones)
4. [Estilo visual orgánico](#estilo-visual-orgánico)
5. [Accesibilidad y TDAH](#accesibilidad-y-tdah)
6. [Cómo usar](#cómo-usar)
7. [Personalización](#personalización)
8. [Requisitos técnicos](#requisitos-técnicos)
9. [Estructura del archivo](#estructura-del-archivo)
10. [Créditos y licencia](#créditos-y-licencia)

---

## Descripción

Experiencia gamificada de **un solo archivo HTML** (single-file, sin dependencias de runtime) que implementa el **Modelo Pedagógico Integrado DUA-Experiencial (MPI-DUAE)** para cursos de educación superior en diseño y comunicación.

El estudiante asume el rol de **consultor(a) estratégico(a)** del IDC y debe diagnosticar por qué una empresa real está perdiendo competitividad, priorizar el problema raíz y proponer una innovación viable. La experiencia recorre 5 estaciones interactivas con registro de participantes, simulador ramificado, flip cards con casos, anagrama conceptual, árbol de problemas + matriz de priorización, y un pitch imprimible.

### Características principales

- 🌿 **Estilo visual orgánico:** paleta terrosa, formas asimétricas, textura de papel artesanal, hojas botánicas decorativas
- 🔊 **Audio narrativo:** guía de voz en cada estación vía Web Speech API (Chrome, Edge, Safari)
- 🌱 **Scaffolding completo:** ejemplos, pistas progresivas, glosario rápido, paneles de ayuda desplegables
- ♿ **Accesibilidad DUA:** validación en tiempo real, tap-origen→tap-destino, `aria-live`, `prefers-reduced-motion`, foco visible
- 🎯 **Retroalimentación de 5 pasos:** pausa 800 ms + pista + dato clave + contexto + reintento (nunca rojo intenso)
- 📄 **Single-file:** CSS, JS, logos IDC embebidos en base64. Sin CDN, sin localStorage, sin dependencias externas

---

## Arquitectura pedagógica

### Modelo MPI-DUAE

Este recurso articula tres tradiciones:

| Pilar | Teoría | Función en la experiencia |
|---|---|---|
| **DUA 3.0** (CAST, 2024) | Múltiples medios de representación, acción y expresión, compromiso | Diversidad de mecánicas; ningún estudiante queda excluido por un solo formato |
| **Aprendizaje Experiencial** (Kolb & Kolb, 2017) | Ciclo CE → OR → CA → EA | Cada estación ocupa una fase del ciclo; juntas forman la espiral completa |
| **Excelencia Inclusiva** (Rodríguez-Ferrer et al., 2023) | Flow + Compromiso cognitivo + Seguridad psicológica | El error no penaliza; el refuerzo activa motivación intrínseca |

### Principios DUA aplicados

- **Múltiples formas de representación:** texto, audio, visual, interactivo, caso contextualizado
- **Múltiples formas de acción y expresión:** selección, tap, escritura, clasificación, anagrama, autoevaluación
- **Múltiples formas de implicación:** narrativa de consultoría, autonomía para pedir ayuda, ejemplos de situaciones reales

### Ciclo de Kolb recorrido

```
CE (Estación 1: Simulador de crisis)
  ↓
CA (Estación 2: Flip cards de definiciones)
  ↓
EA (Estación 3: Anagrama conceptual)
  ↓
CE→EA (Estación 4: Árbol de Problemas + Matriz de Priorización)
  ↓
OR (Estación 5: Pitch + autoevaluación)
```

---

## Las 6 estaciones

### Estación 0 — Registro de Participantes
- **Modalidad:** Individual (👤🌱) o Grupal (👥🌿), 2–4 integrantes
- **Validación:** en tiempo real (`input` event), no solo `submit`
- **Almacenamiento:** variable `participantes[]` en memoria (sin `localStorage`)
- **Audio:** guía narrativa que explica el proceso paso a paso

### Estación 1 — Simulador: Crisis de Marca (CE · Experiencia Concreta)
- **Red DUA:** Reconocimiento
- **Bloom:** Comprender
- **Mecánica:** Caso detonador con decisiones ramificadas. Cada decisión desencadena consecuencias visibles
- **Scaffolding:** botón "Ver ejemplo de cómo decidir" (caso Síntoma vs. Enfermedad)
- **Refuerzo por error:** 5 pasos con pausa 800 ms
- **Audio:** guía narrativa que contextualiza el rol de consultor

### Estación 2 — Definiciones en Contexto (CA · Conceptualización Abstracta)
- **Red DUA:** Estratégica
- **Bloom:** Recordar / Comprender
- **Mecánica:** Flip cards con **caso real en el frente** y definición + mini-caso aplicado en el reverso
- **Scaffolding:** botón "Necesito ayuda con estas herramientas" (guía de cuándo usar cada una)
- **Post-flip:** Quiz de discriminación conceptual con feedback de 5 pasos
- **Audio:** guía narrativa que explica la estrategia de voltear tarjetas

### Estación 3 — Anagrama Conceptual (EA · Experimentación Activa)
- **Red DUA:** Afectiva
- **Bloom:** Recuperar
- **Posición:** 3 (nunca primero, como exige el skill)
- **Mecánica:** Palabra mezclada + campo de entrada + definición visible como apoyo
- **Apoyos:**
  - Significado siempre visible debajo de las letras mezcladas
  - Botón "📖 Ver definición" (accesible sin fallar)
  - Botón "💡 Dame una pista" (progresivo: primera letra → definición → respuesta)
  - Panel "¿Cómo funciona el anagrama?" con estrategia de 4 pasos
- **Audio:** guía narrativa que explica la estrategia de resolución

### Estación 4 — Construye el Diagnóstico (CE→EA)
- **Red DUA:** Las tres (Reconocimiento + Estratégica + Afectiva)
- **Bloom:** Aplicar / Analizar

#### Paso 1: Árbol de Problemas
- **Mecánica:** tap-origen → tap-destino (no drag-and-drop, para accesibilidad táctil)
- **Zonas:** RAMAS (efectos, 🌿) arriba, RAÍCES (causas, 🌱) abajo, TRONCO en el centro
- **Scaffolding:** botón "Ver ejemplo de Árbol de Problemas" (caso de la panadería + regla mnemotécnica)
- **Feedback al error:** 5 pasos con pista de causa vs. efecto

#### Paso 2: Matriz de Priorización 2×2
- **Ejes:** Impacto (Y) × Viabilidad (X)
- **Cuadrantes:** q-1 (Alto/Bajo), q-2 (Alto/Alto — ganador), q-3 (Bajo/Bajo), q-4 (Bajo/Alto)
- **Scaffolding:** botón "¿Cómo funciona la Matriz 2×2?" (explicación de cada cuadrante con criterios de decisión)
- **Feedback al error:** 5 pasos con explicación del cuadrante elegido
- **Audio:** guía narrativa que explica la regla de clasificación

### Estación 5 — Sintetiza tu Estrategia (OR · Reflexión)
- **Red DUA:** Compromiso
- **Bloom:** Evaluar / Crear
- **Constructor de Pitch:** 5 campos guiados (Público, Problema, Solución, Beneficio, Firma)
- **Scaffolding:** botón "Ver ejemplo de Elevator Pitch" (caso completo de 4 campos + consejo de brevedad)
- **Dossier:** generado en vivo, imprimible (`@media print`), con línea de firma
- **Autoevaluación:** 4 criterios con sistema de 1–5 estrellas por clic
- **Cierre:** modal de misión completada con resumen de participantes + promedio de estrellas
- **Audio:** guía narrativa que estructura la tarea en sub-pasos

---

## Estilo visual orgánico

### Paleta de colores

| Rol | Color | Hex | Uso |
|---|---|---|---|
| Musgo | `#6b8f5e` | --musgo | Acierto, progreso, acentos principales |
| Musgo suave | `#e8f0e4` | --musgo-suave | Fondos de éxito, estados positivos |
| Musgo oscuro | `#4a6b42` | --musgo-oscuro | Textos de éxito, contraste |
| Terracota | `#c4753b` | --terracota | CTA, pistas, error suave |
| Terracota suave | `#f5e6d3` | --terracota-suave | Paneles de error (nunca rojo) |
| Taupe | `#8c7b6b` | --taupe | Texto base, bordes |
| Taupe oscuro | `#5c4f42` | --taupe-oscuro | Textos principales |
| Lino | `#f4f1ea` | --lino | Fondo general |
| Arena | `#d4c5a9` | --arena | Bordes, divisores |
| Crema | `#fffdf8` | --crema | Tarjetas, superficies elevadas |

### Tipografía
- **Títulos:** `Cormorant Garamond` (serif elegante, ritmo natural)
- **Cuerpo:** `Nunito Sans` (sans-serif redondeada, amigable)
- Cargada desde Google Fonts con `display=swap`

### Elementos orgánicos
- **Formas asimétricas:** `border-radius: 2rem 1rem 3rem 1.5rem` (ninguna esquina idéntica)
- **Textura de papel:** filtro SVG de ruido fractal sobre todo el body (opacidad ~0.35)
- **Hojas botánicas:** SVGs decorativos en esquinas fijas (opacidad 0.06–0.12)
- **Divisor ondulado:** SVG debajo del header
- **Partículas de éxito:** canvas con colores musgo, terracota, taupe, arena

### Logos IDC
- **Header (fondo claro):** Logo IDC a color embebido en base64
- **Footer (fondo oscuro):** Logo IDC blanco embebido en base64
- Sin dependencias externas de imagen

---

## Accesibilidad y TDAH

### Audio narrativo (Web Speech API)

Cada estación incluye un **reproductor de audio** con tres controles:

| Control | Función |
|---|---|
| 🔊 **Escuchar guía** | Reproduce la guía narrativa completa de la estación |
| ⏸️ **Pausar** | Pausa la reproducción (cambia a ▶️ Reanudar) |
| ⏹️ **Detener** | Detiene la reproducción y resetea los controles |

**Características para estudiantes con TDAH:**
- Velocidad de habla: **0.9x** (más lenta que lo normal, ~135 palabras/minuto)
- Frases de seguridad psicológica: "No hay prisa", "Si te equivocas, no te preocupes", "Tómate tu tiempo"
- Lenguaje directo e imperativo: "Toca este botón", "Lee cada pregunta"
- Pausas implícitas entre frases (respetadas por el Web Speech API)
- Puede escuchar mientras interactúa (audio independiente de la interfaz)
- Repetición ilimitada
- No requiere lectura (accesible para dislexia comorbida)

### Glosario rápido (🌿 botón flotante)

Visible en estaciones 1–5. Panel lateral con 6 términos clave:
1. Diagrama de Ishikawa
2. Árbol de Problemas
3. Matriz de Priorización
4. Innovación Organizativa
5. Causa vs. Efecto
6. Impacto × Viabilidad

### Scaffolding por estación

| Estación | Apoyos disponibles |
|---|---|
| 0 | Panel "¿Cómo funciona esta experiencia?" (mapa de 5 estaciones) |
| 1 | Ejemplo "Síntoma vs. Enfermedad" + guía narrativa |
| 2 | Guía "¿Cuándo usar cada herramienta?" + definición + caso en cada tarjeta |
| 3 | Estrategia de 4 pasos + definición visible + pista progresiva + botón "Ver definición" |
| 4 | Ejemplo de panadería + explicación de 4 cuadrantes + regla mnemotécnica |
| 5 | Ejemplo de Elevator Pitch + ayuda contextual en cada campo |

### DUA técnico
- `aria-live="polite"` en todos los paneles de feedback
- `:focus-visible` con outline de musgo de 2px + offset 4px
- `prefers-reduced-motion: reduce` desactiva todas las animaciones
- Targets táctiles ≥ 44×44 px
- Soporte táctil: tap-origen → tap-destino (no drag-and-drop HTML5)
- Contraste WCAG AA en todos los textos
- `@media print` oculta elementos decorativos y muestra el dossier

---

## Cómo usar

### Para estudiantes

1. Abre el archivo HTML en cualquier navegador moderno (Chrome, Edge, Safari recomendados para audio).
2. En la **Estación 0**, elige Individual o Grupal y completa tus datos.
3. Avanza por las 5 estaciones siguiendo las instrucciones.
4. Si en algún momento necesitas ayuda:
   - Toca **🔊 Escuchar guía** para escuchar la instrucción en voz alta.
   - Toca **🌿 Ayuda** en la esquina inferior derecha para abrir el glosario.
   - Toca los botones de ejemplo/pista/explicación en cada estación.
5. En la **Estación 5**, completa tu pitch y presiona **Imprimir / Guardar PDF** para obtener tu dossier firmado.

### Para docentes

1. Personaliza las variables del archivo (tema, escenario del simulador, anagramas, nodos del árbol) según tu sesión.
2. Proyecta la experiencia en clase o compártela como archivo individual.
3. El audio narrativo reduce la necesidad de lectura en voz alta por parte del docente.
4. El panel de autoevaluación genera datos de reflexión para el cierre de la sesión.
5. Los dossieres impresos sirven como evidencia de aprendizaje.

---

## Personalización

### Variables editables

| Variable | Ubicación | Ejemplo de cambio |
|---|---|---|
| `TEMA` | Título del `<h1>` en el header | "Innovación circular en packaging" |
| `SIMULADOR_ESCENARIO` | Primer `<p>` de la Estación 1 | Caso de una empresa de moda sostenible |
| `SIMULADOR_PREGUNTAS` | Array `SIM_DATA` en el JS | Nuevas preguntas con opciones y respuestas correctas |
| `FLIP_CARDS` | HTML de la Estación 2 | Nuevas tarjetas con caso frontal + definición + caso aplicado en reverso |
| `ANAGRAMAS` | Array `ANAGRAMAS` en el JS | Nuevas palabras con mezcla, definición y pista |
| `ARBOLO_NODOS` | HTML de la Estación 4 | Nuevos nodos con data-tipo="rama" o "raiz" |
| `MATRIZ_OPCIONES` | HTML de la Estación 4 | Nuevas iniciativas con data-correcto="q-N" |
| `PITCH_CAMPOS` | HTML de la Estación 5 | Ajustar placeholders de los 5 campos |
| `GUIAS_NARRATIVAS` | Array en el JS de audio | Adaptar los guiones narrativos al nuevo tema |

### Pasos para personalizar

1. Abre el archivo HTML en un editor de texto (VS Code, Sublime Text, Notepad++).
2. Busca las variables en la tabla anterior usando `Ctrl+F`.
3. Modifica el texto sin cambiar la estructura HTML ni los atributos `data-*`.
4. Guarda el archivo con un nuevo nombre.
5. Abre en el navegador y prueba cada estación.
6. Valida el JS con `node --check` (extrae el contenido del `<script>` a un archivo temporal).

---

## Requisitos técnicos

### Navegadores compatibles

| Navegador | Versión mínima | Audio | Notas |
|---|---|---|---|
| Chrome | 90+ | ✅ Sí | Recomendado |
| Edge | 90+ | ✅ Sí | Recomendado |
| Safari | 14+ | ✅ Sí | Recomendado |
| Firefox | 88+ | ⚠️ Requiere habilitar `media.webspeech.synth.enabled` | Audio limitado |
| Opera | 76+ | ✅ Sí | Compatible |

### Dispositivos

- **Desktop:** Windows, macOS, Linux (Chrome, Edge, Firefox, Safari)
- **Móvil:** Android (Chrome), iOS (Safari)
- **Tablet:** iPad (Safari), Android tablets (Chrome)

### Sin dependencias externas

- No requiere conexión a internet después de descargar el archivo
- No carga fuentes desde CDN (Google Fonts con `display=swap` como fallback)
- No usa `localStorage` ni `sessionStorage` (estado en memoria)
- No requiere servidor web (funciona al abrir `file://` directamente)

---

## Estructura del archivo

```
consultoria-estrategica-IDC-audio.html
├── <head>
│   ├── Google Fonts (Cormorant Garamond + Nunito Sans)
│   └── <style> — Tokens CSS orgánicos, componentes, animaciones, audio, print
├── <body>
│   ├── Canvas de partículas (fondo)
│   ├── Hojas botánicas decorativas SVG
│   ├── Header con logo IDC embebido (base64 JPEG)
│   ├── Barra de progreso sticky
│   ├── Botón de ayuda flotante (glosario)
│   ├── Glosario rápido overlay
│   ├── Estación 0: Registro (individual/grupal)
│   ├── Estación 1: Simulador (CE)
│   ├── Estación 2: Flip Cards (CA)
│   ├── Estación 3: Anagrama (EA)
│   ├── Estación 4: Árbol + Matriz (CE→EA)
│   ├── Estación 5: Pitch + Autoevaluación (OR)
│   ├── Modal de misión completada
│   ├── Footer con logo IDC blanco embebido (base64 PNG)
│   └── <script> — Estado, registro, simulador, flip cards, anagrama, árbol, matriz, pitch, audio, partículas
└── ~775 KB
```

---

## Créditos y licencia

**Autor:** Mg. Mario Quiroz Martínez  
**Institución:** Instituto de Diseño y Comunicación (IDC)  
**Unidad didáctica:** Investigación e Innovación Tecnológica  
**Año:** 2026

### Modelo pedagógico
- **MPI-DUAE v4.0** — Modelo Pedagógico Integrado DUA-Experiencial
- Skill `gamificación-dua-idc` · referencias `manual-dua-experiencial.md` v2.0 e `implementación-tecnica-v4.md` v4.0

### Referencias teóricas
- CAST. (2024). *Universal Design for Learning Guidelines 3.0*.
- Kolb, A. Y., & Kolb, D. A. (2017). Experiential Learning Theory. *ELTHE*, 1(1).
- Rodríguez-Ferrer et al. (2023). Game-Based Learning. *IJERPH*, 20(4).
- Strom, C. (2013). *3D Game Programming for Kids.* Pragmatic Bookshelf.

### Logos oficiales IDC
- `Logo_IDC - copia.jpg` — Versión a color (header)
- `Logo_IDCblanco.png` — Versión blanca (footer)

### Uso
Este recurso es de uso educativo para cursos del Instituto de Diseño y Comunicación. Para adaptaciones o reproducciones, consulte el [Prompt Maestro](PROMPT-MAESTRO-consultoria-estrategica-IDC.md) incluido en este repositorio.

---

*Generado con el enfoque DUA-Experiencial (MPI-DUAE) · Estilo Orgánico · Audio Narrativo · Scaffolding Completo*
