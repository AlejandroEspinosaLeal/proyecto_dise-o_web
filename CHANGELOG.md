**Autor:** Alejandro Espinosa Leal  
**Módulo:** Diseño de Interfaces Web · Órbita 1 (Diseñar para que funcione)  
**Modelo usado:** Gemini  

---

## Resumen de cómo he utilizado la IA en el proyecto

Lo he estado utilizando para resolver dudas de cómo utilizar Figma Design y también para que me diera un prototipo más o menos de diseño y algunas apps de referencia de algo parecido a lo mío. Me dio enlaces hacia las webs que se parecían y una guía de prototipo, y a partir de ahí lo he estado haciendo yo, aunque sobre todo lo he utilizado para los wireframes ya que no sabía cómo empezar. Estos son los enlaces que me dio de las apps en las que también me fijé en su diseño: [Velor](https://velor.win/) y [Gankster](https://duos.gankster.gg/).

También la utilicé al principio para que me diese la idea de este proyecto: Gemini me preguntó cosas sobre mí y mis gustos y me dio un par de ideas, pero vi que ninguna era buena tal cual, así que cogí e intenté combinar un par de esas ideas con las apps que vi para adaptarlo a lo que necesitábamos mis amigos y yo al jugar.

---

## Desglose (Qué le pedí, qué me devolvió, qué conservé y qué cambié)

* **Qué le pedí:**  
  * Que me hiciera preguntas sobre mí para ayudarme a sacar una idea de proyecto.
  * Que me diera enlaces de apps parecidas a lo mío para ver cómo eran.
  * Dudas de cómo utilizar Figma Design y una base de cómo empezar a hacer los wireframes, el sitemap y el brief.
* **Qué me devolvió:**  
  * Un par de ideas iniciales, los enlaces a las webs [Velor](https://velor.win/) y [Gankster](https://duos.gankster.gg/), y una referencia de prototipo y estructura para guiarme.
* **Qué conservé:**  
  * Las apps de referencia ([Velor](https://velor.win/) y [Gankster](https://duos.gankster.gg/)) en las que me fijé para el diseño y la organización de las pantallas.
  * La guía base para poder empezar a dibujar mis wireframes en Figma Design y organizar el sitemap.
* **Qué cambié y por qué:**  
  * Descarté las primeras ideas que me dio Gemini porque vi que ninguna era buena, así que cogí e intenté combinar parte de esas ideas con lo que vi en las apps para enfocarlo en encontrar compañeros del mismo nivel y horario en Valorant y Fortnite.
  * A partir de esa guía hice yo mis propios wireframes en escala de grises adaptados a mi encuesta (metiendo el test inicial de 3 pasos de juego, rango y horario, y la pantalla de valorar con estrellas y reportar tóxicos).

---

## Órbita 3 — Maquetación de SquadMatch

**Modelo usado:** asistente de IA (OpenCode / Muse)

### Añadido

- Estructura del proyecto: un HTML por pantalla (11 pantallas del wireframe enlazadas entre sí, incluidas `04-web-elegir-juego.html`, `05-web-verificacion-cuenta.html` y `06-crear-perfil.html`) más `componentes.html`, y el CSS organizado en Sass con carpetas ITCSS (`settings/`, `tools/`, `generic/`, `elements/`, `objects/`, `components/`, `utilities/`) que compila a un único `css/main.css`.
- Tokens llevados desde Figma (primitivos purple/slate/red/green/yellow, semánticos de color con `light-dark()`, espaciado y radios en `rem`, escala tipográfica).
- Componentes con variantes y estados (botón, campo, chip, segmentado, pasos, panel, badge, avatar, opción de juego, tarjeta de jugador, barra lateral, alerta, mensajes, valoración y diálogo) y página `componentes.html` para verlos todos.
- Modo oscuro con `light-dark()`, breakpoints en `rem`, container queries en la cuadrícula de juegos y en la lista de jugadores, y transiciones respetando `prefers-reduced-motion` (`no-preference`).
- `ORBITA3.md` con las decisiones de la órbita y esta sección del `CHANGELOG.md`.

### Uso de IA en la Órbita 3

- Uso de un asistente de IA para generar la maquetación inicial (estructura de carpetas, parciales SCSS y HTML de las 11 pantallas) a partir del diseño de la Órbita 2 y de los apuntes de la Órbita 3, y para redactar los textos de apoyo (`README.md` y `ORBITA3.md`).
- Revisión posterior: comprobar que los nombres de los tokens coinciden con las variables de Figma, que los componentes solo usan tokens semánticos, que el HTML es semántico (sin `<div>` ni `<span>`) y que el Sass compila sin errores. La IA no conoce los tokens propios del proyecto, así que cualquier valor devuelto con números escritos a mano se ha sustituido por el token correspondiente antes de entregar.
