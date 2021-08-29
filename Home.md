La idea es hacer un sistema de riego que tenga la capacidad de regar independientemente y que el usuario pueda controlar el riego por una página en la que se ven los valores de humedad de cada sector, la temperatura, si las válvulas están abiertas o cerradas, si hay agua o no, y si hay un error que código de error hay.

![](https://user-images.githubusercontent.com/62080927/131259867-be8476e2-6cdc-412e-99b1-7ae348a15b92.jpeg)

Como la presión del agua no es la suficiente para regar todos los sectores al mismo tiempo el código tiene una función que evalúa los sectores y riega de a uno por vez, este sistema pasó la prueba en el prototipo del sistema automático

![](https://user-images.githubusercontent.com/62080927/131260231-236340b7-48cb-40cb-95d9-b0c8e1c97ed2.jpeg)

Si el código encuentra un error en la parte de hardware se va a prender un led rojo, cuando el usuario apriete un pulsador otro led amarillo va a dar un código de error entre 01 y 06 en código morse.
El circuito que envía la información a la página es una placa nodeMCU ESP8266, pero como esa placa no tiene suficientes entradas analógicas, los valores son transmitidos por comunicación serie desde el arduino UNO hacia el ESP8266 como un archivo JSON que es después decodificado y enviado a la página.