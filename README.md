# UI Kit - Sistema de Control de Rescates y Adopciones Animales

Biblioteca de componentes visuales reutilizables desarrollada en **CSS3 puro**, sin frameworks externos.

## Estructura del Proyecto
- `style.css`: Variables globales (`:root`), reset `box-sizing: border-box` y clases de componentes.
- `ui-kit.html`: Catálogo visual interactivo de los componentes del Design System.
- `index.html`, `reportar.html`, `rescates.html`: Vistas principales del sistema de gestión.

## Guía de Uso Rápido

1. **Botones:** Combine la clase base `.btn` con una variante de estado:
   - `.btn-primario`, `.btn-secundario`, `.btn-peligro`
2. **Formularios:** Use `.grupo-formulario` para envolver `<label class="etiqueta-formulario">` y controles `<input>` o `<select>` con la clase `.control-formulario`.
3. **Alertas (Badges):** Combine `.badge` con `.badge-alta`, `.badge-media` o `.badge-baja`.
4. **Tarjetas (Cards):** Estructure contenedores con `.card`, `.card-header`, `.card-body` y `.card-footer`.