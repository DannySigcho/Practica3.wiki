# Integrantes
* Daniel Tenemaza
* Danny Sigcho
# **Resumen**
El trabajo consiste en un Menú interactivo para administrar usuarios y grupos en el sistema, así mismo con la función de procesar un archivo logs.csv. Las opciones del menú permiten listar usuarios y grupos existentes, mostrar terminales disponibles, verificar la pertenencia de usuarios a grupos, viceversa y obtener información detallada sobre un usuario específico. Además, el script filtra valores únicos de "Nombre completo de usuario", "Nombre de evento" y "Dirección IP" del archivo logs.csv y genera un archivo CSV con los eventos y marcas de tiempo de un usuario seleccionado, el cual puede ser transferido fuera del servidor para su visualización en Excel.
# **Introducción**
Este script bash proporciona un menú interactivo diseñado para la administración de usuarios y grupos en el sistema, así como para el procesamiento de datos contenidos en un archivo logs.csv. El script utiliza **AWK**, una poderosa herramienta de procesamiento de texto y reportes en Unix/Linux, para filtrar y manipular datos de manera eficiente. **AWK** es especialmente útil para extraer y procesar información de archivos estructurados, como logs.csv, permitiendo filtrar valores únicos y generar informes personalizados. En este menú, **AWK** se emplea para obtener listas de "Nombre completo de usuario", "Nombre de evento" e "Dirección IP" sin duplicados, y para generar un archivo CSV con eventos y marcas de tiempo específicos de un usuario seleccionado.

Además de las funcionalidades de **AWK**, el script incluye opciones para listar usuarios y grupos existentes en el sistema, mostrar terminales disponibles, verificar la pertenencia de usuarios a grupos y viceversa, y obtener información detallada sobre un usuario específico. Estas tareas se realizan mediante comandos básicos de bash y herramientas estándar de Unix/Linux, como cut, id, getent, who, ls, y grep.

