# camisetas-pro
Sitio web de una tienda de camisetas de fútbol, desarrollado como estructura base en HTML5 semántico. Este proyecto corresponde a la pre-entrega del módulo de HTML del curso de Desarrollo Web.

## Tabla de contenidos

1. [Descripción](#descripción)
2. [Objetivo](#objetivo)
3. [Estructura del proyecto](#estructura-del-proyecto)
4. [Páginas del sitio](#páginas-del-sitio)
5. [Tecnologías utilizadas](#tecnologías-utilizadas)

## Descripción

**Camisetas Pro** es una tienda online ficticia de camisetas de fútbol de clubes, selecciones y ediciones retro. El sitio presenta la tienda, su historia, el catálogo por categorías, las preguntas frecuentes de los clientes y los datos de contacto.

## Objetivo

Crear el esqueleto semántico de un sitio web de varias páginas aplicando:

- La estructura básica de un documento HTML5.
- Etiquetas semánticas en lugar de contenedores genéricos.
- Una jerarquía de títulos lógica y sin saltos de nivel.
- Imágenes accesibles con texto alternativo y leyenda.
- Rutas relativas correctas entre archivos y carpetas.

## Estructura del proyecto

```
tienda-camisetas/
├── index.html
├── README.md
├── img/
│   ├── logo.png
│   ├── foto-inicio.jpg
│   ├── foto-sobre-nosotros.jpg
│   ├── foto-camisetas.jpg
│   ├── foto-faq.jpg
│   └── foto-contacto.jpg
└── pages/
    ├── sobre-nosotros.html
    ├── camisetas.html
    ├── faq.html
    └── contacto.html
```

- **`index.html`**: página de inicio, en la raíz del proyecto.
- **`pages/`**: las 4 páginas secundarias.
- **`img/`**: todas las imágenes del sitio.

## Páginas del sitio

| Página | Archivo | Contenido |
|---|---|---|
| Inicio | `index.html` | Presentación, información general y destacados de la tienda. |
| Sobre nosotros | `pages/sobre-nosotros.html` | Historia de la tienda y qué la distingue. |
| Camisetas | `pages/camisetas.html` | Catálogo dividido en clubes, selecciones y retro. |
| FAQ | `pages/faq.html` | Preguntas frecuentes sobre talles, envíos y cambios. |
| Contacto | `pages/contacto.html` | Correo, horario de atención y ubicación. |

## Tecnologías utilizadas

- **HTML5**: estructura y semántica del contenido.
- **Visual Studio Code**: editor de código.
- **Git y GitHub**: control de versiones y alojamiento del repositorio.
