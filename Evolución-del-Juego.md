# Desarrollo del Videojuego:

## Diseño
### HUD 
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/2bcd30f7-2e78-4075-9c84-ffeada42d580" />                                          
 
#### En desarrollo el diseño. Elegimos este HUD básico debido a que es un prototipo. Tenemos planeado mejorarlo y poner una imágen del personaje.

### Portada y botones
<img width="637" height="511" alt="image" src="https://github.com/user-attachments/assets/7b5dae42-f64c-4561-a42a-6a226c8ba5fd" />
 
#### El videojuego debe ser lo mas atractivo posible, por ende le pedimos a un amigo que haga un dibujo de portada. Por otra parte, elegimos botones para empezar la partida porque es lo básico.

### Inicio de la ejecución del código
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/94d02d68-9fd2-41fa-bd60-005de9798a71" />

#### Creación de un nuevo launcher para que al iniciar el juego/código, aparezca con la pantalla completa por razones de que es mucho más apegado a un videojuego y es más agradable.

### Mapa
<img width="1053" height="518" alt="image" src="https://github.com/user-attachments/assets/21fbda9a-7d74-463d-9462-781f1dea2c16" />

#### Uso de archivos tmx creados en Tiled debido a más profesionalismo y mayor grado de comodidad para la implementación de colisiones.

## Mecánicas
### Subir/bajar el volumen
Elección temporal que para subir y bajar el volumen tengas que apretar las flechas (↑ ↓), de modo que la de arriba es para aumentar y la de abajo para reducir. Uso de Gdx.input.isKeyPressed, asignando teclas que cambian el valor de una variable float volumen, que sirve para alterar una variable Music.

### Movimientos del personaje
El clásico WASD por comodidad. Uso de Gdx.input.isKeyPressed, asignando teclas y de acuerdo a la tecla que presiones, la coordenada en x o y del personaje aumenta o decrece.

### Colisiones
El sistema de colisiones evita que el personaje pueda atravesar paredes u obstáculos definidos en el mapa .tmx. Estas zonas están definidas como objetos rectangulares dentro de una capa llamada "colisiones". El jugador elige a donde moverse, entonces el personaje calcula hacia dónde quiere ir. Sin embargo, antes de moverse realmente, se genera una "hitbox tentativa"(El personaje no se mueve sino que esto calcula el espacio que ocuparia su hitbox si se moviera a alguna de las direcciones). Luego se recorre la capa de colisiones del mapa buscando si esa hitboxTentativa se superpone con alguno de los rectángulos de la capa "colisiones". Finalmente, se verifica si dos rectángulos se solapan. Si eso sucede, significa que el personaje está intentando entrar en una zona bloqueada. Decisión de movimiento: Si no hubo colisión, el personaje se mueve normalmente a la nueva posición. Sin embargo, si hubo colisión, el personaje se queda donde estaba (se vuelve a aplicar su posición actual).