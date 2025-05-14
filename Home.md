# Propuesta del Juego: Juego inspirado en Bro Force 
![](https://lh3.googleusercontent.com/proxy/N5_5AoFqgx9jMvou-WYsEZBrAhGovAx7nDQiyMOgRf8KNe059Ov8cZX5fqF1lnjQmPPvzC43PGTVBmNxiZQegH8oEpRFN8kdreicQx43f_8fDw7En68)
## Laboratorio y Programación 6to año

**Fecha:** 20/04/2025  
**División:** 6to 2da  
**Integrantes del grupo de trabajo:**
- Kevin De Groote  
- Eynar Mejía  
- Eduardo Orsi  

## Tabla de Contenidos
- ## 1. INTRODUCCIÓN
  - ### 1.1 Objetivo
  - ### 1.2 Alcance
- ## 2. TEMAS A INVESTIGAR
- ## 3. DESCRIPCIÓN DE LA PROPUESTA
  - ### 3.1 Controles
  - ### 3.2 Gráficos o bocetos ilustrativos
  - ### 3.3 Mecánica del juego
  - ### 3.4 Elementos Claves
- ## 4. APORTES
- ## 5. APROBACIÓN

## 1. INTRODUCCIÓN

### 1.1 Objetivo

Crear un juego inspirado en el videojuego *Bro Force*, en el que dos jugadores recorrerán niveles con vista lateral enfrentándose a enemigos mediante el uso de diferentes personajes de anime.

La perspectiva del juego será de tipo scroll lateral o side-scroller.

Se incluirá un modo cooperativo local/en red y un modo solitario. El cooperativo podrá jugarse de forma local o a través de red, conectando a dos jugadores para que avancen juntos por los niveles.

En cuanto al gameplay, el jugador tendrá una vida (a no ser que utilice a personajes que como habilidad especial tengan 2 vidas) que perderá al mínimo daño que reciba del enemigo. En el caso de los enemigos aplica lo mismo, mayoritariamente enemigos con 1 vida a excepción de algunos. Sin embargo, el otro jugador podrá revivir a su compañero mediante el contacto de una caja especial.
![](https://shared.cloudflare.steamstatic.com/store_item_assets/steam/apps/274190/ss_6251732e2da9375775452863b8b8de763da7a7c9.1920x1080.jpg?t=1728690033)

### 1.2 Alcance

**Alcance deseable:**
- El juego contará con 15 niveles (3 regiones de 5 niveles cada una).
- Habrá 4 enemigos diferentes por cada región, con habilidades únicas.
- El jugador podrá elegir entre 8 personajes jugables, cada uno con habilidades distintas.
- El mapa tendrá destrucción de entorno que cambiará con la interacción del jugador.
- Habilidad super especial que solo puede usarse una vez, pero se recarga al encontrar una caja especial.
- Cajas especiales que permiten cambiar de personaje (al azar).
- Jefes al final de cada región.
- Modo solitario disponible.

**Alcance mínimo:**
- 2 niveles (2 regiones diferentes).
- 4 tipos de enemigos en total.
- 4 personajes jugables, pero solo se puede cambiar al inicio del nivel.
- No habrá cajas para recargar la habilidad especial.
- Las cajas para revivir al compañero seguirán presentes.
- Un solo jefe en todo el juego.
- Solo modo multijugador.

## 2. TEMAS A INVESTIGAR

### Bibliotecas y frameworks ideales para creación de videojuegos:
- LibGDX: saber cómo utilizar este framework y sus herramientas.

### Música y Efectos Sonoros:
- Búsqueda de efectos adecuados para el gameplay.
- Implementación de efectos sonoros en LibGDX.

### Herramientas de creación de diseños de personajes y mapas:
- Tiled: crear mapas y saber cómo integrarlos en LibGDX.
- Piskel: diseñar personajes con tamaños y detalles adecuados, e integrarlos al código.

### Assets para el videojuego:
- Crear sprites para personajes y enemigos con Piskel.
- Crear animaciones fluidas para movimientos.

### Gestión del proyecto:
- Uso de Git para control de versiones, permitiendo revertir errores y seguir el desarrollo.

### Multijugador en red:
- Comunicación cliente-servidor.
- Implementación de sockets TCP para sincronización de acciones como ataques, revivir y movimiento.
- Manejo compartido de físicas y colisiones.

## 3. DESCRIPCIÓN DE LA PROPUESTA

### 3.1 Controles

- Movimiento: teclas A y D para moverse, W para saltar.
- Interacción: el jugador choca con las cajas para revivir o recargar habilidades.
- Ataque: click izquierdo del mouse.

### 3.2 Gráficos o bocetos ilustrativos

- Personajes jugables: basados en protagonistas de series o videojuegos.
- Enemigos: soldados con diferentes armaduras.
- Cajas especiales 1: reviven al compañero.
- Cajas especiales 2: cambian el personaje al azar.
- Jefe: enemigo fuerte con mecánicas únicas.

Ejemplo: personaje jugable
![leone_de_frente(detenida)](https://github.com/user-attachments/assets/451b66e3-017a-4924-aee6-439daa718f4e)

Ejemplo: enemigo
![enemy2](https://github.com/user-attachments/assets/e9c612eb-86ce-4c05-a00b-fe764239708c)

Ejemplo: jefe
![esdeath](https://github.com/user-attachments/assets/c4d9eb27-1132-4f36-844e-2cdc81964cf0)

### 3.3 Mecánica del juego

- **Objetivo del jugador:** llegar al final del nivel eliminando enemigos.
- **Sistema de puntuación:**
  - Puntos por enemigos derrotados.
  - Bonificaciones por tiempo, muertes y finalización.
  - Puntaje mostrado al final del nivel y en ranking.

- **Progresión de dificultad:**
  - Cada región aumenta la dificultad.
  - Aumenta la cantidad y variedad de enemigos y sus habilidades.
  - Mapas más grandes.
  - Jefes más complejos con más vida y mecánicas especiales.

- **Progresión del juego:**
  - Un jugador inicia la partida.
  - El segundo puede unirse.
  - Se recorren niveles hasta el jefe final.
  - Si lo vencen, aparecen los créditos.

### 3.4 Elementos Claves

- **Mapas con enemigos definidos:** los enemigos aparecen en zonas fijas, IA variable.
- **HUD (interfaz de usuario):**
  - Barra de vida (superior izquierda).
  - Icono del personaje y estado de la habilidad especial.
  - Puntaje (superior derecha).
  - Estado del compañero (si está vivo o muerto) en multijugador.

- **Multijugador en red:**
  - Arquitectura cliente-servidor.
  - Sincronización de movimientos, disparos, eventos.
  - El servidor mantiene el estado global.
  - TCP para estabilidad, UDP opcional para efectos.

## 4. APORTES



## 5. APROBACIÓN


