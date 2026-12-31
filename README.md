# PROYECTO DE ANALISIS SOBRE UNA DATA ESTUDIANTIL
PARA FINES DE PRACTICAR PYTHON NUMPY- PANDAS--- Student Performance in ExamS

Podemos ver que en general la calificación de las tres materias es menor a 70, teniendo la menor calificación en matemáticas la menor calificación en general con un 66 en promedio, mientras que en lectura y escritura la calificación fue mayor con 69 y 68 puntos respectivamente.

Ahora, al tener calificación dividida por género veremos como fue el rendimiento entre hombres y mujeres, es importante destacar que hay más mujeres que hombres. Pues en el conjunto podemos encontrar 518 mujeres y 482 hombres. Y aquí podemos analizar que la mujeres tuvieron un peor rendimiento en matemáticas con 63.6 puntos respecto a los hombres, los cuales obtuvieron 68.7 puntos. Pero si volteamos a ver las demás calificaciones podemos ver que las mujeres les fue mejor en lectura y escritura con 72.6 y 72.5, contra los hombres quienes obtuvieron una calificación de 65.4 y 63.3. Un punto importante ha destacar es que la diferencia entre las calificaciones de los hombres y las mujeres es mayor en donde las mujeres obtuvieron mejores calificaciones que los hombres.

| gender   |   math score |   reading score |   writing score |
|:---------|-------------:|----------------:|----------------:|
| female   |      63.6332 |         72.6081 |         72.4672 |
| male     |      68.7282 |         65.473  |         63.3112 |

En términos generales el promedio de toda la data analizada de los estudiantes esta muy por debajo de un buen promedio, la media está rondando entre 66 y 70 entre las diferentes materias analizadas, La media y la mediana son cercanas, lo que sugiere poca asimetría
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

Solo 52 estudiantes sacaron un promedio igual o mayor a 90 y 146 estudiantes sacaron entre 80 y 89,9, y 802 estudiantes estuvieron por debajo de 80. 

Será que los estudiantes que sacaron malas notas en matemáticas ¿también lo hicieron con las otras dos materias?
|               |   math score |   reading score |   writing score |
|:--------------|-------------:|----------------:|----------------:|
| math score    |     1        |        0.81758  |        0.802642 |
| reading score |     0.81758  |        1        |        0.954598 |
| writing score |     0.802642 |        0.954598 |        1        |

Se observa una correlación significativa cercana a 1 por lo que los estudiantes que sacaron mala nota en matemáticas tiene una correlación de 0.81 y 0.8 en las demás materias por lo que si tiene relacion y mas si se observa en lectura y escritura, por tanto se lleva a la conclusion. Un estudiante que le va mal en escritura también le va a ir mal en lectura, y un estudiante que le va mal en matematica con menos correlacion pero siendo esta también significativa le podría ir mal en escritura como en lectura.

Otra pregunta que se podría generar con la base de dato analizada,  el nivel educativo de los padres son relevantes con respecto a las notas analizadas ....
| parental level of education   |   math score |   reading score |   writing score |
|:------------------------------|-------------:|----------------:|----------------:|
| associate's degree            |      67.8829 |         70.9279 |         69.8964 |
| bachelor's degree             |      69.3898 |         73      |         73.3814 |
| high school                   |      62.1378 |         64.7041 |         62.449  |
| master's degree               |      69.7458 |         75.3729 |         75.678  |
| some college                  |      67.1283 |         69.4602 |         68.8407 |
| some high school              |      63.4972 |         66.9385 |         64.8883 |

A simple vista se nota que el entorno educativo familiar pesa con mayor fuerza en las competencias verbales que en el cálculo. De hecho, en casi todos los segmentos lectura y escritura se sitúan por encima de matemáticas, salvo en high school, donde escritura (62.45) queda prácticamente empatada con matemáticas (62.14). y que los padres con niveles educativos con master sobresalen por encima del resto, ¿pero esto es suficiente para sacar conclusiones de causualidad con respecto a las notas educativas de los estudiantes?..

se realizo mediante estadistica descriptiva la media, mediana, desviación estándar e IQR para detectar desbalance de grupos o asimetría antes de concluir con pruebas no paramétricas cuando corresponda (por ejemplo, Kruskal-Wallis y p-valor)

Resumen por nivel educativo (Markdown):
| parental level of education   |   n |   mediana |    q1 |    q3 |   IQR |
|:------------------------------|----:|----------:|------:|------:|------:|
| associate's degree            | 222 |     69.67 | 58.67 | 79    | 20.33 |
| bachelor's degree             | 118 |     71.16 | 64.08 | 80.67 | 16.59 |
| high school                   | 196 |     65    | 53.92 | 72.67 | 18.75 |
| master's degree               |  59 |     73.33 | 63.16 | 85.5  | 22.34 |
| some college                  | 226 |     68.67 | 60    | 78    | 18    |
| some high school              | 179 |     66.67 | 55.66 | 76.5  | 20.84 |

