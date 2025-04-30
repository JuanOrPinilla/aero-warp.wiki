🗓️ Semana 5 - Aero Warp

## Integrantes

| Nombre               | Correo institucional       | 
|----------------------|----------------------------|
| Juan David Orduz             | j.orduz@uniandes.edu.co       | 
| Henry Santiago Antolínez             | h.antolinez@uniandes.edu.co        | 
| David Pérez Cárdenas          | d.perezc23@uniandes.edu.co        | 

---

## Propuesta técnica del proyecto

Desde un punto de vista técnico y arquitectónico, el proyecto será desarrollado utilizando:

- **Lenguaje:** Python
- **Motor / Framework:** Pygame
- **Patrón arquitectónico:** Implementación del patrón Entidad-Componente-Sistema (ECS) de forma manual para separar los datos (componentes), lógica (sistemas) y entidades.
- **Archivos de configuración:** Se utilizan archivos JSON para definir la configuración de entidades y personajes (atributos como velocidad, salud, sprites, etc.).
- **Modularidad:** El proyecto está dividido en módulos independientes para entrada del jugador, lógica de movimiento, sistema de colisiones, IA enemiga, renderizado y manejo de eventos.
- **Distribución:** Se utiliza PyInstaller para empaquetar el proyecto como un archivo ejecutable `.exe`, facilitando su distribución y ejecución sin necesidad de instalar dependencias.
- **Control de versiones:** Git + GitHub para trabajo colaborativo, gestión de ramas, y documentación del progreso semanal.

---

## Documento de avance

### 🔧 Descripción inicial de la arquitectura (ECS)

## 🧩 Entidades

Las entidades representan objetos del juego. No contienen lógica ni datos por sí mismas, pero se definen por sus componentes.

| **Entidad**    | **Descripción**    |
|----------------|--------------------|
|                |                    |

## 🧩 Componentes

Los componentes contienen los datos. Se adjuntan a las entidades para dotarlas de comportamiento.

| **Componente**         | **Descripción**  |
|------------------------|------------------|
|                        |                  |

---

## ⚙️ Sistemas

| **Sistema**      | **Descripción**     |
|------------------|---------------------|
|                  |                     |

Los sistemas contienen la lógica del juego. Se ejecutan sobre entidades que tengan ciertos componentes.


