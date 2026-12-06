# Reflexión individual

## Estado de interfaz y datos persistentes

En mi aplicación hay dos tipos de información. El estado de interfaz es lo que solo importa mientras uso la pantalla: el mes seleccionado, el texto del buscador, los filtros de tipo y categoría, la pestaña abierta y lo que escribo en el formulario antes de guardar. Vive en variables de los `StatefulWidget` y se pierde al cerrar la app. Los datos persistentes son los movimientos, las categorías y los presupuestos. Se guardan en dos cajas de Hive, `movements_v1` y `settings_v1`, y sobreviven al reinicio. Lo comprobé en la prueba M10: cerré el proceso desde apps recientes, volví a abrir la app y encontré los mismos movimientos, la categoría Mascotas y el presupuesto de $600. En cambio, el mes seleccionado y los filtros empiezan otra vez en sus valores iniciales. Para que la interfaz no dependa directamente de Hive, todo el acceso pasa por el repositorio `FinanceStore`.

## Prevención de errores en importes y duplicados

Para los importes, no uso números decimales: convierto el texto a centavos enteros con `parseCents`. Así 12.35 se guarda como 1235 y no aparecen errores de redondeo al sumar. La validación acepta coma o punto y rechaza el campo vacío, el cero, los negativos, el texto y más de dos decimales. Lo comprobé en la prueba M03 con `0`, `-5`, `abc` y `2.345`, que mostraron el error, mientras que `12,50` y `12.50` se guardaron como $12.50. Para no duplicar al editar, el movimiento conserva su clave de Hive: los nuevos se guardan con `add`, que genera una clave, y los editados con `put` sobre la misma clave. Cuando cambié Alimentación de $85 a $90 siguió habiendo un solo registro y los gastos pasaron de $575 a $580.

## Un error que encontré

Al reemplazar `main.dart`, pegué el código dos veces sin darme cuenta. El archivo quedó con 83 líneas en vez de 42, y `flutter analyze` mostró 6 errores por declaraciones duplicadas, como `main` repetida. Lo reproduje ejecutando `flutter analyze`, que siempre señalaba las mismas líneas. Lo corregí seleccionando todo el archivo (Ctrl+A), borrándolo y pegando el código una sola vez. Comprobé la corrección con `flutter analyze` (No issues found!), con `flutter test` (todas las pruebas pasaron) y ejecutando la app en el emulador. Aprendí a revisar el número de líneas y a analizar antes de hacer commit.

## Respaldo y sincronización

Hoy los datos solo existen en el teléfono. Si se desinstala la app o se pierde el dispositivo, se pierde todo. Para un respaldo simple, agregaría una opción para exportar las dos cajas a un archivo JSON y otra para importarlo. Para sincronizar entre dispositivos usaría un servicio en la nube con cuenta de usuario, y mantendría Hive como copia local para seguir funcionando sin internet. Cada movimiento necesitaría un identificador único global (por ejemplo, un UUID) en lugar de la clave entera de Hive, además de una fecha de última modificación para resolver conflictos cuando el mismo dato cambie en dos teléfonos.
