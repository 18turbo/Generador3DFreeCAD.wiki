Cree las vistas adecuadas con bocetos (sketch) con el banco de trabajo SKETCHER.

Para la generación de un objeto 3D, se necesitan, al menos 2 vistas, que deben corresponderse a la Planta, Alzado y/o Lateral de la pieza. 

Los salientes no los interpreta por el momento, pero los agujeros sí. Un boceto puede contener varios contornos, siempre y cuando no se crucen o sean vaciados (agujeros).

Una vez creados los sketch (bocetos), active el script pulsando el icono de la barra. En la ventana de tareas, debe asignar a cada vista el boceto correcto.

Cuando termine, pulse "OK", lo que generará el objeto sólido en 3D.

Si solo ha creado dos bocetos para dos vistas, deje la tercera vista (sea cual sea) sin activar (sin acivar ningún sketch).

Las vistas se quedan ocultas.

## Offset y Longitud en cada vista

Cada extrusión (en cada vista) puede controlarse mediante un offset (es decir, una separación inicial de la extrusión), y una longitud (es decir, el recorrido de extrusión definido)

## Crear Carpeta automáticamente para vistas

Desde la versión 0.0.12BETA, se incluye un casilla (que está marcada por defecto). Si se mantiene marcada, cuando se pulsa "OK" se creará automáticamente una carpeta donde guardará las vistas de la pieza. Esta opción se incorporó en la versión 0.0.16 BETA del proyecto.


## Ocultar vistas al generar el sólido

Por defecto esta casilla en el Generador 3D estará activa. Si se mantiene, ocultará las vistas una vez generado correctamente el sólido. Si se desmarca, el script mantendrá el estado de las vistas tal cual está.


## Tolerancia 3D

Desde la versión 0.0.11BETA, se incluye una tolerancia 3D que está **predefinida en 0.01 mm**. Puede dejarse a 0 o un valor superiora cero y menor a 100. El valor por defecto es el adecuado y en la mayoría de los casos esta tolerancia no afecta al resultado final. Solo en algunas formas, el valor 0 podría dar fallo en las operaciones booleanas. Los demás valores positivos NO deberían afectar a la pieza final.

Cuando se introduce una longitud determinada en las vistas, se recomienda poner la tolerancia 3D a 0. Pero si se hace una extrusión "normal" (sin offset ni longitud) se recomienda una tolerancia de 0,01 o mayor.


## Notas de funcionamiento

Si una vista se asigna de forma equivocada (por ejemplo, una vista en Planta se asigna a un frontal), aunque hace la operación, el resultado no será correcto. Esto, por el momento no está depurado. Este script es una versión BETA. No usar sin la pertinente copia de seguridad de los modelos a realizar.


## Vídeo de funcionamiento:


[![Vídeo de Youtube](https://i9.ytimg.com/vi/wODulASYc_s/maxresdefault.jpg?time=1659626400000&sqp=CKDHr5cG&rs=AOn4CLB4iP9ExX4EKld1cP8v3efhnbHfhg)](https://www.youtube.com/watch?v=wODulASYc_s )