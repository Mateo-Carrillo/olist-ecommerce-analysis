# Olist Ecommerce — Análisis de ventas, logística y experiencia del cliente

## Descripción del proyecto

Este proyecto analiza el dataset público de Olist, un marketplace brasileño, con el objetivo de transformar datos transaccionales en indicadores útiles para la toma de decisiones.

El trabajo se dividió en dos etapas:

1. **Python:** exploración, validación, limpieza, unión de tablas y creación de bases analíticas.
2. **Power BI:** modelado, medidas DAX y construcción de un dashboard de tres páginas.

El foco no estuvo solamente en calcular KPI, sino también en comprobar que los datos utilizados fueran coherentes con la métrica. Cuando apareció un dato problemático, se evitó eliminar el pedido completo: siempre que fue posible, se excluyó únicamente de la medición afectada.

## Objetivos

- Medir el volumen de pedidos, ventas y clientes.
- Analizar la evolución mensual del valor entregado.
- Identificar las categorías con mayor valor comercial.
- Evaluar tiempos de entrega y nivel de cumplimiento.
- Comparar la experiencia del cliente entre entregas a tiempo y demoradas.
- Detectar problemas de calidad que pudieran alterar los KPI.

## Herramientas utilizadas

- Python
- pandas
- NumPy
- Jupyter Notebook
- Power BI
- Power Query
- DAX
- Git y GitHub

## Archivos del repositorio

```text
olist-ecommerce-analysis/
├── notebooks/
│   └── Proyecto_2_Python_Final.ipynb
├── powerbi/
│   └── Proyecto_2_Ecommerce_Olist.pbix
├── Data Raw/          # datos originales, no versionados
├── Data Processed/    # CSV generados por el notebook, no versionados
├── requirements.txt
├── .gitignore
└── README.md
```

- [Notebook de análisis en Python](notebooks/Proyecto_2_Python_Final.ipynb)
- [Dashboard de Power BI](powerbi/Proyecto_2_Ecommerce_Olist.pbix)

## Cómo reproducir el análisis