Contraste estadístico (Markdown):
| prueba         |     H |   p-valor |   epsilon² |    N |   grupos |
|:---------------|------:|----------:|-----------:|-----:|---------:|
| Kruskal-Wallis | 44.73 | 1.648e-08 |    0.03997 | 1000 |        6 |

Al revisar el contraste de Kruskal-Wallis, el estadístico H = 44.73 refleja un desbalance real en los rangos de los 6 niveles educativos parentales y el p-valor (1.648e-08) queda muy por debajo del umbral de 0.05 (5 %), por lo que se rechaza la hipótesis nula: al menos un grupo difiere del resto. Sin embargo, el tamaño del efecto eta² basado en H= 0.040) aterriza el hallazgo y muestra que solo cerca del 4 % de la variación en rangos responde al nivel educativo parental.Si llevamos esto a la distribución de las cajas, los rangos efectivamente cambian entre grupos, aunque se traslapan bastante. Es cierto que a mayor nivel educativo parental aumenta la probabilidad de ver medianas más altas —como en master's degree, cuya concentración se ubica por encima del resto y parte de un piso mayor—, pero al pesar apenas un 4 % en conjunto y no aislar otras variables, estos datos sirven como contexto, no como una relación causal ni como una sentencia sobre el rendimiento de un alumno en particular.En cuanto a la dispersión interna respecto a la mediana, tomando como referencia some college (n = 226), q1 (60.00) se ubica a 8.67 puntos de la mediana (68.67) y q3 (78.00) a 9.33 puntos. La diferencia entre ambos lados es mínima, lo que muestra un 50 % central bastante equilibrado —con los valores extremos concentrados fuera de los bigotes en la cola baja— y un IQR de 18.00, reflejo de una dispersión moderada.

------------
------------
# MODELO DE REGRESION
Buscando tener mas argumentos para encontrar alguna causalidad entre las variables (parental level of education, test preparation course, lunch) con respecto al promedio de los estudiantes, se busco la forma de mirar el nivel de significancia y que puntos aumentan cada una con respecto al promedio mediante una ecuacion lineal de minimo cuadrado ordinarios con un modelo aditivo.
dando un modelo con estas caracteristicas.

Selección y diagnóstico del modelo: Se probó una interacción entre almuerzo y curso. No fue significativa y no mejoró el R² ajustado, por lo que se eligió el modelo aditivo.


	R cuadrado	R cuadrado ajustado	  
	0.203940	      0.198323	   

  Coeficientes HC3 - modelo Aditivo:
|                                                  |   coef |   IC95% inferior |   IC95% superior |   p-valor |
|:-------------------------------------------------|-------:|-----------------:|-----------------:|----------:|
| Intercept                                        | 64.084 |           62.193 |           65.974 |  0        |
| lunch = free/reduced                             | -8.905 |          -10.603 |           -7.207 |  8.54e-25 |
| test_preparation_course = completed              |  7.678 |            6.053 |            9.303 |  2.05e-20 |
| parental_level_of_education = associate's degree |  5.738 |            3.301 |            8.176 |  3.95e-06 |
| parental_level_of_education = bachelor's degree  |  8.168 |            5.221 |           11.114 |  5.55e-08 |
| parental_level_of_education = master's degree    | 10.535 |            6.949 |           14.121 |  8.49e-09 |
| parental_level_of_education = some college       |  4.89  |            2.491 |            7.288 |  6.45e-05 |
| parental_level_of_education = some high school   |  0.756 |           -1.92  |            3.433 |  0.58     |

Multicolinealidad: sin problemas relevantes (VIF < 2).

Heterocedasticidad: Breusch-Pagan no rechaza la homocedasticidad (p = 0,195).

Normalidad: Jarque-Bera la rechaza (p = 0,008), aunque la desviación es leve

donde se podria relacionar a varias conclusiones
El almuerzo, el curso de preparación y el nivel educativo de los padres están asociados significativamente con el promedio de los estudiantes.
Tener almuerzo gratuito o reducido se asocia con 8,9 puntos menos frente al estándar, manteniendo lo demás constante.
Completar el curso de preparación se asocia con 7,7 puntos más Frente a padres con high school, 
los niveles desde some college hasta maestría se asocian con entre 4,9 y 10,5 puntos más. Some high school no muestra una diferencia significativa.
El modelo explica el 20,4 % de la variabilidad del promedio, así que hay otros factores importantes que no están incluido.
por lo que en conclusión
El perfil con mayor promedio estimado (82,3) es el de un estudiante con almuerzo estándar, curso completado y padres con maestría, frente a 55,2 para uno con almuerzo reducido, sin curso y padres con high school. Sin embargo, el modelo explica apenas el 20,4 % de la variación del promedio, por lo que existe una amplia variabilidad individual: un estudiante del segundo perfil puede obtener un promedio superior al de uno del primero. Además, al tratarse de datos observacionales, estos resultados muestran asociaciones y no relaciones de causa y efecto."

# Limitaciones
Los datos son observacionales y faltan variables, como hábitos de estudio o notas previas. Hay mucha variación entre estudiantes con el mismo perfil.
