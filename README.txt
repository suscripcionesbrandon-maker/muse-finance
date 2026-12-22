# Muse Finance Web | MVP para Windows + iPhone

Esta es **una primera aplicación web instalable (PWA)**, no una app nativa iOS. Se entrega código funcional para registro local y llamadas documentadas a Google Sheets, pero **las llamadas OAuth/Sheets no pudieron probarse con tu cuenta** y pueden requerir resolver condiciones de Google Cloud. No simula movimientos. No hay integración con Muse de Meta, Apple Pay, OCR, voz ni notificaciones.

## Comprobarla en Windows
1. Extrae el archivo ZIP. Instala VS Code + la extensión Live Server, o desde una terminal en esta carpeta escribe `python -m http.server 8000` (necesitas Python). Abre `http://localhost:8000` en el navegador. También puedes visualizar `index.html` sin servidor, pero OAuth y la instalación PWA requieren un origen web correcto.
2. Agrega un movimiento en **Inicio** o **Movimientos**. Se guarda en `localStorage` del navegador. Puedes explorar **Estadísticas** y escribir `Ayer gasté 180 pesos en comida y 95 pesos en café` en **Asistente**. Confirma cada registro.
3. No guardes movimientos financieros reales en una PC compartida: el navegador no cifra los datos de esta aplicación por separado. No borres historial/datos del sitio mientras tengas movimientos pendientes.

## Publicar sin Mac usando GitHub Pages
1. Crea una cuenta en GitHub y un repositorio público nuevo llamado `muse-finance`. Evita incluir datos personales, tokens o contraseñas: los archivos públicos del repositorio son visibles.
2. Sube **el contenido extraído** (`index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`, `icon.svg`) a la raíz de la rama `main`.
3. En GitHub: **Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save**. Espera a que se publique la URL que te mostrará GitHub (habitualmente `https://TU_USUARIO.github.io/muse-finance/`). Activa **Enforce HTTPS** si aparece.
4. En el iPhone entra a esa URL con Safari > botón Compartir > **Añadir a pantalla de inicio**. Si se muestra la opción para abrir como app web, selecciónala.
5. Los movimientos locales en la PC no se copian automáticamente a iPhone. Para disponer de ellos en ambos, conecta la **misma Google Sheet** desde ambos dispositivos y sincroniza.

## Activar Google Sheets REAL (requiere tu autorización)
1. Visita Google Cloud Console, crea o elige un proyecto y habilita **Google Sheets API**.
2. En Google Auth Platform configura la pantalla de consentimiento y el permiso `https://www.googleapis.com/auth/spreadsheets`. En modo prueba registra el correo de Google que usarás en **Test users** si aplica.
3. Crea un **OAuth 2.0 Client ID de tipo Web application**, no de iOS. Agrega orígenes JavaScript autorizados **sin ruta**: `http://localhost:8000` para pruebas y `https://TU_USUARIO.github.io` para GitHub Pages. Guarda.
4. En la app > **Ajustes**, pega el Client ID (termina en `.apps.googleusercontent.com`) y pulsa **Guardar ID local**. Es un identificador público, NO el client secret.
5. Pulsa **Conectar cuenta Google** (ventana emergente de consentimiento), después **Crear hoja Muse Finance**. O indica un ID de hoja existente con pestaña MOVIMIENTOS y encabezados compatibles. La creación prepara las pestañas: MOVIMIENTOS, CATEGORÍAS, PRESUPUESTOS, RESUMEN MENSUAL, CONFIGURACIÓN; estas cuatro últimas quedan vacías en el MVP.
6. Crea un gasto; pulsa **Sincronizar ahora** y verifica que tenga un UUID en Google Sheets. Repite desde otro navegador conectado a la misma hoja. Google puede solicitar autorizar de nuevo cuando el token expire; la app **no** conserva tokens en storage.

## Seguridad y límites importantes
- El permiso `spreadsheets` da acceso de lectura y escritura a **todas** tus hojas de Google; úsalo solo en un proyecto y cuenta de confianza. Google recomienda permisos más limitados cuando el flujo lo permite; en una futura versión podremos restringirlo mediante un selector de archivo/Drive.
- `localStorage` no proporciona cifrado ni control de acceso por usuario; la copia local permanece al desconectar Google. No uses el MVP en dispositivo compartido. El navegador puede limpiar almacenamiento, por lo que exporta/verifica tus movimientos en Sheets.
- Sin Google, los movimientos quedan locales; al volver a conectar, sincroniza. Sincronización manual, al volver a estar online o tras guardar si existe token válido; iOS no garantiza ejecución en segundo plano.
- La deduplicación compara IDs antes de registrar, pero **no es transaccional**: múltiples clientes concurrentes pueden duplicar entradas. No edites manualmente un ID ni modifiques filas ya sincronizadas: la edición/borrado y conciliación se construirán en otra etapa. Ante conflicto de UUID se deja pendiente y no se pisa el dato remoto.
- La app **no** guarda presupuestos en Sheets todavía. Estadísticas computadas en el dispositivo: solo MXN, sin conversión.
- El servicio web para OAuth de Google es externo; no cargará si se usa sin conexión. El icono SVG debería funcionar en navegadores modernos, pero se recomendó añadir íconos PNG Apple Touch Icons para mayor compatibilidad; no están incluidos en este paquete.
- Costes: el código no usa APIs de IA de pago. GitHub Pages ofrece publicación de repositorios públicos en Free; Google Sheets API tiene cuotas y Google Cloud puede requerir verificaciones para publicar a otros usuarios.

## Pruebas recomendadas
- Manual: $125 Starbucks, MXN, Cafeterías; revisar total y sincronización.
- Sin conexión: crear compra, verificar pendiente; reconectar Google y sincronizar.
- Texto: dos gastos en una frase, confirmar y ver dos UUID independientes.
- Google Sheets: crear hoja, comprobar formato, importar registros desde otro dispositivo.
- Validación: importe cero, negativo, texto inválido y fechas inválidas no se registran.

## Próxima versión
OAuth con permisos por archivo, IndexedDB con migraciones, versiones y conflictos, CRUD desde Google Sheets, presupuestos sincronizados, OCR y voz según soporte de Safari, API/MCP con identidad propia, y automatización Wallet vía Atajos donde se permita.
