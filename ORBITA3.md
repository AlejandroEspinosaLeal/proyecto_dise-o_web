# Órbita 3: maquetación de SquadMatch

## Enlaces

| Qué | Enlace |
|---|---|
| Aplicación publicada | https://alejandroespinosaleal.github.io/proyecto_dise-o_web/ |
| Página de componentes | https://alejandroespinosaleal.github.io/proyecto_dise-o_web/componentes.html |
| Archivo de Figma (versión "Entrega Órbita 2") | _Pendiente: pegar el enlace al archivo de Figma de la Órbita 2._ |

## Decisiones

**Sass.** Se usa Sass para repartir el CSS en parciales ITCSS (carpeta por capa) y compilar un único `css/main.css` con `npm run build` (`npm run dev` en desarrollo). Además de los parciales: variables de Sass solo para los breakpoints (en una media query no se puede usar `var()`), el mixin `from()` para los breakpoints y `focus-ring` para el anillo de foco compartido, y `@use` con `@layer` + `meta.load-css()` para que el navegador garantice el orden de las capas. Los tokens van en propiedades personalizadas, no en variables de Sass, porque tienen que cambiar con el modo oscuro.

**Del sistema al código.** Cada variable de Figma se ha pasado a una propiedad personalizada con el mismo nombre: primitivos con su valor (`--purple-600`, `--slate-50`…), semánticos apuntando a un primitivo con `light-dark()` (`--color-primary`, `--color-surface`…), el espaciado de Figma (4/8/16/24/32) convertido a `rem` (`--space-xs` a `--space-xl`) y los radios igual. Faltaba un borde suave para tarjetas y un fondo para los mensajes propios, así que se han creado `--color-border-soft`, `--color-surface-raised`, `--color-surface-avatar`, `--color-on-avatar`, `--color-chat-other`, `--color-chat-own`, `--color-on-error`, `--color-error-text` y `--color-danger-bg` a partir de primitivos existentes (estos dos últimos derivados del red-500 porque el rojo tal cual no llega a 4,5:1 como texto pequeño ni con el blanco encima en modo claro); hay que añadirlos también a Figma para que el diseño y el código coincidan. En el login el wireframe repetía el título «Crea tu cuenta» por error; en el código se ha corregido a «Inicia sesión» (hay que corregir también el texto en Figma) para que el encabezado coincida con la pestaña activa «Ya soy miembro».

**Componentes.** Botón (principal, secundario, peligro y a bloque; estados hover, foco visible con `:focus-visible`, desactivado), marca, avatar (normal, pequeño y grande), campos de formulario (`input` y `select` con error `:user-invalid` + `:has()`, desactivado, casillas con `accent-color`), opciones tipo píldora (chip con `:checked` y foco), acceso segmentado con `aria-current="page"`, pasos de registro con `aria-current="step"`, panel y panel destacado, etiqueta/badge (seleccionado, libre, completa), opción de juego (radio con `:checked`/`:focus-visible`), tarjeta de jugador, barra lateral de la app, avisos (`alert--success`/`alert--error` con `role="status"`), mensajes de chat (propio/ajeno), valoración por estrellas (radios) y diálogo nativo `<dialog>`. Todo está en [`componentes.html`](componentes.html) con variantes y estados.

**Diseño adaptable.** Breakpoints en `rem` como variables de Sass usadas con el mixin `from()`: `$bp-sm: 30rem`, `$bp-md: 48rem` (la barra lateral pasa de fila superior en móvil a columna fija en escritorio y los formularios de dos columnas pasan de una) y `$bp-lg: 64rem`. Se eligen pensando en las personas de la Órbita 1 (móvil estrecho frente a escritorio). Container queries: la cuadrícula de juegos (`.game-grid`, contenedor ≥ 40rem: el icono crece) y la lista de jugadores (`.players`, contenedor ≥ 36rem: el metadato cambia de color secundario a primario). Así, un componente que aparece en sitios de distinto ancho no depende solo de la ventana.

**Modo oscuro.** Cada token semántico de color lleva sus dos valores con `light-dark()` y `color-scheme: light dark` en `:root` y en el `<head>` de cada pantalla. Al comprobar las pantallas en oscuro (panel Renderizado del inspector) las superficies de tarjeta se distinguen del fondo (`--color-surface` slate-900 frente a `--color-surface-card` slate-800, sin negro puro) y el texto secundario usa slate-400, así que no ha hecho falta ajustar ningún color de la tabla de la Órbita 2; las sombras apenas se notan en oscuro y las tarjetas se separan con el borde suave en su lugar.

## Uso de IA y pendientes

He usado una IA para maquetar la estructura del proyecto (carpetas ITCSS, parciales y el HTML/CSS de las pantallas a partir del wireframe y de los tokens de la Órbita 2) y para esta documentación; el detalle de cada uso está en el `CHANGELOG.md`. He revisado que los nombres de los tokens coinciden con los de Figma, que no hay valores escritos a mano fuera de Settings y que el HTML no usa `<div>` ni `<span>`.

Pendiente antes de entregar:

- Pegar el enlace al archivo de Figma (versión "Entrega Órbita 2") en la tabla de enlaces de este fichero. La aplicación ya está publicada en GitHub Pages desde la raíz del repositorio `proyecto_dise-o_web` (rama `main`).
- Validar cada pantalla en el validador del W3C (HTML) y el `css/main.css` en el de CSS, guardando la evidencia.
- Sustituir la ilustración SVG provisional de `index.html` y los iconos con iniciales de los juegos por imágenes reales con licencia, y añadir los tokens nuevos a Figma.
- Comprobar en el inspector: cambio de un primitivo (prueba del color principal), modo oscuro en todas las pantallas, letra al 200 % y recorrido completo con Tab.
- La interactividad (abrir el diálogo, enviar mensajes de chat, «Voz Discord», «Reportar comportamiento tóxico») se hará con JavaScript en DWEC; en esta órbita los enlaces entre pantallas ya funcionan.
