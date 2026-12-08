# Actividad 3 - Versión corregida de compilación

## Estructura (subir estos archivos/carpetas juntos a Overleaf)
- `Actividad3_Protocolo_Modos_Normales.tex` (archivo principal)
- `screening.bib`
- `results/synthetic_summary.tex`
- `results/synthetic_alarm_rate.pdf`
- `notebooks/Mode_Coverage_Protocol.ipynb`
- `requirements.txt`



```latex
\centering\scriptsize\input{results/synthetic_summary.tex}
\centering\includegraphics[width=.97\columnwidth]{results/synthetic_alarm_rate.pdf}
```

## Compilación
Desde esta carpeta:
```
pdflatex -interaction=nonstopmode -halt-on-error Actividad3_Protocolo_Modos_Normales.tex
bibtex8 Actividad3_Protocolo_Modos_Normales
pdflatex -interaction=nonstopmode -halt-on-error Actividad3_Protocolo_Modos_Normales.tex
pdflatex -interaction=nonstopmode -halt-on-error Actividad3_Protocolo_Modos_Normales.tex
```

El cuaderno Jupyter regenera los dos resultados sintéticos. Estas salidas no son resultados de laboratorio ni prueban la hipótesis.

