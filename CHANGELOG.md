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

## Órbita 3: maquetación de SquadMatch

**Modelo usado:** un asistente de IA (OpenCode)

He usado la IA para montar la primera versión de la maquetación. Le pasé mi wireframe y los tokens de Figma (los purple, slate, red, green y yellow, el espaciado y los radios) y me devolvió el HTML de las 11 pantallas y el Sass repartido en carpetas ITCSS, que compila a un solo `css/main.css`. El modo oscuro va con `light-dark()` en los tokens semánticos y los breakpoints en `rem` con variables de Sass. También dejó dos container queries, en la cuadrícula de juegos y en la lista de jugadores.

Lo que he cambiado yo al revisarlo:

* **Nombres de los tokens.** Los he dejado como están en Figma (`--purple-600`, `--color-primary`…). La IA devolvía valores escritos a mano y los he sustituido por tokens. En los componentes solo quedan tokens semánticos.
* **Textos sueltos.** En el login el título venía como «Crea tu cuenta» y lo he cambiado a «Inicia sesión». Quité un botón de «+ Nueva búsqueda» que salía en dos pantallas y no estaba en mi diseño.
* **Contraste del error.** El red-500 se quedaba en 3,76:1 como texto pequeño, así que creé dos tokens derivados (`--color-error-text` y `--color-danger-bg`). Queda apuntado en `ORBITA3.md` para añadirlos a Figma.
* **Nombres de archivo.** Las pantallas 04, 05 y 06 se llaman como los frames de Figma (`04-web-elegir-juego.html`, `05-web-verificacion-cuenta.html`, `06-crear-perfil.html`) para encontrarlas sin buscar.
* **Revisión del HTML.** Comprobé que no hubiera `<div>` ni `<span>`, que cada pantalla tuviera un solo `<main>` y un solo `<h1>`, y que el Sass compila sin errores con `npm run build`.

El detalle de las decisiones de esta órbita está en `ORBITA3.md`.
