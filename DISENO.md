# Guía de estilo y diseño

Estilo base para apps móviles sencillas, de una sola columna, pensadas para usarse con una mano y por personas a las que les cuesta la tecnología. Sale de la app de Jose's Barber.

En una frase: **fondo oscuro, la fuente Outfit en grueso, números enormes, esquinas muy redondeadas y solo dos colores de acento.**

---

## 1. Principios

1. **Una sola cosa importante por pantalla.** El dato principal (un monto, un total) va enorme y arriba. Todo lo demás es más chico.
2. **Pocos colores y con un significado fijo.** El color base se usa para lo positivo y las acciones principales. El color de alerta solo para lo que resta o es delicado. No hay colores de adorno.
3. **Sin bordes, con bloques.** Las secciones se separan con superficies de otro tono y esquinas redondas, no con líneas.
4. **Al alcance del pulgar.** Las acciones principales van abajo; la principal, abajo a la derecha.
5. **Botones que dicen lo que hacen.** "Ver estos 3 días", "Siguiente: elegir el mes". Nunca "Aceptar" ni "OK".
6. **Nada cambia hasta confirmar.** "Cerrar" siempre deja todo como estaba.
7. **Textos con palabras, no solo íconos.** "‹ Atrás" y "Cerrar ✕" llevan texto.
8. **Áreas táctiles de 44 px como mínimo.** Las acciones principales, de 56 a 64 px.

---

## 2. Fuente

**Outfit**, de Google Fonts, con los pesos 400, 500, 600, 700 y 800.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700;800&display=swap" rel="stylesheet">
```

```css
body { font-family: Outfit, system-ui, -apple-system, sans-serif; }
button, input { font-family: inherit; }
```

| Uso | Tamaño | Peso | Extra |
|---|---|---|---|
| Monto principal | `clamp(42px, 14vw, 58px)` | 800 | `letter-spacing: -2px; line-height: 1.05` |
| Monto de captura (teclado) | `clamp(52px, 17vw, 68px)` | 800 | `letter-spacing: -2.5px` |
| Título de pantalla | 28px | 800 | `letter-spacing: -0.6px` |
| Monto en tarjeta | `clamp(20px, 6.6vw, 26px)` | 800 | `letter-spacing: -0.8px` |
| Saludo / pregunta | 22px | 700 | |
| Encabezado / selector | 20px | 700 | |
| Botón principal | 17–18px | 700 | |
| Texto de lista | 15–16px | 500–600 | |
| Etiqueta secundaria | 14px | 400–600 | color `--mu` |
| Texto pequeño (hora, fecha) | 12–13px | 400–600 | color `--mu` |

**Números:** siempre con `font-variant-numeric: tabular-nums`, para que las cifras no "bailen". En el monto principal, los centavos van en un color apagado (`--dim`):

```html
<div class="disp-v">Q390<span class="dec">.00</span></div>
```

**Montos largos:** la letra se achica con clases según cuántos caracteres tenga el monto:

```css
.disp-v.largo     { font-size: clamp(34px, 11vw, 46px); letter-spacing: -1.5px; }  /* 10–12 caracteres */
.disp-v.muy-largo { font-size: clamp(28px, 9vw, 38px);  letter-spacing: -1px; }    /* 13 o más */
```

---

## 3. Colores

Se definen como variables. Hay dos temas: **oscuro por defecto** y claro opcional.

```css
:root {
  color-scheme: dark;
  --bg: #111317;      /* fondo */
  --s1: #1E232C;      /* superficie: tarjetas, botones */
  --s2: #232936;      /* superficie 2: dentro de hojas y modales */
  --ln: #313949;      /* líneas y bordes finos */
  --tx: #F1F3F6;      /* texto */
  --mu: #9AA4B5;      /* texto secundario */
  --dim: #6E788A;     /* texto muy apagado (centavos) */
  --off: #5C6577;     /* deshabilitado */
  --acc: #7D8DB0;     /* COLOR BASE: acción principal, positivo */
  --acc-tx: #111317;  /* texto sobre el color base */
  --ret: #D2703F;     /* ALERTA: lo que resta, retirar, borrar */
  --ret-tx: #111317;  /* texto sobre alerta */
  --inv: #F1F3F6;     /* invertido: chip seleccionado, avisos */
  --inv-tx: #111317;
  --velo: rgba(17,19,23,.72);  /* fondo detrás de menús y modales */
  --err: #F08A7A;     /* mensajes de error */
}
html[data-tema="claro"] {
  color-scheme: light;
  --bg: #F3F4F6; --s1: #FFFFFF; --s2: #E8EBF0; --ln: #D5DAE2;
  --tx: #15181D; --mu: #5C6577; --dim: #8A93A3; --off: #B9C0CB;
  --acc: #556789; --acc-tx: #FFFFFF; --ret: #C0602F; --ret-tx: #FFFFFF;
  --inv: #15181D; --inv-tx: #FFFFFF; --velo: rgba(21,24,29,.45); --err: #B3362B;
}
```

**Para usarlo en otro proyecto, cambia solo `--acc` y `--ret`** (y sus versiones del tema claro). El resto funciona con cualquier marca.

- En el tema claro, el color base y el de alerta van **más oscuros** para que se lean bien sobre blanco.
- El texto sobre `--acc` es oscuro en el tema oscuro y blanco en el claro.

Reglas:
- **Positivo, entradas y acción principal:** `--acc`.
- **Negativo, salidas y acciones delicadas:** `--ret`.
- **Seleccionado** en filtros tipo chip: `--inv` (blanco sobre oscuro).
- **No uses verde ni rojo** para lo positivo y lo negativo: el par base/alerta ya lo comunica.

### Recordar el tema sin parpadeo

Va en el `<head>`, antes de que se pinte la página:

```html
<script>
  try { if (localStorage.getItem('app-tema') === 'claro') document.documentElement.setAttribute('data-tema', 'claro'); } catch (e) {}
