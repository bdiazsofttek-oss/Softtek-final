# Integración de funcionalidades en develop

Fecha: 2026-12-08. Solicitada por Brandon. Destino: develop del repositorio bdiazsofttek-oss/Softtek-final. Rama de preparación: integration/develop-all-20261208, creada desde 73bc30ed.

## Alcance y procedencia

La comparación de las 25 ramas vigentes del original mostró que develop ya incluía nuestra PWA 2916218b y la mayoría de los cambios del equipo. Se integran los historiales todavía pendientes para que cada una de esas ramas sea ancestro de develop.

| Funcionalidades                                                      | Procedencia y conciliación                                                                                                                                                                                                 |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mesas, plano 2D/3D, pedidos, cuentas, cobros demo, cocina y reservas | feat/PWA-improvement, incluida en el develop de partida. Se conservan las fichas de mesa y la fase05.                                                                                                                      |
| Propietarios, jerarquía del equipo y PostgreSQL                      | feature/deployment-infrastructure y feature/team-environment, incluidas en develop.                                                                                                                                        |
| Inventario, agotados, corte de caja y reportes de servicio           | Cambios del equipo ya integrados en develop, incluidos en su regresión.                                                                                                                                                    |
| Página digital, GrapesJS, widgets y propuestas de IA                 | Ramas de page-builder ya incorporadas. La revisión 46b00153 tiene un parche equivalente en 867349dd; se concilia su historial sin duplicar el diseño.                                                                      |
| Directorio, fichas públicas, reservas y landing /business            | Ramas de Pública y business ya integradas en develop.                                                                                                                                                                      |
| Visión, ocupación, grabaciones y estado de mesas en Gestión          | Ramas de visión y claude/project-thread ya incorporadas. La comprobación automática usa observaciones sintéticas.                                                                                                          |
| Arranque, migraciones y permisos de la API en contenedor             | Se fusiona claude/project-thread-3t3sdz en 6daa4d6d, incluidas sus guías de hosting.                                                                                                                                       |
| Diseño de Gestión                                                    | feat/pb-06.1-gemini-schema conciliada en ffd635bc; integracion/demo-unificada en 12b21041. Se conserva la estructura actual del Resumen, navegación y accesibilidad; se incorporan colores compatibles e icono de la demo. |

master es una beta 0.2 con Node/SQLite y Vite, sin ancestro común con el monorepo actual. Su README y BETA.md describen flujos que ya tienen implementación en Next/FastAPI: administración, pedidos, cocina, cobro demo, reservas, cuenta de cliente, visión guiada, alertas, reportes, publicación y PWA. Se conserva como historial de esa versión; no se restaura services/api ni el antiguo POS sobre la arquitectura actual.

Pública empaqueta DM Sans e Inter con la aplicación. Se retira el enlace externo que bloqueaba lint. La regresión de la landing comprueba el carrusel, la vuelta al directorio y las fuentes locales en móvil y escritorio.

La regresión de simulación detectó que el rediseño había dejado fuera los paneles de mesas y cocina y el acceso Nuevo pedido de Resumen. fc654091 los recupera con los estilos actuales, conserva la apertura del compositor y bloquea nuevos pedidos sin conexión. El panel cuenta el estado Libre del catálogo; la limpieza y los bloqueos se consultan en Mesas.

La última actualización del original durante la comprobación llevó claude/project-thread-3t3sdz a 94b63de2. Se incorporó en 7c011d04: guías de hosting actualizadas y siete pruebas de aislamiento por restaurante. La conciliación mantiene las fuentes empaquetadas, que resuelven la advertencia sin desactivar la regla de lint.

También se incluyen 771ed5be y 6b300893, publicados durante el cierre: actualizan el uso de main para hosting y el formato de las guías. Solo cambian documentación. El código funcional comprobado es el mismo de add26650; develop continúa como rama de integración y no se publica sobre main en esta tarea.

## Compatibilidad de bases PWA anteriores

Infraestructura insertó 0006_money_cents y 0007_restaurant_owner antes de floor_0006, que ya se había publicado en PWA. Alembic no ejecuta nuevos ancestros al actualizar una base que ya registra floor_0006 o una revisión posterior. Además, los pagos de esa PWA podían usar INTEGER en PostgreSQL.

La regresión reproduce ese esquema en bases temporales desde floor_0006 y kitchen_0014. Antes de corregirlo, upgrade head dejaba ausente el índice que impide dos propietarios activos por restaurante.

La nueva revisión integration_0018, posterior a inventory_0017, crea ese índice cuando falta y amplía los cuatro importes monetarios a BIGINT en PostgreSQL cuando corresponde. Las bases nuevas mantienen sus tipos e índice existentes. No se cambian IDs de revisiones anteriores ni se vuelven a cargar fixtures. La regresión comprueba conservación de usuarios, contraseñas e importes, rechazo de un propietario activo duplicado y repetición de la actualización. Está incluida también en la suite PostgreSQL de CI.

