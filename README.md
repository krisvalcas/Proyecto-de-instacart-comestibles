# 🛒 Análisis de Hábitos de Compra en Instacart

## Resumen del Proyecto

Este proyecto realiza un Análisis Exploratorio de Datos (EDA) sobre un conjunto de datos de Instacart, una plataforma de entrega de comestibles. El objetivo es descubrir patrones de comportamiento de los clientes para proporcionar insights valiosos que puedan informar decisiones de negocio, como estrategias de marketing, gestión de inventario y optimización de la experiencia del usuario.

---

### 🎯 Objetivos del Análisis

* Identificar los días y horas de mayor volumen de pedidos.
* Determinar la frecuencia con la que los clientes vuelven a ordenar productos.
* Descubrir los productos más vendidos y los que se vuelven a pedir con más frecuencia.
* Analizar la distribución de los pedidos y el comportamiento de compra para segmentar a los clientes.

---

### 🔧 Metodología

1.  [cite_start]**Carga y Exploración Inicial:** Se cargaron los conjuntos de datos (`orders.csv`, `products.csv`, etc.) y se realizó una exploración inicial para entender su estructura y contenido[cite: 1].
2.  [cite_start]**Limpieza y Preprocesamiento de Datos:** Se manejaron valores ausentes, se verificaron y corrigieron tipos de datos, y se buscaron duplicados para asegurar la calidad y consistencia de la información[cite: 1].
3.  **Análisis Exploratorio de Datos (EDA):** Se utilizaron técnicas de visualización para analizar:
    * La distribución de pedidos por hora del día y día de la semana.
    * El tiempo transcurrido entre pedidos de un mismo cliente.
    * Los 20 productos más populares y los 20 más reordenados.
4.  **Conclusiones:** Se sintetizaron los hallazgos para generar insights accionables sobre el comportamiento del consumidor.

---

### 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python
* **Librerías:**
    * **Pandas:** Para la manipulación y limpieza de datos.
    * **Matplotlib y Seaborn:** Para la creación de visualizaciones y gráficos informativos.
    * **Jupyter Notebook:** Como entorno de desarrollo interactivo.

---

### 💡 Resultados y Conclusiones Clave

* [cite_start]**Horas Pico:** Se identificó que la mayor concentración de pedidos ocurre en las horas de la tarde, principalmente entre las 13:00 y las 16:00[cite: 1].
* [cite_start]**Días de Mayor Demanda:** Los días con mayor volumen de pedidos son el domingo (día 0) y el lunes (día 1)[cite: 1].
* **Lealtad del Cliente:** Una gran proporción de los clientes realiza nuevos pedidos en un plazo de 7 días o después de 30 días, lo que sugiere dos tipos de comportamiento: compras semanales regulares y compras mensuales.
* [cite_start]**Productos Estrella:** El "Banana" es consistentemente el producto más pedido, seguido de productos orgánicos como fresas y espinacas, lo que indica una fuerte preferencia por productos frescos y saludables[cite: 1].
