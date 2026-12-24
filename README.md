# TEBL

**Asistencia, adelantos y pagos de una cuadrilla de trabajo, en un solo lugar.**

Página web, app Android y automatización para una pequeña empresa que paga por día trabajado. Está en uso real.

[![Resumen de TEBL](capturas/01-resumen.png)](https://pollo98-alt.github.io/)

▶ [**Ver el video en mi portafolio**](https://pollo98-alt.github.io/) · Descargar: [demostración](TEBL-demo.mp4), [aviso](TEBL-aviso.mp4)

> Todas las personas, montos y comprobantes de estas imágenes y videos son **ficticios**. El código es privado
> porque el sistema maneja datos reales de trabajadores.

## El problema

Una empresa chica anota en un cuaderno quién vino, a quién se le adelantó plata y cuánto se pagó. Al final de la
semana nadie está seguro de cuánto se le debe a cada persona.

TEBL responde tres preguntas: **quién vino, cuánto se debe y qué ya se pagó.**

## Qué hace

| | |
|---|---|
| **Asistencia** | Se marca a diario desde el teléfono, con recordatorios a la hora que se configure. En la web se corrige cualquier día del mes. |
| **Saldo automático** | Días trabajados × la tarifa vigente ese día, menos adelantos y pagos. |
| **Comprobantes** | Se sube la foto o el PDF de una transferencia. El sistema lee monto, fecha y destinatario, encuentra al trabajador y pide confirmar. |
| **Pagos por revisar** | Lo dudoso (repetido, monto que no cuadra, persona no encontrada) no se registra solo: espera a una persona. |
| **Reportes** | Por período y por trabajador, en Excel o PDF. |
| **Asistente e informes con IA** | Preguntas sobre los datos en lenguaje natural e informes semanales y mensuales. |

## Pantallas

| Asistencia del mes | Cuenta de cada trabajador |
|---|---|
| ![Asistencia](capturas/02-asistencia.png) | ![Ficha del trabajador](capturas/04-ficha.png) |

| Gráficos del mes | Confirmar un comprobante |
|---|---|
| ![Gráficos](capturas/07-graficos.png) | ![Comprobante](capturas/08-comprobante-2.png) |

La web en el teléfono:

<p>
  <img src="capturas/10-movil-resumen.png" width="30%" alt="Resumen en el teléfono">
  <img src="capturas/11-movil-asistencia.png" width="30%" alt="Asistencia en el teléfono">
  <img src="capturas/12-movil-trabajadores.png" width="30%" alt="Trabajadores en el teléfono">
</p>

## Cómo está construido

```mermaid
flowchart LR
  A[App Android] -->|API con token| W[Web Next.js]
  N[Navegador] --> W
  W --> R[Reglas de dinero]
  R --> S[(Supabase<br/>Postgres con RLS)]
  W -->|comprobante| O[n8n]
  O -->|si las reglas no bastan| G[Gemini]
  W -->|informes| H[Hugging Face]
```

| Parte | Tecnologías |
|---|---|
| Web | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Recharts |
| Datos | Supabase: Postgres con RLS, Auth y Storage privado |
| Android | Kotlin, Jetpack Compose |
| Automatización | n8n en un servidor propio |
| IA | Gemini (asistente y lectura de comprobantes), Hugging Face (texto de los informes) |
| Pruebas | Vitest, Playwright, Stryker, JUnit |

## Decisiones técnicas

**Las reglas de dinero viven en un solo lugar.** La app Android no calcula saldos: los pide a la API. Así no hay dos
versiones del cálculo que puedan dar resultados distintos.

**No se puede pagar sobre un saldo viejo.** Cada trabajador tiene una versión que cambia con cualquier movimiento. Un
pago solo entra si la versión sigue siendo la misma con que se calculó el saldo; si no, se pide revisar.

**La base de datos es la última defensa.** Los permisos están en Postgres (RLS), no solo en las pantallas. Quien toma
asistencia puede marcar solo el día de hoy y los tres anteriores, y no puede registrar pagos.

**Nada se borra.** Pagos y adelantos no se editan ni se eliminan: se anulan con un motivo y queda registrado quién y
cuándo.

**La IA no toca el dinero.** El asistente solo dispone de consultas fijas de lectura. En los informes, las cifras las
calcula el servidor y se verifican los números del texto antes de mostrarlo.

**Lo que lee la máquina, lo confirma una persona.** Los datos de cada comprobante se validan de nuevo en el servidor y
se confirman antes de guardarse.

## Pruebas

| Tipo | Casos |
|---|---|
| Unitarias, web | 663 |
| Unitarias, Android | 238 |
| Integración, contra una base Postgres local | 145 |
| De punta a punta, en un navegador real | 43 |

Las de integración prueban los permisos de cada rol, la concurrencia de los pagos y la anulación de movimientos.

## Sobre la demostración

Se grabó con el sistema real corriendo en un entorno local. La lectura del comprobante y la respuesta del asistente
usan servicios simulados, los mismos de las pruebas automáticas.
