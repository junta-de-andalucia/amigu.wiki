 
Preguntas frecuentes sobre AMIGU (F.A.Q. AMIGU)
=
 
----
 
***¿Qué es AMIGU?***

 
AMIGU es el asistente de migración de Guadalinex. Permite transferir los archivos y configuraciones de los sistemas operativos de Microsoft&reg;, Windows 2000&copy;, Windows XP&copy;, Windows Vista&copy; y Windows 7&copy;, que esten instalados en el pc.

 
***¿Sólo funciona en Guadalinex?***

 
No, funciona en cualquier sistema operativo compatible con GNU/LINUX aunque el instalador está empaquetado para distribucciones Debian, como son Ubuntu y Guadalinex

 
***¿Dónde puedo conseguirlo?***

 
AMIGU se puede descargar de la página de la Forja de Guadalinex (http://forja.guadalinex.org/repositorio/projects/amigu/).

 
Desde la versión 4.1 de Guadalinex AMIGU está integrado dentro de la distribucción base

 
***¿Qué versión debo instalar?***

 
Generalmente la versión más alta suele ser la más estable y proveer de más funcionalidades.

 
También puede descargar una copia de desarrollo desde Subversion. svn http://forja.guadalinex.org/amigu/trunk amigu

 
***¿Qué funcionalidades tiene?***

 
AMIGU permite migrar y/o importar las siguientes opciones:


* Documentos personales
* Descargas completas e incompletas del programa eMule
* Configuración, correos, contactos y calendario de Outlook (2000/XP/2002/2003/2007)
* Configuración y correos de Outlook Express
* Configuración y correos de Windows Mail y Windows Live Mail
* Configuración de Mozilla-Thunderbird
* Contactos de Windows Vista
* Calendario de Windows Vista
* Configuración de eMule
* Favoritos y marcadores de los principales navegadores Web (Internet Explorer, Firefox, Google Chrome y Opera)
* Cuentas de mensajería instantánea de MSN&reg;, Hotmail&reg;, Windows Live&reg;, Yahoo!&reg;, y Gtalk
* Fuentes tipográficas
* Fondo de escritorio de Windows
* Imagen de Usuario
  
***¿Sobre qué programas actúa el asistente de migración?***

 
Por el momento el asistente modifica la configuración de los siguientes programas:


* Evolution (cliente de correo)
* Mozilla-Thunderbird (cliente de correo)
* Pidgin (cliente de mensajería instantánea multi-protocolo)
* Mozilla-Firefox (navegador web)
* aMule (cliente libre de redes P2P)
  
***¿Qué necesito para usar AMIGU?***

 
Una vez descargado el paquete .deb necesitará las siguientes dependencias:<br>


* python(&gt;=2.4.2-0ubuntu2)
* python-gtk2 (&gt;=2.8.1-0ubuntu2)
* gconf2 (&gt;=2.12.0-0ubuntu1)
* gnome-mount
* readpst
* unoconv
* dumphive
  
***¿Cómo se ejecuta el programa?***

 
Una vez instalado aparecerá un icono en el Menú Aplicaciones&gt;&gt;Accesorios&gt;&gt;AMIGU.
También puede ejecutar el programa desde consola ejecutando el comando 'amigu'. Esto le permitirá ver la salida detallada en el terminal mientras ejecuta el programa.

 
***¿Puedo perder algún tipo de información al realizar la migración?***

 
No, el migrador no modificará los datos originales de la partición de Windows.
Se recomienda utilizar el migrador en sistemas Linux recién instalados o en usuarios nuevos para evitar que se pueda sobreescribir algún archivo que ya existiese con el mismo nombre en la ubicación de destino.

 
***Después de hacer la migración no puedo abrir algunos archivos pero otros sí, ¿ha fallado algo?***

 
El asistente de migración transfiere archivos de una ubicación a otra y realiza la conversión de ficheros compatibles con OpenOffice.org. Otros tipos de archivos, como pueden ser los multimedia, requieren la instalación de programas o plugins compatibles con ellos.

 
***¿Soporta AMIGU el nuevo sistema operativo Windows 7?***

 
Sí, debido a las similitudes entre Windows Vista y Windows 7 muchas de las funcionalidades son compatibles con este nuevo sistema

 