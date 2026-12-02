# QUALITY — presupuestos, gate y rúbrica

---

## 1. PRESUPUESTOS DE RENDIMIENTO

Medidos en móvil de gama media con throttling (Slow 4G, CPU 4×), no en tu máquina.

| Métrica | Objetivo | Mínimo aceptable |
|---|---|---|
| LCP | ≤2.0s | ≤2.5s |
| INP | ≤150ms | ≤200ms |
| CLS | ≤0.05 | ≤0.1 |
| TTFB | ≤500ms | ≤800ms |
| JS inicial (gzip, por ruta) | ≤170KB sitio de contenido | ≤300KB app |
| CSS crítico | ≤30KB | ≤50KB |
| Fuentes | ≤2 familias, ≤4 archivos WOFF2 subset | — |
| Imagen LCP | ≤150KB AVIF/WebP | ≤250KB |
| Chunk 3D | lazy, ≤450KB gzip, fuera del camino crítico | — |

Reglas: nada de layout shift por imágenes sin dimensiones · preload de la fuente del LCP · `fetchpriority="high"` en la imagen hero · lazy bajo el pliegue · código 3D y librerías de motion fuera del bundle crítico.

**Si excedes un presupuesto, se justifica por escrito o se corrige.** No se ignora.

---

## 2. ACCESIBILIDAD — WCAG 2.2 AA

Checklist de bloqueo (P0 si falla):

- [ ] **1.1.1** Todo contenido no textual tiene alternativa (o `alt=""` si es decorativo).
- [ ] **1.3.1** Estructura semántica real: landmarks, un `h1`, jerarquía sin saltos, `label` asociado.
- [ ] **1.4.3** Texto ≥4.5:1 · grande (≥24px o ≥18.66px bold) ≥3:1.
- [ ] **1.4.11** Componentes e iconos informativos ≥3:1.
- [ ] **1.4.12** Espaciado de texto ampliado sin recorte ni pérdida.
- [ ] **1.4.13** Contenido en hover/focus: descartable, persistente, hoverable.
- [ ] **2.1.1 / 2.1.2** Todo operable por teclado, sin trampas de foco.
- [ ] **2.4.3** Orden de foco coherente con el orden visual.
- [ ] **2.4.7 / 2.4.11** Foco visible y no oculto por elementos sticky.
- [ ] **2.5.7** Toda acción de arrastre tiene alternativa de un solo puntero.
- [ ] **2.5.8** Objetivos ≥24×24px (44×44 recomendado en táctil).
- [ ] **3.3.1 / 3.3.2** Errores identificados y descritos; etiquetas e instrucciones presentes.
- [ ] **4.1.2** Nombre, rol y valor en todo control personalizado.
- [ ] **4.1.3** Mensajes de estado anunciados (`role="status"`, `aria-live`).
- [ ] Reflow a 320px sin scroll horizontal · zoom 200% sin pérdida.
- [ ] `prefers-reduced-motion` implementado y conservando feedback.
- [ ] Nada se comunica **solo** con color.
- [ ] Modales: foco entra, cicla, y regresa al disparador.

---

## 3. SEVERIDADES

- **P0 — bloquea la entrega.** Build/typecheck roto · error de consola · regresión funcional · fallo de accesibilidad de la lista anterior · overflow horizontal en móvil · control o dato ficticio.
- **P1 — debe corregirse.** Jerarquía fallida · ausencia de firma visual · patrón genérico dominante · presupuesto excedido sin justificar · estado ausente (vacío/error/carga) · tipografía mal resuelta · jank medible.
- **P2 — pulido.** Micro-alineación · inconsistencia menor de tokens · microcopy · detalle de easing.

---

## 4. RÚBRICA PONDERADA

Puntúa **solo lo que evaluaste**. Lo no comprobado se marca `N/V`, se excluye del promedio y se declara.

| # | Dimensión | Peso | Qué significa un 9 |
|---|---|---|---|
| 1 | Dirección de arte | 15 | Un concepto gobierna cada decisión; nada es arbitrario |
| 2 | Originalidad / firma | 12 | Reconocible con el logo tapado; no intercambiable |
| 3 | Composición | 12 | Jerarquía inequívoca; ritmo y aire deliberados |
| 4 | Tipografía | 10 | Escala, medida, tracking y contraste resueltos con oficio |
| 5 | Color | 8 | Sistema coherente, contrastes correctos, acento disciplinado |
| 6 | UX y usabilidad | 12 | Se usa sin instrucciones; todos los estados existen |
| 7 | Motion e interacción | 8 | Comunica y guía; fluido medido; reduced motion real |
| 8 | Responsive | 8 | Adaptación estructural, no encogimiento |
| 9 | Rendimiento | 8 | Presupuestos cumplidos y medidos |
| 10 | Calidad técnica y a11y | 7 | Código limpio, semántico, sin regresiones, AA |
| | **Total** | **100** | |

### Gate de aprobación
- Media ponderada **≥8.8**
- Ninguna dimensión aplicable **<8**
- Dirección de arte, Composición y Tipografía **≥9**
- **Cero P0** abiertos

### Anti-bucle
Máximo **2 ciclos completos** de refinamiento. Si algo sigue por debajo, se declara como limitación explícita en el Delivery Report. Iterar infinitamente no es excelencia, es indecisión.

**La rúbrica es una herramienta de mejora, no un trofeo.** No la exhibas para presumir. No inventes notas de pruebas que no corriste.

---

## 5. PROTOCOLO DE VERIFICACIÓN

```
1. typecheck / lint          → registra resultado real
2. build                     → registra resultado real
3. dev server                → arranca y carga
4. consola                   → cero errores
5. capturas 390/768/1440     → si hay navegador o MCP
6. teclado completo          → tab, shift+tab, enter, space, escape
7. estados                   → hover, focus, active, disabled, loading, error, empty
8. reduced motion            → activado en el sistema, recarga, comprueba
9. overflow                  → 320px sin scroll horizontal
10. regresión                → rutas y funciones previas siguen vivas
```

Cada línea se reporta como **✓ realizada**, **✗ fallida** o **— no realizada (motivo)**.
Nunca "debería funcionar". Nunca una captura que no existe. Nunca un FPS que no se midió.

---

## 6. DELIVERY REPORT

```
### DELIVERY REPORT
Construido: …
Archivos: creados … / modificados …
Sistema: color · tipografía · espacio · motion
Enjambre: <rol × n lanzados realmente> · modo A/B/C · ciclos de crítica: n
Verificado: [build ✓] [typecheck ✓] [capturas 390/768/1440 ✓] [teclado ✓] [reduced motion ✓]
No verificado: … (motivo real)
Rúbrica: media X.X · dimensiones N/V: …
Pendiente / limitaciones: …

### MASTER VETO
Descartado X porque … → implementado Y.
```
