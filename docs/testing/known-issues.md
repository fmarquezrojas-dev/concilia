# Limitaciones y hallazgos conocidos

- **Límites de la devolución.** Solo se acreditan líneas originales completas. Las fracciones, descuentos libres, reembolsos automáticos y emisión real ante SUNAT quedan pendientes. Un resultado incierto conserva la reserva. Tras agotar los intentos de recuperación requiere intervención operativa.
- **Pendiente externo:** Mercado Pago sandbox no se ha verificado con cuenta test y URL publica autorizada. Un adaptador sintetico no demuestra checkout/webhook externo. Las cuentas de comercio y la cuenta de suscripciones de Concilia requieren verificación externa por separado.
- **Correo:** Mailpit confirma recepcion SMTP local. No se verifican llegada a buzones externos ni lectura.
- **Publicacion:** repositorio de demostracion, sin despliegue publico, carga productiva, clientes comerciales ni certificacion de seguridad.
- **Herramientas.** npm sigue avisando del fin de soporte de ESLint 9.
- **Pruebas.** Quedan pendientes la medición de cobertura y la configuración de Larastan.

## Fase 0 · 10 de diciembre de 2026 (Lima)

En `main`, el commit `c1e943d` pasó la instalación limpia. Composer informó 43 avisos en ocho paquetes y npm informó ocho resultados. La auditoría de npm también detuvo la construcción de la imagen de integración, antes del recorrido en Chrome. [Ejecución de GitHub Actions](https://github.com/fmarquezrojas-dev/concilia/actions/runs/48704229539)

La rama local `fix/fase-0-ci` corrigió las dependencias en `e84471d`. Laravel Framework y MCP son dependencias de la aplicación. Laravel también incorpora los paquetes afectados de Guzzle, CommonMark, Carbon y Symfony. En el frontend, ESLint incorpora `cross-spawn` y el analizador de TypeScript usa `minimatch`. Los dos se usan durante el desarrollo y la verificación de la imagen.

| Comprobación local desde los archivos de bloqueo | Resultado |
| --- | --- |
| `composer install`, `composer validate` y `composer audit` | Manifiesto y bloqueo válidos. Cero avisos. |
| `php vendor/bin/pint --test` y `./scripts/test-backend.ps1` | Formato correcto en 237 archivos. Pasaron 408 pruebas con 2.295 aserciones en PostgreSQL. |
| `npm ci --ignore-scripts`, `npm audit`, `npm run lint`, `npm test -- --maxWorkers=2` y `npm run build` | Cero avisos de seguridad. Pasaron lint, las 161 pruebas y la compilación. |
| `node scripts/run-integral-e2e.cjs` | Pasaron los recorridos en Chrome, la recuperación tras interrumpir Redis y el worker, y la comprobación de tres PDF. |
| Instalación limpia con Compose y `python scripts/verify-demo-install.py` | Se aplicaron las 23 migraciones en una base nueva. Pasaron el inicio de sesión y las consultas de la demostración. |

GitHub Actions verificó `main` en el commit `4e52a7d`. Pasaron `backend`, `frontend`, `integration` y `clean-install`. [Ver ejecución en main](https://github.com/fmarquezrojas-dev/concilia/actions/runs/48861840869)

Corregidos con evidencia: bypass local de Horizon (gate y regresion); Actualizar estado bloqueado al agotar cuota (regresion React); dependencia transitiva minimatch (override acotado y auditoria); fecha UTC del ejecutor E2E (ahora America/Lima). Los nombres facturly de infraestructura, cookies y claves de idempotencia se conservan intencionalmente.
