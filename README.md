# CLASE-20-02-2026
CLASE DE BIOINFORMÁTICA Práctica con dplyr, tidyr y ggplot2
==========================================

BASE DE DATOS: Expresión génica (10,000 filas)

NIVEL 1 – Manipulación básica con dplyr

Reto 1: ¿Cuál es el promedio de expresión por tratamiento?

> reto1 <- base %>%
+     group_by(Tratamiento) %>%
+     summarise(Promedio_Expresion = mean(Expresion_TPM, na.rm = TRUE))
> reto1

Reto 2: Filtrar solo: - Tejido = Higado - Estrés = Alto - Tiempo = 48h
Ordenar por mayor expresión.

reto2 <- base %>%                                                                                 
filter(Tejido == "Higado",
+      Estres == "Alto",
+  Tiempo == "48h") %>%
+ arrange(desc(Expresion_TPM))
> reto2

Reto 3: ¿Cuáles son los 10 genes más expresados en condiciones de
CRISPR?

reto3 <- base %>%
+     filter(Tratamiento == "CRISPR") %>%
+     group_by(Gene) %>%
+     summarise(Promedio = mean(Expresion_TPM, na.rm = TRUE)) %>%
+     arrange(desc(Promedio)) %>%
+     slice_head(n = 10)
> 
> reto3

NIVEL 2 – Resúmenes complejos

Reto 4: Calcular media y desviación estándar por Gene y Tratamiento.

reto4 <- base %>%
+     group_by(Gene, Tratamiento) %>%
+     summarise(Media = mean(Expresion_TPM, na.rm = TRUE),
+               SD = sd(Expresion_TPM, na.rm = TRUE),
+               .groups = "drop")
> 
> reto4

Reto 5: ¿Cuál tratamiento aumenta más la expresión bajo estrés alto?

reto5 <- base %>%
+     filter(Estres == "Alto") %>%
+     group_by(Tratamiento) %>%
+     summarise(Promedio = mean(Expresion_TPM, na.rm = TRUE)) %>%
+     arrange(desc(Promedio))
> 
> reto5

Reto 6: Calcular fold change promedio respecto a Control.

 # Promedio por Gene y Tratamiento
> promedios <- base %>%
+     group_by(Gene, Tratamiento) %>%
+     summarise(Media = mean(Expresion_TPM, na.rm = TRUE),
+               .groups = "drop")
> 
> # Separar Control
> control <- promedios %>%
+     filter(Tratamiento == "Control") %>%
+     select(Gene, Media_Control = Media)
> 
> # Calcular Fold Change
> reto6 <- promedios %>%
+     left_join(control, by = "Gene") %>%
+     mutate(Fold_Change = Media / Media_Control)
> 
> reto6
> 
>Reto 7: Crear tabla ancha donde: Filas = Gene Columnas = Tratamiento
Valores = promedio de expresión.

> > reto7 <- base %>%
+ group_by(Gene, Tratamiento) %>%
+     summarise(Promedio = mean(Expresion_TPM, na.rm = TRUE),
+                        .groups = "drop")
> reto7

#para el reto 7 para poder poder los genes en varias columnas
reto7_mod <- base %>%
+     group_by(Tratamiento, Gene) %>%
+     summarise(Promedio = mean(Expresion_TPM, na.rm = TRUE),
+               .groups = "drop") %>%
+     pivot_wider(names_from = Gene,
+                 values_from = Promedio)
> 
> reto7_mod
