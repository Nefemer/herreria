# Herrería San Ignacio — Sitio Web

Sitio web estático desarrollado para la herrería **San Ignacio**, con el objetivo de presentar los servicios del taller y permitir a los clientes solicitar un presupuesto personalizado.

🔗 **Ver sitio en vivo:** https://nefemer.github.io/herreria/

---

## Descripción

El sitio fue diseñado siguiendo la estructura de un sitio de herrería real como referencia visual, adaptando el contenido y el diseño a la identidad de Herrería San Ignacio. La paleta de colores fue personalizada manualmente utilizando variables CSS.

---

## Estructura de archivos

```
herreria/
├── index.html        # Estructura principal de la página junto con el estilado en CSS
├── README.md         # Documentación del proyecto
└── img/              # Imágenes del sitio (logo, fotos del hero, etc.)
```

---

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura y contenido |
| CSS3 | Estilos, layout y responsive design |
| Google Fonts | Tipografías: Oswald, Source Serif 4, Grenze Gotisch |
| GitHub Pages | Hosting y publicación del sitio |

---

## Secciones del sitio

- **Top bar** — Datos de contacto y WhatsApp
- **Header** — Logo, nombre del taller y navegación
- **Hero** — Fotos del taller con título y llamada a la acción
- **Tira de servicios** — Resumen rápido de los trabajos que se realizan
- **Quiénes somos** — Descripción del taller y tipos de trabajos
- **Formulario de presupuesto** — El cliente describe lo que necesita fabricar *(formulario de muestra, sin backend)*
- **Ventajas** — Entrega, garantía, materiales y atención
- **Footer** — Logo, servicios y datos de contacto

---

## Diseño y paleta de colores

Los colores se definen como variables CSS en `:root` dentro del archivo `styles.css`, lo que permite modificar toda la paleta desde un solo lugar.

```css
:root {
  --negro:    /* fondo principal */
  --carbon:   /* fondo secundario */
  --acero:    /* fondo de campos y cards */
  --gris:     /* texto secundario */
  --plata:    /* texto suave */
  --claro:    /* texto sobre fondos oscuros */
  --crema:    /* fondo general de la página */
  --naranja:  /* color de acento principal (azul en esta versión) */
  --naranja2: /* color de acento hover */
  --dorado:   /* detalle decorativo */
}
```

> **Nota:** Las variables mantienen nombres como `--naranja` por convención del código original, aunque en esta versión los valores fueron reemplazados por tonos azules personalizados.

---

## Cómo correr el proyecto localmente

1. Clonar o descargar el repositorio
2. Abrir la carpeta en **Visual Studio Code**
3. Instalar la extensión **Live Server** (Ritwick Dey)
4. Hacer clic derecho sobre `index.html` → **Open with Live Server**
5. El sitio se abre automáticamente en el navegador

---

## Autor

Nicolas Mantaras.
