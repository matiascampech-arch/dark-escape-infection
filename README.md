# 🎮 Dark Escape: Infection

**Un juego indie de horror en primera persona completamente original.**

> Sobrevive en la oscuridad, lucha por tu vida y escapa de las criaturas mutadas en una atmósfera de terror psicológico.

---

## 📋 Características

### 🎮 Gameplay
- ✅ **Cámara FPS** completa con controles suaves
- ✅ **Sistema de combate** con 3 armas (Pistola, Rifle, Escopeta)
- ✅ **Munición limitada** con gestión estratégica
- ✅ **Inventario dinámico** con items consumibles
- ✅ **5 enemigos diferentes** con IA básica
- ✅ **Sistema de salud y estrés mental**
- ✅ **Linterna con batería limitada**
- ✅ **Puzzles y cierre de puertas**
- ✅ **Guardado y carga de partidas**

### 🗺️ Niveles
1. **Hospital Central** - Inicio del juego
2. **Metro Subterráneo** - Oscuro y acústico
3. **Laboratorio Secreto** - Puzzles complejos
4. **Ciudad Destruida** - Exterior con peligro extremo
5. **Refugio Subterráneo** - Final del juego

### 🎨 Optimización
- **Low Poly** compatible con PCs débiles
- **Sombras Baked** para mejor rendimiento
- **Texturas comprimidas**
- **Sin efectos visuales pesados**
- **Tamaño ligero**

---

## 🚀 Instalación

### Requisitos
- **Godot Engine 4.0+**
- **PC con Windows/Linux**
- **2GB RAM mínimo**
- **Tarjeta gráfica básica**

### Pasos

1. **Clonar el repositorio**
```bash
git clone https://github.com/matiascampech-arch/dark-escape-infection.git
cd dark-escape-infection
```

2. **Abrir en Godot 4**
   - Abre Godot Engine 4
   - Selecciona "Abrir Proyecto"
   - Navega a la carpeta descargada
   - Click en "project.godot"

3. **Ejecutar**
   - Presiona **F5** o click en Play
   - ¡Juega!

---

## 🎮 Controles

| Acción | Tecla |
|--------|-------|
| Mover | W/A/S/D |
| Saltar | Espacio |
| Correr | Shift |
| Disparar | Click izquierdo |
| Recargar | R |
| Linterna | F |
| Interactuar | E |
| Inventario | I |
| Pausa | ESC |

---

## 📁 Estructura del Proyecto

```
dark-escape-infection/
├── project.godot                 # Configuración de Godot
├── README.md                     # Este archivo
├── scripts/
│   ├── utils/
│   │   ├── constants.gd          # Configuración global
│   │   ├── event_bus.gd          # Sistema de eventos
│   │   └── helper_functions.gd   # Funciones auxiliares
│   ├── systems/
│   │   ├── player_stats.gd       # Salud, estrés, batería
│   │   ├── inventory_system.gd   # Gestión de items y armas
│   │   └── game_manager.gd       # Control del juego
│   ├── player/
│   │   ├── player_controller.gd  # Movimiento FPS
│   │   └── weapon_manager.gd     # Sistema de armas
│   └── enemies/
│       └── enemy_base.gd         # Clase base para enemigos
├── scenes/
│   ├── main_menu.tscn            # Menú principal (por crear)
│   ├── game.tscn                 # Escena del juego (por crear)
│   ├── pause_menu.tscn           # Menú de pausa (por crear)
│   └── levels/                   # Niveles del juego
├── assets/
│   ├── sounds/                   # Archivos de audio
│   ├── music/                    # Música de fondo
│   └── placeholder_models/       # Modelos 3D
└── game_data/
    └── saves/                    # Archivos de guardado
```

---

## ⚙️ Sistemas Implementados

