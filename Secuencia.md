La secuencia correcta
El navegador lee el HTML y arma el DOM al mismo tiempo. Leer el HTML y crear el DOM son el mismo trabajo, no dos pasos separados.
Termina de leer: el DOM queda completo y readyState pasa a "interactive".
Corren los scripts defer, uno por uno y en orden.
Se dispara DOMContentLoaded y el navegador llama a los listeners que estaban anotados.
Cargan imágenes y CSS, y readyState pasa a "complete". Se dispara load.


1. El DOM se crea antes de los defer, no después. En tu secuencia pusiste los defer y luego el DOM. Es al revés: los defer necesitan que el DOM ya esté completo, y por eso esperan.

2. Los scripts normales sí corren antes, durante la lectura del HTML. El navegador frena, descarga, ejecuta y sigue leyendo. No necesitan que el DOM esté completo, pero solo ven lo que ya se leyó. Si un script normal pide un elemento que está más abajo en el HTML, obtiene null. Por eso existen defer y DOMContentLoaded.

3. Los normales y los async no corren “después”. Todos corren en el mismo hilo de JavaScript, uno a la vez. Lo que cambia es cuándo: los normales mientras se lee el HTML, los defer al terminar de leerlo y los async apenas se descargan (en cualquier momento).