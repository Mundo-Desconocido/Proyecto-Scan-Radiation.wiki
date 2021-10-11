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
## 5.- Conectamos con un cable ethernet el escudo a un router
## 6.- finalmente debe quedar algo parecido a esto:

![](https://www.mundodesconocido.es/wp-content/uploads/2021/10/04.jpg)

