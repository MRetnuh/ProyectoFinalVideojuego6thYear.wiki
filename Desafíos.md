# Problemas y sus soluciones:

## Importación del proyecto
Al inicio, tuvimos complicaciones para importar el proyecto. Conseguíamos importarlo pero no de la forma correcta y por ende no ejecutaba. No aparecía la opción de ejecutarlo como aplicación de java. Lo solucionamos mediante dos métodos: el primero fue eliminar dos líneas en dos archivos y luego refrescar el gradle. De este modo, ya podía ejecutar como aplicación de java y mostrar la interfaz. El segundo (el que estamos usando actualmente) fue importarlo desde github vinculando la URL del repositorio. Tras eso, ya podíamos usar el código (y ejecutarlo de la forma correcta) y la ventaja de que para tener la versión mas reciente no había que importar de vuelta, en cambio, solo un git pull desde la terminal.

## Uso del Sprite del personaje
Por razones desconocidas, el código no agarraba las direcciones de las imágenes, tirando como error que no existían, a pesar de que si estaban y no había ningún error gramatical. Suponemos que la carpeta donde estaban las imágenes se había creado mal. Tras crear de vuelta la carpeta, funcionaba y aparecían los sprites.