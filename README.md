# Tetris_java

## Objetivo

El objetivo de este proyecto es realizar el juego de Tetris en java utilizando los conceptos de POO ademas de implementar mecanicas nuevas para la jugabilidad de este mismo y su interfas grafica

Este proyecto consiste en crear una version del juego Tetris desarrollado en Java .En un tablero de 10*20 casillas con piezas de 7 formas distintas (I,O,T,Z,J y L) el jugador puede interactuar moviendolas ,rotandolas y acelerando la caida .Cada fila completa se eliminara y suma puntos y el juego termian cuando las piezas se aplilan hasta llegar a la parte superior 

Esto se organiza mediante clases con diferentes responsabilidades 
*Tipotetromino:descrive las piezas 
*Pieza:las mueve y rota
*Tablero:guarda los bloques y valida las reglas 
*Juego:cordina la partida
*Renderizador:dibuja
*ManejadorEntrada:lee el teclado
*Main:arma el programa 
