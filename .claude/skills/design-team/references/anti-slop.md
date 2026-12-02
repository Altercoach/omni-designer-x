# ANTI-SLOP — identidad contra genérico

El fallo por defecto de la IA no es la fealdad: es la **corrección sin carácter**.
Este documento existe para que el resultado no pueda intercambiarse con el de otros diez productos.

---

## 1. LISTA NEGRA (prohibidos como decisión automática)

| Patrón | Por qué falla | Qué hacer en su lugar |
|---|---|---|
| Gradiente morado→azul | Firma visual de "producto generado" | Un acento quirúrgico sobre monocromo tintado; o gradiente derivado del color real de marca |
| Inter / Roboto / system-ui por defecto | Cero personalidad | Elige una familia con anatomía que diga algo del producto; justifica la elección |
| Hero centrado: título + subtítulo + 2 botones | Estructura de plantilla | Asimetría editorial, escala de póster, entrada lateral, imagen a sangre, o dato como protagonista |
| 3 tarjetas iguales con iconos intercambiables | No hay jerarquía de contenido | Bento asimétrico con una celda dominante, o lista editorial numerada |
| `rounded-2xl` + `shadow-lg` en todo | Material sin sistema | Un sistema de radios y ≤3 elevaciones con luz coherente |
| Glassmorphism generalizado | Sustituto de dirección de arte | Solo sobre contenido real que merezca verse, con contraste verificado |
| Bento grid sin lógica | Moda, no estructura | El tamaño de cada celda = importancia real del contenido |
| Misma animación de entrada en cada sección | Ruido temporal | Un lenguaje con jerarquía: qué se revela y qué simplemente está |
| Elementos flotantes decorativos | Rellenan, no comunican | Espacio negativo deliberado |
| Emojis como iconos de UI | Inconsistencia entre plataformas | Una familia de iconos con trazo constante |
| `lorem ipsum`, `href="#"`, botones muertos | Producto ficticio | Contenido real o estado explícito |

**No están prohibidos por sí mismos.** Están prohibidos **sin intención**. Si usas uno, escribe la razón en una línea.

---

## 2. BIBLIOTECA DE FIRMAS VISUALES

**Elige UNA dominante. Máximo dos de apoyo.** Una firma repetida con disciplina construye identidad; cinco efectos compitiendo la destruyen.

1. Tipografía como arquitectura: titulares a escala de póster que sangran el grid.
2. Índice lateral sticky con numeración editorial (`01 —`).
3. Retícula revelada: las líneas del grid como elemento gráfico visible.
4. Monocromo tintado + un acento quirúrgico en ≤10% de la superficie.
5. Cursor magnético con etiqueta contextual de acción.
6. Transición de máscara (`clip-path`) entre imágenes.
7. Scroll horizontal narrativo con pin, en una sola sección.
8. Bento asimétrico con celda protagonista 3×.
9. Un objeto 3D con material improbable (vidrio esmerilado + metal cepillado).
10. Grano de película uniforme en toda la superficie.
11. Datos con versalitas y numeración tabular, estilo ficha técnica.
12. Hairlines con etiquetas de sección tipo plano de ingeniería.
13. Fotografía en duotono de marca con recorte consistente.
14. Hover que revela metadata en la esquina, estilo archivo.
15. Footer como póster final a gran escala.
16. Estados vacíos ilustrados con la misma geometría del sistema.
17. Loading como progreso tipográfico con contador tabular.
18. Un solo eje diagonal que gobierna toda la composición.

---

## 3. TERRITORIOS (descriptores, no etiquetas)

Úsalos como punto de partida y **desvíalos un 3%**. Nunca los apliques tal cual.

- **Editorial suizo cálido** — grid 12, grotesk neutra + serif de titular, papel tintado L97%, acento bermellón, hairlines, numeración, foto a sangre.
- **Minimalismo cinemático** — negro L14%, un solo haz de luz, escala extrema, movimiento lento (700ms expo-out), silencio como material.
- **Archivo técnico** — mono para metadatos, cotas y anotaciones, plano cenital, azul cian único, densidad alta controlada.
- **Brutalismo contemporáneo** — bordes 0, contraste duro, tipografía masiva, un color plano saturado, retícula expuesta, cero sombras.
- **Lujo digital** — serif de alto contraste, espacio extremo, paleta de 3 tonos, fotografía macro, movimiento mínimo y lentísimo.
- **Orgánico espacial** — formas suaves, gradientes de un solo tono, profundidad real 3D, materiales translúcidos, física de resorte.
- **Neo-industrial** — gris grafito + amarillo señal, tipografía condensada, iconografía de sistema, feedback seco y rápido (120ms).
- **Comercio editorial** — producto como objeto de museo, ficha técnica como poesía, precio con numeración tabular, fondo papel.

---

## 4. LA REGLA DEL 3%

Toma la convención del sector y desvíala un 3% deliberado. No la destruyas: **recontextualízala**.
Parallax clásico → profundidad de campo real. Tabla de precios → ficha de archivo. Carrusel → scroll narrativo con pin. Formulario → conversación de una pregunta por pantalla.

El 3% es reconocible y propio. El 100% es inusable.

---

## 5. TESTS DE IDENTIDAD (aplicar en Fase 05)

- **Ojos entrecerrados** — difumina. ¿Sobrevive la jerarquía? ¿Hay un protagonista?
- **Escala de grises** — sin color, ¿la estructura aguanta? Si no, el color estaba tapando un fallo de composición.
- **Logo tapado** — ¿podría ser de cualquier otra marca? Entonces no hay firma.
- **5 segundos** — ¿qué es, para quién, qué hago ahora?
- **Junto al competidor** — pon la captura al lado de la referencia del sector. ¿Se distingue?
- **Pulgar** — a 390px, ¿todo se alcanza, se lee y se toca sin precisión?

Si fallan dos o más: **la dirección de arte no está terminada**. Vuelve a Fase 02, no a Fase 04.
