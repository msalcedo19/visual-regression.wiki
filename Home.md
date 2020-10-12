# Taller 6

## Preguntas

¿Qué información puedo obtener de una imagen al usar resembleJS y que significado tiene cada uno de los componentes de la respuesta?.

Se puede obtener información básica de la imagen como su composición rgb y el brillo. Ejemplo:
  
      red: 255,

      green: 255,

      blue: 255,

      brightness: 255


¿Qué información puedo obtener al comparar dos imágenes?

Se puede obtener el porcentaje de discordancia entre las dos imágenes aproximada a dos decimales o con todos los decimales. Además, se puede saber si tienen las mismas dimensiones.

      misMatchPercentage : 100, // %

      isSameDimensions: true, // or false

      dimensionDifference: { width: 0, height: -1 }, // defined if dimensions are not the same

      getImageDataUrl: function(){}
    

¿Qué opciones se pueden seleccionar al realizar la comparación ?

Se puede escalar la segunda imagen, para que tenga las mismas dimensiones que la primera. Además, se puede ignorar el antialiasing, el Alpha o los colores de una imagen.

      .scaleToSameSize()

      .ignoreColors()

      .ignoreAlpha()

      .ignoreAntialiasing()

## Funcionamiento
![Imagen1](https://github.com/msalcedo19/visual-regression/blob/master/img1.png)

![Imagen2](https://github.com/msalcedo19/visual-regression/blob/master/img2.png)

![Funcionamiento](https://github.com/msalcedo19/visual-regression/blob/master/taller6.gif)