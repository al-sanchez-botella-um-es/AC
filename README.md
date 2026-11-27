# Práctica de la asignatura Aprendizaje Computacional (curso 2026-27).

Arancha Baena León, Ana Luo Sánchez Botella y Domingo Pujante López de Ochoa.

## Script raíz

El fichero principal es `Memoria.Rmd`. Cada apartado está en la carpeta `secciones/` y se incluye desde `Memoria.Rmd`, así que no hay que compilarlos por separado.

## Cómo compilar

1. Abrir el proyecto `AC.Rproj`.
2. Session -> Restart R y vaciar el Environment.
3. En la consola: `rmarkdown::render("Memoria.Rmd", envir = globalenv())`

## Ficheros

- `crx.data`: base de datos Credit Approval.
- `credit.trainIdx.rds`: índices de entrenamiento (586) y test (104).
- `modelos/`: modelos ya entrenados. Si un `.rds` existe, se carga; si no, se entrena y se guarda (tarda más).
- `SesionFinal.RData`: copia del espacio de trabajo final.

## Paquetes

```r
install.packages(c("caret", "gbm", "nnet", "rpart", "rpart.plot",
                   "ggplot2", "ggfortify", "gridExtra", "corrplot", "rmarkdown"))
```