# Rendimiento estudiantil en exámenes

Análisis exploratorio y regresión con Python sobre las notas de 1.000 estudiantes.

**Pregunta:** ¿cómo se relacionan el almuerzo, el curso de preparación y el nivel educativo de los padres con el promedio?

## Hallazgos principales

- Almuerzo gratuito o reducido: **8,9 puntos menos** que el almuerzo estándar.
- Curso de preparación completado: **7,7 puntos más** que sin curso.
- Padres con *some college* o más: entre **4,9 y 10,5 puntos más** que con *high school*.
- El modelo explica el **20,4 %** de la variación. Son asociaciones, no relaciones de causa y efecto.

![Coeficientes del modelo](images/coeficientes.png)

## Datos

Archivo `StudentsPerformance.csv`: género, grupo, nivel educativo de los padres, almuerzo, curso de preparación y notas de matemáticas, lectura y escritura. El promedio es la media de las tres notas.

## Exploración

| Materia | Media | Mediana | Desviación estándar |
|---|---:|---:|---:|
| Matemáticas | 66,1 | 66 | 15,2 |
| Lectura | 69,2 | 70 | 14,6 |
| Escritura | 68,1 | 69 | 15,2 |

- **Género (518 mujeres, 482 hombres):** los hombres promedian más en matemáticas (68,7 frente a 63,6); las mujeres, en lectura (72,6 frente a 65,5) y escritura (72,5 frente a 63,3).
- **Categorías:** A (90 o más): 52; B (80 a 89,9): 146; C (70 a 79,9): 261; D (60 a 69,9): 256; F (menos de 60): 285.
- **Correlación:** las notas tienden a moverse juntas, sobre todo lectura y escritura (0,95). Con matemáticas es de 0,82 y 0,80.

## Nivel educativo de los padres

![Promedio por nivel educativo](images/promedio_por_educacion.png)

La prueba de Kruskal-Wallis indica que al menos un grupo difiere (H = 44,73; p < 0,001). El efecto es pequeño (eta² basado en H = 0,040) y las distribuciones se traslapan bastante.

## Modelo de regresión

Mínimos cuadrados ordinarios con errores robustos HC3. Base: almuerzo estándar, sin curso y padres con *high school*.

| Término | Coeficiente | IC95% | p-valor |
|---|---:|---|---:|
| Intercepto | 64,08 | 62,19 a 65,97 | < 0,001 |
| Almuerzo reducido | -8,91 | -10,60 a -7,21 | < 0,001 |
| Curso completado | 7,68 | 6,05 a 9,30 | < 0,001 |
| Padres: *some high school* | 0,76 | -1,92 a 3,43 | 0,58 |
| Padres: *some college* | 4,89 | 2,49 a 7,29 | < 0,001 |
| Padres: *associate's* | 5,74 | 3,30 a 8,18 | < 0,001 |
| Padres: *bachelor's* | 8,17 | 5,22 a 11,11 | < 0,001 |
| Padres: *master's* | 10,54 | 6,95 a 14,12 | < 0,001 |

R² = 0,204; R² ajustado = 0,198.

**Ejemplo:** el promedio estimado es 82,3 con almuerzo estándar, curso y padres con maestría, frente a 55,2 con almuerzo reducido, sin curso y padres con *high school*.

## Selección y diagnóstico del modelo

Se probó una interacción entre almuerzo y curso. No fue significativa y no mejoró el R² ajustado, por lo que se eligió el modelo aditivo.

- **Multicolinealidad:** sin problemas relevantes (VIF < 2).
- **Heterocedasticidad:** Breusch-Pagan no rechaza la homocedasticidad (p = 0,195).
- **Normalidad:** Jarque-Bera la rechaza (p = 0,008), aunque la desviación es leve.

## Limitaciones

Los datos son observacionales y faltan variables, como hábitos de estudio o notas previas. Hay mucha variación entre estudiantes con el mismo perfil.

## Cómo ejecutarlo

```bash
git clone https://github.com/feortega2002-bit/GIFT-PYTHON-FACIL.git
cd GIFT-PYTHON-FACIL
pip install -r requirements.txt
jupyter notebook
```

Abre `exploracion.ipynb` y después `regresion.ipynb`.

---
*Proyecto desarrollado para practicar NumPy, pandas y modelos estadísticos.*
