# Biblia de Auditoría de Sistemas — COBIT 2019

Aplicación web de **consulta rápida** (solo lectura) para auditoría de sistemas basada en la estructura pública de **COBIT 2019**. Permite buscar objetivos de gobierno y gestión, filtrar por dominio y palabra clave, y consultar fichas técnicas con numeral, objetivo de control, evidencias esperadas, pruebas recomendadas y riesgo asociado.

> **Alcance:** herramienta de referencia. No incluye módulos transaccionales, edición desde UI, generación de informes ni simuladores. El contenido es sintético/plausible y no sustituye las publicaciones oficiales de ISACA.

## Stack

- **React 18 + Vite + TypeScript** — SPA ligera, rápida de construir y desplegar.
- **Tailwind CSS** — estilos utilitarios, responsive mobile-first.
- **Vitest** — pruebas unitarias para la lógica de búsqueda/filtrado.
- **Datos en JSON/TS estructurado** (`src/data/cobitData.ts`) — sin backend, acorde al alcance de solo consulta.

## Requisitos

- Node.js 18+ (recomendado 20+)
- npm 9+

## Instalación y ejecución

```bash
# 1. Instalar dependencias
npm install

# 2. Ejecutar en desarrollo
npm run dev
```

La app quedará disponible en la URL que indique Vite (por defecto `http://localhost:5173`).

## Scripts

| Comando | Descripción |
|---|---|
| `npm run dev` | Levanta el servidor de desarrollo con HMR. |
| `npm run build` | Compila TypeScript y genera el build de producción en `dist/`. |
| `npm run preview` | Sirve localmente el build de producción. |
| `npm run test` | Ejecuta las pruebas unitarias (Vitest). |

## Estructura de carpetas

```text
COBIT2019/
├─ index.html
├─ package.json
├─ vite.config.ts
├─ tsconfig.json
├─ tailwind.config.js
├─ postcss.config.js
├─ README.md
└─ src/
   ├─ main.tsx                 # Punto de entrada React
   ├─ index.css                # Tailwind + estilos base
   ├─ App.tsx                  # Layout principal y estado de filtros
   ├─ types/
   │  └─ cobit.ts              # Modelo de datos (tipos)
   ├─ data/
   │  └─ cobitData.ts          # Seed: dominios, palabras clave y objetivos
   ├─ lib/
   │  └─ search.ts             # Lógica de búsqueda/filtrado (testeable)
   ├─ components/
   │  ├─ SearchBar.tsx         # Buscador con debounce (200 ms)
   │  ├─ DomainFilter.tsx      # Filtro por dominio EDM/APO/BAI/DSS/MEA
   │  ├─ KeywordIndex.tsx      # Índice interactivo de palabras clave
   │  └─ ObjectiveCard.tsx     # Ficha/tarjeta de referencia rápida
   └─ tests/
      └─ search.test.ts        # Pruebas mínimas de búsqueda/filtrado combinado
```

## Modelo de datos

El seed sigue el modelo sugerido (solo lectura):

- `domains`: `id`, `code` (EDM/APO/BAI/DSS/MEA), `name`.
- `objectives`: `id`, `domainId`, `code`, `name`, `purpose`, `controls[]`, `evidences[]`, `tests[]`, `risks[]`, `keywordIds[]`.
- `controls`: `id`, `objectiveId`, `code`, `description`.
- `evidences`: `id`, `objectiveId`, `name`, `type` (documento/registro/configuración/log/informe/acta).
- `tests`: `id`, `objectiveId`, `technique` (inspección/indagación/observación/re-ejecución/CAATs/analítica), `description`.
- `risks`: `id`, `objectiveId`, `description`.
- `keywords`: `id`, `term`.
- `objective_keyword`: relación N:M representada por `objective.keywordIds[]`.

Cada objetivo debe poder renderizar la ficha con **al menos 3 de los 5 campos** obligatorios (numeral, objetivo de control, evidencia, prueba, riesgo).

## Cómo añadir o modificar objetivos y palabras clave

Todo el contenido está en `src/data/cobitData.ts`.

### Añadir una palabra clave

1. Agregar un objeto en `keywords` con un `id` único y el `term`:
   ```ts
   { id: 'k-nueva', term: 'Nueva palabra clave' }
   ```
2. Referenciar su `id` en `keywordIds` de los objetivos relacionados.

### Añadir un objetivo

1. Ubicar el dominio (`domainId`) correcto (`d-edm`, `d-apo`, `d-bai`, `d-dss`, `d-mea`).
2. Agregar un objeto en `objectives` con la estructura completa:
   ```ts
   {
     id: 'obj-apo07',
     domainId: 'd-apo',
     code: 'APO07',
     name: 'Gestionar los recursos humanos',
     purpose: 'Asegurar personal competente y alineado a las necesidades de TI (máx. 2 líneas).',
     controls: [
       { id: 'c-apo07-01', objectiveId: 'obj-apo07', code: 'APO07.01', description: '...' }
     ],
     evidences: [
       { id: 'e-apo07-1', objectiveId: 'obj-apo07', name: '...', type: 'documento' }
     ],
     tests: [
       { id: 't-apo07-1', objectiveId: 'obj-apo07', technique: 'inspección', description: '...' }
     ],
     risks: [
       { id: 'r-apo07-1', objectiveId: 'obj-apo07', description: 'Riesgo concreto (máx. 2 líneas).' }
     ],
     keywordIds: ['k-roles', 'k-gobierno']
   }
   ```
3. Mantener `id` únicos y la relación `objectiveId` coherente.
4. Verificar con `npm run test` y `npm run build`.

### Convenciones de redacción

- **Objetivo de control** y **Riesgo**: máximo 2 líneas, concretos.
- **Evidencias**: viñetas cortas, tipo explícito.
- **Pruebas**: técnica + acción concreta (inspección, indagación, observación, re-ejecución, CAATs, analítica).
- **Contenido**: redacción sintética, sin copiar texto propietario de ISACA.

## Criterios de aceptación cubiertos

- Catálogo carga sin errores (10 objetivos seed).
- Búsqueda por código (ej. `APO12`, `DSS05.01`) lleva al detalle correcto.
- Filtros por dominio + palabra clave + texto se combinan (AND).
- Cada ficha muestra los 5 campos obligatorios (≥3 requeridos).
- Índice con 30 palabras clave (rango 15–50), clic filtra fichas vinculadas.
- Sin módulos transaccionales, sin informes, sin simuladores.

## Notas

- La búsqueda es instantánea en cliente con debounce de 200 ms.
- Los datos se cargan estáticamente; para ampliar el catálogo, edite el seed y reconstruya.
