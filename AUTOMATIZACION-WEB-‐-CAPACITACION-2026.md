## Resolucion de la Actividad
### 1.- Elegir 3 flujos del sitio demo: https://www.saucedemo.com/
-Flujo 1: Carrito (gestión del carrito)
Este flujo consiste en agregar y quitar productos del carrito desde el inventario y desde el carrito, validando el contador (badge), la correcta visualización de los ítems agregados y que la información (nombre/precio) se mantenga consistente al navegar entre páginas.<br>
-Flujo 2: Checkout con validaciones (campos obligatorios y errores)
Este flujo consiste en iniciar el proceso de compra y validar el comportamiento del formulario de checkout cuando faltan datos obligatorios (First Name, Last Name, Postal Code), comprobando que el sistema muestre mensajes de error y no permita continuar hasta completar la información requerida.<br>
-Flujo 3: Menú lateral (logout y reset app state)
Este flujo consiste en interactuar con el menú hamburguesa (sidebar), validando el cierre de sesión (Logout), el retorno a inventario con “All Items” y el restablecimiento del estado de la app con “Reset App State” (por ejemplo, limpiar carrito y resetear botones de “Add to cart”).<br>
### 2.- Para cada uno, decidir ¿qué automatizar ahora / después / no? (y porqué)
-Flujo 1: Carrito (gestión del carrito)<br>
Automatizar ahora: agregar 1 producto al carrito desde inventario y validar badge = 1, ingreso a carrito y que el producto aparece con nombre y precio correctos.<br>
Por qué: es parte crítica para poder comprar; si esto falla, el checkout pierde sentido.<br>
Automatizar después: agregar varios productos, quitar desde inventario y desde carrito, y validar persistencia del carrito al navegar (ir a detalle y volver, volver al inventario, etc.).<br>
Por qué: amplía cobertura con mayor combinación de casos sin bloquear el flujo principal.<br>
No automatizar: validaciones visuales/estéticas del badge, estilos de cards, orden por UI no funcional.<br>
Por qué: son frágiles ante cambios de UI y aportan poco valor funcional.<br>
-Flujo 2: Checkout con validaciones (campos obligatorios y errores)<br>
Automatizar ahora: checkout con datos faltantes (First Name vacío, Last Name vacío, Postal Code vacío) validando mensaje de error y que no avance.<br>
Por qué: validación crítica de reglas del negocio y control de errores, muy relevante en banca/retail.<br>
Automatizar después: variaciones con espacios en blanco, combinaciones de campos vacíos, y casos válidos mínimos que permitan continuar.<br>
Por qué: se cubren bordes sin aumentar demasiado el costo de mantenimiento.<br>
No automatizar: pruebas exhaustivas de longitudes máximas, caracteres especiales para todos los campos, combinatorias masivas.<br>
Por qué: son muchas combinaciones y suelen cubrirse mejor con validaciones unitarias/contratos; alto costo y baja ganancia en demo.<br>
-Flujo 3: Menú lateral (logout y reset app state)<br>
Automatizar ahora: Logout y validar retorno a login; adicionalmente validar que no se puede acceder a inventario sin sesión (por ejemplo, refrescar o volver atrás).<br>
Por qué: es crítico para control de sesión y seguridad básica.<br>
Automatizar después: “Reset App State” para validar que limpia el carrito y resetea el estado de los productos; “All Items” para volver a inventario.<br>
Por qué: son útiles para regresión y estabilidad del entorno de pruebas, pero no siempre bloquean la compra.<br>
No automatizar: navegación hacia páginas externas (por ejemplo “About” si redirige fuera del sitio) o links que dependan de terceros.<br>
Por qué: alta inestabilidad por dependencias externas y cambios fuera de control.<br>
### 3. Indicar si sería: smoke, regresión o e2e <br>
-Flujo 1: Carrito (gestión del carrito)<br>
Es un Smoke Test porque valida una funcionalidad crítica previa al checkout y también un Regression Test al cubrir agregar/quitar y múltiples ítems.<br>
-Flujo 2: Checkout con validaciones (campos obligatorios y errores)<br>
Es un Regression Test porque valida reglas y mensajes de error que suelen romperse con cambios en formularios; y puede considerarse parte de un E2E cuando se encadena con compra completa.<br>
-Flujo 3: Menú lateral (logout y reset app state)<br>
Es un Smoke Test por el Logout (crítico) y un Regression Test por el “Reset App State” y navegación interna que puede afectarse con cambios frecuentes en UI.<br>