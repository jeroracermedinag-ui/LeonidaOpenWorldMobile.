# Leonida Open World Mobile — Prototipo 0.3

Proyecto original en Godot 4 para un juego 3D de mundo abierto inspirado en una ciudad costera ficticia. No contiene recursos, marcas, mapas ni contenido propietario de GTA.

## Novedades de 0.3
- Objetos físicos dinámicos: cajas y barriles con colisiones y gravedad.
- El deportivo puede empujar objetos rígidos al chocar.
- Tienda ficticia y misión arcade activable al acercarse.
- Sistema de búsqueda de 1 a 5 estrellas.
- Patrullas policiales arcade que persiguen al jugador y pueden detenerlo.
- Se mantiene la conducción básica, el cambio de cámara y los controles táctiles de la versión 0.2.

## Contenido y seguridad
Las misiones son ficticias y abstractas. Esta versión no incluye armas reales ni instrucciones para cometer delitos. En una actualización futura se pueden añadir herramientas de juego claramente fantásticas y no dañinas.

## Rendimiento
Se limita la cantidad de objetos dinámicos y patrullas según el nivel de búsqueda para cuidar el rendimiento en móviles de 4 GB de RAM.

## Abrir el proyecto
1. Instala Godot 4.2 o posterior.
2. Descomprime el ZIP.
3. Importa `project.godot` en Godot.
4. Ejecuta el proyecto. Esta entrega es código fuente y todavía requiere pruebas en Godot y en un teléfono Android.

## Controles
- Pantalla táctil: cruceta, ACELERAR, FRENO, ENTRAR / SALIR, CÁMARA y MISIÓN TIENDA.
- Teclado: WASD/flechas, E para entrar/salir y V para cambiar cámara.


## Prototipo 0.4 - ciudad viva optimizada para móviles
- Añadidos 6 peatones de bajo coste (mallas simples, sin colisiones ni IA pesada).
- Añadidos 4 vehículos de tráfico decorativos (sin simulación física).
- Movimiento de peatones y tráfico actualizado a unos 15 Hz.
- Personajes y vehículos lejanos se ocultan para reducir trabajo de renderizado.
- Sombras en tiempo real y antialiasing 3D desactivados para reducir carga gráfica.
- Se mantiene el renderizador Godot Compatibility para móviles.

**Objetivo de rendimiento:** apuntar a teléfonos Android con 4 GB de RAM. El rendimiento real depende también del procesador, GPU, resolución, temperatura y versión de Android; se debe probar en el dispositivo antes de prometer ausencia total de lag.