</script>
```

Al cambiar de tema, actualiza también `<meta name="theme-color">` (`#111317` en oscuro, `#F3F4F6` en claro).

---

## 4. Formas y espacios

| Elemento | Radio |
|---|---|
| Botón flotante, barra de navegación, botón Guardar | 32px (forma de píldora) |
| Tarjetas grandes, resumen | 24px |
| Hojas inferiores (modales) | 28px arriba |
| Filas de lista, servicios | 18–20px |
| Campos de texto, botones de opción | 16px |
| Botones de ícono (44×44) | 14px |
| Logo (40×40) | 12px |

- **Márgenes de la pantalla:** 16px a los lados (12px en pantallas de menos de 370px).
- **Separación entre elementos:** 6, 8, 10, 12, 14 y 18px. Grupos apretados usan 6–8px y secciones, 14–18px.
- **Ancho en teléfono:** una columna de hasta 480px.
- **Computadora (desde 860px):** menú fijo a la izquierda en lugar de la barra flotante, repuestos en tabla, vehículos y precios en varias columnas y la ficha en un panel a la derecha. Colores, fuente y esquinas no cambian.
- **Respeta las zonas seguras del iPhone:** `env(safe-area-inset-top)` y `env(safe-area-inset-bottom)`.

```css
* { box-sizing: border-box; }
html, body { overscroll-behavior: none; }
body { margin: 0; background: var(--bg); color: var(--tx); -webkit-tap-highlight-color: transparent; }
.col { max-width: 480px; margin: 0 auto; position: relative; }
.pantalla { padding: max(14px, env(safe-area-inset-top)) 16px calc(112px + env(safe-area-inset-bottom)); }
```

El espacio de 112px abajo deja lugar a la barra flotante.

---

## 5. Estructura de la pantalla principal

```
┌──────────────────────────────────┐
│ [logo] 📅 Hoy ⌄        [▭] [☀]  │  encabezado: logo, selector de periodo, íconos
│                                  │
│ Buenas tardes, José              │  saludo (22px / 700)
│ Tienes disponible hoy            │  etiqueta (14px, --mu)
│ Q390.00                    (👁)  │  monto enorme + ocultar montos
│                                  │
│ ┌──────────────┐┌──────────────┐ │
│ │Ingresos    ↗ ││Retiros     ↙ │ │  dos tarjetas: la primera llena de --acc,
│ │Q390          ││Q0            │ │  la segunda en --s1 con el monto en --ret
│ └──────────────┘└──────────────┘ │
│                                  │
│ 4:03 pm   Corte            +45   │  lista simple con separador sutil
│ 3:10 pm   Barba            +40   │
│                     Ver todos    │
│                                  │
│ (⌂  ≡)                     ( + ) │  barra flotante + botón principal
└──────────────────────────────────┘
```

---

## 6. Componentes

### Encabezado

```css
.top { display: flex; align-items: center; gap: 10px; min-height: 48px; }
.marca { width: 40px; height: 40px; border-radius: 12px; background: var(--acc); color: var(--acc-tx);
         display: flex; align-items: center; justify-content: center; flex: none; }
.ico { width: 44px; height: 44px; border-radius: 14px; border: 0; background: var(--s1);
       display: flex; align-items: center; justify-content: center; flex: none; }
.ico:active { background: var(--ln); }
```

El selector de periodo es texto grande (20px / 700) con un ícono de calendario en `--acc` y una flecha ⌄. Si el texto no cabe, se cambia por una versión corta ("19 de noviembre" pasa a "19 nov").

### Tarjetas de resumen

