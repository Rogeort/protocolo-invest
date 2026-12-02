# Protocolo de investigación: IA y EPP

Proyecto LaTeX revisado. Documento principal: `main.tex`. Compilador: pdfLaTeX. Bibliografía: BibLaTeX con Biber (estilo IEEE).

## Compilación

En Overleaf, importar el ZIP y seleccionar `main.tex` como documento principal, con pdfLaTeX. En instalación local con TeX Live:

```
latexmk -pdf -interaction=nonstopmode main.tex
```

Alternativamente: `pdflatex main.tex`, `biber main`, `pdflatex main.tex` dos veces.

## Estructura

- `src/chp1.tex`: Marco de Referencia.
- `src/chp2.tex`: Marco Teórico.
- `src/chp3.tex`: Desarrollo del proyecto.
- `bibliography.bib`: 22 referencias bibliográficas; se reconstruyó porque el archivo original contenía texto LaTeX en lugar de registros BibTeX.
- `bachelorstitlepageUNAM.sty` y escudos PDF: plantilla institucional original adaptada.

## Puntos por confirmar antes de ejecutar la investigación

- Nombre del asesor y fecha definitiva de entrega. La portada conserva los cuatro autores del original y utiliza diciembre de 2026.
- Disponibilidad y modelo de Jetson, cámara, equipo de entrenamiento, presupuesto y cotizaciones. Los montos son estimaciones preliminares en MXN.
- Autorización institucional, régimen de protección de datos, lugar y participantes; no se presume que existan convenios.
- Niveles experimentales, tamaño muestral, margen FP16, ventana de decisión y duración del proyecto. Son propuestas metodológicas, no datos experimentales ni criterios de certificación.
- El sistema de bloqueo se limita a una maqueta de demostración; el detector no certifica cumplimiento normativo ni reemplaza una función de seguridad.

Se verificó compilación con latexmk, pdfLaTeX y Biber sin citas ni referencias sin resolver.

## Revisión de citas

Se cotejaron las 22 claves de cita de `main.tex` y `src/*.tex` con las entradas de `bibliography.bib`. Se conservaron las claves originales y se completaron los autores del artículo de Ahmed et al. y de la patente US12243317B1. Si Overleaf muestra interrogaciones o citas indefinidas, ejecutar Recompile from scratch. No mezclar BibTeX con Biber ni agregar un segundo paquete de bibliografía.
