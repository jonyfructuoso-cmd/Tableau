# Tableau
Dashboard interactivo en Tableau que analiza ventas y satisfacción del cliente en 4 sucursales de Starbucks Córdoba (2025). Incluye KPIs, parámetros dinámicos, conjuntos y navegación entre dashboards.

# ☕ Starbucks Córdoba: Ventas y Satisfacción del Cliente | Tableau

Proyecto final del curso de **Data Visualization con Tableau** en **Coderhouse** (Comisión 93905).

Reporte interactivo para la gerencia general de Starbucks Córdoba que analiza si el **rendimiento comercial** (ventas, ticket promedio, mix de canales) está alineado con la **satisfacción del cliente**, y busca patrones que ayuden a decidir dónde poner el foco comercial y cómo mejorar la experiencia de servicio.

🔗 **[Ver el dashboard en Tableau Public](#)** (https://public.tableau.com:9443/views/Ventas_starbucks_2025/Dashboard1?:language=es-ES&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## 📌 Objetivo

Responder a preguntas de negocio como estas:

- ¿Qué sucursales venden más y cuáles combinan ventas altas con buena satisfacción?
- ¿Qué productos y categorías generan más ingresos?
- ¿Cómo se distribuyen las ventas por canal (en tienda, take away, delivery) y por método de pago?
- ¿El tiempo de preparación afecta a la satisfacción del cliente?
- ¿Las promociones, el turno, el empleado o la membresía cambian la experiencia del cliente?

## 🗂️ Dataset

- **Fuente:** `Ventas_starbucks_2025.xlsx` (Kaggle). Son datos simulados.
- **Volumen:** 5.000 registros de ventas y 21 variables.
- **Período:** del 01/01/2025 al 18/04/2025 (abril está incompleto).
- **Alcance:** 4 sucursales de Córdoba, Argentina.
- **Variables principales:** fecha y hora, sucursal, producto y categoría, tamaño, cantidad, precio, total de venta, método de compra y de pago, cliente miembro y descuento, promoción aplicada, empleado, turno, demora de preparación (min), satisfacción del cliente (escala 1 a 5) y stock antes y después de la venta.

**Modelo de datos:** una sola tabla, sin relaciones entre tablas, porque el proyecto no combina varias fuentes.

## 🛠️ Desarrollo técnico

**Campos calculados**
- `Ticket Promedio`: ventas totales divididas por la cantidad de ventas
- `Cantidad Ventas` / `Satisfacción Promedio` / `Prom. Demora`
- `Rotación de Stock`: diferencia entre el stock antes y después de la venta
- `Categoría de Demora`: agrupa los tiempos de preparación en rangos
- `Satisfacción Alta`: campo booleano
- `Mes/Semana de Venta` y `Semana/Fin de Semana`
- `Selector de Métrica`: métrica dinámica asociada a un parámetro

**Parámetros**
- **Selector de Métrica:** cambia entre Ventas ($), Cantidad y Ticket Promedio en el gráfico de tendencia y en el ranking de productos.
- **Top N Productos:** ranking dinámico de 3 a 15 productos.

**Conjuntos**
- **Sucursales Alto Rendimiento:** sucursales cuyas ventas y satisfacción superan al mismo tiempo el promedio general.

**Interactividad**
- Filtros globales por sucursal, rango de fechas, turno y categoría de producto
- Navegación entre dashboards desde una portada con botones
- Tooltips personalizados

## 📊 Estructura del reporte

| Dashboard | Contenido |
|---|---|
| **1. Portada** | Menú de navegación hacia las secciones del reporte |
| **2. KPIs y Ventas** | KPIs de ventas totales, ticket promedio, cantidad de ventas y satisfacción promedio; tendencia mensual de semana contra fin de semana; mix de método de compra y pago; Top N productos; ventas por sucursal resaltando las de alto rendimiento |
| **3. Satisfacción del cliente** | Heatmap de sucursal por categoría; dispersión de demora contra satisfacción con línea de tendencia; promociones (ventas y satisfacción); satisfacción por empleado y turno; miembros contra no miembros |
| **4. Documentación** | Objetivo, fuente, usuarios, modelo, campos calculados, parámetros, conclusiones y glosario |


## 💡 Principales hallazgos

| KPI | Valor |
|---|---|
| Ventas totales | $1.949.040.262 |
| Cantidad de ventas | 5.000 |
| Ticket promedio | $389.808 |
| Satisfacción promedio | 3,03 / 5 |

- **Las 4 sucursales tienen un desempeño homogéneo:** venden entre $476M y $501M y su satisfacción va de 3,01 a 3,04. Ninguna queda claramente rezagada.
- **La categoría de producto es lo que más mueve la satisfacción.** Va de 2,83 en Bebida Espresso Helada a 3,15 en Café en Granos, una diferencia mayor que la de cualquier variable operativa.
- **La demora no explica la satisfacción.** No hay correlación entre el tiempo de preparación y la satisfacción del cliente.
- **La operación está estandarizada.** Turno, empleado, promoción y membresía no muestran diferencias relevantes en satisfacción (todos entre 3,00 y 3,06).
- **La caída de abril se debe al corte de datos** del 18/04 y no a una baja real de demanda.

## 🧰 Herramientas

- Tableau Public
- Microsoft Excel (fuente de datos)

*Proyecto con fines educativos. Los datos son simulados y no representan información real de Starbucks.*
