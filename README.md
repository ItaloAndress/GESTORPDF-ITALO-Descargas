# GESTORPDF - ITALO TORRES

Organiza documentos en perfiles reutilizables e imprime un lote en el orden que elijas. Cada perfil conserva las rutas de los originales, las copias y las páginas elegidas.

**Windows x64 · Versión estable 1.3.1**  
[Descargar ZIP para Windows](https://github.com/ItaloAndress/GESTORPDF-ITALO-Descargas/releases/latest/download/GESTORPDF-ITALO-Simple-Windows-x64.zip) · [Notas de la versión 1.3.1](https://github.com/ItaloAndress/GESTORPDF-ITALO-Descargas/releases/tag/v1.3.1) · [Todas las versiones](https://github.com/ItaloAndress/GESTORPDF-ITALO-Descargas/releases)

**Si ya usas el gestor**, vuelve a abrirlo con internet. Después del logo, lee las novedades y pulsa **Actualizar ahora**. Si prefieres esperar, pulsa **Cerrar** y vuelve a **Configuración → Buscar actualizaciones** cuando quieras.

**Primera instalación**. Extrae el ZIP completo en una carpeta local con permisos de escritura. Abre `GESTORPDF - ITALO Simple.exe` y conserva la carpeta `_internal` junto al ejecutable. Encontrarás más instrucciones en `Guia.txt`.

## Novedades de la 1.3.1

| Corrección | Resultado |
| --- | --- |
| Inicio de Windows | Se corrige el error de la 1.3.0 que impedía abrir la ventana principal. |

Si la 1.3.0 no abre, cierra el aviso, descarga el ZIP de Windows y usa **Extraer todo** en una carpeta nueva. Abre el ejecutable desde allí. Tus perfiles se conservan en el mismo usuario de Windows.


## Novedades de la 1.3.0

| Función | Qué puedes hacer |
| --- | --- |
| Apariencia | Elige Clásico, Liquid Glass claro u oscuro en ☰ → Apariencia y ajusta los efectos. |
| Búsqueda | Usa Ctrl+F para buscar por nombre, alias o código. Enter y Mayús+Enter recorren resultados sin cambiar las marcas de impresión. |
| Organizar páginas | Haz clic derecho en un PDF para reordenar, girar, eliminar, agregar, extraer o dividir páginas. El original se conserva en disco. Revisa los rangos antes de imprimir. |
| Comparar documentos | Selecciona dos filas con Ctrl+clic y elige Comparar. Revisa las versiones en paralelo y salta entre cambios con F3. La detección es orientativa, especialmente en escaneos o páginas repetidas. |
| Actualizar documentos | Filtra resultados, elige qué archivo es el nuevo y revisa los perfiles afectados antes de confirmar. |
| Editor | Desplázate en ambos ejes, ajusta el zoom y usa Ctrl+Z y Ctrl+Y para deshacer y rehacer. |
| Acciones en grupo | Selecciona filas con Ctrl+clic y abre el menú contextual para marcar, desmarcar, enviar a otro perfil, unir o quitar. |
| Impresión | Ajusta papel y caras desde la ventana principal y consulta la estimación de hojas. |
| Word y Excel | Consulta el estado de conversión desde el punto del documento y reintenta si falla. |

Para actualizar, acepta el aviso al iniciar o entra en ☰ → Actualizaciones. Si es tu primera instalación en Windows x64, descarga el ZIP, elige **Extraer todo** y abre el ejecutable junto a su carpeta `_internal`.

## Novedades de la 1.2.11

| Cambio | Cómo usarlo |
| --- | --- |
| Menú lateral | Pulsa **☰** para abrir Configuración sin perder de vista tu lista. Usa la flecha para volver o pulsa fuera del panel para cerrarlo. |
| Una cara | Selecciona **Impresión → Una cara** para imprimir cada página en una hoja nueva. |
| Doble cara inteligente | Para leer como un libro, usa el borde largo en vertical y el corto en horizontal. En lotes mixtos, la orientación del frente de cada hoja determina el giro del reverso. |
| Giro manual | Puedes fijar el borde largo o corto. Una línea roja en el dibujo indica por dónde girar la hoja. |
| Inicio animado | El lema **Más acciones. Menos clics.** cambia del rojo al blanco durante el inicio. |

El modo inicial respeta la configuración de la impresora. El modo que elijas se recuerda y tiene prioridad sobre el diálogo de Windows, sin cambiar las preferencias del sistema. Si el controlador no lo confirma, el gestor detiene el envío. Prueba primero unas pocas páginas para comprobar la orientación física.

## Versión anterior · 1.2.10

| Cambio | Cómo usarlo |
| --- | --- |
| Compartir app | En **Configuración → Compartir app** se copia el [enlace al ZIP de Windows x64](https://github.com/ItaloAndress/GESTORPDF-ITALO-Descargas/releases/latest/download/GESTORPDF-ITALO-Simple-Windows-x64.zip). Pégalo en un mensaje con Ctrl+V. El enlace no incluye documentos ni perfiles. |
| Escribir sobre la página | Activa **Configuración → Herramientas avanzadas → Habilitar editor inteligente de PDF**. Haz clic derecho en un PDF, selecciona **Editar PDF** y escribe sobre el texto. |
| Vista previa y alineación | Revisa el espacio estimado y elige izquierda, centro o derecha. Pulsa **Enter** para revisar el resultado. Puedes seguir editando antes de guardar. |
| Fuente alternativa | **Buscar una similar** compara el texto con variantes de Helvetica, Times y Courier. Comprueba la apariencia antes de guardar. |

**Aplicar y guardar** modifica el mismo archivo para todos los perfiles que lo usan. Se guarda un respaldo local antes del primer cambio de cada sesión. El editor sigue desactivado por defecto y requiere texto digital compatible.

## Versión 1.2.9

| Cambio | Cómo usarlo |
| --- | --- |
| Editor opcional | En **Configuración → Herramientas avanzadas**, marca **Habilitar editor inteligente de PDF**. Está desactivado por defecto y recuerda tu preferencia. |
| Selección de texto | Haz clic derecho sobre un PDF y elige **Editar PDF**. Selecciona el texto visible y escribe la corrección. El gestor verifica la fuente, el tamaño y el color. |
| Guardado directo | **Aplicar y guardar** actualiza el mismo archivo en todos los perfiles que lo usan. Antes del primer cambio de cada sesión se guarda un respaldo local. **Deshacer** también guarda. |

El editor funciona con texto digital horizontal compatible. No incluye OCR ni sustitución automática de fuentes. Bloquea la edición si detecta firmas o protección. Revisa el resultado antes de imprimir. Los respaldos quedan en `%LOCALAPPDATA%\GESTORPDF ITALO Personal\Respaldos`.

## Versión 1.2.8

| Cambio | Cómo usarlo |
| --- | --- |
| Unir dentro del perfil | Selecciona dos o más archivos o usa los marcados y elige **Unir** con el botón derecho. El gestor guarda el PDF en su carpeta local y sustituye las partes solo en el perfil activo. |
| Nombre y orden | El PDF toma el nombre, la posición, las copias y la marca de impresión del primer documento según el orden visible. Se incorpora cada rango de páginas una sola vez. |
| Deshacer y exportar | Usa **Ctrl+Z** para recuperar las partes o haz clic derecho sobre el resultado y elige **Guardar una copia** para compartirlo. |

Los originales permanecen intactos. Si cambian las partes, vuelve a unirlas para incorporar los cambios.

## Versión 1.2.7

| Cambio | Cómo usarlo |
| --- | --- |
| Impresión sin abrir la vista previa | Pulsa **Imprimir** una vez mientras se convierte Word o Excel. El gestor continuará cuando estén listos los documentos marcados. |
| Barra inferior | Sigue la preparación o pulsa **Cancelar** para retirar la solicitud. La conversión puede continuar. |
| Revisión en Office | Si se necesita autorización, pulsa **Revisar en Word** o **Revisar en Excel** y verifica el origen y el contenido antes de decidir. |
| Cambios durante la espera | Si cambias de perfil o modificas las copias, las páginas o la selección antes del envío, revisa el lote y pulsa **Imprimir** de nuevo. |

Para los documentos de Office, el punto ámbar puede indicar que la conversión sigue en curso o que hace falta una revisión. El verde indica que el documento está listo. Si aparece en rojo, pasa el puntero sobre el nombre para leer el motivo.

## Versión 1.2.6

| Cambio | Cómo usarlo |
| --- | --- |
| Revisión de archivos descargados | Si un documento indica **Revisión necesaria**, haz doble clic o usa el menú **Revisar en Word** o **Revisar en Excel**. |
| Vista protegida | Office abre una copia temporal. Verifica el origen y el contenido. Si tienes dudas, cierra la copia sin habilitar la edición. |
| Preparación para imprimir | Si autorizas la edición de un documento de confianza, el gestor intenta convertir la copia en un PDF temporal. Office puede impedir la conversión según sus restricciones. |

Se necesita Word o Excel de escritorio instalado y activado. Se verificaron la apertura y la cancelación en Vista protegida y la conversión de documentos locales. El paso de autorización y conversión posterior de archivos descargados se probó mediante simulación.

## Versión 1.2.5

| Cambio | Cómo aprovecharlo |
| --- | --- |
| Recuperación automática de rutas | Abre el gestor con los archivos disponibles antes de renombrar una carpeta. Si la renombras dentro de la misma ubicación, el gestor busca los archivos por su identificador de Windows y conserva el orden, las copias y las páginas de cada perfil. |
| Volver a vincular carpeta | Si la ruta sigue en rojo, haz clic derecho en un documento cuya carpeta falta. Elige la nueva carpeta y revisa la propuesta antes de confirmar. Se usan los mismos nombres y subcarpetas en todos los perfiles y se guarda un respaldo. |
| Actualización rápida | Pulsa **F5** o haz clic derecho en un espacio vacío y elige **Actualizar** para revisar las rutas y los documentos. |
| Usar propuesta como nueva | En **Actualizar documentos**, selecciona la fila y pulsa **Usar propuesta como nueva**. Quedarán marcados los perfiles con el mismo archivo original y la misma propuesta. Desmarca los que quieras excluir y confirma las rutas. |

Si mueves archivos entre unidades o Windows no conserva su identificador, puede ser necesario volver a vincularlos manualmente.

## Versión 1.2.4

| Cambio | Qué puedes hacer |
| --- | --- |
| Forzar actualización | En **Actualizar documentos**, agrega el archivo nuevo y marca cada perfil que quieras cambiar. Si falta el código o la revisión, pulsa **Forzar actualización**. También puedes elegir una revisión igual o anterior. |
| Confirmación por perfil | Revisa la ruta actual y la propuesta antes de confirmar. Las coincidencias dudosas requieren selección manual. Los conflictos de código o tipo y los rangos incompatibles siguen bloqueados. |
| Escritorio local | Si OneDrive redirige tu escritorio, puedes aceptar un acceso en el escritorio público local. Será visible para todas las cuentas del equipo y puede requerir permisos. |
| Icono del escritorio | El gestor notifica la creación del acceso a Windows para que actualice el icono sin pulsar F5. |
| Aviso de actualización | Consulta la lista de cambios antes de instalar la nueva versión. |

## Mejoras acumuladas

| Área | Mejora | Beneficio |
| --- | --- | --- |
| Configuración | Menú lateral por categorías | Ajusta las preferencias sin salir de la lista. |
| Impresión | Una cara, doble cara inteligente y giro manual | Controla cómo se lee el reverso de cada hoja. |
| Compartir | Enlace directo de Windows x64 | Comparte el programa sin enviar tus documentos. |
| Tipografía | Ajuste de alineación y comparación de fuentes | Revisa el resultado sobre la página antes de guardarlo. |
| Edición | Editor opcional con respaldo local y Deshacer | Corrige texto compatible sin volver a cargar el PDF. |
| Rutas | Recuperación tras renombrar carpetas y vinculación manual | Repara referencias en varios perfiles sin volver a armar las listas. |
| Revisión de archivos | F5 y menú contextual en espacios vacíos | Comprueba las rutas sin reiniciar el gestor. |
| Reemplazo en varios perfiles | Selección por archivo original y propuesta | Elige dónde aplicar el cambio antes de confirmar. |
| Carga | Selección múltiple y arrastre de archivos | Prepara un lote sin cargar carpetas enteras. |
| Orden | Arrastre por nombre o número | Cambia la posición de un documento sin volver a agregarlo. |
| Selección | Casilla general y marcas individuales | Incluye o excluye documentos sin quitarlos del perfil. |
| Copias | Controles por documento y totales | Imprime distintas cantidades en un mismo lote. |
| Páginas | Rangos como `1, 3-5` y validación | Imprime solo las páginas que necesitas. |
| Perfiles | Panel lateral, clonación y cambio de nombre | Reutiliza una lista y modifica solo lo necesario. |
| Listas | Importación, exportación y guardado automático opcional | Recupera listas anteriores y conserva el trabajo. |
| Menú contextual | Envío de varios documentos a otro perfil | Evita buscar los mismos archivos de nuevo. |
| Vista compacta | Filas pequeñas y ventana siempre visible opcional | Consulta más documentos mientras trabajas con otras ventanas. |
| Vista previa | Doble clic individual y vista del lote con barra vertical | Revisa el orden, las páginas y las copias antes de imprimir. |
| Unión | PDF interno con el nombre del primer archivo y exportación opcional | Une las páginas en el orden visible sin elegir carpeta y conserva los originales. |
| Documentos descargados | Revisión en Vista protegida con doble clic | Permite revisar la copia en Office antes de decidir si se procesa. |
| Word y Excel | Conversión local con Microsoft Office instalado y activado | Combina documentos y planillas con PDF. Para PDF basta el gestor. |
| Preparación de Office | Espera automática y cancelación en la barra inferior | Solicita la impresión sin abrir antes la vista previa. |
| Impresión | Progreso integrado, cancelación e impresión directa opcional | Sigue el envío a la cola desde la aplicación. |
| Papel | Formato automático o manual y ajuste al área imprimible | Adapta el contenido al formato indicado por la impresora. |
| Contador | Total abreviado y detalle al pasar el puntero | Consulta una estimación de hojas enviadas a Windows. La impresora puede entregar una cantidad distinta. |
| Identificación | Nombres en mayúsculas y etiquetas personalizadas | Reconoce los documentos sin renombrar los archivos originales. |
| Revisiones | Comparación local de códigos, títulos, tipos y versiones entre perfiles | Detecta posibles actualizaciones aunque cambie el formato del nombre. |
| Alertas | Indicadores de color, comparación y opción de ignorar una versión | Revisa cada propuesta antes de aceptarla. |
| Recuperación | Historial, respaldos de perfiles y deshacer | Revierte el último lote si los originales siguen disponibles y sin cambios. |
| Actualizador | Versión al inicio, reintentos y comprobación de la firma del manifiesto y del ZIP mediante su huella | Verifica la descarga antes de sustituir la aplicación. |

El reconocimiento de documentos es orientativo. Comprueba la versión vigente con la fuente original antes de forzar un cambio. Las copias de los perfiles conservan referencias a los archivos, por lo que debes guardar los originales.

La consulta de actualizaciones no envía tus documentos ni perfiles a GitHub. La firma del manifiesto es independiente de la firma de ejecutables de Windows.

Desarrollado por [Italo Andres Torres Rojas](https://www.linkedin.com/in/italotorresrojas/).
