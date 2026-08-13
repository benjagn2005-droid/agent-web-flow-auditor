# Agent Web Flow Auditor

Una capa mínima de configuración y protocolo para que un coding agent intente un objetivo real dentro de una aplicación web mediante [Playwright CLI](https://playwright.dev/agent-cli/). No incluye código de automatización, un test runner, un framework de QA, backend ni una Skill propia: Playwright CLI y sus Skills oficiales son herramientas externas.

## Qué hace

Le da al agente una URL, un objetivo, criterios de éxito observables, credenciales opcionales y límites de acción. El agente recorre la interfaz visible con Playwright CLI e intenta completar el objetivo dentro de esos límites.

Al terminar, puede dejar evidencia de la ejecución:

- recorrido realizado;
- estado final (`COMPLETED`, `COMPLETED_WITH_FRICTION` o `BLOCKED`);
- screenshots de estados relevantes;
- trace de Playwright;
- un reporte basado únicamente en lo observado.

Cada auditoría es una ejecución puntual. Los resultados se generan localmente y no forman parte de este repositorio.

## Qué no hace

- No reemplaza un proceso completo de QA, pruebas automatizadas ni user testing.
- No garantiza encontrar todos los problemas ni demuestra que una web sea buena o mala.
- No establece cómo se comportarán todos los usuarios ni el impacto comercial de una observación.
- No es pentesting ni busca vulnerabilidades de ciberseguridad.
- No debe usarse para sortear autenticación, CAPTCHA, 2FA ni ningún otro mecanismo de seguridad.

Usalo únicamente sobre sitios y flujos para los que tengas autorización.

## Requisitos

- Un coding agent compatible, como Codex, Claude Code, GitHub Copilot o equivalente, con acceso a la carpeta clonada.
- Node.js 20 o superior y npm para la instalación global recomendada de Playwright CLI. Verificá con `node --version` y `npm --version`.
- [Playwright CLI](https://playwright.dev/agent-cli/installation).
- Un navegador compatible instalado por Playwright CLI.
- Las [Skills oficiales de Playwright CLI](https://playwright.dev/agent-cli/skills) disponibles para el agente cuando éste las soporte.

Instalación y verificación recomendadas:

```bash
npm install -g @playwright/cli@latest
playwright-cli --help
playwright-cli install-browser
playwright-cli install --skills
```

El navegador se puede descargar automáticamente en el primer uso; `install-browser` permite hacerlo explícitamente. En Linux, usá `playwright-cli install-browser --with-deps` sólo si faltan dependencias del sistema. Si tu versión del CLI o agente difiere, revisá `playwright-cli --help` y la documentación oficial enlazada antes de continuar.

## Quick Start

1. Cloná este repositorio:

   ```bash
   git clone https://github.com/<tu-usuario>/agent-web-flow-auditor.git
   cd agent-web-flow-auditor
   ```

2. Abrí la carpeta con Codex, Claude Code u otro coding agent compatible y pedile que lea este `README.md`.
3. Instalá o verificá Playwright CLI, el navegador y las Skills oficiales con los comandos de la sección anterior.
4. Copiá la configuración de ejemplo (PowerShell):

   ```powershell
   Copy-Item audit-input.example.yaml audit-input.yaml
   ```

   En macOS o Linux: `cp audit-input.example.yaml audit-input.yaml`.

5. Editá `audit-input.yaml`: completá `url`, `objective`, `success_criteria` y los límites de acción.
6. Sólo si el flujo necesita credenciales, creá el archivo local (PowerShell):

   ```powershell
   Copy-Item .env.example .env
   ```

   En macOS o Linux: `cp .env.example .env`.

   Completá `.env` localmente. Nunca lo subas ni lo commitees.
7. Pedile al agente que ejecute la auditoría respetando la configuración y que guarde resultados en `runs/<run-id>/`.
8. Revisá el reporte, los screenshots y el trace antes de sacar conclusiones.

## Prompt sugerido

> Leé `README.md`. Ayudame a configurar `audit-input.yaml` para mi web y después ejecutá la auditoría utilizando Playwright CLI. Seguí las reglas del repositorio, documentá únicamente lo observado y generá screenshots, trace y reporte.

## Configuración

`audit-input.example.yaml` es una plantilla genérica. Copiala como `audit-input.yaml` y usá ese archivo local como única autoridad para:

- URL objetivo;
- resultado que el agente debe intentar conseguir;
- criterios de éxito observables;
- credenciales opcionales por variables de entorno;
- autorización explícita para un envío final;
- acciones permitidas y prohibidas;
- notas estrictamente necesarias.

Para credenciales, `.env.example` define sólo los nombres de variables:

```env
AUDIT_USERNAME=
AUDIT_PASSWORD=
```

Copialo como `.env`, cargá valores únicamente en tu máquina y referencialos desde `audit-input.yaml`. Ni `.env` ni `audit-input.yaml` deben versionarse.

## Protocolo de ejecución

El agente debe:

1. Leer la configuración sin copiar credenciales en notas, nombres de archivos, screenshots ni reporte.
2. Iniciar una sesión nueva de Playwright CLI y tracing antes del recorrido.
3. Operar la interfaz visible usando snapshots y los refs actuales; volver a observar después de cada acción relevante.
4. Actuar sólo dentro de `allowed_actions` y no realizar ninguna acción irreversible salvo que `allow_final_submission: true` la autorice expresamente.
5. Guardar screenshots sólo de estados relevantes, detener el trace al finalizar y generar `runs/<run-id>/report.md` desde `REPORT_TEMPLATE.md`.
6. Si no puede avanzar, hacer como máximo un intento de recuperación razonable. Si el impedimento persiste, detenerse y registrar `BLOCKED` con evidencia.

No debe leer previamente el código fuente del sitio para guiar el recorrido, inyectar JavaScript, modificar el DOM, cookies, almacenamiento, requests, responses o mocks, ni forzar estados mediante DevTools. No debe fabricar evidencia ni reenviar una ejecución para hacer que el resultado parezca distinto.

## Resultados locales

Una ejecución puede usar esta estructura local:

```text
runs/<run-id>/
├── report.md
├── trace.zip
└── screenshots/
    ├── 01-start.png
    └── 99-end-state.png
```

Los nombres y la cantidad de screenshots dependen de los estados realmente alcanzados. No recrees un estado después para producir una captura. `runs/`, `.playwright-cli/`, traces, videos, sesiones y archivos de configuración privados están ignorados por Git.

## Reporte y límites de evidencia

Usá `REPORT_TEMPLATE.md` para el reporte. Para cada hallazgo, separá **Observed** (hechos visibles y verificables) de **Interpretation** (conclusión limitada sobre el objetivo). Marcá cada criterio como `PASS`, `FAIL` o `NOT REACHED` y enlazá la evidencia disponible.

Un trace respalda el recorrido de una ejecución, no una afirmación universal sobre el producto o sus usuarios. Revisá que el trace abra correctamente en Playwright Trace Viewer y documentá cualquier limitación.

## Licencia y dependencias

El contenido propio de este repositorio se distribuye bajo [MIT](LICENSE). Playwright CLI, sus Skills y sus navegadores son dependencias externas con sus propias licencias; este repositorio no copia ni redistribuye código de Playwright.
