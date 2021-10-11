Nota preliminar: estamos terminando la wiki para hacer el hardware, esperamos en unos pocos días tenerla completa, gracias por vuestra paciencia
![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/Screenshot_1.jpg)
# Descripción del Proyecto Scan Radiation:

Con este proyecto, se pretende detectar anomalias en la potencia de emisión de las frecuencias Ionizantes y No ionizantes, en un primer estádio y a la espera de que nos llegue el hardware de sensores necesario para poder medir la radiación No ionizante (4G y 5G), hemos decidido comenzar con la implementación de la radiación Ionizante de la que si disponemos de momento del hardware necesario.

La Radiación Ionizante detectada, es la comprendida por las frecuencias Gamma y Beta, y la medida obtenida aparece reflejada en unidades de micro-Sieverts.

https://es.wikipedia.org/wiki/Sievert

## Hardware Necesario
•	Arduino Uno (o compatible)

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/119620-01-z-e1633937349923.jpg)

•	W5100 Ethernet Shield

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/71s-nMl9b5L._SL1500_-e1633937340382.jpg)

•	Detector de Radiación Contador Geiger con tubo Miller

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/geig-e1633937284114.jpg)

•	dos Semáforo de Leds

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/sem-e1633937197908.jpg)

CONEXIONES:

## 1.- ## Colocar el Shield de Ethernet sobre arduino (asegurarse de hacerlo bien)

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/01.jpg)

## 2.- Conectamos el Contador Geiger al Shield Ethernet de la forma indicada abajo

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/02.jpg)

## 3.- Conectamos los dos semáforos de la siguiente manera

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/03.jpg)

## 4.- Conectamos una fuente de alimentación apropiada (por USB o por la toma de Corriente del Arduino)
## 5.- Conectamos con un cable ethernet del escudo a un router
## 6.- finalmente debe quedar algo parecido a esto:

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/04.jpg)

## 7.- Creamos una base de datos en un servidor
Yo utilizo [www.remotemysql.com](https://www.remotemysql.com) con la versión gratuita es suficiente y permite la entrada de datos externa

## 8.- Incorporamos los datos de acceso del software como indico abajo

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/05.jpg)

## 9.- La Estructura de la base de datos, debe quedar de la siguiente forma:

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/06.jpg)

## 10. - Cargar el Software en el Arduino y comprobar con la consola que todo funciona correctamente

### NOTAS ADICIONALES

## A.-Notas sobre el cálculo de conversión de los clicks del contador geiger a uSv/h
Para efectuar el adecuado cálculo sobre el tubo del contador, hemos utilizado esta referencia que equivale al tubo utilizado
[https://www.pocketmagic.net/tube-sbm-20-%D1%81%D0%B1%D0%BC-20-geiger-tube/](https://www.pocketmagic.net/tube-sbm-20-%D1%81%D0%B1%D0%BC-20-geiger-tube/)

## B.- Es recomendable instalar todo el conjunto en una caja estanca
Manteniendo el tubo del contador en posición vertical alejada de cualquier fuente de emisión de radiación como ciertos minerales, telas o utensilios radiantes, las antenas de telefonía y los teléfonos móviles asi como cualquier otro emisro de RF o EMF (radiaciones NO ionizantes) NO afectan a las mediciones.
## C.- Los Semáforos y su significado

// 2 leds verdes Muy Seguro

/ 1 leds Verde Seguro

/ 1 leds Amarillo Leve

// 2 leds Amarillos Alto

/ 1 leds Rojo Muy Alto

// 2 leds Rojos Peligro

/// 3 leds rojos y amarillos Alto Peligro

## D.- ¿Qué significan todos los leds apagados?
El sistema no esta conectado y está reintentando la conexión, en el momento que se enciende cualquier led de los semáforos, es indicativo de que la conexión se ha establecido

## E.- Ejemplo de funcionamiento.
[https://www.mundodesconocido.es/radiacion-ionizante-zona-noroeste-de-espana_post/](https://www.mundodesconocido.es/radiacion-ionizante-zona-noroeste-de-espana_post/)

## F.- Convertir los datos de la base de datos a gráfica.
Podéis utilizar esta aplicación gratuita que convierte los datos de SQL a un gráfico en tiempo real.
[https://dashboardbuilder.net](https://dashboardbuilder.net)