```css
.tiles { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 18px; }
.tile { height: 112px; border-radius: 24px; border: 0; padding: 16px; text-align: left; background: var(--s1);
        display: flex; flex-direction: column; justify-content: space-between; }
.tile.ing { background: var(--acc); color: var(--acc-tx); }   /* la positiva va llena */
.tile.ret .v { color: var(--ret); }                           /* la negativa solo colorea el número */
.tile:active { filter: brightness(.94); }
```

### Lista simple (inicio)

```css
.fila { display: flex; align-items: center; gap: 12px; min-height: 46px; border-bottom: 1px solid var(--s2); }
.fila .h { width: 62px; font-size: 13px; color: var(--mu); }   /* hora o fecha */
.fila .t { flex: 1; font-size: 15px; }                         /* descripción */
.fila .m { font-size: 16px; font-weight: 600; }                /* monto: +45 en --acc, −120 en --ret */
```

### Lista en tarjetas (pantalla de detalle)

Cada fila es una tarjeta `--s1` de 60px con una barrita de color a la izquierda que indica el tipo. Las filas se agrupan bajo títulos de día ("Hoy · Sábado 12") de 13px / 600 en `--mu`.

```css
.mov-c { min-height: 60px; border-radius: 18px; border: 0; background: var(--s1);
         display: flex; align-items: center; gap: 12px; padding: 8px 14px; }
.mov-c .bar { width: 4px; height: 28px; border-radius: 2px; background: currentColor; }
```

### Filtros tipo chip

```css
.tipos button { height: 40px; padding: 0 16px; border-radius: 20px; border: 1px solid var(--ln); background: none;
                font-size: 14px; font-weight: 600; }
.tipos button.on { background: var(--inv); color: var(--inv-tx); border-color: var(--inv); }
```

### Barra flotante y botón "+"

La navegación es una píldora a la izquierda y la acción principal un botón grande a la derecha. Al tocar "+" se abre un menú de dos opciones encima, con un velo detrás, y el "+" gira 45° para convertirse en ✕.

```css
.nav { position: absolute; left: 16px; bottom: calc(24px + env(safe-area-inset-bottom)); height: 64px; width: 152px;
       border-radius: 32px; background: var(--s1); border: 1px solid var(--ln);
       display: flex; align-items: center; justify-content: space-around; }
.nav button { width: 52px; height: 48px; border-radius: 24px; border: 0; background: none; color: var(--mu); }
.nav button.on { background: var(--ln); color: var(--acc); }
.fab { position: absolute; right: 16px; bottom: calc(24px + env(safe-area-inset-bottom)); width: 72px; height: 64px;
       border-radius: 32px; border: 0; background: var(--acc); color: var(--acc-tx);
       box-shadow: 0 8px 24px rgba(125,141,176,.25); }   /* sombra del color de --acc */
.fab svg { transition: transform .2s; }
.menu-abierto .fab svg { transform: rotate(45deg); }
.menu button { height: 52px; padding: 0 20px; border-radius: 26px; border: 0; font-size: 17px; font-weight: 700; }
```

### Formulario de captura (pantalla completa)

- **Arriba:** ✕ para cerrar, el título y un botón de fecha que dice "Hoy".
- **Centro:** el monto enorme. La "Q" va en `--dim`.
- **Atajos:** botones grandes de opciones frecuentes (servicios) y montos frecuentes en píldoras.
- **Teclado numérico propio** abajo, sin bordes: solo se ilumina al tocar.
- **Botón Guardar** fijo abajo, de ancho completo, 64px de alto, en `--acc`. Si la acción es una salida, va en `--ret`.
- **Aviso** bajo el monto, por ejemplo "Solo tienes Q500.00" en `--err` cuando no se puede.

```css
.teclas { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-top: auto; }
.teclas button { height: clamp(50px, 7.6vh, 64px); border-radius: 16px; border: 0; background: none; font-size: 26px; }
.teclas button:active { background: var(--s1); }
.guardar button { width: 100%; height: 64px; border-radius: 32px; border: 0; background: var(--acc); color: var(--acc-tx);
                  font-size: 18px; font-weight: 700; }
.guardar button:disabled { opacity: .4; }
```

En pantallas de menos de 700px de alto, todo se compacta (`@media (max-height: 700px)`) para que el teclado nunca quede debajo de Guardar.

### Hoja inferior (modal) y asistente por pasos

```css
.modal { position: fixed; inset: 0; z-index: 12; background: var(--velo); display: flex; align-items: flex-end; }
.hoja { width: 100%; max-width: 480px; margin: 0 auto; background: var(--s1); border-radius: 28px 28px 0 0;
        padding: 18px 16px calc(24px + env(safe-area-inset-bottom)); max-height: 92dvh; overflow-y: auto; }
```

Patrón para elegir algo en varios pasos (por ejemplo, año → mes → días):

