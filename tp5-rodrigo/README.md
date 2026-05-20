1- elegi esas dos porque creo que me parecieron las mas apropiadas para poder hacer cambios pero tampoco tan drasticos en todo el portafolio pero si que le dan un toque que queda bien a la vista.

2- Pseudo-clase (:hover): sirve para aplicar estilos cuando un elemento está en un estado especial o en una interacción.

Por ejemplo, :hover cambia el estilo cuando el usuario pasa el mouse sobre el elemento.

Pseudo-elemento (::before): sirve para crear o seleccionar una parte específica y virtual de un elemento.

Por ejemplo, ::before permite agregar contenido antes del texto de un elemento sin modificar el HTML.

3- :hover va antes de :active en el css. Si los invertís, el estilo de :hover puede sobrescribir al de :active, entonces si haces clic no se ve el cambio en la pantalla del estado activo. Esto pasa porque cuando las dos reglas tienen la misma especificidad, la última escrita tiene el primer lugar por asi decirlo.

4- ::selection es un pseudo-elemento y me di cuenta porque primero se escribe con doble dos puntos(::), no como las pseudo clases que se escriben con un solo dos puntos(:), tambien de por si ::selection ya habla de un elemento como antes dicho pseudo-elemento.

6-si afecto las dos listas pero pude resolverlo,cuando use li:first-child se colocaron todas de la primera fila de cada lista en el mismo color, pero lo que hice para arreglarlo fue identificar las el li:first-child para que se dirija a habilidades. Cuando puse :last-child se cambio y se puso abajo, en la ultima fila, creo que eso es en lo unico que cambia.

7- la diferencia entre object-fit: cover y object-fit: contain es que object-fit: cover lo que hace es ajustar la imagen al contenedor sin deformarlo, no como object-fit: contain ajusta dentro de su contenedor manteniendo su proporción original y como estirando la imagen