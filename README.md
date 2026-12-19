# Análisis RFM de clientes para una joyería online

Identificar segmentos de clientes según su comportamiento de compra para diseñar estrategias de conversión a clientes recurrentes, retención y fidelización. 

## Estado del proyecto

🪧 **En desarrollo.** 
- **Completado:** planteamiento del problema y selección de los datos. 
- **Siguiente paso:** exploración y limpieza.

## Contexto y problema
*Este es un caso de práctica: los datos son públicos y el problema está planteado a partir de cómo suele funcionar el sector de venta de joyería*

En una joyería online, los clientes suelen comprar de forma ocasional, cuando surge una necesidad o deseo, por lo que la tienda tiene pocas oportunidades de venderle de nuevo a una misma persona. Además, como no pueden ver ni probarse la pieza antes de comprarla, la primera compra requiere confianza. Cuando un cliente no regresa, la tienda pierde posibles ingresos futuros y a alguien que ya confiaba en ella, y vuelve al punto de partida: ganarse la confianza de un cliente nuevo. 

Sin una segmentación, es difícil distinguir a los clientes que generan más valor de los que tienen potencial de volver a comprar, y decidir qué estrategia conviene para cada grupo.

## Preguntas de negocio
**Principal:** ¿Qué grupos de clientes generan más valor y cuáles tienen potencial de volver a comprar?

**Secundarias:**
- ¿En qué se diferencian, por precio y tipo de producto, las primeras compras de quienes volvieron y de quienes compraron una sola vez?
- ¿Qué porcentaje de los ingresos aporta cada segmento?


## Objetivos
1. Limpiar y preparar los datos de compras para que el análisis sea confiable.
2. Calcular la recencia, la frecuencia y el monto de compra de cada cliente.
3. Agrupar a los clientes en segmentos según esos tres indicadores.
4. Presentar los hallazgos en un dashboard, con recomendaciones de marketing para cada segmento.

## Datos
- **Fuente:** [eCommerce purchase history from jewelry store](https://www.kaggle.com/datasets/mkechinov/ecommerce-purchase-history-from-jewelry-store), publicado en Kaggle con datos de [REES46 Marketing Platform](https://rees46.com/)
- **Periodo:** 1 de diciembre de 2018 a 1 de diciembre de 2021.
- **Tamaño:** 95,911 filas y 13 columnas. El archivo original no incluye encabezados.
- **Nivel de detalle:** cada fila es un producto comprado. Un pedido con varios productos ocupa varias filas.

*El dataset se puede descargar desde la fuente.*

## Metodología prevista
| Etapa | Herramienta |
|---|---|
| Exploración y limpieza | Python (pandas) |
| Cálculo de RFM y segmentación | MySQL |
| Modelo de datos y dashboard | Power BI |

## Fuera de alcance 
- Embudo de compra y abandono del carrito.
- Predicción de compras futuras.

## Limitaciones
- Los datos muestran qué compraron los clientes, pero no por qué lo hicieron.
- No hay información de costos ni de campañas, por lo que no se puede medir la rentabilidad.
- No hay datos demográficos de los clientes.
- La fuente no indica el país de la tienda, lo que limita la interpretación de las temporadas.

## Próximos pasos 
- [ ] Explorar los datos y documentar problemas de calidad
- [ ] Limpiar los datos
- [ ] Calcular RFM y definir segmentos
- [ ] Construir el dashboard
- [ ] Redactar hallazgos y recomendaciones

## Autora

**Sofía Reyes** . [LinkedIn](https://www.linkedin.com/in/karla-sofia-caceres-reyes)
