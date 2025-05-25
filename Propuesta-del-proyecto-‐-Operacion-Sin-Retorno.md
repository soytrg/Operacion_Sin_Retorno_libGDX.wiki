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
Crear un videojuego de plataforma 2D, el mismo se va a desarrollar en el lenguaje de programación Java, con ayuda del framework LibGDX.


### 1.2 Alcance
El alcance del proyecto son en parte las tecnologías utilizadas para la creación del videojuego, la versión “Un jugador” y la versión “Cooperativo” que la misma va a abarcar como mucho a 2 personas.

---


## 2. Descripción de la propuesta

### 2.1 Cómo se va a trabajar este proyecto
Para realizar la creación del videojuego se van a utilizar:
* **Framework LibGDX**
* **Niveles y sus ambientes**: se van a crear ambientes que den una sensación de intranquilidad e incomodidad al usuario.
* **Banda sonora**: música de terror, o simplemente sonidos ambientales para que el usuario no se sienta seguro.
* **Sistema de disparos**: apuntar y disparar con el mouse cercano a lo hecho en el juego llamado “Intrusión”
* **Sistema de plataformas**: Parecido al juego “Intrusión”
* **Power ups**: varias formas en las que el usuario podría llegar a tener un poco de ventaja en las peleas contra los enemigos

Se realizará una debida investigación para poder utilizar las tecnologías y crear todo lo necesario para el desarrollo del videojuego. Luego se verá la parte del diseño en la cual se desarrollan los niveles con sus respectivos ambientes, las armas que el usuario va a utilizar, alguna customización que el usuario quiera hacer. Posterior a esta etapa, se realizará la programación correspondiente para el juego. Y por último se realizará la etapa de testeo en la cual se testea en busca de errores en el juego los cuales serán informados en un documento para su posterior análisis.

### 2.2 Descripción del juego

**Título del juego:** *Operación Sin Retorno*

_**“Operación Sin Retorno”**_ es un juego en el cual te adentrarás en la piel de un soldado ruso llamado Dimitri Tripaloski, quien fue asignado a una misión que lo llevará a un mundo salvaje y perturbador, donde la cordura, el entorno hostil y los enemigos humanos o mutados amenazan constantemente al jugador.

Ambientado en 1936, el juego sitúa a Dimitri en una isla remota, donde se descubren instalaciones secretas pertenecientes a fuerzas nazis. En estos laboratorios ocultos, se realizan experimentos inhumanos con prisioneros judíos, transformándolos en criaturas caníbales sedientas de sangre. Estas abominaciones, creadas a partir de torturas y alteraciones biológicas, son uno de los principales peligros que deberá enfrentar el jugador a lo largo de su travesía.

A través de una mezcla de sigilo, acción táctica y supervivencia psicológica, el jugador deberá avanzar por escenarios cada vez más tétricos, desbloqueando armamento, mejorando su equipo y resistiendo los horrores tanto físicos como mentales del entorno… mientras busca una sola cosa: escapar con vida.

Inspirado en títulos como **The Forest** _(caníbales)_, **Resident Evil 4** _(sistema de armamento)_, e **Intrusión** _(modo de juego 2D)_, Operación Sin Retorno ofrece una experiencia intensa donde sobrevivir puede parecer fácil, pero escapar es otra historia.

![Titulo del juego](https://cdn.discordapp.com/attachments/1277709243226525768/1363275249801625861/uriifs3A2F2FM2F5ddc73e1-f97b-47ba-9c45-9e2e05523bc6.png?ex=68343dc3&is=6832ec43&hm=b49d0d83f3162136aa0cb24e089b7ed4d1d5c7e085a40516c4dacc6b72d19fbc&)

### 2.3 Cómo va a ser el diseño del juego
El juego va a ser del tipo plataforma en 2D con vista lateral, el usuario dependiendo del nivel va a poder o no agarrarse de ciertas superficies las cuales le servirán para poder defenderse de sus enemigos. El ambiente va a ser uno oscuro, va a hacer de noche por casi todo el juego, los ambientes trataran de infundir el terror en el usuario, y de dar una pizca de incomodidad e intriga de lo que el usuario podría llegaras a encontrar a lo largo de los niveles. al final de cada nivel exceptuando el primero ya que el mismo solo servirá como un tutorial para que el usuario entienda las mecánicas del juego, habrá un mini boss el cual el usuario deberá derrotar para pasar al siguiente nivel, en el último nivel el usuario se enfrenta al boss final el cual seria el mas dificil y complicado	
	
Ejemplo de agarrarse de superficies: (Juego: Intrusion)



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
