# Registro de pruebas manuales

- **Fecha de ejecución:** 2026-12-06
- **Dispositivo:** emulador Android Pixel 10 Pro XL, Android 17 (API 37), x86_64 (`emulator-5554`)
- **Sistema del equipo:** Windows 11 con Android Studio
- **Flutter / Dart:** Flutter 3.47.9 (stable), Dart 3.13.7
- **Comandos ejecutados antes de las pruebas:** `dart format lib test`, `flutter analyze` (No issues found!) y `flutter test` (+6: All tests passed!). Evidencia: [verificacion.png](capturas/verificacion.png)

Todas las capturas están en `docs/capturas/`.

| Caso | Acción | Resultado esperado | Resultado real | Estado | Evidencia |
|---|---|---|---|---|---|
| M01 | Abrir instalación vacía | Ceros y mensajes claros; sin errores | Inicio mostró Ingresos, Gastos y Balance en $0.00 y el mensaje "Todavía no hay movimientos en este mes." Sin errores. | Aprobado | [inicio-vacio.png](capturas/inicio-vacio.png) |
| M02 | Registrar ingreso y gasto | Historial y resumen se actualizan | Registré Salario $1500.00 (ingreso) y Alimentación $85.00 (gasto). Inicio e Historial se actualizaron al guardar: Balance $1415.00. | Aprobado | [formulario.png](capturas/formulario.png), [inicio.png](capturas/inicio.png) |
| M03 | Introducir vacío, 0, -5, abc y 2.345 | Rechaza cantidades inválidas | Las cinco entradas mostraron "Escribe una cantidad positiva con hasta 2 decimales." y no se guardaron. `12,50` y `12.50` sí se aceptaron como $12.50. | Aprobado | [validacion.png](capturas/validacion.png), [coma-y-punto.png](capturas/coma-y-punto.png) |
| M04 | Editar un gasto | Cambian importe y totales; no se duplica | Edité Alimentación de $85.00 a $90.00: siguió habiendo un solo registro y los totales cambiaron. Con los datos de prueba: Gastos $580.00 y Balance $920.00. | Aprobado | [inicio.png](capturas/inicio.png), [editar-90.png](capturas/editar-90.png) |
| M05 | Cancelar y confirmar eliminación | Conserva al cancelar; borra al confirmar | Al cancelar, el movimiento de prueba de $5.00 se conservó (4 movimientos). Al confirmar se eliminó (3 movimientos). Al eliminar Alimentación $90 los gastos quedaron en $490.00 y el balance en $1010.00. | Aprobado | [eliminar-confirmar.png](capturas/eliminar-confirmar.png), [eliminar-editado.png](capturas/eliminar-editado.png) |
| M06 | Filtrar por tipo, categoría y texto | Muestra solamente coincidencias del mes | Buscar "perro" mostró solo "Comida del perro". El filtro por categoría Mascotas mostró 1 movimiento. Con "xyz" apareció "No hay movimientos que coincidan con los filtros." | Aprobado | [historial-busqueda.png](capturas/historial-busqueda.png), [historial-filtros.png](capturas/historial-filtros.png), [historial-vacio.png](capturas/historial-vacio.png) |
| M07 | Añadir categoría y repetir su nombre | Guarda la primera; rechaza el duplicado | "Mascotas" se guardó ("Categoría añadida."). "mascotas" en minúsculas se rechazó con "La categoría ya existe." | Aprobado | [categoria-mascotas.png](capturas/categoria-mascotas.png) |
| M08 | Definir y superar presupuesto | Calcula disponible/exceso y avisa | Con un presupuesto de $600.00 y gastos de $575.00: Disponible $25.00, Usado 95.8%. Con un gasto temporal de $100: Exceso $75.00, Usado 112.5%, aviso "Has superado el presupuesto." La barra no se desbordó y el registro no se bloqueó. | Aprobado | [presupuesto.png](capturas/presupuesto.png), [presupuesto-excedido.png](capturas/presupuesto-excedido.png) |
| M09 | Cambiar de mes y de año | No mezcla movimientos ni presupuestos | 2026-11 mostró solo Transporte $30.00. En 2027-01 (cambio de año) aparecieron gastos en $0.00, sin presupuesto ("Aún no has definido un presupuesto para este mes.") y reportes en estado vacío. | Aprobado | [mes-anterior.png](capturas/mes-anterior.png), [presupuesto-mes-siguiente.png](capturas/presupuesto-mes-siguiente.png), [reportes-vacio.png](capturas/reportes-vacio.png) |
| M10 | Cerrar proceso y volver a abrir | Conserva movimientos, categoría y presupuesto | Cerré la app desde "Apps recientes" y la volví a abrir desde el cajón de apps. Se conservaron los movimientos (Balance $1385.00), la categoría Mascotas y el presupuesto de $600.00. | Aprobado | [persistencia.png](capturas/persistencia.png), [persistencia-categoria.png](capturas/persistencia-categoria.png), [persistencia-presupuesto.png](capturas/persistencia-presupuesto.png) |
| M11 | Activar modo avión y usar la aplicación | Permite consultar, crear, editar y eliminar | Con modo avión activado, creé, consulté, edité y eliminé un gasto (Salud $20.00) sin errores. | Aprobado | [modo-avion-fecha.png](capturas/modo-avion-fecha.png), [editar-fecha.png](capturas/editar-fecha.png) |
| M12 | Ver reportes sin gastos | Estado vacío; no divide entre cero | Reportes en 2027-01 mostró "Registra un gasto para ver la gráfica." y Gastos $0.00, sin errores. | Aprobado | [reportes-vacio.png](capturas/reportes-vacio.png) |
| M13 | Abrir teclado en teléfono pequeño | Permite desplazarse hasta Guardar | Con el emulador en horizontal (alto muy reducido) y el teclado numérico abierto, el formulario se desplazó hasta mostrar el botón Guardar. | Aprobado | [teclado.png](capturas/teclado.png) |
| M14 | Crear y editar con otra fecha | El registro aparece en el mes correspondiente | Creé Salud $20.00 con fecha 15/01/2027: apareció solo en 2027-01. Cambié la fecha a 10/12/2026: pasó a 2026-12 (Gastos $595.00). | Aprobado | [modo-avion-fecha.png](capturas/modo-avion-fecha.png), [editar-fecha.png](capturas/editar-fecha.png) |