### 🔧 Constants.gd
**Configuración centralizada del juego**
- Velocidades de movimiento
- Datos de armas y munición
- Configuración de enemigos (5 tipos)
- Multiplicadores de dificultad
- Mensajes de interfaz

### 🔔 Event Bus.gd
**Sistema de eventos global**
- Señales de jugador (salud, estrés, munición)
- Eventos de enemigos (detection, muerte)
- Eventos de nivel y guardado
- Comunicación entre sistemas sin acoplamiento

### 🛠️ Helper Functions.gd
**Funciones reutilizables**
- Matemáticas (distancia, interpolación)
- Manejo de archivos JSON
- Logging y debug
- Funciones random

### ❤️ Player Stats.gd
**Gestión de estadísticas del jugador**
- Salud (0-100)
- Estrés mental (0-100)
- Resistencia (stamina)
- Batería de linterna
- Sistema de inmunidad

### 🎒 Inventory System.gd
**Gestión de inventario**
- 3 armas diferentes
- Munición por tipo
- Items consumibles
- Sistema de llaves
- Persistencia de datos

### 🎮 Game Manager.gd
**Control central del juego**
- Gestión de niveles
- Sistema de dificultad
- Guardado y carga
- Pausa/reanudación
- Autosave automático

### 🏃 Player Controller.gd
**Controlador FPS**
- Movimiento completo (W/A/S/D)
- Cámara con mouse
- Saltos y agacharse
- Sprint con fatiga
- Raycast para interacción

### 🔫 Weapon Manager.gd
**Sistema de armas**
- Disparos con raycast
- Recarga automática
- Cambio de armas
- Cooldown de fuego
- Efectos de sonido

### 👾 Enemy Base.gd
**Clase base para enemigos**
- Máquina de estados (Idle, Patrol, Chase, Attack)
- Detección por vista y sonido
- Sistema de ataques
- Salud y daño
- IA heredable

---

## 🎯 5 Tipos de Enemigos

1. **Infectado Normal**
   - Velocidad media, resistencia normal
   - Detecta al jugador a 20m
   - Ataca cada 1.5 segundos

2. **Corredor Rápido**
   - Velocidad 8.0, muy peligroso
   - Detecta a 30m
   - Ataca cada 0.8 segundos

3. **Criatura Ciega**
   - No puede ver, detecta sonido a 40m
   - Más lenta (4.0)
   - Ataca fuerte (25 daño)

4. **Mutación Experimental**
   - Armadura (reduce 30% daño)
   - Muy resistente (80 salud)
   - Peligroso y lento

5. **Shadow Stalker**
   - Enemigo invencible
   - Muerte instantánea (100 daño)
   - Aparece en zona final

---

## 💾 Sistema de Guardado

El juego guarda automáticamente cada 5 minutos.

**Datos guardados:**
- Nivel actual
- Dificultad
- Estadísticas del jugador
- Inventario completo
- Timestamp

**Archivos guardados en:** `user://saves/save_X.json`

---

## 🔧 Próximos Pasos

- [ ] Crear escenas 3D (hospitales, metro, laboratorio)
- [ ] Implementar enemigos específicos
- [ ] Agregar modelos Low Poly
- [ ] Sistema de sonido ambiental
- [ ] Puzzles interactivos
- [ ] Menú principal y pausa
- [ ] HUD visual completo
- [ ] Cinemáticas introductorias

---

## 📝 Licencia

**100% Original - Todos los derechos te pertenecen**

Este proyecto es completamente original con:
- ✅ Código único en GDScript
- ✅ Historia original
- ✅ Personajes únicos
- ✅ Enemigos originales
- ✅ Mecánicas propias

---

## 🐛 Reportar Bugs

Si encuentras errores, abre un issue en el repositorio.

---

## 👏 Créditos

**Desarrollador:** matiascampech-arch
**Motor:** Godot Engine 4
**Género:** Survival Horror
**Estado:** En desarrollo

---

**¡Disfruta el terror! 🎮👾**
