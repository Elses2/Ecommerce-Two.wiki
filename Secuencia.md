La secuencia correcta
El navegador lee el HTML y arma el DOM al mismo tiempo. Leer el HTML y crear el DOM son el mismo trabajo, no dos pasos separados.
Termina de leer: el DOM queda completo y readyState pasa a "interactive".
Corren los scripts defer, uno por uno y en orden.
Se dispara DOMContentLoaded y el navegador llama a los listeners que estaban anotados.
Cargan imágenes y CSS, y readyState pasa a "complete". Se dispara load.