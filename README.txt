MIRROR BEAUTY - PANEL PRIVADO PWA
Ubicación: San Lorenzo, Paraguay.

ESTRUCTURA
Todos los archivos están directamente en la carpeta raíz. No hay subcarpetas.

ARCHIVOS
index.html          Interfaz y pantalla de bloqueo.
style.css           Diseño negro, blanco y plateado; incluye estilos de impresión.
app.js              Módulos, PIN, almacenamiento local, compresión de fotos y reportes.
manifest.json       Configuración instalable PWA.
sw.js               Caché de recursos para uso sin conexión.
icon-192.png        Icono PWA 192x192.
icon-512.png        Icono PWA 512x512.
mirror-beauty-flyer.png Imagen de identidad del salón.

ACCESO
PIN inicial: 2468. Cambiar desde Configuración > Cambiar PIN.
La pantalla de bloqueo aparece al iniciar una sesión nueva. El botón Bloquear cierra la sesión.

MÓDULOS
Servicios: alta, edición, pausa/activación y eliminación; nombre, categoría, duración y precio.
Trabajos realizados: alta, edición y eliminación; categorías Peinados, Cortes, Coloración y Manicura. Las fotos se redimensionan a un máximo de 1400 px y se convierten a JPEG en el dispositivo. El nombre de la clienta no es obligatorio ni se solicita.
Citas, clientes, inventario, caja y finanzas, personal y promociones.
Finanzas: filtros diario, semanal, mensual, todos o rango personalizado; impresión/Guardar como PDF y exportación CSV.
Configuración: cambio de PIN, exportación y restauración de respaldo JSON.

PUBLICACIÓN
Subir todos los archivos a la raíz del repositorio. Publicar con HTTPS. Abrir la URL publicada y agregar a pantalla de inicio desde el navegador compatible.

LIMITACIONES IMPORTANTES
- Los datos se guardan en localStorage del navegador/dispositivo; no existe sincronización entre teléfonos.
- El PIN es una barrera básica de interfaz, NO autenticación fuerte ni cifrado. No almacenes datos altamente sensibles en esta versión.
- Las fotos se comprimen en el cliente, pero siguen ocupando almacenamiento local. Exportá respaldos y administra el espacio disponible.
- La caché PWA guarda los recursos de la aplicación, no convierte los datos locales en una base de datos sincronizada.
- Para uso multiusuario o protección profesional de datos se requiere backend, autenticación real, control de permisos, cifrado y copias de seguridad seguras.
- Probá la instalación y la impresión en los dispositivos Android/iOS de destino antes del uso diario.
