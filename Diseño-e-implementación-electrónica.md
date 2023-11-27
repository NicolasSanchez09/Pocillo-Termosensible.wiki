# **_Diseño de la parte electrónica del proyecto_**

## _Diseño esquemático de las conexiones requeridas_

Para poder llevar a cabo la tarea de realizar la PCB, primero fue necesario entender cómo son las diferentes conexiones de todos los componentes a utilizar, para eso se realizó un diagrama esquemático, mostrado a continuación:

![image](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/cffc5f71-ce22-44b7-8876-efde9e8ecad1)

En este diagrama se evidencia cómo están conectados todos los componentes para el correcto funcionamiento del dispositivo, además de los diferentes voltajes manejados y los pines específicos utilizados en la esp32.

# _Acerca de la PCB_

## _Primer intento de la PCB_

Durante el proceso de fabricación del prototipo, hubo bastantes errores y cosas por corregir, entre ellas la PCB, a pesar de recibir el visto bueno por parte del profesor, y no obtener ningún error en el programa Kicad, al conectar la PCB con todos los componentes y agregar la esp32, esta última marcaba un error de ejecución, indicando que el circuito no estaba cerrado completamente. a continuación, adjunto todos los archivos referentes a esta primera PCB, que a pesar de no funcionar para el proyecto, nos dejó varias enseñanzas.

### _Ruteo de la PCB_

![Imagen de WhatsApp 2023-11-26 a las 21 16 41_c5739c71](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/a3d5b263-f876-413d-97ba-8a8cae0bc681)

### _Imagen 3D de la PCB_

![3d demo](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/7ec63265-f313-47cf-b7bd-ad8aec8d5288)

### _Fotografía de la PCB ya fabricada_

![IMG-20231123-WA0089](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/c44492d0-922a-436e-a9ea-0b9d869c98db)

### _Imagen de la PCB con todos los componentes soldados_

![IMG-20231123-WA0090](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/4e31173b-6135-486b-85a5-709c44a34c7d)

## _PCB 2.0 más eléctrica que nunca_

Afortunadamente, la solución del problema de la PCB fue bastante sencilla. Gracias a la amable ayuda de nuestra compañera Laura, nos dimos cuenta de que el problema residía en un fallo a la hora de importar la esp32, que resultó con 3 entradas de ground, algo que no permitía el correcto funcionamiento del prototipo.

La solución fue bastante sencilla, lo único que tuvimos que hacer fue aislar ese punto de la ruta de ground y ya, todo el sistema empezó a funcionar a la perfección.