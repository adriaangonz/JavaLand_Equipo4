# ⚔️ JavaLand vs. El Compilador Oscuro — Equipo 4

![Java](https://img.shields.io/badge/Java-25-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![NetBeans](https://img.shields.io/badge/IDE-NetBeans%20(Ant)-1B6AC6?style=flat-square&logo=apachenetbeanside&logoColor=white)
![JUnit](https://img.shields.io/badge/Tests-JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)

Juego **RPG por turnos en Java** donde los **Valientes de JavaLand** recorren el mapa, recolectan objetos y equipamiento, y se enfrentan a monstruos hasta derrotar a las fuerzas del **Compilador Oscuro**.

---

## ✨ Características y arquitectura

El proyecto sigue una arquitectura orientada a objetos separando **interfaces** (`javaland_interfaces`) e **implementaciones** (`javaland_equipo4`):

- **Personajes y facciones**: `Personaje`, `Valiente`, `Monstruo` y el jefe final `CompiladorOscuro`.
- **Combate por turnos**: Sistema de batalla (`Combate` / `CombateInterface`) con pruebas unitarias en `test/javaland_equipo4/CombateTest.java`.
- **Equipamiento e inventario**: `Objeto`, `Arma`, `Escudo`, `Planta`, `Inventario` y `GeneradorObjetos`.
- **Gestión del mundo**: `Mapa`, `Juego`, `GestorValientes` y `GestorMonstruos`.

---

## 📁 Estructura del proyecto

```text
JavaLand_Equipo4/
├── src/
│   ├── javaland_equipo4/          # Clases principales del RPG
│   │   ├── JavaLand_Equipo4.java  # Punto de entrada (main)
│   │   ├── Juego.java             # Bucle principal del juego
│   │   ├── Mapa.java              # Gestión del tablero/mapa
│   │   ├── Combate.java           # Lógica de combate por turnos
│   │   ├── Personaje.java / Valiente.java / Monstruo.java / CompiladorOscuro.java
│   │   ├── Inventario.java / GeneradorObjetos.java / Objeto.java / Arma.java / Escudo.java / Planta.java
│   │   └── GestorValientes.java / GestorMonstruos.java
│   └── javaland_interfaces/       # Contratos e interfaces del sistema
├── test/
│   └── javaland_equipo4/
│       └── CombateTest.java       # Tests del sistema de combate
└── nbproject/                     # Configuración de proyecto NetBeans
```

---

## 🚀 Cómo ejecutar

### Desde NetBeans
1. Abre **Apache NetBeans** y selecciona *Open Project...* sobre la carpeta `JavaLand_Equipo4`.
2. Pulsa **Run Project (F6)** (clase principal: `javaland_equipo4.JavaLand_Equipo4`, Java 25).

### Desde terminal (compilación manual)
```bash
mkdir -p out
javac -d out src/javaland_interfaces/*.java src/javaland_equipo4/*.java
java -cp out javaland_equipo4.JavaLand_Equipo4
```

---

## 👥 Integrantes del Equipo 4

- Saul G.
- Adrián
- Marcos
- Ciro
- Diego Berdial
- Miguel Meñaca
