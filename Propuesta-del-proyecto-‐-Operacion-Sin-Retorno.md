# Propuesta del Proyecto - Operación Sin Retorno
**Laboratorio y Programación – 6to año**  
**Tema:** Videojuego de plataforma en 2D  
**Fecha:** 21/04/25  

**Integrantes del grupo:**  
- Luca Amodeo  
- Tiziano Roberti  

---

## Índice
1. [Introducción](#1-introducción)  
   1.1 [Objetivo](#11-objetivo)  
   1.2 [Alcance](#12-alcance)  
2. [Descripción de la Propuesta](#2-descripción-de-la-propuesta)  
   2.1 [Cómo se va a trabajar este proyecto](#21-cómo-se-va-a-trabajar-este-proyecto)  
   2.2 [Descripción del Juego](#22-descripción-del-juego)  
   2.3 [Diseño del Juego](#23-cómo-va-a-ser-el-diseño-del-juego)  
3. [Aprobación](#3-aprobación)  

---

## 1. Introducción

### 1.1 Objetivo
Crear un videojuego de plataforma 2D utilizando Java y el framework LibGDX.

### 1.2 Alcance
El proyecto incluirá tecnologías específicas y dos modos de juego: un jugador y cooperativo (hasta 2 jugadores).

---

## 2. Descripción de la propuesta

### 2.1 Cómo se va a trabajar este proyecto
Se utilizará el framework LibGDX. Algunos aspectos clave:
- **Ambientes**: oscuros e incómodos para crear tensión.
- **Banda sonora**: terror y sonido ambiental.
- **Sistema de disparos y plataformas**: estilo del juego *Intrusión*.
- **Power-ups**: que dan ventaja en combates.
- Investigación previa → diseño de niveles, armas, customización → programación → testeo y corrección de errores.

### 2.2 Descripción del juego

**Título del juego:** *Operación Sin Retorno*

**Contexto:**  
Encarnas a Dimitri Tripaloski, un soldado ruso en 1936, enviado a una isla remota con instalaciones secretas nazis. Estas realizan experimentos inhumanos en prisioneros, creando criaturas caníbales.

**Inspiraciones:**  
- *The Forest* (caníbales)  
- *Resident Evil 4* (armamento)  
- *Intrusión* (2D y mecánicas)

**Jugabilidad:**  
Mezcla sigilo, acción táctica y supervivencia psicológica. El objetivo es sobrevivir... y escapar.

### 2.3 Cómo va a ser el diseño del juego

- Juego 2D de plataformas con vista lateral.
- Niveles oscuros, clima nocturno, sensación de terror.
- Tutorial en el primer nivel.
- Mini boss al final de cada nivel (excepto el primero).
- Boss final en el último nivel.

#### Mecánica de sigilo
- *Sigilosa*: esconderse, matar silenciosamente. Menos enemigos.
- *Ruidosa*: usar armas libremente, más enemigos y refuerzos.

#### Atributos del jugador:
- **Vidas**: 3
- **Salud**: 300 puntos
- **Sanidad mental**: baja por eventos traumáticos. Si llega a 0%, se pierde una vida.

#### Sistema de combate
- Mouse para apuntar y disparar.
- Tecla `V` para ataque cuerpo a cuerpo.
- Armas se pueden usar en plataformas de agarre. No se puede mover mientras se agarra.

#### Enemigos
- **Caníbales**: 150 de vida. Recompensan sanidad si se eliminan a distancia.
- **Soldados nazis**: 300 de vida. Atacan con cuchillos o armas.

#### Power-ups:
- *Recarga rápida* (60s)
- *Bomba nuclear* (daño masivo)
- *Double points* (x2 puntos por 60s)

#### Menú inicial:
- Un jugador  
- Cooperativo  
- Opciones  
- Salir  

#### Customización:
- Cambios de apariencia.
- Selección de dificultad (afecta cantidad de enemigos, power-ups, vidas).

#### Modo Cooperativo:
- Hasta 2 jugadores.
- Dificultad limita armas disponibles.
  - Fácil: todas las armas.
  - Regular: pistolas y subfusiles.
  - Difícil: solo pistolas.

#### Tienda en cada nivel:
- Armas, munición, medicina.
- Ejemplo inspirado en *Resident Evil 4*.

#### Armas:
- **Pistolas**
  - Glock: Daño 20, Recarga 2.5s, Munición 12/36
  - Deagle/Revolver: Daño 90, Recarga 2s, Munición 6/36
- **Subfusiles**
  - Uzi: Daño 15, Recarga 1.5s, Munición 30/120
- **Fusiles de asalto**
  - AK-47: Daño 45, Recarga 2s, Munición 30/120

#### Sistema de puntos:
- Se consiguen por:
  - Headshots
  - Eliminar enemigos o jefes
  - Obtener power-ups
- Sirven como dinero para la tienda y para ranking en modo cooperativo.

---

## 3. Aprobación

**Firma:**  
**Aclaración:**  
**Fecha:**  