## Datos de prueba reproducibles

Registré los datos de la tabla del proyecto en 2026-12 (y Transporte $30.00 en 2026-11). Los resultados coinciden con los esperados:

| Comprobación | Esperado | Obtenido |
|---|---|---|
| Ingresos | $1500.00 | $1500.00 |
| Gastos del mes | $575.00 | $575.00 |
| Balance del mes | $925.00 | $925.00 |
| Presupuesto $600.00 | $25.00 disponibles, 95.8% | $25.00 disponibles, 95.8% |
| Porcentajes por categoría | Alimentación 14.8%, Transporte 7.0%, Vivienda 78.3% | Alimentación 14.8%, Transporte 7.0%, Vivienda 78.3% |
| Mes anterior y diferencia | $30.00; $545.00 | $30.00; $545.00 |
| Alimentación $85 → $90 | Gastos $580.00, balance $920.00 | Gastos $580.00, balance $920.00 |
| Eliminar el movimiento editado | Gastos $490.00, balance $1010.00 | Gastos $490.00, balance $1010.00 |

Evidencia: [datos-prueba.png](capturas/datos-prueba.png), [presupuesto.png](capturas/presupuesto.png), [reportes.png](capturas/reportes.png), [mes-anterior.png](capturas/mes-anterior.png), [editar-90.png](capturas/editar-90.png) y [eliminar-editado.png](capturas/eliminar-editado.png).