```
┌──────────────────────────────────┐
│ [‹ Atrás]   Paso 2 de 3  [Cerrar ✕]│
│ ¿Qué mes de 2025?                │  pregunta (22px / 700)
│ Puedes tocar uno o varios.       │  ayuda (15px, --mu)
│ [      Todo el año 2025       ]  │  opción "todos"
│ [Enero ✓][Febrero ][Marzo   ]    │  opciones en cuadrícula
│ ...                              │
│ [  Siguiente: elegir los días  ] │  el botón dice qué pasará
└──────────────────────────────────┘
```

- **Lo elegido** va en `--acc` con una ✓ en la esquina.
- **Lo que no aplica** (sin datos, en el futuro) va deshabilitado en `--off`.
- **Un puntito de 4px en `--acc`** marca las opciones que tienen datos.
- **El botón de abajo cambia de texto:**
  - "Elige un mes", deshabilitado, si no hay nada elegido.
  - "Siguiente: …" si hay un solo elemento.
  - "Ver estos N …" si hay varios.

```css
.opc.on { background: var(--acc); color: var(--acc-tx); }
.opc.on::before { content: '✓'; position: absolute; top: 4px; right: 8px; font-size: 13px; font-weight: 800; }
.datos::after { content: ''; position: absolute; bottom: 7px; left: 50%; margin-left: -2px;
                width: 4px; height: 4px; border-radius: 2px; background: var(--acc); }
```

### Paginación

"‹ Anterior · Página 2 de 5 · Siguiente ›" con botones de 48px. "Siguiente" va lleno en `--acc` y a la derecha, donde cae el pulgar. El botón que no aplica se esconde, pero conserva su espacio (`visibility: hidden`).

### Pantalla de carga

El logo grande (96px, radio 30px) late suavemente, con el nombre de la app debajo (26px / 800).

```css
@keyframes latido { 50% { transform: scale(1.05); opacity: .85; } }
#cargando .marca { width: 96px; height: 96px; border-radius: 30px; animation: latido 1.6s ease-in-out infinite; }
```

### Avisos (toast)

Una píldora `--inv` abajo, encima de la barra, que se va sola en 2.5 s. Si es un error, va en `--err` y dura 4.5 s.

```css
.toast { position: fixed; left: 50%; bottom: calc(104px + env(safe-area-inset-bottom)); transform: translateX(-50%);
         background: var(--inv); color: var(--inv-tx); padding: 12px 18px; border-radius: 16px; font-size: 15px;
         font-weight: 500; box-shadow: 0 8px 24px rgba(0,0,0,.25); }
```

### Ocultar montos

Un botón de ojo redondo (44px, borde `--ln`) desenfoca los montos de la pantalla principal y recuerda la elección:

```css
.oculto .money { filter: blur(10px); }
```

---

## 7. Íconos

- **SVG de línea**, en un `viewBox` de 24, con `stroke="currentColor"`, `stroke-width` de 2 a 2.6, `stroke-linecap="round"` y sin relleno.
- **Tamaños:** 16–22px. Dentro de un botón, el ícono toma el color del texto.
- **Los íconos decorativos** llevan `aria-hidden="true"`. Los botones que son solo un ícono llevan `aria-label`.
- **Logo:** un ícono simple y relacionado con el negocio (aquí, una tijera), en color `--acc-tx` sobre un cuadro `--acc`.

---

## 8. Cómo se escriben los textos

| En lugar de | Escribe |
|---|---|
| "Disponible: Q390" | "Tienes disponible hoy" + **Q390.00** |
| "Aceptar" | "Ver estos 3 días" / "Guardar" |
| "Error: saldo insuficiente" | "Solo tienes Q500.00" |
| "Registro exitoso" | "¡Listo! Depositaste Q45.00" |
| "2026-12-09" | "Ayer", "Hoy", "miércoles 9", "9 de diciembre" |
| "‹" sin texto | "‹ Atrás" |

- **Tutea** al usuario y salúdalo por su nombre según la hora: "Buenos días, José".
- **Fechas relativas** cuando se pueda ("Hoy", "Ayer"). Agrega el año solo si no es el actual.
- **Mensajes de error** que digan qué hacer: "Sin conexión. Revisa tu internet e inténtalo de nuevo."

---

## 9. Detalles técnicos

- **Una sola página:** HTML, CSS y JavaScript sin librerías.
- **`-webkit-tap-highlight-color: transparent`** y estados `:active` propios, para que se sienta como una app.
- **`overscroll-behavior: none`**, para que la página no rebote al hacer scroll.
- **Campos de texto de 16px como mínimo**, para que el iPhone no haga zoom al tocarlos.
- **Efecto hover solo en computadora:** `@media (hover: hover) { .ico:hover { filter: brightness(1.12); } }`.
- **Instalable como app:** con `manifest.webmanifest` en `display: standalone`, íconos de 192, 512 y 180 (Apple) y `theme-color` igual a `--bg`.
