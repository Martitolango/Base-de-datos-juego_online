CREATE DATABASE IF NOT EXISTS Juego_online;
USE Juego_online;

CREATE TABLE Clanes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(12) NOT NULL,
    creado DATE NOT NULL DEFAULT (CURRENT_DATE)
);

CREATE TABLE Jugadores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nickname VARCHAR(12) NOT NULL UNIQUE,
    nivel INT NOT NULL DEFAULT 1,
    dinero INT NOT NULL DEFAULT 0,
    clan_id INT NULL,
    FOREIGN KEY (clan_id) REFERENCES Clanes(id)
);

CREATE TABLE Objetos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(20) NOT NULL UNIQUE,
    tipo ENUM('melee','rango','magia','armadura','consumible') NOT NULL,
    calidad ENUM('comun','poco_comun','raro','epico','legendario') NOT NULL
);

CREATE TABLE Inventario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    jugador_id INT NOT NULL,
    objeto_id INT NOT NULL,
    cantidad INT NOT NULL DEFAULT 1,
    FOREIGN KEY (jugador_id) REFERENCES Jugadores(id),
    FOREIGN KEY (objeto_id) REFERENCES Objetos(id)
);