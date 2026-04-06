# Cotizador Web BNC — versión lista para GitHub Pages

## Estructura final

```text
cotizador_web_bnc_github_pages_ready/
├── index.html
├── .nojekyll
├── .gitignore
└── assets/
    ├── css/
    │   └── styles.css
    ├── js/
    │   └── app.js
    └── img/
        ├── bnc-mark.svg
        └── favicon.svg
```

## Qué hace esta versión

- Replica la lógica del Excel validado.
- Soporta convenio, precio tabla, manual y auto.
- Convenio por peso real unitario multiplicado por cantidad.
- Tabla por mayor entre peso real línea y KV línea.
- Retiro y domicilio por suma del mayor entre peso real y KV por línea.
- Dashboard fiel al cálculo.
- Se puede publicar tal cual en GitHub Pages.

## Branding BNC incluido

Esta versión incluye branding base BNC con:
- nombre comercial BUS NORTE CARGO
- paleta verde / naranjo / blanco
- isotipo SVG editable en `assets/img/bnc-mark.svg`

Si luego quieres usar el logo oficial, reemplaza solo `assets/img/bnc-mark.svg` y `assets/img/favicon.svg`.

## Publicación rápida en GitHub Pages

1. Crea un repositorio nuevo en GitHub.
2. Sube el contenido completo de esta carpeta a la raíz del repositorio.
3. En GitHub entra a `Settings` > `Pages`.
4. En `Build and deployment`, elige `Deploy from a branch`.
5. En `Branch`, selecciona `main` y carpeta `/ (root)`.
6. Guarda.
7. Espera a que GitHub publique el sitio.

## Recomendación

Para un sitio principal, usa un repositorio llamado:

```text
TU-USUARIO.github.io
```

Así el sitio quedará publicado directamente en la raíz del subdominio de GitHub Pages.
