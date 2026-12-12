# Órbita 3: maquetación de SquadMatch

## Enlaces

| Qué | Enlace |
|---|---|
| Aplicación publicada | https://alejandroespinosaleal.github.io/proyecto_dise-o_web/ |
| Página de componentes | https://alejandroespinosaleal.github.io/proyecto_dise-o_web/componentes.html |
| Archivo de Figma (versión "Entrega Órbita 2") | _Pendiente: pegar el enlace al archivo de Figma de la Órbita 2._ |

## Decisiones

**Sass.** Uso Sass para repartir el CSS en parciales, una carpeta por capa de ITCSS, y compilo un solo `css/main.css` con `npm run build`. Para trabajar uso `npm run dev`, que recompila al guardar. Las variables de Sass las dejo solo para los breakpoints, porque `var()` no funciona dentro de una media query. Los mixins que uso en todas partes son `from()` para los breakpoints y `focus-ring` para el anillo de foco. Cargo las capas con `@use`, `@layer` y `meta.load-css()` para que el navegador respete el orden aunque algún selector tenga más especificidad. Los tokens no van como variables de Sass: van en propiedades personalizadas (`--color-primary`, etc.) porque tienen que cambiar solos con el modo oscuro.

**Del sistema al código.** He pasado cada variable de Figma a una propiedad personalizada con el mismo nombre. Los primitivos llevan su valor (`--purple-600`, `--slate-50`), y los semánticos apuntan a un primitivo con `light-dark()`, por ejemplo `--color-primary: light-dark(var(--purple-600), var(--purple-400))`. El espaciado de Figma lo he convertido a `rem` dividiendo entre 16 (los 16 px pasan a `--space-md: 1rem`) y los radios igual. Me faltaban un borde suave para las tarjetas y un color distinto para los mensajes propios, así que he creado otros tokens desde los primitivos que ya tenía: `--color-border-soft`, `--color-surface-raised`, `--color-surface-avatar`, `--color-on-avatar`, `--color-chat-other`, `--color-chat-own`, `--color-on-error`, `--color-error-text` y `--color-danger-bg`. Los dos últimos salen del red-500 porque ese rojo se queda en 3,76:1 como texto pequeño. Estos tokens también los tengo que añadir a Figma. En el login el wireframe repetía el título «Crea tu cuenta»; lo he cambiado a «Inicia sesión» en el código y tengo que corregirlo en Figma, porque la pestaña activa es «Ya soy miembro».

**Componentes.** Tengo botón (principal, secundario, peligro y a bloque), marca, avatar en tres tamaños, campos de formulario, panel y etiqueta. El botón cambia de variante solo cambiando sus tokens de componente (`--button-bg`, `--button-fg`), así el hover se escribe una vez. En los campos el error sale con `:user-invalid` y `:has()`, sin JavaScript, y va asociado con `aria-describedby`. El resto de piezas son el acceso segmentado con `aria-current="page"`, los pasos del registro con `aria-current="step"`, la opción de juego (un radio con `:checked`), la tarjeta de jugador, la barra lateral, los avisos con `role="status"`, los mensajes del chat, la valoración por estrellas y el diálogo con `<dialog>`. Todos están en [`componentes.html`](componentes.html), con hover, foco visible, desactivado y error donde toca.

**Diseño adaptable.** Los breakpoints son variables de Sass en `rem` (`$bp-sm: 30rem`, `$bp-md: 48rem`, `$bp-lg: 64rem`) y los uso con el mixin `from()`. El de 48rem es el que más se nota: ahí la barra lateral deja de ser una fila arriba y pasa a columna fija, y los formularios de dos columnas pasan a una. Los he puesto pensando en mis personas de la Órbita 1, de un móvil estrecho a escritorio. También uso container queries en dos sitios: en `.game-grid` (a partir de 40rem del contenedor el icono del juego crece) y en `.players` (a partir de 36rem el metadato del jugador pasa de color secundario a primario). Lo hago ahí porque esos componentes aparecen en sitios con distinto ancho y no tienen que depender solo de la ventana.

**Modo oscuro.** Cada token semántico de color lleva sus dos valores en la misma línea con `light-dark()`, y he puesto `color-scheme: light dark` en el `:root` y en el `<head>` de cada pantalla. Al mirar las pantallas en oscuro en el panel Renderizado no he tenido que cambiar ningún color de mi tabla: el fondo es slate-900 y las tarjetas slate-800, sin negro puro, y el texto secundario pasa a slate-400. Las sombras apenas se ven en oscuro, así que las tarjetas se separan con el borde suave.

## Uso de IA y pendientes

He usado un asistente de IA para montar la primera versión del HTML y el Sass a partir de mi wireframe y de los tokens de Figma, y también me ha ayudado a redactar estos textos. Después lo he revisado pantalla por pantalla: que los nombres de los tokens sean los de Figma, que no queden valores escritos a mano fuera de Settings y que el HTML no use `<div>` ni `<span>`. El detalle de lo que he tocado con la IA está en el `CHANGELOG.md`.

Pendiente antes de entregar:

- Pegar el enlace al archivo de Figma (versión "Entrega Órbita 2") en la tabla de enlaces. La aplicación ya está publicada en GitHub Pages desde la raíz del repo `proyecto_dise-o_web` (rama `main`).
- Validar cada pantalla en el validador del W3C (HTML) y el `css/main.css` en el de CSS, guardando la evidencia.
- Sustituir la ilustración SVG de `index.html` y los iconos con iniciales de los juegos por imágenes reales con licencia, y añadir los tokens nuevos a Figma.
- Comprobar en el inspector el cambio de un primitivo (la prueba del color principal), el modo oscuro en todas las pantallas, la letra al 200 % y el recorrido completo con Tab.
- La interactividad (abrir el diálogo, enviar mensajes en el chat, «Voz Discord», «Reportar comportamiento tóxico») la haré con JavaScript en DWEC. En esta órbita los enlaces entre pantallas ya funcionan.
