# SquadMatch: Órbita 3, maquetación

**Aplicación publicada:** https://alejandroespinosaleal.github.io/proyecto_dise-o_web/
**Página de componentes:** https://alejandroespinosaleal.github.io/proyecto_dise-o_web/componentes.html
**Autor:** Alejandro Espinosa Leal · **Módulo:** Diseño de Interfaces Web

Aquí está mi maquetación de SquadMatch en HTML y Sass, pasada desde el sistema de Figma de la Órbita 2. La corrección empieza por [`ORBITA3.md`](./ORBITA3.md).

## Pantallas (una por archivo, enlazadas y adaptables web/móvil)

1. [`index.html`](./index.html) — Inicio / comienza ahora
2. [`registro.html`](./registro.html) — Crea tu cuenta
3. [`iniciar-sesion.html`](./iniciar-sesion.html) — Ya soy miembro
4. [`04-web-elegir-juego.html`](./04-web-elegir-juego.html) — Elige tu juego (frame `04_Web_Elegir_Juego`)
5. [`05-web-verificacion-cuenta.html`](./05-web-verificacion-cuenta.html) — Verifica tu nivel (frame `05_Web_Verificacion_Cuenta`)
6. [`06-crear-perfil.html`](./06-crear-perfil.html) — Crea tu perfil (frame `06_Crear_perfil`)
7. [`menu-principal.html`](./menu-principal.html) — Menú principal
8. [`buscar-companeros.html`](./buscar-companeros.html) — Buscar compañeros de Equipo
9. [`jugadores-compatibles.html`](./jugadores-compatibles.html) — Jugadores Compatibles
10. [`chat.html`](./chat.html) — Sala de Chat y Quedada
11. [`valorar-companero.html`](./valorar-companero.html) — Partida Finalizada
12. [`componentes.html`](./componentes.html) — Página de componentes

## Compilar

```sh
npm install
npm run dev    # vigila scss/ y recompila css/main.css al guardar
npm run build  # CSS comprimido para publicar
```

Todas las pantallas cargan el mismo `css/main.css`, compilado desde `scss/main.scss` con las capas de ITCSS. `node_modules/` está en el `.gitignore`. El `main.css` compilado sí va subido, porque es el que sirve GitHub Pages.

---

# Proyecto Órbita 1: Diseñar para que funcione
**Autor:** Alejandro Espinosa Leal  
**Módulo:** Diseño de Interfaces Web  
---
## ¿De qué trata mi proyecto?
Es una aplicación web pensada para jugadores competitivos de juegos como **Valorant** o **Fortnite** que buscan compañeros de equipo fiables de su **mismo nivel (rango) y horario**, para no tener que depender del emparejamiento aleatorio (*randoms*), evitar la toxicidad y poder coordinarse fácilmente.
---

## Archivos de este repositorio (Entrega Órbita 1)
* **[BRIEF.md](./BRIEF.md):** Documento principal del proyecto (problema validado con mi encuesta, alcance del MVP,criterios de éxito y restricciones).
* **[CHANGELOG.md](./CHANGELOG.md):** Registro de cómo he utilizado la IA (Gemini) durante el proyecto.
