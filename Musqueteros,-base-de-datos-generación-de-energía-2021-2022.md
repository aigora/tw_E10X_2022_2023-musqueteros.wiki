En un principio, planteamos nuestro proyecto como una consultora de generación energética centrada en comunidades autónomas. Aunque esta idea inicial parecía prometedora, nos dimos cuenta de que podría complicar nuestro programa y dificultar su comprensión para los usuarios. Con el objetivo de simplificarlo y hacerlo más accesible, decidimos realizar algunas modificaciones clave.

La modificación más destacable fue el cambio hacia un enfoque de generación energética a nivel nacional. A cambio de esta transición, ampliamos los distintos periodos de tiempo contemplados en nuestro programa. Esta adaptación nos permite ofrecer una solución más accesible y comprensible para los usuarios, al tiempo que brinda una visión integral del panorama energético a lo largo de distintos periodos de tiempo. Pudiendo proporcionar un análisis más completo y preciso que abarca desde 20221 a 2022.

Nuestro proyecto se centra en cuatro funcionalidades principales que permiten al usuario estudiar y modificar los datos de la Red Nacional Eléctrica de manera eficiente. Las primeras tres funcionalidades tienen como objetivo facilitar la comprensión de los datos y explorar diversas perspectivas de la generación energética durante este periodo. La cuarta funcionalidad permite al usuario realizar modificaciones en los datos existentes, en caso de que sea necesario.Además, hemos implementado una función de contraseña para garantizar la seguridad de los datos. Esta función utiliza contraseñas diferentes para las dos partes del programa, con el fin de proteger la información de manera efectiva.

Para presentar el codigo hemos hecho un diagrama de flujo que ilustra de manera visual el funcionamiento del programa que describiremos en detalle más adelante.

![](https://github.com/aigora/tw_E10X_2022_2023-musqueteros/blob/master/diagramadeflujo.png)

Adjuntamos video de ejemplo del funcionamiento del codigo: [video_ejemplo](https://github.com/aigora/tw_E10X_2022_2023-musqueteros/blob/master/videoejemplo_funcionamiento.mp4)



Todo el codigo esta regido por un sistema de contraseñas con el que con una misma contraseñas, con una misma contraseña se puede acceder a las tres primeras funciones de visualizacion de datos y existe una contraseña diferente para acceder a la parte de cambiar datos, la funcion numero 4.

En la primera funcion primero se pide al usuario que escoja distintas opciones posteriormente compara diferentes datos con un sistema de distintos if y un contador por decenas para identificar el mes pico, posteriormente hace un escalado de los datos a 30 como maximo para imprimir una grafica y calcula las proporciones respecto al total que representa la energia escogida. Todos los datos utilizados son almacenados en un vector de estructuras con un vector en su interior.

En la segunda funcion nuevamnete se le pide al usuario que escoja el rango temporal a estudiar, y tras almacenar los datos en una estructura con vectores ordena los mismos calculando su porcentaje e imprimiendo por pantalla su ordenacion porcentaje y nombre.

En la tercera funcion se imprimen los datos de las distintas energias que elija el usuario en forma de columna para poder compararlos entra si ordenados cronologicamente durante el rango temporal de 2 años, estando todos los datos almacenados en vectores.

En la cuarta funcion se encuentra en largo menu en el cual te deja elegir si quieres ver o cambiar un dato y este le el fichero y almacena los datos antes de dicha eleccion, si quieres cambiarlo se abre el fichero para añadir texto y se modifica el dato elegido en el switch anterior.

En resumen, nuestra labor se ha enfocado en la presentación, comparación y explicación de datos mediante el uso de tablas, gráficos y estadísticas. Pudiendo ofrecer al usuario una forma completa y sencilla de analizar la información, facilitando tanto la modificación como la comprensión de los datos.






