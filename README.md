# Portafolio de Desarrollo y Diseño de Videojuegos
**Gerardo Israel Arreola Osorio**  
Estudiante de desarrollo y diseño de videojuegos, enfocado en programación en Unity (C#) y diseño de mecánicas de juego.

**Contacto:** `kabiyang3@gmail.com` | **Discord:** `kabiyang2026`

---

## Proyectos incluidos
* [1. Catcher Pato (Unity / C#)](#1-catcher-pato-unity--c)
* [2. Clicker My Game (Unity / C#)](#2-clicker-my-game-unity--c)
* [3. Juego de Cartas Estratégico (Game Design)](#3-juego-de-cartas-estratégico-game-design)
* [4. El Tributo del Hambre (Game Design)](#4-el-tributo-del-hambre-game-design)
* [5. Simulador de Dado 3D con Físicas (Unity / C#)](#5-simulador-de-dado-3d-con-físicas-unity--c)
* [6. Sistemas de Lógica y Programación Orientada a Objetos en C# (Visual Studio)](#6-sistemas-de-lógica-y-programación-orientada-a-objetos-en-c-visual-studio)
* [7. Videojuego de Plataformas 2D (Unity / C#)](#7-videojuego-de-plataformas-2d-unity--c)

---

## 1. Catcher Pato (Unity / C#)
* **Mi rol** Programación completa en C#, diseño de mecánicas, interfaz y fondos. *(Créditos — el diseño del pato fue hecho por Mónica Acedo).*
* **De qué trata** Un juego arcade infinito donde tienes que atrapar objetos que caen, cuidando tus vidas y buscando la puntuación más alta.
* **Decisiones de diseño** En lugar de hacer niveles con final, decidí dejarlo infinito para que el jugador intente superar su propio récord, usando colores distintos en las esferas para que se identifiquen rápido al caer y evitar confusiones.
* **Matemáticas aplicadas** Uso de números aleatorios (`Random.Range`) para generar los objetos en distintas posiciones del eje X, cálculo de caída en 2D y sumas/restas para el puntaje (+1 amarilla, +10 azul) y las vidas (5 al inicio, +1 verde, -1 roja o si se cae una buena).
* **Qué aprendí** A programar colisiones en 2D (`OnTriggerEnter2D`), controlar el flujo de pantallas (inicio, juego y *Game Over*) y estructurar un ciclo de juego completo en Unity.
* **Código fuente (C#)**
  * [CambioEscenas.cs](CambioEscenas.cs)
  * [Catcher.cs](Catcher.cs)
  * [Drop.cs](Drop.cs)
  * [GameManager.cs](GameManager.cs)
  * [MostrarPuntuación.cs](MostrarPuntuaci%C3%B3n.cs)
  * [TextoFlotante.cs](TextoFlotante.cs)
    

### Capturas de gameplay (*Catcher Pato*)

| Pantalla 1 | Pantalla 2 | Pantalla 3 |
| :---: | :---: | :---: |
| <img src="Catcher-Game%20%281%29.png" width="220"> | <img src="Catcher-Game%20%282%29.png" width="220"> | <img src="Catcher-Game%20%283%29.png" width="220"> |

| Pantalla 4 | Pantalla 5 | Pantalla 6 |
| :---: | :---: | :---: |
| <img src="Catcher-Game%20%284%29.png" width="220"> | <img src="Catcher-Game%20%285%29.png" width="220"> | <img src="Catcher-Game%20%286%29.png" width="220"> |

* **Video de gameplay:** [Ver / descargar video de Catcher Pato (MP4)](Catcher.mp4)


---

## 2. Clicker My Game (Unity / C#)
* **Mi rol** Proyecto individual (100% programación en C#, mecánicas e interfaz).
* **De qué trata** Un juego casual contrarreloj donde debes hacer la mayor cantidad de clics posibles antes de que se acabe el tiempo.
* **Decisiones de diseño** Ajusté las partidas para que duren 20 segundos, aunque puede aumentarse este límite si uno tiene suerte, y agregué un aumento en el valor del clic después de pasar los primeros 10 para darle más ritmo a la partida.
* **Matemáticas aplicadas** Uso de `Time.deltaTime` para llevar el conteo regresivo exacto, cálculo de probabilidades en cada clic para soltar bonos aleatorios (+10 puntos o +2 segundos extra) y multiplicadores simples (pasar de 1 a 2 puntos por clic al superar los 10 clics).
* **Qué aprendí** A manejar temporizadores precisos en tiempo real y a programar eventos aleatorios que respondan rápido al jugador.
* **Código fuente (C#)**
  * [Bonus.cs](Bonus.cs)
  * [CambioEscenas-Clicker.cs](CambioEscenas-Clicker.cs)
  * [Game_Clicker.cs](Game_Clicker.cs)
  * [Score.cs](Score.cs)

### Capturas de gameplay (*Clicker My Game*)

| Pantalla 1 | Pantalla 2 | Pantalla 3 | Pantalla 4 |
| :---: | :---: | :---: | :---: |
| <img src="Clicker-Game%20%281%29.png" width="180"> | <img src="Clicker-Game%20%282%29.png" width="180"> | <img src="Clicker-Game%20%283%29.png" width="180"> | <img src="Clicker-Game%20%284%29.png" width="180"> |

| Pantalla 5 | Pantalla 6 | Pantalla 7 |
| :---: | :---: | :---: |
| <img src="Clicker-Game%20%285%29.png" width="180"> | <img src="Clicker-Game%20%286%29.png" width="180"> | <img src="Clicker-Game%20%287%29.png" width="180"> |

* **Video de gameplay:** [Ver / descargar video de Clicker (MP4)](Clicker.mp4)

---

## 3. Juego de Cartas Estratégico (Game Design)
* **Mi rol** Diseño completo de las mecánicas, reglas y balanceo de mazos. *(Créditos — las ilustraciones conceptuales se apoyaron con herramientas de IA).*
* **De qué trata** Un juego de mesa competitivo de gestión de recursos y sabotear a los demás jugadores pensado para 2 a 4 jugadores (todos contra todos) o en equipos de 2 contra 2.
* **Decisiones de diseño** Después de hacer pruebas de juego (*playtesting*), tuve que cambiar efectos de cartas, rediseñar las reglas y rediseñar el tablero, entre otras cosas.
* **Matemáticas aplicadas** Balanceo de metas de victoria (juntar 12 recursos en individual o 20 en equipos, repartidos entre Oro y Elixir) y límite de acciones por turno (2 acciones — robar y jugar carta).
* **Qué aprendí** A redactar reglas claras para que otros puedan jugar sin dudas y a ajustar efectos de cartas cuando algo queda muy fuerte para intentar balancearlo.

### Fotos de las cartas impresas

| Recursos (Diseño 1) | Recursos (Diseño 2) | Sabotajes (Diseño 1) | Sabotajes (Diseño 2) |
| :---: | :---: | :---: | :---: |
| <img src="Recursos-Dise%C3%B1o.jpeg" width="180"> | <img src="Recursos-Dise%C3%B1o2.jpeg" width="180"> | <img src="Sabotajes-Dise%C3%B1o.jpeg" width="180"> | <img src="Sabotajes-Dise%C3%B1o2.jpeg" width="180"> |
---

## 4. El Tributo del Hambre (Game Design)
* **Mi rol** Proyecto en equipo. Participé en la lluvia de ideas general del juego y me encargué **del diseño e ilustración de las cartas de enemigos de mazmorra (*dungeon*)**.
* **De qué trata** Un juego de mesa de supervivencia donde los jugadores administran comida, dinero y cordura mientras deciden cómo administrarán su dinero y cómo obtendrán más.
* **Decisiones de diseño** Dividimos las acciones del turno en opciones seguras (trabajar), opciones con riesgo medio (cultivar, que depende de qué tanta cordura tengas) y riesgo alto (entrar a la mazmorra a pelear).
* **Matemáticas aplicadas** Tiradas de dados para resolver combates contra enemigos, cobro periódico de impuestos (5 monedas cada 5 turnos) y conteo de desgaste (-1 de comida por turno, y si llega a 0 empieza a bajar la cordura).
* **Qué aprendí** A coordinarme en equipo repartiendo tareas claras y a diseñar enemigos que tuvieran sentido con la dificultad del tablero.

### Fotos del prototipo de tablero

| Vista general | Vista alterna |
| :---: | :---: |
| <img src="Tributo_del_hambre.jpeg" width="300"> | <img src="Tributo_del_hambre1.jpeg" width="300"> |

### Proceso de arte — Bocetos iniciales a lápiz (*Dungeon*)

| Boceto Bruja | Boceto Mímico y Diablo | Boceto Murciélago, Espíritu y Duende | Boceto Lobo Gigante, Slime, Dragón y Gólem |
| :---: | :---: | :---: | :---: |
| <img src="Boceto-BrujaPrimerDise%C3%B1o.jpeg" width="180"> | <img src="Boceto-Mimico-Diablo.jpeg" width="180"> | <img src="Boceto-Murcielago-Espiritu-Duende.jpeg" width="180"> | <img src="Boceto-LoboGigante-Slime-Dragon-Golem.jpeg" width="180"> |

### Diseño final de enemigos (*Dungeon* — Dibujos propios)

| Bruja (Rediseño) | Bruja (Diseño anterior) | Cofre mímico | Demonio | Dragón |
| :---: | :---: | :---: | :---: | :---: |
| <img src="Bruja_redise%C3%B1ada.jpeg" width="140"> | <img src="Bruja_anterior_dise%C3%B1o.jpeg" width="140"> | <img src="Mimico.jpeg" width="140"> | <img src="Demonio.jpeg" width="140"> | <img src="Dragon.jpeg" width="140"> |

| Duende | Espíritu | Gólem | Lobo | Slime |
| :---: | :---: | :---: | :---: | :---: |
| <img src="Duende.jpeg" width="140"> | <img src="Espiritu.jpeg" width="140"> | <img src="Golem.jpeg" width="140"> | <img src="Lobo.jpeg" width="140"> | <img src="Slime.jpeg" width="140"> |

---

## 5. Simulador de Dado 3D con Físicas (Unity / C#)
* **Mi rol** Desarrollo individual (programación en C#, configuración de físicas 3D, colisiones e interfaz UI en Unity).
* **De qué trata** Prototipo interactivo en 3D que simula el lanzamiento físico de un dado tanto con tecla (`Space`) como mediante un botón de interfaz, detectando automáticamente la cara superior al detenerse.
* **Decisiones de diseño** Implementé un sistema basado en físicas reales en lugar de un cálculo puramente matemático para lograr un comportamiento visual orgánico, separando el control de lanzamiento manual, el lanzamiento por UI, la zona de detección y la actualización del marcador.
* **Matemáticas y físicas aplicadas** Aplicación de fuerzas verticales (`AddForce`), rotación aleatoria en tres ejes (`Random.Range` + `AddTorque`), validación de velocidad lineal en cero (`rb.linearVelocity`) y lógica inversa de caras opuestas (`switch-case`) para determinar el resultado.
* **Qué aprendí** A trabajar con `Rigidbody` en 3D, detectar estados de reposo mediante `OnTriggerStay` y conectar botones de UI con objetos físicos en tiempo real.
* **Código fuente (C#)**
  * [AutoLauncherScript.cs](AutoLauncherScript.cs)
  * [DiceScript.cs](DiceScript.cs)
  * [DiceCheckZoneScript.cs](DiceCheckZoneScript.cs)
  * [DiceNumberTextScript.cs](DiceNumberTextScript.cs)

* **Video de demostración:** [Ver / descargar video del Dado 3D (MP4)](Dado.mp4)


---

## 6. Sistemas de Lógica y Programación Orientada a Objetos en C# (Visual Studio)
* **Mi rol** Desarrollo individual (100% programación en C#, diseño de lógica de sistemas y arquitectura orientada a objetos).
* **De qué trata** Colección de tres sistemas completos desarrollados en consola que muestran mi evolución desde programación estructurada hasta Programación Orientada a Objetos (POO) aplicada a videojuegos:
  1. **Tienda de Objetos RPG (`TiendaObjetosJugador.cs`):** Sistema de inventario y comercio por turnos donde un jugador administra monedas y estadísticas (salud, defensa y ataque) al comprar pociones, escudos y espadas con existencias limitadas y diálogos reactivos del vendedor.
  2. **Sistema de Gestión de Estacionamiento (`GestionEstacionamiento.cs`):** Registro modular de vehículos con cálculo de tarifas por hora, descuentos por estancia y reportes estadísticos automáticos.
  3. **Cotizador de Seguro Vehicular (`CotizadorSeguroVehicular.cs`):** Evaluador de solicitudes con validación cruzada de datos, reglas de rechazo y cálculo porcentual de riesgos y plazos de pago.
* **Decisiones de diseño** En el cotizador prioricé validaciones cruzadas inmediatas (`while`) para evitar datos incongruentes; en el sistema de estacionamiento evolucioné la arquitectura dividiendo toda la lógica en 10 métodos reutilizables, usando `int.TryParse` para prevenir fallos por entradas de texto y bloques `try-catch-finally` para control de errores; y en la tienda RPG implementé clases independientes (`Jugador` y `ObjetoTienda`) con propiedades encapsuladas.
* **Matemáticas y lógica aplicadas** Encapsulamiento de atributos, enumeradores (`enum`), validación de rangos y límites, cálculo de porcentajes acumulables, promedios y estructuras de control (`switch-case`, `do-while`, `for`).
* **Qué aprendí** A modelar entidades de un videojuego mediante clases y objetos en C#, proteger el estado de las variables con propiedades y estructurar sistemas escalables antes de llevarlos a Unity.
* **Código fuente (C#)**
  * [TiendaObjetosJugador.cs](TiendaObjetosJugador.cs)
  * [GestionEstacionamiento.cs](GestionEstacionamiento.cs)
  * [CotizadorSeguroVehicular.cs](CotizadorSeguroVehicular.cs)

---

## 7. Videojuego de Plataformas 2D (Unity / C#)
* **Mi rol** Programación completa en C#, diseño de niveles, físicas 2D, sistema de habilidades, IA básica de enemigos, transiciones e interfaz en Unity. *(Créditos — los sprites del personaje, escenarios y enemigos corresponden a assets gráficos utilizados para el desarrollo del nivel).*
* **De qué trata** Videojuego de plataformas en 2D ambientado en niveles de playa y cielo donde el jugador recolecta monedas azules, esquiva monedas rojas de penalización y evade enemigos patrulleros utilizando una habilidad de ralentización del tiempo para superar saltos y obstáculos hasta alcanzar la moneda dorada de meta.
* **Decisiones de diseño** Incorporé una mecánica de cámara lenta (`LeftShift`) que reduce la velocidad del entorno manteniendo la movilidad del personaje para dar control táctico en secciones difíciles; además, diseñé las monedas rojas como penalización de puntaje (-5 puntos o *Game Over* si no alcanza el saldo) para que recolectar monedas normales tenga un valor estratégico y no sea solo decorativo.
* **Matemáticas y físicas aplicadas** Manipulación de escala de tiempo (`Time.timeScale` y `Time.fixedDeltaTime`) con compensación inversa de velocidad (`1 / Time.timeScale`), detección de suelo mediante círculos de colisión (`Physics2D.OverlapCircle`), cálculo de distancias euclidianas (`Vector2.Distance`) para la IA de persecución y límites territoriales, e interpolación lineal (`Mathf.Lerp`) para transiciones suaves entre escenas.
* **Qué aprendí** A estructurar un juego multinivel completo en Unity conectando controladores de escenas, memoria de reintento (`ultimoNivelJugado`), menús de pausa con el nuevo *Input System*, corrutinas de transición y comportamientos de enemigos con *respawn*.
* **Qué mejoraría** Añadir más niveles con mecánicas de plataformas móviles, integrar un medidor o límite de energía para la habilidad de cámara lenta y pulir el feedback visual al recibir penalizaciones.
* **Proyecto completo y código fuente (Unity 6 / C#)**
  * [Descargar paquete del proyecto (.unitypackage)](ProyectoProgramacion.unitypackage) *(Incluye los scripts `Player.cs`, `EnemigoPersigue.cs`, `ControladorEscenas.cs`, `Transicion.cs`, `MenuPausa.cs`, `CameraFollow.cs`, `MonedaNivel.cs`, escenas y prefabs).*

### Capturas de gameplay (*Plataformas 2D*)

| Pantalla 1 | Pantalla 2 | Pantalla 3 |
| :---: | :---: | :---: |
| <img src="JuegoDePlataformas%20%281%29.png" width="220"> | <img src="JuegoDePlataformas%20%282%29.png" width="220"> | <img src="JuegoDePlataformas%20%283%29.png" width="220"> |

| Pantalla 4 | Pantalla 5 | Pantalla 6 |
| :---: | :---: | :---: |
| <img src="JuegoDePlataformas%20%284%29.png" width="220"> | <img src="JuegoDePlataformas%20%285%29.png" width="220"> | <img src="JuegoDePlataformas%20%286%29.png" width="220"> |
---
* **Video de gameplay:** [Ver / descargar video de Plataformas 2D (MP4)](Plataforms.mp4)

### Anexo
* [Ver mapa y planeación inicial del portafolio (PDF)](Mapa_Portafolio_GerardoArreola.pdf)
*
