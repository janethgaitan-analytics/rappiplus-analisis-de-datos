# RappiPlus | Proyecto final de análisis de datos

Proyecto académico aprobado en el programa de Análisis de Datos de TripleTen. Analicé el desempeño comercial de RappiPlus durante el primer semestre de 2025 para evaluar la rentabilidad de las ventas, identificar puntos de abandono en el proceso de compra y medir la retención de usuarios y el efecto de un cambio en la interfaz de pago.

## Hallazgos principales

| Área | Resultado |
| --- | --- |
| Calidad de datos | Tras revisar duplicados, cantidades negativas y valores atípicos, conservé **24.986 de 25.100 registros de pedidos**. |
| Rentabilidad | Los ingresos del semestre fueron de **9.643.909,56**. La utilidad después del gasto en marketing fue de **2.881.309,70** para el período con datos de ambas fuentes, del 1 de enero al 29 de junio. |
| Embudo de compra | **258 de 7.796 usuarios (3,31 %)** completaron el recorrido hasta la compra. La mayor caída en número de usuarios se produjo entre el carrito y el inicio del pago (**2.320 usuarios**). |
| Retención | Entre **8.000 usuarios** agrupados por mes de registro, cerca del **42 %** estuvo activo en cada medición a los 7, 14 y 21 días. |
| Prueba A/B | La conversión pasó de **15,69 %** en control a **16,29 %** en tratamiento. La diferencia observada de **0,60 puntos porcentuales** no fue estadísticamente significativa (**p = 0,4161**). |

El análisis señaló dos prioridades de negocio: revisar los precios, descuentos y costos de los productos con pedidos deficitarios e investigar la caída de usuarios entre el carrito y el pago.

## Herramientas

- **Python, pandas y Jupyter** para limpiar los datos e integrar pedidos, catálogo e inversión en marketing.
- **SQL y PostgreSQL** para construir el embudo secuencial y calcular la retención por cohortes.
- **statsmodels** para evaluar el experimento con una prueba z bilateral de dos proporciones.
- **Power BI** para visualizar los indicadores comerciales y explorar el detalle de los pedidos.

## Archivos del proyecto

- [Notebook de Jupyter](RappiPlus_Proyecto_Final.ipynb) con el código, las consultas SQL, los resultados guardados y el resumen ejecutivo. Para volver a ejecutar las consultas se requiere acceso a la base de datos y configurar las variables de entorno indicadas en la celda de conexión.
- **Dashboard de Power BI (PDF)** con una vista estática del informe para consultar los indicadores y las visualizaciones.

**Autora:** Janeth Gaitán
