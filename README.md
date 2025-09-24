## 🧰 Tech Stack del Proyecto

<p align="center">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=000" />
  <img alt="Excel" src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=fff" />
  <img alt="Python" src="https://cdn.simpleicons.org/python/3776AB" height="40" />
  <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=fff" />
  <img alt="Git" src="https://cdn.simpleicons.org/git/F05032" height="40" />
  <img alt="GitHub" src="https://cdn.simpleicons.org/github/ffffff" height="40" />
  <img alt="Canva" src="https://cdn.simpleicons.org/canva/00C4CC" height="40" />
</p>


<p align="center">
  <img alt="Power Query (M)" src="https://img.shields.io/badge/Power%20Query%20(M)-ETL%20en%20Power%20BI-2b2b2b?labelColor=111&style=for-the-badge" />
  <img alt="DAX" src="https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-2b2b2b?labelColor=111&style=for-the-badge" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-Transformaciones%20y%20Consultas-2b2b2b?labelColor=111&style=for-the-badge" />
</p>




Análisis del Comportamiento
 de Clientes en E-Commerce
  
                                           Carlos Gómez - Data Analytics
<img width="1000" height="589" alt="image" src="https://github.com/user-attachments/assets/a22e2b47-90ba-427a-b49e-0b54bc234540" />

- Análisis Empresarial de Olist:  Este proyecto analiza los clientes, productos y pedidos del gigante brasileño del comercio electrónico Olist.
- Resumen:
 Olist Store es la tienda departamental más grande de los marketplaces brasileños. Olist conecta a pequeñas empresas de todo Brasil con los canales de
 venta de forma sencilla y con un solo contrato. El conjunto de datos públicos de comercio electrónico brasileño de pedidos (de 2016 a 2018) realizados
 en Olist Store se proporciona a su empresa para su análisis. 

Se propuso analizar críticamente los conjuntos de datos proporcionados utilizando herramientas de inteligencia empresarial y que proporcione
 hallazgos y recomendaciones de marketing en formato de informe. El conjunto de datos contiene información de 100 000 pedidos realizados en
 múltiples marketplaces de Brasil. Sus funciones permiten visualizar un pedido desde múltiples dimensiones: desde el estado del pedido, el precio, el
 pago y el rendimiento del envío hasta la ubicación del cliente, los atributos del producto y, finalmente, las reseñas de los clientes. También se integra un
 conjunto de datos de geolocalización que relaciona los códigos postales brasileños con las coordenadas de latitud y longitud. 

Tras la compra de un producto en Olist Store, el vendedor recibe una notificación para procesar el pedido. Una vez recibido el producto o cuando se
 acerca la fecha de entrega, el cliente recibe una encuesta de satisfacción por correo electrónico donde puede dejar una reseña de su experiencia de
 compra y escribir sus comentarios. 
 
 - Se Utilizo Power BI, para responder a las siguientes preguntas: 
1. ¿Cuántos clientes, pedidos y pedidos por cliente tiene la empresa? 
2. ¿Cuántos clientes hay por estado? 
3. ¿Cuántos pedidos se realizan por mes? 
4. ¿Cuáles son las 5 categorías principales de productos? 
5. Visualice la demografía de los clientes de la empresa, la tendencia de ventas, los pedidos por categoría, los cambios en los pedidos por año, etc., y
 utilice Power BI para tomar mejores decisiones. 
6. Mapee y compare los datos de los informes con los datos de la consulta y el Dataset (DataNormalizada), para validarlos. 
7. Analice críticamente los datos relevantes mediante métodos estadísticos. 
8. Ofrecí recomendaciones y mejoras para futuro

- Conclusiones Finales — Análisis Empresarial de Olist (2016–2018).

-- Radiografía del negocio (KPIs clave):

  -Pedidos: 99.441.

  -Clientes únicos: 96.096.

  -Pedidos por cliente: 1,03 (alto peso de primera compra).

  -Ventas (suma de price): 11.871.659.

  -Flete: 1.978.082.

  -On-Time delivery: 91,9% (sobre pedidos con fechas de entrega y estimada).

  -Tiempo a entrega: promedio 12,1 días | mediana 10 días (p90: 23 días).

  -Reviews: promedio 4,09/5 | mediana 5 (sesgo positivo).

  -Cobertura temporal (fechas de compra válidas): sep-2016 a oct-2018.

  -Aclaración: ~37% de pedidos carecen de order_purchase_timestamp en la fuente: los análisis temporales usan la base con fecha válida.

