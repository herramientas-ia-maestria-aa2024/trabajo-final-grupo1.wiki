![](https://www.kaggleusercontent.com/kf/5752232/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2In0..YZZBXoxWJz24nLmohSXPDA.28efRZmQOiKCxMp7BOdwCG867D-XSmg9aczuQKG5u1B7jzcoF0SV3lTcO0BUorxwMcNh_JHkz9TdmqZrHRZKpHApupfrUgVJtyT-d6MagJi3YG0GK-Seql9arzowfgZYFuwricwS9q9WCJhuSrjAqNU8ONLD5hUPUnW00LkQPqp1MBU3KQdtPjBKa1-qXomq1TVe3IPVeXB6X9xUX28Qb7X5rZ23ZNJ1xM2ceDLzJ48H2DQ4n0capTDFuHsi1sVIUtHPZ6ZSsRM_qjIv_q9Bqjj_jiO6i8X-TOSDSjjTlulAxOAxn5KCia04yaOr7RfnbWTkSbDea7g_8y6pvARFkueRYtURev2dBEUxQIHjpruWByUg2qnFasc1b0tAt66mPb9Dds206XsyxcHIvpCugruAGT4cPcc7rPs05QGlqcNNx2xsaXbCiq02LfeQT5fttox-gAK-_tH3UdiHJhPN1TaYOVZwxrkfqAar8M6nBYXfFIdxpGcnCD9Z1Nvux5dWqSz01KQ-dWgFKz2XCiU-TKaPJ5zZz-E1f1oZHIt4LgvmkduoizQ-OWOBl5Sf_yYRDdIhDGh6IDJbxrOAAZvhXdJ2rEY_3YZnns8Mx-Qd_TPZi5_yhYd4SEoGJEuII3DhTOFRnTYIRu1DfnNbdjhPLVo9zfeSJ6bs6eIB-T-iPLA.8eG9Y-MO3UJ-xQ5YtLS-nQ/__results___files/__results___1_0.png)
El dataset caso de estudio de este repositorio es un conjunto de datos históricos sobre los Juegos Olímpicos modernos, incluidos todos los Juegos desde Atenas 1896 hasta Río 2016. Extraje estos datos de www.sports-reference.com en mayo de 2018. El código R que utilicé para extraer y discutir los datos es en GitHub. Recomiendo revisar mi kernel antes de comenzar su propio análisis.

Tenga en cuenta que los Juegos de Invierno y Verano se celebraron en el mismo año hasta 1992. Después de eso, los escalonaron de modo que los Juegos de Invierno se realicen en un ciclo de cuatro años comenzando en 1994, luego el Verano en 1996, luego el Invierno en 1998, y así sucesivamente. . Un error común que se comete al analizar estos datos es suponer que los Juegos de Verano e Invierno siempre han sido escalonados.

Contenido
El archivo atleta_events.csv contiene 271116 filas y 15 columnas. Cada fila corresponde a un atleta individual que compite en un evento olímpico individual (evento-atleta). Las columnas son:

ID - Número único para cada deportista
Nombre - Nombre del atleta
Sexo - M o F
Edad - Entero
Altura - En centímetros
Peso - En kilogramos
Equipo - Nombre del equipo
NOC - Código de 3 letras del Comité Olímpico Nacional
Juegos - Año y temporada
Año - Entero
Temporada: verano o invierno
Ciudad - Ciudad anfitriona
Deporte - Deporte
Evento - Evento
Medalla: oro, plata, bronce o NA
Agradecimientos
Los datos olímpicos disponibles en www.sports-reference.com son el resultado de una increíble cantidad de investigaciones realizadas por un grupo de entusiastas de la historia olímpica y autoproclamados "estadistas". Consulte su blog para obtener más información. Todo lo que hice fue consolidar sus décadas de trabajo en un formato conveniente para el análisis de datos.

Inspiración
Este conjunto de datos brinda la oportunidad de hacer preguntas sobre cómo han evolucionado los Juegos Olímpicos a lo largo del tiempo, incluidas preguntas sobre la participación y el desempeño de las mujeres, diferentes naciones y diferentes deportes y eventos.