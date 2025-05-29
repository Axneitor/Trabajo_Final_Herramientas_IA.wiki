## Visualización de datos

Una vez que contamos con el DataFrame completo y unificado, el siguiente paso fue analizar la base de datos con el objetivo de identificar posibles problemáticas o patrones que pudieran explorarse en profundidad. Para ello, vinculamos distintas columnas del conjunto de datos que, al ser observadas en conjunto, podían revelar situaciones relevantes o relaciones significativas.

A partir de este análisis inicial, se generaron 3 diversas visualizaciones utilizando las librerías Pygwalker, Bokeh y Matplotlib, que nos permitieron representar gráficamente la información y facilitar la interpretación de los resultados.

### Caso Práctico 1
* En el sector hotelero, las cancelaciones afectan directamente la planificación y los ingresos. Identificar qué tipo de cliente cancela con mayor frecuencia permite anticipar comportamientos y optimizar estrategias. Este análisis busca revelar patrones de cancelación según el tipo de cliente.

> X: customer_type

> Y: is_canceled

> Gráfico: Bar Chart

![Cliente_propenso_a_cancelar](https://github.com/user-attachments/assets/bd83e9f3-1b91-44ac-b83b-f73e615f8f6b)

*Gráfico utilizando la librería Pygwalker*
