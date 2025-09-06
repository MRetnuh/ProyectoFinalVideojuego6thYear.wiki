# Problemas y sus soluciones:

## Importación del proyecto
Al inicio, tuvimos complicaciones para importar el proyecto. Conseguíamos importarlo pero no de la forma correcta y por ende no ejecutaba. No aparecía la opción de ejecutarlo como aplicación de java. Lo solucionamos mediante dos métodos: el primero fue eliminar dos líneas en dos archivos y luego refrescar el gradle. De este modo, ya podía ejecutar como aplicación de java y mostrar la interfaz. El segundo (el que estamos usando actualmente) fue importarlo desde github vinculando la URL del repositorio. Tras eso, ya podíamos usar el código (y ejecutarlo de la forma correcta) y la ventaja de que para tener la versión mas reciente no había que importar de vuelta, en cambio, solo un git pull desde la terminal.

## Uso del Sprite del personaje
Por razones desconocidas, el código no agarraba las direcciones de las imágenes, tirando como error que no existían, a pesar de que si estaban y no había ningún error gramatical. Suponemos que la carpeta donde estaban las imágenes se había creado mal. Tras crear de vuelta la carpeta, funcionaba y aparecían los sprites.

## Implementación del mapa
Ya que habíamos decidido usar Tiled para los mapas y no poner solamente imágenes estáticas de fondo, tuvimos problemas al tratar de implementar el mapa. El problema no radicaba en las líneas de código de la clase Partida donde cargábamos el mapa, sino en el archivo .tmx. Esto se debía a que el archivo requería que los tiles (pequeñas imágenes) del archivo del mapa estuvieran en el proyecto. La solución fue simplemente añadir todos esos tiles en una carpeta llamada imágenes. Con eso, el mapa funciono bien y aparecía al ejecutar el código. 

## Interacción de Jugador con objeto "Caja"
Una vez colocado un objeto "caja" para hacer que el cambio de personaje tuvimos problemas para entender el porque se rompía el código a la hora de golpear la caja con ataque.

## Modificar los controles
Con los controles tuvimos problemas al momento de adaptarlos con inputController ya que no sabíamos bien como se debía implementar y tuvimos problemas a la hora de adaptarlo para cuando agregamos al segundo jugador.