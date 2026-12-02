# GA-EXP-02 — Evaluación de pares de exposición

**Estudiante:** Angelo Maximiliano Espinoza Pivaque  
**Equipo del evaluador:** CES  
**Asignatura:** Ingeniería de Requerimientos (ISR-401)  
**Exposición evaluada:** GA-SUM-02 / EXP-1

## Contenido

El archivo [main.pdf](main.pdf) reúne tres informes individuales, de una página cada uno, correspondientes a los equipos FNR, BCCH y AALM.

Cada informe incluye identificación, niveles de D1 a D6, evidencias registradas, cálculo de la nota sugerida y retroalimentación constructiva.

## Estado de revisión

Esta versión conserva las puntuaciones del informe original como provisionales. Antes de cerrar la evaluación, el evaluador debe contrastar el contenido con sus apuntes personales y confirmar:

- La fecha real de la exposición; el original consigna 21 de noviembre de 2026.
- La duración observada y las preguntas técnicas con sus respuestas.
- Las fuentes visibles de los datos y las capturas.
- La correspondencia de los niveles con todos los indicadores exigidos, especialmente D1 y D6 de AALM y D2 de BCCH.
- Que estos sean todos los equipos observados, excluido el propio.

Los datos no registrados no deben reconstruirse como si hubieran sido observados. Si se cambia un nivel, debe actualizarse el cálculo correspondiente.

## Cálculo

Nota sobre 10 = (10*n1 + 20*n2 + 15*n3 + 20*n4 + 25*n5 + 10*n6) / 40.

## Archivos

- `main.tex`: fuente editable en LaTeX.
- `main.pdf`: informe compilado de tres páginas, una por equipo.
- `README.md`: descripción, estado e instrucciones de compilación.

## Compilación local

Se requiere TeX Live o MiKTeX con pdfLaTeX y los paquetes `inputenc`, `fontenc`, `babel`, `geometry`, `lmodern`, `xcolor`, `tabularx`, `array`, `fancyhdr` y `hyperref`. La fuente utiliza la clase `article`. No se requiere BibTeX ni Biber.

Desde la raíz del repositorio personal, en PowerShell:

```powershell
cd GA-EXP-02
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
Invoke-Item .\main.pdf
```

Si la carpeta está dentro de otro directorio, ajusta el primer comando. Si ya estás dentro de `GA-EXP-02`, omítelo. `Invoke-Item` abre el PDF en Windows; no forma parte de la compilación.

## Compilación en Overleaf

1. Crear un proyecto en blanco.
2. Subir `main.tex`.
3. Seleccionar `main.tex` como archivo principal y pdfLaTeX como compilador.
4. Pulsar Recompilar y revisar las tres páginas.
5. Descargar el PDF y guardarlo como `main.pdf`.

## Comprobación

Comprobar que aparecen los tres equipos, los seis criterios, los cálculos y la retroalimentación; revisar que no haya texto fuera de los márgenes y que el PDF corresponda a la última versión del fuente.

Los archivos auxiliares `.aux`, `.log` y `.out` se regeneran al compilar y no se incluyen en esta carpeta de entrega.

## Reglas de la actividad

La guía proporcionada exige evaluación individual, sin coordinación con otros evaluadores ni grabaciones, y entrega al docente al finalizar la sesión. La publicación en GitHub no acredita por sí sola el cumplimiento de esa entrega ni sustituye sus condiciones.

## Uso de inteligencia artificial

Se utilizó ChatGPT para revisar la estructura, la redacción, la coherencia entre indicadores y justificaciones, verificar cálculos y preparar el PDF y este README. La herramienta no observó las exposiciones ni verificó los hechos descritos durante la sesión. La validación de las observaciones y la decisión de las puntuaciones corresponden al evaluador.