1. Clonar este repositorio.
2. Crear un entorno virtual e instalar las dependencias con `pip install -r requirements.txt`.
3. Descargar el [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
4. Crear la carpeta `Data Raw` en la raíz del proyecto y colocar allí los CSV originales.
5. Abrir `notebooks/Proyecto_2_Python_Final.ipynb` y ejecutar sus celdas en orden.

El notebook crea automáticamente `Data Processed` y exporta las seis bases utilizadas por Power BI. Los datos originales y procesados no se versionan para mantener el repositorio liviano y evitar duplicar el dataset público.

## Tablas utilizadas

Se trabajó con las tablas de clientes, productos, pedidos, ítems, pagos, reseñas, vendedores y traducción de categorías.

La tabla de geolocalización no se incorporó porque no era necesaria para responder las preguntas definidas. Agregarla habría aumentado la complejidad y el riesgo de duplicar registros sin aportar información a los KPI seleccionados.

## Granularidad y modelo de datos

Uno de los principales aprendizajes fue identificar qué representa cada fila antes de unir tablas:

| Tabla analítica | Granularidad |
|---|---|
| `Pedidos` | Una fila por `order_id` |
| `Items` | Una fila por ítem de cada pedido |

Las tablas con varias filas por pedido, como pagos, reseñas e ítems, fueron agregadas antes de incorporarlas a la base de pedidos. De esta forma se evitó multiplicar filas y, como consecuencia, inflar ventas, cantidades o promedios.

En Power BI se utilizó una relación activa de uno a muchos:

`Pedidos[order_id]` **1 → \*** `Items[order_id]`

Las medidas de pedidos se calcularon desde `Pedidos`; las medidas que necesitan producto o categoría se calcularon desde `Items`.

## Validaciones y decisiones de calidad

No todos los valores faltantes representan un error. Por ejemplo, es esperable que un pedido cancelado no tenga fecha de entrega. Por eso, los nulos se analizaron junto con el estado del pedido y no de forma aislada.

| Situación detectada | Tratamiento aplicado | Motivo |
|---|---|---|
| Productos sin categoría | Se conservaron como `sem_categoria` | Evitar perder ventas reales |
| Medidas físicas iguales a cero | Se reemplazaron por nulos en una copia limpia | Cero no representa una medida física válida |
| Fechas sin formato válido | Se convirtieron con `errors="coerce"` | Detectarlas sin detener el proceso |
| Despacho anterior a la aprobación | Se marcó con una bandera y se anuló solo el tiempo de preparación | No eliminar el pedido de otros análisis válidos |
| Entrega anterior al despacho | Se anuló solo el tiempo de transporte | La secuencia temporal es imposible |
| Entrega anterior a la compra | Se anuló el tiempo total de entrega | Evitar duraciones negativas |
| Pedidos cancelados o no disponibles sin entrega | No se trataron automáticamente como error | La ausencia puede ser coherente con su estado |
| Meses incompletos del comienzo y final del dataset | Se excluyeron de la tendencia principal | Evitar interpretar una cobertura parcial como caída del negocio |

Entre los controles encontrados se observaron:

- 610 productos sin categoría, asociados a 1.603 ítems y aproximadamente al 1,32 % del valor de los ítems.
- 2 productos con medidas físicas faltantes y 4 con peso igual a cero. Su impacto comercial fue muy bajo.
- 8 pedidos marcados como entregados sin fecha de entrega.
- 14 entregados sin fecha de aprobación y 2 sin fecha de despacho.
- 23 entregas registradas antes del despacho.
- 1.359 despachos anteriores a la aprobación. Se mantuvieron para los análisis que no dependen del tiempo de preparación.

Estos casos se presentaron como problemas de calidad o de registro; no se asumió que todos fueran fallos reales del proceso logístico.

## Datos utilizados y evitados en los KPI

| KPI | Datos utilizados | Datos excluidos o no incluidos |
|---|---|---|
| Pedidos totales | `order_id` únicos | Filas duplicadas por uniones incorrectas |
| Pedidos entregados | Pedidos con estado `delivered` | Otros estados |
| Tasa de cancelación | Pedidos `canceled` sobre pedidos totales | No aplica fechas de entrega |
| Valor entregado | Precio de los ítems de pedidos entregados | Flete y pedidos no entregados |
| Ticket promedio entregado | Valor de ítems entregados dividido por pedidos entregados | Flete y pedidos no entregados |
| Tiempo de entrega | Pedidos entregados con compra y entrega válidas | Fechas faltantes y secuencias imposibles |
| Entregas a tiempo | Entregados con fecha real y fecha estimada válidas | Pedidos sin alguna de esas fechas |
| Atraso promedio | Solo pedidos entregados después de la fecha estimada | Entregas a tiempo y registros inválidos |
| Review promedio | Pedidos con reseña disponible | Pedidos sin review |
| Categorías | Ítems vendidos y categoría del producto | Los faltantes no se borraron: se agruparon como `sem_categoria` |
| Evolución mensual | Meses completos entre 2017-01 y 2018-08 | Períodos parciales que producían caídas artificiales |

## Errores encontrados durante el desarrollo

El proyecto también permitió resolver errores técnicos y conceptuales que forman parte del aprendizaje:

### Python

- **`ModuleNotFoundError` al importar librerías:** el paquete no estaba instalado en el entorno utilizado por el kernel. Se corrigió instalándolo en el mismo entorno y verificando el kernel activo.
- **`KeyError` al seleccionar columnas:** se utilizó un nombre que no coincidía exactamente con el DataFrame. Se aprendió a comprobar `df.columns` antes de filtrar.
- **Confusión entre `customer_id` y `customer_unique_id`:** el primero identifica al cliente dentro de un pedido; el segundo permite reconocer a la misma persona entre diferentes pedidos. La recurrencia se calculó con `customer_unique_id`.
- **Riesgo de duplicar filas al hacer merges:** se controló la granularidad y se agregaron las tablas antes de unirlas.
- **Tratamiento excesivo de errores:** se aprendió que limpiar no significa eliminar toda fila irregular. La decisión correcta depende del KPI afectado.

### Power BI

- **Importación de una carpeta en lugar de los CSV:** Power BI mostró metadatos como nombre, extensión y ruta. Se corrigió importando las bases procesadas individualmente.
- **Medidas escritas en la vista de consultas DAX:** una medida no se crea como una consulta. Se corrigió desde **Nueva medida** dentro del modelo.
- **Medidas guardadas bajo una tabla distinta:** se comprendió que la tabla de inicio de una medida organiza el modelo, pero no modifica las columnas que utiliza su fórmula.
- **Tasas en blanco:** algunas medidas dependían de banderas importadas con un tipo diferente. Se reemplazaron por filtros directos sobre `order_status` y se utilizó `DIVIDE`.
- **Importes negativos o desproporcionados:** Power BI interpretó incorrectamente el punto decimal por la configuración regional. Se corrigió el tipo numérico usando una configuración compatible con el formato original.
- **Meses de distintos años agrupados:** usar solamente el nombre del mes mezclaba, por ejemplo, todos los eneros. Se creó `AñoMes` con formato `yyyy-MM`.
- **Serie temporal ordenada por valor:** el gráfico parecía crecer o caer de forma perfecta porque estaba ordenado por la medida. Se corrigió ordenándolo cronológicamente por `AñoMes`.
- **Últimos meses con una caída artificial:** eran meses con cobertura incompleta. Se filtró el período principal hasta 2018-08.
- **Segmentadores mostrados como listas o tablas:** se utilizaron visuales de segmentación y se configuraron como desplegables.
- **Unidades automáticas poco claras (`0 mil`):** se ajustaron las unidades y etiquetas para no ocultar valores pequeños.

## KPI y resultados principales

| Indicador | Resultado |
|---|---:|
| Pedidos totales | 99.441 |
| Pedidos entregados | 96.478 |
| Tasa de entrega | 97,02 % |
| Pedidos cancelados | 625 |
| Tasa de cancelación | 0,63 % |
| Clientes únicos | 96.096 |
| Clientes recurrentes | 2.997 (3,12 %) |
| Valor de ítems entregados | R$ 13,23 millones |
| Ticket promedio entregado | R$ 137,08 |
| Precio promedio por ítem | R$ 120,02 |
| Categorías vendidas | 74 |
| Entregas a tiempo | 93,23 % |
| Pedidos con demora | 6.542 |
| Tiempo promedio de entrega | 12,52 días |
| Tiempo mediano de entrega | 10,00 días |
| Atraso promedio de pedidos demorados | 10,62 días |
| Review promedio | 4,09 |

## Principales aprendizajes de negocio

- La tasa general de entrega es alta y la cancelación es baja.
- El promedio de entrega es mayor que la mediana, lo que indica que algunos pedidos muy lentos elevan el promedio.
- Aunque la mayoría de los pedidos llega a tiempo, los pedidos demorados acumulan un atraso importante.
- Las entregas demoradas presentan una valoración claramente menor que las entregas a tiempo. Esto muestra una relación fuerte entre cumplimiento logístico y experiencia del cliente, aunque por sí sola no demuestra causalidad.
- La recurrencia de clientes es baja, por lo que existe una oportunidad de trabajar retención y recompra.
- Los productos sin categoría tienen un peso reducido, pero fueron conservados porque eliminarlos habría subestimado el valor vendido.

## Dashboard

El informe de Power BI se organizó en tres páginas:

1. **Resumen Ejecutivo:** pedidos, clientes, cancelación, ticket, entregas a tiempo, valor entregado, estado de las órdenes y evolución mensual.
2. **Ventas y Categorías:** precio e ítems promedio, categorías vendidas, ranking de categorías y tendencia mensual.
3. **Logística y Experiencia:** tiempos de entrega, pedidos demorados, estados con mayor demora y review según cumplimiento.

La calidad de datos quedó desarrollada en Python y documentada aquí. Se decidió no agregar una cuarta página al dashboard para mantener el informe enfocado en decisiones de negocio.

## Conclusión

El proyecto permitió recorrer un flujo completo de análisis: entender tablas con diferente granularidad, validar datos, tomar decisiones de limpieza, construir bases analíticas, definir KPI, modelar relaciones y presentar los resultados en Power BI.

El aprendizaje principal fue que un KPI no se vuelve confiable solamente porque su fórmula funciona. También es necesario entender qué representa cada fila, qué registros entran en el cálculo, cuáles deben quedar fuera y por qué.
