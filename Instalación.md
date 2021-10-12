### General
Para implementar el software es necesario montar los tres componentes que componen el UDECdash, asumimos que quien desee implementar la herramienta tiene el conocimiento técnico para montar un entorno de aplicaciones, por lo cual, nos limitaremos a explicar lo necesario.

El desarrollo de UDECDash se basa en los frameworks [Laravel](https://laravel.com/) y [Vue JS](https://vuejs.org/), si haz trabajado con dichas tecnologías antes será muy amigable poner en producción una nueva instancia del software.

Como se menciona en otros apartados UDECDash se compone de tres elementos, cada uno cuenta con su guía de instalación y configuración en el respectivo repositorio. Es requerido que todos los elementos hayan sido instalados para un correcto funcionamiento del software.

**Repositorios:**
- [UDECDash Data Updater](https://github.com/ideclab/udecdash-data-updater)
- [UDECDash Backend](https://github.com/ideclab/udecdash-backend)
- [UDECDash Frontend](https://github.com/ideclab/udecdash-frontend) 

**¿En que orden debería instalarlos?**

En cualquiera, los componentes no tienen dependencias entre si para su instalación.

### Detalles de la implementación

La base de datos debe ser centralizada, por lo cual, debe emplear la misma base de datos local Para UDECdash Data Updater e UDECdash Backend.

**1) UDECdash Data Updater:** Se instala como cualquier paquete python de forma local, utilice la plantilla dentro del repositorio llamada “main_example.py” para crear su script, complete las variables de entorno y configure un “cron job” para ejecutar el script con un mínimo de 24 horas.
Las colas de trabajo son gestionadas por “supervisor” tal como lo recomienda la documentación de laravel, asegúrese de tener instalada dicha aplicación y configurada, una plantilla de configuración de supervisor está incluida dentro del repositorio.

La descarga de datos se realiza con un script en nodejs que provee instructure (Los creadores de Canvas LMS), dicho script se llama “canvas data cli” y se puede encontrar en el [repositorio oficial](https://github.com/instructure/canvas-data-cli) de la empresa en github, asegúrese de tenerlo instalado.

***

**2) UDECdash Backend:** Se monta como una aplicación de Laravel tradicional, pero existen nuevas variables en el fichero de entorno que deben ser definidas para las redirecciones y autorización de OAuth.

Las nuevas claves son auto explicativas, sin embargo, las que comienzan con el prefijo “CANVAS_” son las claves correspondientes a OAuth, los valores de estas son entregados por el LMS luego de registrar una nueva integración OAuth, de todas formas en el readme.md de dicho componente se puede leer una breve descripción de cada clave en el apartado configuración.

La creación de las tablas de Canvas Data Portal no se encuentra en las migraciones de laravel, por lo cual, luego de crear su base de datos y ejecutar las migraciones deberá cargar el script DDL de las tablas de canvas data portal que se encuentra en la carpeta “LoadCanvasData” dentro de la raíz del proyecto.


***

**3) UDECdash Frontend:**  Se monta como una aplicación Vue JS tradicional, puede utilizar [Vue-Cli](https://cli.vuejs.org/) para simplificar la compilación. Dentro del proyecto se deberá configurar el archivo llamado CONFIG.js, este posee variables de entorno para definir la URL de lanzamiento de OAuth y el dominio de UDECdash Backend, luego de las modificaciones vuelva a compilar el proyecto y cargue los archivos resultantes en su servidor.

