# MOTION & SPATIAL — lenguaje y presupuestos

---

## 1. TOKENS DE MOVIMIENTO

```css
:root {
  --ease-standard: cubic-bezier(0.2, 0.8, 0.2, 1);   /* movimiento dentro del mismo contexto */
  --ease-enter:    cubic-bezier(0.16, 1, 0.3, 1);    /* expo-out: entra rápido, se posa */
  --ease-exit:     cubic-bezier(0.7, 0, 0.84, 0);    /* expo-in: se va y no vuelve */
  --ease-emphasis: cubic-bezier(0.34, 1.56, 0.64, 1);/* overshoot controlado, uso puntual */

  --dur-micro:  120ms;  /* hover, color, foco */
  --dur-small:  200ms;  /* tooltip, chip, toggle */
  --dur-medium: 320ms;  /* dropdown, acordeón, tarjeta */
  --dur-large:  500ms;  /* modal, drawer, entrada de sección */
  --dur-scene:  700ms;  /* transición de página, reveal hero */

  --stagger: 40ms;      /* entre elementos de una lista */
}
```

### Heurísticas
- **Duración ∝ distancia y tamaño.** Un tooltip a 20px no tarda lo mismo que un drawer a 400px.
- **Entradas desaceleran, salidas aceleran.** Salir siempre más rápido que entrar (~70%).
- Lo continuo (marquee, rotación, progreso indeterminado) es **lineal**.
- `ease-in-out` para todo = interfaz sin carácter. Reservado para movimiento simétrico reversible.
- Stagger 30–60ms, **techo total 400ms**. Una lista de 20 elementos no se anima durante 2 segundos.
- Springs (Motion): UI `stiffness 180–260, damping 22–30, mass 0.8`; elementos grandes `stiffness 120, damping 20`.
- Cursor magnético: `lerp 0.12–0.2` por frame, `translate3d`, un solo `rAF` compartido.

---

## 2. REGLAS DE RENDIMIENTO

- **Solo `transform` y `opacity`.** `filter` con moderación (costoso en superficies grandes). Nunca `width/height/top/left/margin/box-shadow` animados.
- Cambios de layout → **FLIP** (First, Last, Invert, Play).
- `will-change` se aplica justo antes y **se retira al terminar**.
- Sin lecturas de layout dentro del bucle de animación (layout thrashing).
- Pausa fuera del viewport (`IntersectionObserver`) y con `document.hidden`.
- Un `requestAnimationFrame` por sistema, no uno por elemento.
- **No secuestres el scroll.** Smooth scroll solo si conserva teclado, anclas, buscar-en-página y barra del navegador. Prioriza `scroll-behavior` y scroll-driven animations nativas.
- Objetivo: frame ≤16.7ms (60fps) o ≤8.3ms (120fps). **Mide, no prometas.**

### `prefers-reduced-motion`
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
Además, en JS: desactiva parallax, pinning, autoplay, cursores personalizados y escena 3D animada. **Conserva el feedback esencial** (un cambio de estado sigue siendo visible). Reduced motion ≠ reduced clarity.

---

## 3. PATRONES DE COREOGRAFÍA

| Patrón | Especificación |
|---|---|
| Reveal de sección | `opacity 0→1` + `translateY 24px→0`, `--dur-large`, `--ease-enter`, trigger al 80% del viewport, **una vez** |
| Entrada de lista | stagger 40ms, techo 400ms, mismo easing |
| Máscara de imagen | `clip-path` wipe direccional, 600ms, `--ease-enter` |
| Sticky pin narrativo | **una sola sección** por página; altura ≤300vh; salida clara; desactivado en móvil si rompe el flujo |
| Cursor contextual | solo `@media (pointer: fine)`; etiqueta de acción; nunca sobre inputs de texto |
| Magnetic button | atracción ≤8px, retorno con spring, desactivado en táctil y reduced motion |
| Contador / dato | `tabular-nums`, animación de valor ≤800ms, valor final siempre accesible |
| Transición de página | salida 250ms `--ease-exit` → entrada 450ms `--ease-enter`; el elemento persistente ancla la continuidad |

**Un momento espectacular por recorrido.** El resto del movimiento es servicio.

---

## 4. 3D / WEBGL

### Decisión
Debe cumplir ≥1 función: identidad · explicar producto · profundidad narrativa · mejorar interacción · diferenciar · impacto emocional. Si no: fuera.

### Stack
Three.js / React Three Fiber + Drei · GLSL propio · Canvas 2D · CSS 3D · SVG animado.
**Elige uno.** No apiles GSAP + Motion + R3F + Lenis por deporte.

### Presupuestos
| Métrica | Móvil gama media | Desktop |
|---|---|---|
| Draw calls | ≤60 | ≤150 |
| Triángulos visibles | ≤150k | ≤500k |
| DPR | `min(devicePixelRatio, 1.5)` | `min(devicePixelRatio, 2)` |
| Texturas | ≤1024² | ≤2048² |
| Chunk 3D (gzip) | carga diferida | ≤450KB, lazy |
| Frame time | ≤16.7ms | ≤16.7ms |

### Técnicas obligatorias
- **Instancing** para repeticiones. Merge de geometrías estáticas.
- Compresión: **KTX2/Basis** para texturas, **Draco o Meshopt** para modelos.
- `frameloop="demand"` si la escena es estática; invalida solo cuando cambia algo.
- **Una** environment map (HDRI ≤1k) + **una** direccional. Contact shadows antes que shadow maps en tiempo real.
- Postprocesado: bloom/DOF solo en tier alto. Es lo primero que se cae.
- `dispose()` de geometrías, materiales, texturas y render targets al desmontar. Sin excepciones.
- Monta la escena **lazy** (intersection o interacción), nunca en el bundle crítico.

### Escalera de degradación
```
tier alto    → escena completa + postprocesado
tier medio   → escena sin postprocesado, DPR 1.5, menos partículas
tier bajo    → escena estática o vídeo/imagen secuencial
sin WebGL    → póster AVIF + gradiente/malla CSS + grano (debe seguir siendo hermoso)
reduced mot. → póster estático, sin autoplay
```
Detección: `WebGL2RenderingContext`, `navigator.hardwareConcurrency <= 4`, `navigator.deviceMemory <= 4`, `prefers-reduced-motion`, `matchMedia('(pointer: coarse)')`.

**La escena nunca bloquea el LCP ni el contenido.** El texto y la acción principal existen antes y sin ella.
