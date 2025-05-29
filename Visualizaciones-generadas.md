## Visualización de datos

Una vez que contamos con el DataFrame completo y unificado, el siguiente paso fue analizar la base de datos con el objetivo de identificar posibles problemáticas o patrones que pudieran explorarse en profundidad. Para ello, vinculamos distintas columnas del conjunto de datos que, al ser observadas en conjunto, podían revelar situaciones relevantes o relaciones significativas.

A partir de este análisis inicial, se generaron 3 diversas visualizaciones utilizando las librerías Pygwalker, Bokeh y Matplotlib, que nos permitieron representar gráficamente la información y facilitar la interpretación de los resultados.

-------------------------------------------------------------------------------

### Caso Práctico 1
* En el sector hotelero, las cancelaciones afectan directamente la planificación y los ingresos. Identificar qué tipo de cliente cancela con mayor frecuencia permite anticipar comportamientos y optimizar estrategias. Este análisis busca revelar patrones de cancelación según el tipo de cliente.

> X: customer_type

> Y: is_canceled

> Gráfico: Bar Chart

![Cliente_propenso_a_cancelar](https://github.com/user-attachments/assets/bd83e9f3-1b91-44ac-b83b-f73e615f8f6b)

*Gráfico utilizando la librería Pygwalker*

![bok1](https://github.com/user-attachments/assets/455dc9cd-5f51-41be-9b3e-254fd3486a6e)

*Gráfico utilizando la librería Bokeh*

![mat1](https://github.com/user-attachments/assets/d58d4f21-ce89-42ac-9f7f-fb07bfc0f28d)

*Gráfico utilizando la librería Matplotlib*

-------------------------------------------------------------------------------
### Caso Práctico 2
* Cada segmento de mercado se comporta de forma diferente al reservar en un hotel. Algunos cancelan más seguido que otros, lo que genera incertidumbre y pérdidas. Con este análisis buscamos descubrir qué tipo de cliente es el más inestable al momento de cancelar.

> X: market_segment

> Y: is_canceled

> Gráfico: Bar Chart

![Mercado_inestable](https://github.com/user-attachments/assets/e35d1561-a410-4b8f-922b-693444e3ca18)

*Gráfico utilizando la librería Pygwalker*

![bok2](https://github.com/user-attachments/assets/24ac58e3-3802-463d-8f3a-b200defd6b2e)

*Gráfico utilizando la librería Bokeh*

![mat2](https://github.com/user-attachments/assets/aba56ec6-4cac-4b56-834e-6bc1b7d16cfb)

*Gráfico utilizando la librería Matplotlib*


-------------------------------------------------------------------------------

### Caso Práctico 3
* No todos los clientes dejan los mismos ingresos ni muestran el mismo compromiso con su reserva. Algunos pagan más y cancelan menos, lo que los vuelve ideales para el negocio. Este análisis busca identificar ese perfil rentable y confiable para enfocar mejor las campañas.

> X: customer_type

> Y: adr

> Gráfico: Bar Chart

> Color: is_canceled

![Cliente_que_paga_mas](https://github.com/user-attachments/assets/4c23cbb9-8ae2-469f-ad6b-859d41ab1336)

*Gráfico utilizando la librería Pygwalker*

![bok3](https://github.com/user-attachments/assets/76d6d145-af99-4f8b-acac-602d4455cc8f)

*Gráfico utilizando la librería Bokeh*

![mat3](https://github.com/user-attachments/assets/42fec9ca-a752-4c5a-95a9-7230581ac165)

*Gráfico utilizando la librería Matplotlib*
