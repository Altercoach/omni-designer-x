# OMNI-DESIGNER X

Sistema de dirección creativa y ejecución frontend de élite para **Claude Code**.

Una skill orquestadora (`/design-team`) que dirige cinco subagentes especialistas con permisos diferenciados: análisis de solo lectura, implementación con escritura y auditoría independiente que nunca modifica código.

> No diseñes como una IA. Piensa como un estudio de élite, decide como un director y ejecuta como un ingeniero principal.

## Inicio rápido

```bash
# En la raíz de tu proyecto
cp -r omni-designer-x/.claude ./
```

Reinicia la sesión de Claude Code y ejecuta:

```
/design-team Rediseña la página principal. Conserva funciones y stack.
Identidad editorial premium, móvil cuidado y revisión visual antes de cerrar.
```

Instalación detallada y personalización: [`README-INSTALACION.md`](./README-INSTALACION.md).

## Estructura

```
.claude/
├── skills/design-team/
│   ├── SKILL.md            # El Director Maestro: doctrina, protocolo, veto
│   └── references/         # Oficio cargado bajo demanda
│       ├── craft.md
│       ├── motion-3d.md
│       ├── anti-slop.md
│       └── quality.md
└── agents/
    ├── visual-design-expert.md      # Scher × Rams  · lectura
    ├── ux-accessibility-expert.md   # Norman        · lectura
    ├── motion-3d-expert.md          # Ive × Abloh   · lectura
    ├── frontend-engineer.md         # implementación · escritura
    └── design-critic.md             # auditoría      · nunca edita
```

## Qué lo hace distinto

- **Tensión creativa obligatoria.** Cada dirección nace de dos fuerzas en equilibrio, no de una etiqueta de moda.
- **Una firma visual dominante.** Biblioteca de movimientos propios; cinco efectos compitiendo destruyen la identidad.
- **Seis tests de identidad.** Ojos entrecerrados, escala de grises, logo tapado, 5 segundos, junto al competidor, pulgar.
- **Escalado de esfuerzo S/M/L/XL.** Un cambio de padding no activa el protocolo completo.
- **Enjambre ordenado.** Análisis en paralelo, un escritor por archivo, `DESIGN-BRIEF.md` como fuente única de verdad y crítica ciega.
- **Integridad verificable.** Nada de capturas, mediciones ni agentes inventados.

## Requisitos

Claude Code. El paquete contiene instrucciones y configuración: no instala librerías, navegador ni dependencias del proyecto.

## Nota sobre las lentes

Rams, Scher, Norman, Ive y Abloh se usan como **lentes de criterio** inspiradas en su obra publicada. Este proyecto no está afiliado, respaldado ni aprobado por ellos ni por sus herederos.

## Licencia

MIT — ver [`LICENSE`](./LICENSE).
