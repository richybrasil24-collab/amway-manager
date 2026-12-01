# AMWAY MANAGER PRO · Android 0.2.0

Esta versión lleva al APK el prototipo HTML completo aprobado, dentro de una aplicación Android mediante WebView.

## Secciones incluidas
- Inicio / Dashboard con ventas del mes, ganancia estimada, PV y meta mensual.
- Clientes, historial de compras y saldos.
- Inventario, costos, precios, PV, existencias y movimientos.
- Pedidos con cantidades mediante flechas, totales automáticos, PV, costo y ganancia.
- Pagos de contado, fiados y parciales; registro de entrega.
- Cuentas por cobrar e historial.
- Informes, exportación CSV, finanzas y respaldo/restauración JSON.

## Datos y privacidad
Los datos se guardan localmente en el almacenamiento del WebView en el teléfono. No hay sincronización automática con Google Drive en esta versión. Se recomienda descargar respaldos periódicos desde Configuración.

## Compilación
Requiere JDK 17, Gradle 8.9 y Android SDK 35. El flujo de GitHub Actions compila directamente desde la raíz del repositorio y publica `app-debug.apk` como artefacto.
