# Expediente PBOT — actualizaciones

Registro de las versiones instaladas de la aplicación, de la más reciente a la más antigua.

[Volver a la descripción técnica](index.html)

## Diciembre de 2026

- Mejora de seguridad: la aplicación indica al navegador qué contenido puede cargar y que no la
  muestre dentro de otros sitios.
- Mejora de seguridad: solo se pueden subir archivos de una lista definida de formatos. Al
  entregarlos, se comprueba el formato para decidir si se muestran en el navegador o solo se
  descargan.
- Mejora de seguridad: quien tiene una clave temporal debe cambiarla antes de usar las demás
  funciones de la aplicación.
- Al abrir una página o enviar un formulario con la sesión vencida o la cuenta desactivada, la
  aplicación lleva a la pantalla de ingreso.
- En la pantalla de ingreso, el correo se conserva si los datos no son correctos, y un botón permite
  ver u ocultar la clave.
- En la lista de documentos se puede consultar tanto el archivo como el enlace externo de un mismo
  documento.
- Al enviar o eliminar un reporte, la aplicación informa el resultado de la acción.
- Se añadió: pruebas automáticas de la aplicación en cada cambio propuesto al código.
- Se añadió: los cambios clasificados como de seguridad, base de datos o infraestructura requieren
  un dictamen de auditoría antes de incorporarse.
- Se añadió: si se olvida la clave de un administrador, se puede generar una clave temporal desde el
  servidor, con permisos de administración del servidor y previa confirmación. Queda en la bitácora y
  la aplicación pide cambiarla al ingresar.
- Se añadió: el primer administrador se crea con una clave temporal aleatoria, que se muestra una
  sola vez; la aplicación pide cambiarla al ingresar.
- Se añadió: cada vez que alguien ve o descarga un archivo guardado en la aplicación queda en la
  bitácora.
- Se añadió: antes de cada copia nocturna se comprueba que el destino en la nube esté indicado y
  escrito correctamente; si no lo está, el respaldo de esa noche se detiene y queda registrado como
  fallido para que se corrija.
- Los correos de los usuarios se guardan sin espacios y en minúsculas.
- Documentación técnica de la infraestructura, con una lista de comprobaciones periódicas del
  servidor, y revisión automática de la documentación en cada cambio.
- Mejora de seguridad: al arrancar, la aplicación comprueba de forma automática que la clave secreta
  con la que protege las sesiones de los usuarios cumple requisitos de solidez.

## Versión inicial (antes de diciembre de 2026)

- La aplicación de seguimiento del PBOT, en un servidor, con acceso solo por red privada y
  copia de seguridad diaria en un segundo disco y en almacenamiento en la nube, cifrada.
- Comprobaciones automáticas para cada cambio propuesto al código.
- Actualización de la aplicación en un solo paso, con copia de seguridad previa y regreso automático
  a la versión anterior si algo falla.
