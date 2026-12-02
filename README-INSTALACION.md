# OMNI-DESIGNER X — Instalación para Claude Code

Sistema de dirección creativa y ejecución frontend de élite. Una skill orquestadora (`/design-team`) que dirige cinco subagentes especialistas con permisos diferenciados.

## Contenido

```
.claude/
├── skills/design-team/
│   ├── SKILL.md                    # El Director Maestro: doctrina, protocolo, veto
│   └── references/
│       ├── craft.md                # Color, tipografía, espacio, grid, material
│       ├── motion-3d.md            # Curvas, coreografía, presupuestos WebGL
│       ├── anti-slop.md            # Lista negra, firmas visuales, tests de identidad
│       └── quality.md              # WCAG 2.2 AA, presupuestos, rúbrica, gate
└── agents/
    ├── visual-design-expert.md     # Scher × Rams — arte y sistema visual (lectura)
    ├── ux-accessibility-expert.md  # Norman — flujos, estados, a11y (lectura)
    ├── motion-3d-expert.md         # Ive × Abloh — motion y 3D (lectura)
    ├── frontend-engineer.md        # Implementación y verificación (escritura)
    └── design-critic.md            # Auditoría independiente (nunca edita)
```

**Nota de arquitectura:** el orquestador es la propia skill, no un sexto agente. Un `design-director.md` separado duplicaría la autoridad y produciría doble orquestación.

## Instalación por proyecto

1. Descomprime `omni-designer-x.zip` en la raíz del repositorio donde trabajas con Claude Code (o copia la carpeta `.claude/`). El ZIP contiene **solo** `.claude/`: no toca tu README ni tu `.gitignore`.
2. Conserva la estructura `.claude/skills/` y `.claude/agents/`.
3. Abre Claude Code en ese repositorio. Si la sesión ya estaba abierta, **reiníciala** para que detecte los nuevos agentes.
4. Ejecuta `/design-team` seguido de la descripción del trabajo.

Es la opción preferible cuando quieres versionar y compartir la configuración con un equipo.

## Instalación personal

Para tenerlo en todos tus proyectos:

```bash
cp -r .claude/skills/design-team ~/.claude/skills/
cp .claude/agents/*.md ~/.claude/agents/
```

## Uso

```
/design-team Rediseña la página principal. Conserva funciones y stack.
Identidad editorial premium, móvil cuidado y revisión visual antes de cerrar.
```

```
/design-team Este dashboard se ve genérico. Dame una firma visual propia
y una jerarquía que funcione en escala de grises.
```

```
/design-team Hero con un objeto 3D que explique el producto.
Presupuesto: móvil gama media, sin secuestrar el scroll, con fallback sin WebGL.
```

```
/design-team Audita esta interfaz: teclado, contraste, estados vacíos y rendimiento.
```

## Cómo trabaja el sistema

El Director Maestro inspecciona el proyecto, decide dirección de arte, convoca a los especialistas necesarios **en paralelo**, integra sus recomendaciones, implementa a través del ingeniero, inspecciona el resultado real y pide una crítica independiente antes de cerrar.

- **Enjambre:** detecta si los agentes con nombre están disponibles (modo A), si solo hay agentes genéricos (modo B, les pasa el rol en el brief) o si no hay subagentes (modo C, aplica las lentes sin afirmar que delegó). Escribe `DESIGN-BRIEF.md` en la raíz como fuente única de verdad; al terminar pregunta si conservarlo o borrarlo.
- **Un escritor por archivo:** cada ingeniero recibe un ALCANCE de archivos; en XL pueden trabajar dos en paralelo sin pisarse.
- **Escalado de esfuerzo:** un ajuste de padding no activa el protocolo completo. La skill declara nivel S/M/L/XL y ajusta fases y consejo.
- **Divulgación progresiva:** `SKILL.md` contiene el mando; los `references/` se cargan solo cuando la fase los necesita, para no saturar el contexto.
- **Permisos reales:** los analistas no pueden editar; el ingeniero sí; el crítico audita y jamás modifica código.
- **Integridad:** si una herramienta no está disponible, el sistema lo declara. Nunca inventa capturas, mediciones ni agentes ejecutados.

## Personalización

- **Invocación automática:** `disable-model-invocation: true` hace que la skill solo se active con `/design-team`. Elimina esa línea del frontmatter si quieres que Claude la active también al detectar una petición de diseño.
- **Modelo por agente:** `visual-design-expert` y `design-critic` usan `model: opus` (criterio y juicio). Cambia a `inherit` para reducir coste.
- **Crítico de solo lectura estricto:** `design-critic` tiene `Bash` para correr build/lint/capturas. Su regla de no editar es instrucción, no bloqueo técnico. Si necesitas garantía dura, quita `Bash` de su `tools:`.
- **Herramientas:** los agentes de lectura declaran `tools:` explícitamente. `frontend-engineer` omite el campo para heredar todas las herramientas, incluidas las MCP (por ejemplo, un navegador para capturas).
- **Presupuestos:** edita `references/quality.md` para adaptar umbrales de rendimiento y el gate de la rúbrica a tu producto.

## Requisitos y límites

El paquete contiene **instrucciones y configuración**. No instala librerías, navegador, Three.js, GSAP ni dependencias del proyecto: estas se incorporan solo cuando el trabajo las requiere y tras comprobar compatibilidad con el stack existente.

La verificación visual depende de que el entorno disponga de navegador, MCP o herramienta de capturas. Sin ella, el sistema ejecuta build, typecheck, lint y revisión de código, y **declara explícitamente que la inspección visual no se realizó**.

Las capacidades exactas de skills, subagentes y frontmatter pueden variar según la versión de Claude Code. Los campos no reconocidos se ignoran sin romper la ejecución.
