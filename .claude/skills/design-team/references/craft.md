# CRAFT — sistema visual ejecutable

Valores de partida profesionales. **Son puntos de origen razonados, no reglas universales**: ajústalos al concepto y declara por qué.

---

## 1. COLOR

### Arquitectura
Trabaja en **OKLCH** (uniformidad perceptual: mismo L = mismo brillo percibido entre tonos). Exporta HEX como fallback.

```css
:root {
  /* Neutros tintados hacia el tono de marca — nunca grises puros por defecto */
  --surface-0: oklch(98.5% 0.004 85);   /* fondo base */
  --surface-1: oklch(96%   0.006 85);   /* superficie elevada */
  --surface-2: oklch(93%   0.008 85);   /* separación */
  --border:    oklch(88%   0.008 85);
  --text-1:    oklch(22%   0.012 85);   /* principal */
  --text-2:    oklch(45%   0.010 85);   /* secundario */
  --text-3:    oklch(60%   0.008 85);   /* terciario / metadatos */

  --accent:      oklch(58% 0.18 32);
  --accent-hover:oklch(52% 0.19 32);
  --accent-soft: oklch(94% 0.04 32);

  --success: …; --warning: …; --danger: …; --info: …;
}
```

### Reglas
- **60 / 30 / 10**: dominante / secundario / acento. El acento ≤10% de la superficie visible.
- **Un acento.** Si necesitas dos, el segundo es semántico, no decorativo.
- Contraste: texto normal ≥4.5:1 · texto grande ≥3:1 · bordes de control e iconos informativos ≥3:1.
- **Dark mode no es inversión.** Sube la luminosidad de las superficies para simular elevación (las sombras no funcionan sobre oscuro), baja la saturación de los acentos (vibran sobre fondo oscuro), evita `#000` y `#fff` puros: texto en L≈92%, fondo en L≈14–18%.
- Verifica el acento sobre **todas** las superficies donde aparece, no solo sobre la base.
- Estados: hover ±6% L · active ±10% L · disabled 38% de opacidad **y** `cursor: not-allowed` **y** semántica real.

---

## 2. TIPOGRAFÍA

### Escala
Elige razón según densidad: `1.125` UI densa · `1.2` producto · `1.25` marketing · `1.333–1.5` editorial display.

```css
--text-xs:   clamp(0.75rem, 0.72rem + 0.15vw, 0.8125rem);
--text-sm:   clamp(0.875rem, 0.85rem + 0.15vw, 0.9375rem);
--text-base: clamp(1rem, 0.96rem + 0.2vw, 1.125rem);
--text-lg:   clamp(1.25rem, 1.15rem + 0.5vw, 1.5rem);
--text-xl:   clamp(1.75rem, 1.4rem + 1.5vw, 2.5rem);
--text-2xl:  clamp(2.5rem, 1.6rem + 4vw, 5rem);
--text-3xl:  clamp(3.5rem, 1.5rem + 8vw, 9rem);   /* display / póster */
```

### Line-height (inversamente proporcional al tamaño y a la medida)
| Uso | line-height |
|---|---|
| Display >64px | 0.92–1.02 |
| H1 40–64px | 1.05–1.15 |
| H2/H3 24–36px | 1.2–1.3 |
| Cuerpo | 1.5–1.65 |
| UI / labels | 1.3–1.4 |

### Tracking
- Display >32px: `-0.02em` a `-0.04em` (la tipografía grande viene espaciada para texto pequeño).
- Cuerpo: `0`.
- Versalitas / labels / eyebrow: `+0.06em` a `+0.12em`.
- Texto <13px: `+0.01em`.

### Medida y detalle
- Cuerpo **45–75 caracteres** (`max-width: 66ch`). Nunca >90ch.
- `text-wrap: balance` en titulares; `pretty` en párrafos.
- `font-variant-numeric: tabular-nums` en tablas, métricas, contadores y precios.
- `font-optical-sizing: auto` en fuentes variables.
- Contraste de peso mínimo **400↔600**; editorial `300↔700`.
- **Máximo 2 familias.** Empareja por contraste estructural (grotesk + serif, geométrica + humanista), no por parecido.
- WOFF2 subsetting, `font-display: swap`, fallback con `size-adjust` para evitar CLS, preload de la fuente del LCP.

---

## 3. ESPACIO Y GRID

Base **4px**. Escala: `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128 · 192`.

- Ritmo entre secciones: ≥96px desktop / ≥64px móvil. El aire es jerarquía.
- **Proximidad Gestalt**: lo relacionado va más junto que lo no relacionado. Si necesitas un divisor, primero prueba con espacio.
- Grid: 12 columnas desktop · 8 tablet · 4 móvil. Gutters 24/16.
- Ancho máximo: 1280–1440px app · 1120–1280px contenido editorial.
- **Alineación óptica > matemática**: comillas, viñetas y formas circulares se salen del margen para *parecer* alineadas.
- Breakpoints donde el contenido se rompe, no donde vive un iPhone concreto.
- `container queries` para componentes que viven en contextos de ancho variable.

---

## 4. JERARQUÍA

- Niveles adyacentes deben diferir en **≥1.5× de tamaño**, o **≥2 pasos de peso**, o **≥2 pasos de luminosidad**. Diferencias tímidas leen como error, no como jerarquía.
- **Un protagonista por viewport.** Escala del protagonista ≥3× la del elemento secundario.
- El CTA primario es visualmente único. El secundario es texto o contorno, nunca un segundo botón sólido compitiendo.
- Test: si al entrecerrar los ojos todo tiene el mismo peso, no hay diseño.

---

## 5. MATERIAL

- **Radios**: elige un sistema y respétalo. `0–2px` editorial/brutalista · `6–10px` producto · `14–20px` consumo suave. Máximo dos valores. Anidado: `r_interno = r_externo − padding`.
- **Bordes**: 1px hairline con color de borde del sistema. Preferible a una sombra para separar planos.
- **Elevación**: máximo 3 niveles, todos con la **misma dirección de luz** (convención: arriba, `0 1px 2px` + `0 8px 24px -8px`). Sombras apiladas sin lógica = ruido.
- **Textura**: grano uniforme al 2–4% de opacidad sobre toda la superficie, o nada. El grano parcial parece un error de exportación.
- **Glassmorphism**: solo si hay algo real detrás que merezca verse, y con contraste de texto verificado sobre el peor fondo posible.

---

## 6. IMAGEN E ICONOGRAFÍA

- Tratamiento consistente: mismo ratio de recorte, misma gradación de color, misma temperatura. Una foto desentonada rompe el sistema entero.
- `aspect-ratio` o `width`/`height` **siempre**. `srcset`/`sizes`. AVIF/WebP. `loading="lazy"` bajo el pliegue; `fetchpriority="high"` en la imagen del LCP.
- Art direction real con `<picture>`: en móvil cambia el **encuadre**, no solo el tamaño.
- Iconos: **una familia**, trazo constante (1.5px a 24px), tamaño óptico ajustado. **Emojis prohibidos como iconografía de UI.**

---

## 7. COMPONENTES

Todo componente interactivo define: `default · hover · focus-visible · active · disabled · loading · error · empty`.

- Foco: anillo de 2px con offset 2px, contraste ≥3:1 contra ambos fondos. Nunca `outline: none` sin reemplazo.
- Loading: skeleton con la **forma del contenido real**, no un spinner genérico centrado.
- Vacío: qué es esto + por qué está vacío + **acción para salir del vacío**.
- Error: qué pasó, en lenguaje humano + qué hacer ahora.
- Transiciones de estado sobre `transform`/`opacity`/`color`, ≤180ms.
