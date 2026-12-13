# Documentación técnica

Este directorio contiene el informe de la práctica experimental GA-PE-U2 — SUM del proyecto CLAB, desarrollado mediante LaTeX.

## Organización

- `main.tex`: archivo principal del informe.
- `main.pdf`: informe técnico compilado.
- `secciones/`: contenido de las secciones del informe.
- `bibliografia/`: referencias bibliográficas individuales.
- `figuras/`: recursos gráficos del documento.
- `api/`: contrato OpenAPI y colección de Postman.

## Compilación

Desde el directorio `docs`, ejecutar:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El documento resultante es `main.pdf`. Las dependencias y las instrucciones generales de reproducción se describen en el README principal del repositorio.