El menú está diseñado para ser fácil de usar, permitiendo al usuario seleccionar opciones mediante la entrada desde el teclado y validando la existencia de usuarios y grupos antes de realizar cualquier acción. Una vez generado, el archivo CSV puede ser transferido fuera del servidor y abierto en Microsoft Excel para su visualización y análisis.
# **Objetivos**
## Objetivo General
* Desarrollar un script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.
## Objetivos Específicos
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.
# **Desarrollo**
## Script Bash
### Crear el script:
Abrimos el editor de texto favorito **VIM** o **NANO**
`nano practica 3`
`vim practica 3`
![image](https://github.com/user-attachments/assets/52a6155b-463d-4597-acf0-db20be542789)
![image](https://github.com/user-attachments/assets/e3487726-12ff-4478-a812-8f6535079c6b)
![image](https://github.com/user-attachments/assets/b8a8134f-7311-453c-8414-41c234f1f700)
## Explicación del script:
1. Verificación del archivo `logs.csv`
* El script verifica si el archivo `logs.csv` existe. Si no existe, muestra un mensaje de error y sale.
## Funciones:
* `listar_usuarios`: Lista todos los usuarios en el sistema.
* `listar_grupos`: Lista todos los grupos en el sistema.
* `listar_terminales`: Lista todas las terminales disponibles en el sistema.
* `mostrar_grupos_usuario`: Muestra los grupos a los que pertenece un usuario específico.
* `mostrar_usuarios_grupo`: Muestra los usuarios de un grupo específico.
* `mostrar_info_usuario`: Muestra toda la información disponible respecto a un usuario.
* `filtrar_valores_unicos`: Utiliza `awk` para filtrar valores únicos de "Nombre completo de usuario", "Nombre de evento" e "Dirección IP".
* `generar_archivo_csv`: Filtra los eventos y marcas de tiempo correspondientes a un usuario y los guarda en un archivo CSV con el nombre formateado como` usuario-fechaActual.csv`.
## Menú principal:
* El menú principal presenta las opciones disponibles y solicita al usuario que seleccione una opción.
* Dependiendo de la opción seleccionada, se llama a la función correspondiente.
* La opción 9 permite salir del menú.

![image](https://github.com/user-attachments/assets/632760bf-5283-4fb3-8f90-671a03c4cb5b)
## Cómo usar el script:
1. Guardar el script:
* Guardar el script en un archivo, por ejemplo, `practica3.sh`.

![image](https://github.com/user-attachments/assets/8d5a3eca-5819-48f8-a92a-4d3e66ad3a7d)

2. Dar permisos de ejecución:
* Abrir una terminal y navegar hasta el directorio donde se guardo el archivo `practica3.sh`.
* Ejecutar el siguiente comando para dar permisos de ejecución al script:
`chmod +x practica3.sh`

![image](https://github.com/user-attachments/assets/14b2a6d5-1fc1-4924-b239-e77af7a5ed46)

## Ejecutar el script:
* Ejecutar el script con el siguiente comando:
`./practica3.sh`

![image](https://github.com/user-attachments/assets/9d0ee051-8ea2-4fb4-bf68-28587274dbae)

## Transferir el Archivo CSV Fuera del Servidor
Para transferir el archivo CSV generado fuera del servidor tenemos dos opciones usar **scp o MobaXterm**.
## Usando MobaXterm
1. Abrir MobaXterm:

Abrir MobaXterm en la máquina local.

![image](https://github.com/user-attachments/assets/3b776c44-b7fd-48c0-b307-c51048765c33)

2. Conectar al servidor:
* En la pestaña "Session", seleccionar "**FTP**" y dar clic en "**New session**".
* En el campo "**Remote server**", ingresar la dirección IP o nombre de dominio del servidor.
* En el campo "Specify username", ingresar el nombre de usuario en el servidor.
* Dar clic en "OK" para conectar al servidor.

![image](https://github.com/user-attachments/assets/1f18d978-3498-4f7e-8f29-89c2351a9393)

3. Transferir el archivo:
* En la ventana de MobaXterm, verás dos paneles. El panel izquierdo muestra los archivos locales y el panel derecho muestra los archivos en el servidor.
* Navega hasta el archivo CSV en el panel derecho.
* Arrastra y suelta el archivo CSV desde el panel derecho al panel izquierdo en la ubicación deseada en tu máquina local.

![image](https://github.com/user-attachments/assets/7f7b834e-9058-40a9-8f0c-c25bbec12fa2)

4. Ingresar la contraseña:
* Nos pedirá la contraseña del usuario en el servidor. Ingresar la contraseña y presionar Enter.

![image](https://github.com/user-attachments/assets/64b470b1-48bb-4932-b590-ce4ccde337c9)

![image](https://github.com/user-attachments/assets/e86320ba-ac3e-47ce-9e75-2b6c314aa3e9)

## Abrir el Archivo CSV en Windows (Excel)
1. Abrir el archivo CSV en Excel:
* Abrir Microsoft Excel en la máquina local.
* Seleccionar "Archivo" > "Abrir" y navegar hasta la ubicación donde se guardo el archivo CSV.
* Seleccionar el archivo CSV y ábrirlo.
* Excel debería mostrar los datos correctamente separados por punto y coma (;).
![image](https://github.com/user-attachments/assets/8d7e1c7f-5c39-4f87-a449-9abd9c9f31d2)
# Conclusiones
* Este script bash con menú interactivo demuestra la efectividad de combinar herramientas como **awk** y comandos básicos de Unix/Linux para la administración de usuarios y grupos, así como para el procesamiento de datos en archivos CSV. **awk** se ha mostrado como una herramienta poderosa para filtrar y manipular datos de manera eficiente, permitiendo extraer información relevante y generar informes personalizados.

* El menú proporciona una interfaz amigable para realizar diversas tareas administrativas, como listar usuarios y grupos, verificar pertenencias y obtener información detallada sobre usuarios específicos. Además, la capacidad de generar archivos CSV con datos filtrados y transferirlos fuera del servidor para su visualización en Excel añade una capa adicional de utilidad y flexibilidad.

* Este enfoque no solo facilita la gestión de sistemas y análisis de datos, sino que también destaca la importancia de conocer y utilizar herramientas de línea de comandos para automatizar y optimizar tareas comunes en entornos Unix/Linux.
# Recomendaciones
1. **Documentación y Comentarios**: Añadir comentarios detallados en el código para explicar cada sección y función. Esto facilitará la comprensión y el mantenimiento del script por parte de otros usuarios o desarrolladores.
2. **Manejo de Errores**: Implementar un manejo de errores más robusto para capturar y gestionar posibles fallos durante la ejecución del script, como problemas de permisos o archivos faltantes.
3. **Validación de Entradas**: Asegurarse de que todas las entradas del usuario sean validadas adecuadamente para evitar errores y proporcionar mensajes claros cuando se ingresan datos incorrectos o inexistentes.
4. **Seguridad**: Considerar aspectos de seguridad, como evitar la exposición de información sensible y asegurarse de que las operaciones que requieren privilegios de administrador se realicen de manera segura.
# Referencias
* [1] D. Lemonaki, «The Linux AWK Command – Linux and Unix Usage Syntax Examples», freeCodeCamp.org, 12 de octubre de 2021. https://www.freecodecamp.org/news/the-linux-awk-command-linux-and-unix-usage-syntax-examples/
* Vinuesa, J. Curso avanzado de programación AWK y Bash para bioinformática. Recuperado el 7 de enero de 2025, de [https://vinuesa.github.io/intro2linux/index.html](https://vinuesa.github.io/intro2linux/index.html)
* UPM. Programación con Bash. Recuperado el 7 de enero de 2025, de [https://blogs.upm.es/estudiaciencia/programacion-con-bash/](https://blogs.upm.es/estudiaciencia/programacion-con-bash/)