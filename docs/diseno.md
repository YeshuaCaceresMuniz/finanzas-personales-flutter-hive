# Diseño inicial: bocetos e historias de usuario

## Boceto de las cinco pantallas

Todas las secciones comparten la barra superior "Mis finanzas" (con el botón para añadir categoría), el selector de mes (`<  2026-12  >`), el botón flotante **+** y la barra de navegación inferior.

```
1. INICIO                         2. HISTORIAL
+-----------------------------+   +-----------------------------+
| Mis finanzas         [+cat] |   | Mis finanzas         [+cat] |
|      <   2026-12   >        |   |      <   2026-12   >        |
| Totales del mes             |   | [Buscar descripción...  ]   |
| [Ingresos       $1500.00]   |   | [Tipo: todos           v]   |
| [Gastos          $575.00]   |   | [Categoría: Todas      v]   |
| [Balance del mes $925.00]   |   | 3 movimiento(s)             |
| Últimos movimientos         |   | [Vivienda · $450.00     x]  |
| [Vivienda · $450.00     x]  |   | [Transporte · $40.00    x]  |
| [Transporte · $40.00    x]  |   | [Alimentación · $85.00  x]  |
|                        (+)  |   |                        (+)  |
| Inicio Historial Pres. Rep. |   | Inicio Historial Pres. Rep. |
+-----------------------------+   +-----------------------------+

3. PRESUPUESTO                    4. REPORTES
+-----------------------------+   +-----------------------------+
| Mis finanzas         [+cat] |   | Mis finanzas         [+cat] |
|      <   2026-12   >        |   |      <   2026-12   >        |
| Presupuesto del mes         |   | Distribución de gastos      |
| [Límite          $600.00]   |   | Vivienda: $450.00 (78.3%)   |
| [Gastado         $575.00]   |   | [##################.....]   |
| [Disponible       $25.00]   |   | Alimentación: $85 (14.8%)   |
| [######################.]   |   | [####...................]   |
| Usado: 95.8%                |   | Transporte: $40 (7.0%)      |
| ( Cambiar presupuesto )     |   | [##.....................]   |
|   Quitar presupuesto        |   | Gastos mes anterior $30.00  |
|                        (+)  |   | Diferencia        $545.00   |
| Inicio Historial Pres. Rep. |   | Inicio Historial Pres. Rep. |
+-----------------------------+   +-----------------------------+

5. NUEVO / EDITAR MOVIMIENTO
+-----------------------------+
| <-  Nuevo movimiento        |
| Tipo         [Gasto     v]  |
| Cantidad en USD [_______]   |
|  Ejemplo: 125.50            |
| Categoría [Alimentación v]  |
| Fecha  06/12/2026   [cal]   |
| Descripción (opcional) [_]  |
|                             |
|        ( Guardar )          |
+-----------------------------+
```

## Historias de usuario

1. Como usuario, quiero registrar un ingreso o un gasto con su cantidad, categoría y fecha para llevar el control de mi dinero.
2. Como usuario, quiero editar un gasto para corregir su cantidad sin crear otro registro.
3. Como usuario, quiero buscar y filtrar mis movimientos por texto, tipo y categoría para encontrar rápidamente una operación.
4. Como usuario, quiero definir un presupuesto mensual y ver cuánto me queda disponible para no gastar de más.
5. Como usuario, quiero ver mis gastos agrupados por categoría y compararlos con el mes anterior para entender en qué gasto más.