# GIFT-PYTHON-FACIL
PARA FINES DE PRACTICAR PYTHON NUMPY- PANDAS--- Student Performance in ExamS

Podemos ver que en general la calificación de las tres materias es menor a 70, teniendo la menor calificación en matemáticas la menor calificación en general con un 66 en promedio, mientras que en lectura y escritura la calificación fue mayor con 69 y 68 puntos respectivamente.

Ahora, al tener calificación dividida por género veremos como fue el rendimiento entre hombres y mujeres, es importante destacar que hay más mujeres que hombres. Pues en el conjunto podemos encontrar 518 mujeres y 482 hombres. Y aquí podemos analizar que la mujeres tuvieron un peor rendimiento en matemáticas con 63.6 puntos respecto a los hombres, los cuales obtuvieron 68.7 puntos. Pero si volteamos a ver las demás calificaciones podemos ver que las mujeres les fue mejor en lectura y escritura con 72.6 y 72.5, contra los hombres quienes obtuvieron una calificación de 65.4 y 63.3. Un punto importante ha destacar es que la diferencia entre las calificaciones de los hombres y las mujeres es mayor en donde las mujeres obtuvieron mejores calificaciones que los hombres.

| gender   |   math score |   reading score |   writing score |
|:---------|-------------:|----------------:|----------------:|
| female   |      63.6332 |         72.6081 |         72.4672 |
| male     |      68.7282 |         65.473  |         63.3112 |

En términos generales el promedio de toda la data analizada de los estudiantes esta muy por debajo de un buen promedio, la media esta rondando entre 66 y 70 entre las diferentes materias analizadas, siendo esta una desviación estándar no tan dispersada por la cercania entre mediana y media de los valores 
|        |   math score |   reading score |   writing score |
|:-------|-------------:|----------------:|----------------:|
| mean   |      66.089  |         69.169  |         68.054  |
| median |      66      |         70      |         69      |
| std    |      15.1631 |         14.6002 |         15.1957 |

si segmentamos nuestra muestra calificandola en categorías de A,B,C,D,F Tenemos que...

| categoria_promedio   |   count |
|:---------------------|--------:|
| F                    |     285 |
| C                    |     261 |
| D                    |     256 |
| B                    |     146 |
| A                    |      52 |

promedio >= 90: return 'A'
promedio >= 80: return 'B'
promedio >= 70: return 'C'
promedio >= 60: return 'D'

Solo 52 estudiantes sacaron un promedio igual o mayor a 90 y solo 146 estudiantes sacaron igual o mayor a 80, y 802 estudiantes estuvieron por debajo de 80. 

Será que los estudiantes que sacaron malas notas en matemáticas ¿también lo hicieron con las otras dos materias?
|               |   math score |   reading score |   writing score |
|:--------------|-------------:|----------------:|----------------:|
| math score    |     1        |        0.81758  |        0.802642 |
| reading score |     0.81758  |        1        |        0.954598 |
| writing score |     0.802642 |        0.954598 |        1        |

Se observa una correlación significativa cercana a 1 por lo que los estudiantes que sacaron mala nota en matemáticas tiene una correlación de 0.81 y 0.8 en las demás materias por lo que si tiene relacion y mas si se observa en lectura y escritura, por tanto se lleva a la conclusion. Un estudiante que le va mal en escritura también le va a ir mal en lectura, y un estudiante que le va mal en matematica con menos correlacion pero siendo esta también significativa le podría ir mal en escritura como en lectura.

Otra pregunta que se podría generar con la base de dato analizada,  el nivel educativo de los padres son relevantes con respecto a las notas analizadas o si el almuerzo tiene relevancia....
| parental level of education   |   math score |   reading score |   writing score |
|:------------------------------|-------------:|----------------:|----------------:|
| associate's degree            |      67.8829 |         70.9279 |         69.8964 |
| bachelor's degree             |      69.3898 |         73      |         73.3814 |
| high school                   |      62.1378 |         64.7041 |         62.449  |
| master's degree               |      69.7458 |         75.3729 |         75.678  |
| some college                  |      67.1283 |         69.4602 |         68.8407 |
| some high school              |      63.4972 |         66.9385 |         64.8883 |


