# Desarrollo del Videojuego:

## Diseño
### HUD 
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/2bcd30f7-2e78-4075-9c84-ffeada42d580" />                                          
 
#### Sigue en desarrollo el diseño. Elegimos este HUD básico debido a que es un prototipo. Tenemos planeado mejorarlo y poner una imagen del personaje.

### Portada y botones
<img width="637" height="511" alt="image" src="https://github.com/user-attachments/assets/7b5dae42-f64c-4561-a42a-6a226c8ba5fd" />
 
#### Queremos que el videojuego sea lo mas atractivo posible, por ende le pedimos a un amigo que haga un dibujo de portada. Por otra parte, elegimos botones para empezar la partida porque es lo basico

### Inicio de la ejecución del código
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/94d02d68-9fd2-41fa-bd60-005de9798a71" />

#### Creamos un nuevo launcher para que al iniciar el juego/codigo, aparezca con la pantalla completa por razones de que es mucho mas apegado a un videojuego y es mas agradable


## Mecánicas
### Subir/bajar el volumen: elegimos (por ahora) que para subir y bajar el volumen tengas que apretar las flechas (↑ ↓), de modo que la de arriba es para aumentar y la de abajo para reducir. Uso de Gdx.input.isKeyPressed, asignando teclas que cambian el valor de una variable float volumen, que sirve para alterar una variable Music.

### Movimientos del personaje: elegimos el clásico WASD por comodidad. Uso de Gdx.input.isKeyPressed, asignando teclas y de acuerdo a la tecla que presiones, la coordenada en x o y del personaje aumenta o decrece.

### Colisiones: en el archivo tmx