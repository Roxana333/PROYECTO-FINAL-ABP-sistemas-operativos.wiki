

Sistemas Operativos




Tareas Desarrollar el script principal del toolkit (main_toolkit.sh) que muestre un menú inicial (aún con opciones limitadas a lo que se implemente en esta evidencia). Crear un script (procesos.sh) invocado desde el menú principal que implemente las siguientes funcionalidades: 
● Muestre los procesos en ejecución (similar a ps aux o top de forma simplificada y estática). 
● Permita al usuario ingresar un PID y muestre información detallada de ese proceso (usando, por ejemplo, ps -p ).
● Permita enviar una señal (ej. SIGTERM) a un proceso por su PID (con confirmación al usuario antes de ejecutar el comando kill).
● Utilice comandos como ps, top (en modo batch), pgrep, kill. Integrar procesos.sh como una opción del menú en main_toolkit.sh. Actualizar el archivo README.md explicando cómo ejecutar el toolkit y la funcionalidad de gestión de procesos implementada. Realizar commits regulares en Git documentando el progreso del equipo.


Entregable Link al repositorio GitHub del proyecto con los scripts main_toolkit.sh, procesos.sh y el README.md actualizado. Se evaluará el historial de commits y la colaboración. Inicio de la elaboración del Informe Final del Proyecto, siguiendo la "Estructura para el diseño de Proyectos ABP" provista (este documento será entregado aparte). Para esta entrega, el informe debe incluir los siguientes puntos completados o en borrador inicial:
 ● 5. Problemáticas/Necesidades: Identificación y descripción inicial de una problemática o necesidad específica en un entorno simulado de PyME (definida por el grupo) que justifique la necesidad de un toolkit de administración.
 ● 6. Fundamentación: Un borrador inicial explicando la importancia de abordar esta problemática/necesidad identificada y la relevancia de la gestión de procesos dentro de un sistema operativo para el correcto funcionamiento de las aplicaciones.
● 10. Producto Final: Una descripción inicial de la parte del producto final que están construyendo en esta etapa (el script de procesos y su integración parcial al menú) como parte del toolkit global.



Problemáticas/Necesidades
En un Centro de Atención al Cliente, uno de los principales desafíos es garantizar que los sistemas de gestión de llamadas, chat y atención automatizada funcionen de manera estable y eficiente. La falta de herramientas sencillas y accesibles para monitorear en tiempo real los procesos que soportan estas funciones puede llevar a problemas como tiempos de inactividad, saturación de servidores, y respuesta lenta a los clientes. Estas situaciones afectan la calidad del servicio y la satisfacción del cliente, repercutiendo directamente en la imagen y productividad del centro. Por ello, surge la necesidad de contar con un toolkit básico que permita a los agentes y al personal técnico gestionar y supervisar los procesos del sistema de atención de manera sencilla.
Fundamentación
Abordar esta problemática es fundamental para mantener la operatividad y eficiencia del centro de atención al cliente. La gestión adecuada de los procesos en el sistema operativo es clave para asegurar que las aplicaciones y servicios de atención funcionen sin interrupciones y con un rendimiento óptimo. La capacidad de supervisar, identificar y, en algunos casos, intervenir en los procesos en ejecución, ayuda a prevenir fallos y a resolver rápidamente problemas que puedan afectar la atención al cliente. La creación de un toolkit simple y accesible, adaptado a las necesidades de un entorno de atención, permitirá mejorar la estabilidad del sistema, reducir los tiempos de inactividad y garantizar un servicio de calidad, fortaleciendo así la satisfacción y fidelidad de los clientes.

Producto Final
En esta etapa del proyecto, estoy desarrollando un script llamado main_toolkit.sh, que ofrece un menú básico para gestionar procesos, y un script adicional (procesos.sh) que permite visualizar los procesos en ejecución y obtener información detallada de los mismos. La integración parcial de estos scripts en el menú facilita acciones como mostrar los procesos en curso y consultar detalles específicos, permitiendo a los operadores y técnicos del centro monitorear el estado del sistema de forma sencilla. Este primer conjunto de funcionalidades sienta las bases para un toolkit más completo, que en futuras fases podrá incluir herramientas de gestión activa y control automático de procesos, optimizando aún más la operatividad del sistema de atención.
