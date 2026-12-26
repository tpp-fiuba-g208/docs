# docs

Documentación técnica del proyecto SMN, hecha con [Just the Docs](https://just-the-docs.com).

**Este repo y el sitio son públicos:** no incluir datos del SMN, credenciales ni configuración interna.

## Ver el sitio en local

Con Docker:

```bash
docker run --rm -it -u "$(id -u):$(id -g)" -e HOME=/tmp -e BUNDLE_PATH=vendor/bundle \
  -p 127.0.0.1:4000:4000 -v "$PWD":/site -w /site ruby:3.3 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

O con Ruby 3.3: `bundle install && bundle exec jekyll serve`.

Queda en <http://localhost:4000>. La primera vez tarda más porque instala las dependencias.

## Publicar

Cada push a `main` publica el sitio en GitHub Pages. La primera vez hay que elegir **GitHub Actions**
como origen en Settings → Pages.

## Sumar una decisión

Los pasos están en [`decisiones/index.md`](decisiones/index.md#cómo-sumar-una-decisión).
