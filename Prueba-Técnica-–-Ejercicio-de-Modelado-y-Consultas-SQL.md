
Como parte del proceso de evaluación, se le solicita al candidato trabajar sobre uno de los dos ****scripts de base de datos adjuntos al pie de este mensaje**** (uno en SQL Server y otro en MySQL), que representan un **modelo simplificado de un flujo de comercio electrónico**.
El objetivo de este ejercicio no es únicamente validar conocimiento sintáctico de SQL, sino **evaluar el razonamiento del candidato**, su capacidad para entender un dominio, analizar datos, diseñar consultas útiles y discutir posibles mejoras o escenarios reales.
________________________________________
**Contexto del modelo**
El modelo representa un flujo básico de ventas y está compuesto por las siguientes entidades:

* **Customers**: Información básica de clientes.
* **Products**: Catálogo de productos, incluyendo precio, stock y categoría.
* **Orders**: Encabezado de pedidos, asociados a clientes y con un tipo de orden.
* **OrderLines**: Detalle de productos por pedido, incluyendo cantidades y precios unitarios.

________________________________________
Relaciones principales:
* Un cliente puede tener múltiples pedidos.
* Un pedido puede tener múltiples líneas.
* Cada línea corresponde a un producto del catálogo.
* Los pedidos pueden ser de tipo ECOMMERCE o RETAIL, con comportamientos distintos a nivel de volumen y cantidades.

Los scripts ya contienen:
* Datos de ejemplo consistentes.
* Reglas de negocio implícitas (por ejemplo, diferencias entre pedidos ECOMMERCE y RETAIL).
* Relaciones correctamente definidas mediante claves foráneas.
________________________________________
**Parte 1 – Consultas y análisis**
El candidato deberá presentar al menos tres consultas o procesos que considere esenciales dentro de este modelo.
Para cada consulta, se espera que explique brevemente:
* Qué problema intenta resolver.
* Por qué considera que es una consulta relevante en un contexto real.
* Qué información aporta al negocio o a la operación.
Algunos ejemplos de consultas posibles (solo como referencia, no obligatorias):
1.	Consulta de pedidos por cliente con el total monetario de cada pedido.
2.	Detección de discrepancias entre las cantidades ordenadas y el stock disponible de productos.
3.	Reporte de productos más vendidos en un rango de fechas.
4.	Comparación de comportamiento entre pedidos ECOMMERCE y RETAIL.
5.	Análisis de ventas por categoría de producto.
El candidato es libre de proponer cualquier otra consulta que considere relevante.
________________________________________
**Parte 2 – Preguntas hipotéticas y discusión**
Además de la demostración práctica, durante la entrevista se realizarán **preguntas hipotéticas** basadas en este mismo modelo.
Estas preguntas no buscan una única respuesta correcta, sino entender **cómo razona el candidato ante escenarios reales**.
Algunos ejemplos de temas que pueden discutirse:
* ¿Cómo escalaría este modelo si el volumen de datos creciera significativamente?
* ¿Qué cambios haría si el negocio incorporara nuevos tipos de pedidos o reglas? Durante la entrevista se realizará una **discusión técnica basada en el modelo y las consultas presentadas** por el candidato.
* Esta instancia tiene como objetivo comprender:
* Cómo el candidato razona sobre el diseño del modelo.
* Cómo interpreta las reglas implícitas en los datos.
* Cómo explicaría o defendería sus decisiones técnicas.
* Cómo abordaría mejoras, cambios o ajustes al modelo desde un punto de vista conceptual.
* No se espera una solución única ni respuestas cerradas; se valorará especialmente la **claridad en la explicación, el criterio técnico y la capacidad de análisis**.
________________________________________
Alcance y expectativas
* No se espera código perfecto ni optimizado al extremo.
* Se valora más la **claridad, el criterio técnico y la capacidad de explicar decisiones**.
* El ejercicio está diseñado para ser abordado y discutido en una entrevista de aproximadamente 30 minutos.
