# Tesis de maestría en Transportes y Conservación Vial

Documento principal: `main.tex`. Compilador: XeLaTeX.

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

- `main.tex`: datos institucionales, carátula e integración del documento.
- `generalidades.tex`: información general de la investigación.
- `estilos.sty`, `estructura.sty` y `tablas.sty`: presentación, semántica y utilidades de tablas de la plantilla v8.
- `figuras/escudo.jpeg`: escudo institucional incluido en la plantilla.

Las convenciones de edición se encuentran en `AGENTS.md`, `NORMAS_FORMATO.md`, `SEMANTICA_DOCUMENTO.md` y `PROMPT_PRODUCCION_FINAL.md`.

Para Overleaf, seleccionar XeLaTeX y `main.tex`. La fuente objetivo es Times New Roman.
