# Expediente PBOT — descripción técnica

Aplicación web para el seguimiento de los proyectos, mandatos e instrumentos del Plan Básico de
Ordenamiento Territorial (PBOT) de Marinilla. Es de uso interno de la Secretaría de Planeación y
Desarrollo Territorial y solo es accesible a través de una red privada; no está publicada en internet.

Esta página describe qué herramientas usa la aplicación y para qué. La columna "Desde" indica cuándo
se incorporó cada una; "Versión inicial" agrupa todo lo que se instaló antes de diciembre de 2026.

[Registro de actualizaciones](actualizaciones.html)

## Infraestructura

| Herramienta | Qué es y para qué se usa | Desde |
|---|---|---|
| Linux (Ubuntu) | Sistema operativo del servidor en el que funciona la aplicación. | Versión inicial |
| Red privada cifrada | Da acceso cifrado (HTTPS) a la aplicación solo a los equipos autorizados, sin exponerla en internet. | Versión inicial |
| Repositorio privado con control de versiones | Guarda el código fuente y el historial de cada cambio. El servidor solo puede leerlo, no modificarlo. | Versión inicial |
| Actualización automatizada | Instala cada versión nueva con un solo paso: hace una copia de seguridad antes, prepara la versión nueva sin detener la que funciona y vuelve sola a la anterior si algo falla. | Versión inicial |

## Aplicación

| Herramienta | Qué es y para qué se usa | Desde |
|---|---|---|
| Node.js | Entorno que ejecuta la aplicación. | Versión inicial |
| Next.js | Framework web con el que están hechas las páginas, los formularios y la exportación de información. | Versión inicial |
| React | Biblioteca para construir la interfaz. | Versión inicial |
| TypeScript | Lenguaje en que está escrito el código, con revisión de tipos. | Versión inicial |
| Tailwind CSS, shadcn/ui y Radix UI | Estilos y componentes de la interfaz, adaptada también a celulares. | Versión inicial |
| Recharts | Gráficos de avance. | Versión inicial |
| ExcelJS | Exporta la matriz de seguimiento a Excel. | Versión inicial |
| React Hook Form | Manejo de los formularios en el navegador. | Versión inicial |

## Datos y respaldos

| Herramienta | Qué es y para qué se usa | Desde |
|---|---|---|
| SQLite | Base de datos en un solo archivo, donde se guarda la información de la aplicación. | Versión inicial |
| Prisma | Acceso a la base de datos y control de los cambios en su estructura. | Versión inicial |
| Copia de seguridad diaria | Cada noche copia la base de datos y los documentos en un segundo disco y verifica la integridad de la copia de la base de datos. Conserva copias diarias y mensuales. | Versión inicial |
| Copia en almacenamiento en la nube | Una segunda copia diaria, cifrada antes de salir del servidor, con la herramienta rclone. | Versión inicial |
| Copia antes de actualizar | Antes de instalar cada versión nueva se guarda una copia adicional de la base de datos. | Versión inicial |
| Comprobación del destino de las copias | Antes de cada copia nocturna se comprueba que el destino en la nube esté indicado y escrito correctamente; si no lo está, el respaldo de esa noche se detiene y queda registrado como fallido para que se corrija. | Diciembre de 2026 |

## Seguridad

| Herramienta | Qué es y para qué se usa | Desde |
|---|---|---|
| Sesiones firmadas | Cada sesión se firma con una clave secreta y vence a las pocas horas. En cada solicitud se confirma que el usuario sigue activo y con el mismo rol. | Versión inicial |
| Comprobación de la clave de sesión | Al arrancar, la aplicación comprueba que la clave secreta de las sesiones cumple requisitos de solidez. | Diciembre de 2026 |
| Cabeceras de seguridad | Indican al navegador qué contenido puede cargar la aplicación y que no la muestre dentro de otros sitios. | Diciembre de 2026 |
| Roles y permisos | Cada usuario tiene un rol que define qué puede ver y hacer. | Versión inicial |
| Bitácora | Registra quién inició sesión, quién creó, editó, aprobó o exportó información, y cuándo. | Versión inicial |
| Registro de consultas de documentos | Cada vez que alguien ve o descarga un archivo guardado en la aplicación queda en la bitácora. Si no se puede registrar, el archivo no se entrega. | Diciembre de 2026 |
| Formatos de archivo admitidos | Solo se pueden subir archivos de una lista definida de formatos. Al entregarlos, se comprueba el formato para decidir si se muestran en el navegador o solo se descargan. | Diciembre de 2026 |
| Validación de datos (zod) | Valida en el servidor los datos de los formularios. | Versión inicial |
| Contraseñas protegidas (bcrypt) | Las contraseñas se guardan como resumen irreversible (hash), nunca en texto claro. | Versión inicial |
| Clave inicial temporal | El primer administrador se crea con una clave temporal aleatoria, que se muestra una sola vez; la aplicación pide cambiarla al ingresar. | Diciembre de 2026 |
| Cambio obligatorio de la clave temporal | Quien tiene una clave temporal debe cambiarla antes de usar las demás funciones de la aplicación. | Diciembre de 2026 |
| Recuperación del acceso de administración | Si se olvida la clave de un administrador, se puede generar una clave temporal desde el servidor, con permisos de administración del servidor y previa confirmación. Queda en la bitácora y la aplicación pide cambiarla al ingresar. | Diciembre de 2026 |
| Copias cifradas | La copia en la nube se cifra antes de salir del servidor; las claves se guardan aparte. | Versión inicial |

## Control de calidad

| Herramienta | Qué es y para qué se usa | Desde |
|---|---|---|
| Solicitudes de cambio | Los cambios se proponen mediante solicitudes de cambio con comprobaciones automáticas. | Versión inicial |
| Auditoría previa | Los cambios clasificados como de seguridad, base de datos o infraestructura requieren un dictamen de auditoría, aparte de la revisión de quienes los desarrollan, antes de incorporarse. | Diciembre de 2026 |
| GitHub Actions | Comprobaciones automáticas en cada cambio: instala la aplicación, valida la base de datos, revisa el código y la construye. | Versión inicial |
| Vitest | Ejecuta las pruebas automáticas de la aplicación en cada cambio propuesto, sobre una base de datos temporal. | Diciembre de 2026 |
| ESLint | Revisa el código en busca de errores comunes. | Versión inicial |
| ShellCheck | Revisa los scripts de instalación y copia de seguridad. | Versión inicial |
| Revisión de documentos | Revisa los documentos en cada cambio propuesto y marca el cambio como fallido si encuentra direcciones de red, correos personales o llaves, para que se corrijan. | Diciembre de 2026 |
