# Contador de coches por color

Página para el móvil que cuenta los coches de cada color.

**Abrir la app:** https://ema2016git.github.io/contador-coches/

- **Cámara fija (por defecto):** con el dispositivo quieto, cada coche que cruza la franja central
  cuenta un paso y se suma por su color. Sirve para coches rápidos, pequeños o de juguete, y cuenta cada vuelta.
- **Cámara en mano:** el propio dispositivo reconoce los coches, los sigue para no contarlos dos veces
  y los suma por color.
- **Foto:** alternativa cuando la cámara no está disponible.
- **A mano:** tocar un color suma un coche; el botón "−" resta uno.

## Cómo funciona

- La detección se hace en el dispositivo con TensorFlow.js y el modelo COCO-SSD
  (`ssdlite_mobilenet_v2`), guardado en `model/` como archivos `.js` (pesos en base64) para cargarlo sin `fetch`. No se envía ninguna imagen a ningún servidor.
- El color sale de los píxeles de la carrocería, así que puede fallar con sombras, reflejos o de noche.
- La cuenta se guarda en el navegador del dispositivo (localStorage).

## Probar en local

Hay que servir la carpeta por HTTP (la cámara y el modelo no funcionan abriendo el archivo directamente):

    python -m http.server 8000 --bind 127.0.0.1

## Créditos

El modelo de `model/` es el COCO-SSD de TensorFlow.js (licencia Apache 2.0), descargado de
`storage.googleapis.com/tfjs-models/savedmodel/ssdlite_mobilenet_v2`. Los archivos de pesos
se han convertido a archivos `.js` con los mismos datos en base64.