- Conclusiones Finales — Anexos visuales, Olist (2016–2018):
<img width="990" height="518" alt="image" src="https://github.com/user-attachments/assets/66e544fd-682e-4acb-aea3-b95e3965996a" />

- Historía (qué nos cuentan los datos):
1) Tracción y estacionalidad:
   - Con la base fechada, los pedidos crecen +19,7% de 2017 a 2018; las ventas +17,0%.
   - Hay picos definidos y una expansión sostenida en 2018 (concentración en Q2–Q3).

2) Mix de categorías:
   - Top 5 por ventas: watches_gifts, health_beauty, bed_bath_table, sports_leisure,computers_accessories.
   - El portafolio combina impulso (regalos,belleza) con ticket medio estable (cama/baño/mesa).

3) Dónde están nuestros clientes:
   - Mayor concentración en SP, RJ, MG (densidad demográfica y madurez e-commerce).
   - Oportunidad de crecimiento en estados del Norte/Noreste con buen On-Time.
 
4) Experiencia del cliente:
   - 91,9% de entregas a tiempo y mediana de 10 días son competitivos para Brasil.
   - La satisfacción está sesgada a 4–5 estrellas; el 1–2 se asocia a demoras y logística.

5) Logística que acompaña el crecimiento:
   - Estados como RO, AM, AP muestran On-Time ≥95% en la base elegible; SP/MG combinan, volumen y cumplimiento alto, aunque con dispersión en picos.

- Respuestas a las preguntas del informe:
 1. ¿Cuántos clientes, pedidos y pedidos por cliente?
    - 96.096 clientes únicos | 99.441 pedidos | 1,03 pedidos/cliente.
     
 2. ¿Clientes por estado?
    - Top: SP, RJ, MG, RS, PR.
 
 3. ¿Pedidos por mes?
    - Tendencia ascendente 2017→2018; picos en 2018 (ver gráfico).
 
 4. ¿Top 5 categorías?
    - watches_gifts, health_beauty, bed_bath_table, sports_leisure, computers_accessories.
 
 5. Visualizaciones clave para decidir:
    - Tendencia de ventas y pedidos (crecimiento), mix por categoría, mapa por estado, On-Time% y días a entrega, distribución de reviews.
 
 6. Mapeo/validación:
    - Reconciliación por distinct counts y sumatorias entre Power Query y medidas DAX; consistencia de llaves (order_id, product_id, customer_id, seller_id).
 
 7. Análisis estadístico:
    - Reviews: media 4,09 / mediana 5 (asimetría positiva).
    - Logística: prom 12,1 días / mediana 10; p90=23 revela “cola” de demoras a atender.
 
 8. Recomendaciones y mejoras:
    - Fidelización: activar cohortes y RFM (alto share de primera compra).
    - Operaciones: reducir la cola de p90 con SLA por categoría/UF y alertas de excepción.
    - Marketing: profundizar health_beauty y watches_gifts (campañas de temporada), y cross-sell desde categorías de alto tráfico a mayor margen.
    - Geografía: planes de expansión en Norte/Noreste con buen On-Time y baja penetración.
    - Datos: completar/depurar order_purchase_timestamp para cerrar brechas temporales y mejorar el forecasting

- Qué podria hacer el negocio, el día de Mañana (Thinking about the future):
   - Lanzar un programa de 2ª compra en 30 días (cupón + bundle categoría afín).
   - SLA por categoría con alarmas en tiempo real (Power BI Service + suscripciones).
   - Top-N campañas por estado (SP/RJ/MG) y prueba A/B en estados emergentes.
   - Tablero operativo con On-Time diario y órdenes en riesgo de atraso.

- Limitaciones y próximos pasos:
   - Fechas faltantes en order_purchase_timestamp (≈37%): no afectan totales de clientes/pedidos/ventas, pero restringen el análisis temporal.
   - Próximo entregable: cohortes, RFM, y forecast por categoría/UF con fechas depuradas - alertas de excepción (On-Time < umbral) en el Service.

- Cierre y proyecciones futuras:
   - Olist creció con mix ganador de categorías y una logística confiable. 
   - El foco ahora son las recompras y optimización de la cola logística (p90).
   - Expansión geográfica con campañas dirigidas a las sectores con menos demanda. 
   - Con el tablero en Power BI, el equipo ahora cuenta con una brújula operativa y estratégica lista para ejecutar sus próximos desafios.






 
