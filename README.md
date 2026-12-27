# Contador de coches por color

Página para el móvil que cuenta los coches de cada color.

- **Cámara en directo:** se enciende la cámara, se apunta a los coches y se van sumando solos por color.
- **Foto:** alternativa cuando la cámara no está disponible.
- **A mano:** tocar un color suma un coche; el botón "−" resta uno.

Es un único archivo, `index.html`, pensado para funcionar como artifact de Claude:
el reconocimiento de los coches lo hace Claude a través de las capacidades `sample`
(con imágenes) y `camera` de la página. Abierto fuera de ahí, solo funciona el conteo a mano.

La cuenta se guarda en el navegador del dispositivo (localStorage).
