# Sistema de Rescate y Adopción — Actividad 5

Biblioteca UI basada en la maquetación HTML5 de `feature/maquetacion-html` del repositorio SDI5. No utiliza frameworks CSS ni dependencias. Los indicadores 25, 8 y 12 se conservan de la página original; el listado contiene cuatro casos de ejemplo, no una base de datos.

## Ejecución

Abrir `index.html` en el navegador. Navegar a `reportar.html` y `rescates.html`. Las tres páginas comparten `style.css`. El formulario valida campos HTML5 y no almacena reportes; usar solo datos de prueba.

## Variables y componentes

| Variable | Color | Uso |
| --- | --- | --- |
| `--color-primary` | #59418A | Acción principal |
| `--color-secondary` | #245A50 | Acción secundaria |
| `--color-success` | #226544 | Urgencia baja |
| `--color-error` | #A52E46 | Peligro y urgencia alta |
| `--color-warning` | #795000 | Urgencia media |

El modelo de cajas se configura con `box-sizing: border-box`. La tipografía base se define en `--font`.

### Botones

```html
<button class="btn btn-primary" type="button">Primario</button>
<button class="btn btn-secondary" type="button">Secundario</button>
<button class="btn btn-danger" type="button">Peligro</button>
```

Las variantes comparten tamaño y espaciado; tienen `:hover` y `:focus`. Los botones de muestra no ejecutan operaciones.

### Formularios

```html
<div class="field">
  <label for="animal">Nombre del animal</label>
  <input id="animal" type="text" required>
</div>
```

La clase `field` también admite `select` y `textarea`. Asociar etiquetas con su campo y utilizar validación HTML5.

### Tarjetas y badges

```html
<article class="card">
  <h3>Max</h3>
  <span class="badge badge-alta">Alta</span>
</article>
```

`badge-media` y `badge-baja` identifican los otros niveles. Las etiquetas incluyen texto, no solo color. `card` aplica bordes redondeados, padding y sombras.

## Comprobaciones

- Abrir las tres páginas y probar navegación.
- Usar Tab para comprobar foco y el puntero para hover.
- Probar envío sin completar los campos y el botón de limpieza.
- Usar F12 para comprobar el diseño a 375, 768 y 1280 px. Las tarjetas se distribuyen en cuatro, dos o una columna; la tabla tiene desplazamiento horizontal propio.

## Base del proyecto

https://github.com/chernandez43171994/SDI5/tree/feature/maquetacion-html
