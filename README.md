# Ingeniería de Requerimientos — ISR-401

**Estudiante:** Angelo Maximiliano Espinoza Pivaque  
**Universidad:** Universidad Técnica Estatal de Quevedo  
**Nivel y paralelo:** Cuarto nivel, paralelo A  
**Docente:** Gleiston Cicerón Guerrero Ulloa, PhD

## Actividades del repositorio

| Actividad | Descripción | Documentación |
|---|---|---|
| FORM-TL-01 | Taller de tipos de requisitos. | Instrucciones en este README. |
| GA-EXP-02 | Evaluación individual de pares de la exposición GA-SUM-02 / EXP-1. | [README de coevaluación](GA-EXP-02/README.md). |

## FORM-TL-01 — Taller de tipos de requisitos

Análisis de los 20 enunciados del caso «Plataforma de gestión
de citas médicas» del Policlínico Ribera del Quevedo.

El documento contiene:

- Clasificación de los 20 enunciados por tipo, producto/proceso
  y sistema/software, con justificación.
- Características y subcaracterísticas de calidad
  de ISO/IEC 25010:2023.
- Reformulación de cinco requisitos vagos con métricas,
  unidades, umbrales y métodos de verificación.
- Comparación de criterios con un compañero.
- Referencias y declaración del uso de inteligencia artificial.

### Archivos

- [main.tex](FORM-TL-01/main.tex): fuente principal.
- [referencias.bib](FORM-TL-01/referencias.bib): bibliografía.
- [main.pdf](FORM-TL-01/main.pdf): documento compilado.

### Herramientas y dependencias

- Una distribución LaTeX: TeX Live o MiKTeX.
- Compilador pdfLaTeX.
- Biber para procesar la bibliografía.
- Paquetes: inputenc, fontenc, babel con español, geometry,
  fancyhdr, tabularx, longtable, xcolor con soporte para tablas,
  hyperref y biblatex.
- Estilo bibliográfico biblatex-ieee.

### Compilación local

Clonar el repositorio:

```bash
git clone https://github.com/Espinoza-A-1006/ISR401-EspinozaAngelo.git
cd ISR401-EspinozaAngelo/FORM-TL-01
```

Ejecutar los comandos en este orden:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado se genera como `main.pdf` dentro de `FORM-TL-01`.
Los comandos deben finalizar sin errores y las citas deben
aparecer resueltas.

### Compilación en Overleaf

1. Crear un proyecto en blanco.
2. Subir `main.tex` y `referencias.bib` en la misma carpeta.
3. Seleccionar `main.tex` como documento principal.
4. Seleccionar pdfLaTeX como compilador.
5. Recompilar y comprobar que las referencias estén resueltas.
6. Descargar el resultado con el nombre `main.pdf`.

### Alcance de las propuestas

Los umbrales cuantificados son propuestas académicas para
el caso ficticio. No representan acuerdos con una organización
real ni resultados de pruebas ejecutadas.

La declaración del apoyo de inteligencia artificial se encuentra
en el documento principal.

### Entrega del taller

En el SGA se entrega únicamente un PDF de una página con
los datos informativos y la URL completa del repositorio
en una sola línea.

Fecha límite registrada para esta actividad:
7 de noviembre de 2026, a las 23:59.

## GA-EXP-02 — Evaluación de pares de exposición

Evaluación individual de los equipos FNR, BCCH y AALM,
correspondiente a GA-SUM-02 / EXP-1.

Cada informe incluye:

- Identificación del evaluador y del equipo evaluado.
- Valoración de los seis criterios con niveles y evidencias.
- Cálculo de la nota sugerida.
- Una fortaleza y un aspecto a mejorar.

### Archivos

- [main.tex](GA-EXP-02/main.tex): fuente editable en LaTeX.
- [main.pdf](GA-EXP-02/main.pdf): informes compilados.
- [README.md](GA-EXP-02/README.md): instrucciones de compilación,
  dependencias, alcance y estado de revisión.

**Estado:** versión en revisión, con puntuaciones provisionales
y datos que deben contrastarse con los apuntes del evaluador.

Las instrucciones específicas para compilar localmente o en
Overleaf se encuentran en el
[README de GA-EXP-02](GA-EXP-02/README.md).

Esta actividad no utiliza Biber ni BibTeX.

La guía de coevaluación exige entregar los informes al docente
al finalizar la sesión. La publicación en este repositorio
no sustituye esa entrega.