Antes de actualizar una instalación existente, respalda su base y verifica el destino de DATABASE_URL. Desde la raíz:

```powershell
uv run --directory services --locked --no-sync alembic heads
uv run --directory services --locked --no-sync alembic current
uv run --directory services --locked --no-sync alembic upgrade head
uv run --directory services --locked --no-sync alembic check
```

Este trabajo no aplica migraciones a Neon ni a la base local habitual. Las pruebas usan bases temporales. Los proveedores de IA/correo, cobros reales y la inferencia con cámara requieren su validación específica.

## Validación

- Node: 43 pruebas correctas.
- Python local: 277 correctas y 91 omitidas por condiciones del entorno, principalmente PostgreSQL optativo. Las siete pruebas de aislamiento añadidas después también pasan.
- Migración de bases PWA y propietarios: ocho regresiones correctas; un solo head, integration_0018.
- Contratos: cuatro comprobaciones OpenAPI/eventos correctas.
- Visión sin cámara: 60 pruebas correctas con dependencias temporales de imágenes y dos pruebas optativas contra FastAPI omitidas. La regresión de navegador comprueba también el visor y su aislamiento por restaurante.
- Navegador: regresión general de 95 pruebas correcta. Después de recuperar Resumen pasaron sus 19 recorridos junto con beta; el ajuste final del conteo pasó cuatro comprobaciones de API y de presentación en 360/768/1440 px.
- Simulación: seis recorridos correctos después de recuperar los paneles; su comprobación visual se repitió correctamente después del ajuste final del conteo.
- Tipos, lint de ambos frontends y Ruff correctos. Compilaciones normales de ambas aplicaciones y perfiles E2E/simulación correctas. Formato de las correcciones propias comprobado; capturas revisadas.
- GitHub Actions sobre 32878265: los tres jobs de [CI #38](https://github.com/Kamus-Ac/Softtek-final/actions/runs/48113091118) pasaron, incluidos 368 tests Python con PostgreSQL real, frontends/E2E e imagen Docker con migración y permisos de roles separados. Los commits posteriores de Resumen y las últimas pruebas de aislamiento se comprobaron localmente y generan una nueva ejecución al publicarse.

La propuesta para el develop original está en el [PR #18](https://github.com/Kamus-Ac/Softtek-final/pull/18), desde bdiaz/integration-develop-20261208. La integración en el fork se publica en develop. Los cambios posteriores deben partir de develop y volver a ella mediante su integración comprobada. El trabajo restante del plan de Gestión conserva sus tareas pendientes.

## Sincronización del 2026-12-09

Se incorporan los 25 commits nuevos del original hasta main a6c57462, que incluye develop 9e65a3af. La integración conserva el historial previo del fork e incluye las 32 ramas originales como ancestros. Los nueve conflictos de componentes, estilos y pruebas se concilian con el diseño vigente del original. Este ya había portado integration_0018, las fuentes locales y los paneles de Resumen desde nuestra propuesta anterior.

Las novedades incluyen el rediseño operativo de Gestión, la portada de Zomak System y el acceso en /acceso, el directorio Zomak-Go adaptable y la ocupación compartida entre lista y planos 2D/3D, con próximas reservas. Se copian al fork las seis ramas nuevas: claude/project-thread-i04iy6, claude/project-thread-mcepcs, claude/project-thread-n6y4gs, claude/project-thread-qmzocr, claude/project-thread-xkkyhd y management-ui-refresh. main avanza al original; develop conserva además nuestros commits. feat/PWA-improvement ya contiene todos los commits de su rama original y conserva su avance propio. No se sobrescriben historiales.

La comprobación del directorio en 360 px detectó un desbordamiento horizontal de nueve píxeles: el carrusel extendía su margen 24 px cuando la página solo tenía 15 px de separación. Pública comparte ahora esa separación mediante --public-gutter. Se añaden regresiones del ancho de la página y los carruseles en 360, 520, 600, 768 y 1440 px.

Comprobaciones locales: 44 pruebas Node y 285 pruebas Python correctas; 91 pruebas Python omitidas por condiciones del entorno, principalmente PostgreSQL optativo. Lint de ambas aplicaciones y Ruff correctos. Alembic conserva un único head, integration_0018. La [CI del original a6c57462](https://github.com/Kamus-Ac/Softtek-final/actions/runs/48277992138) pasó backend con PostgreSQL, frontends/E2E e imagen Docker. Esa ejecución precede al ajuste del margen y sus nuevas regresiones.

Después del ajuste pasan las siete pruebas de directorio y landing sobre la simulación compilada. Ambas aplicaciones compilan con comprobación de tipos. El recorrido adicional en Edge verifica portada, acceso, paneles de Resumen y ficha pública en 360 y 1440 px, además de las diez mesas y los planos 2D/3D en escritorio, sin errores de página.

El arranque usa npm.cmd run simulation desde develop, conserva services/data/gestion-simulation.sqlite y publica Gestión en 5184, Pública en 5185 y la API en 3151. No se inicializa ni modifica la base habitual de desarrollo para esta comprobación.
