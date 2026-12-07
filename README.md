# Mis finanzas: finanzas personales con Flutter y Hive

- **Autor:** Yeshua D. Cáceres Muñiz
- **Curso:** COMP2850 – Mobile Computing
- **Propósito:** aplicación móvil para registrar ingresos y gastos personales, consultar el historial, controlar un presupuesto mensual y ver reportes por categoría. Funciona sin conexión: todos los datos se guardan en el dispositivo con Hive.

## 1. Funciones implementadas y reglas de negocio

**Funciones**
- **Movimientos:** registrar, consultar, editar y eliminar ingresos y gastos, con tipo, cantidad, categoría, fecha y descripción opcional.
- **Inicio:** resumen del mes seleccionado (ingresos, gastos y balance) con los últimos movimientos.
- **Navegación por mes:** cambiar de mes y de año con las flechas; nada se mezcla entre meses.
- **Historial:** búsqueda por descripción o categoría y filtros combinables por tipo y por categoría.
- **Categorías:** siete categorías iniciales y categorías personalizadas.
- **Presupuesto:** un presupuesto general por mes, que muestra el monto disponible o el exceso.
- **Reportes:** distribución de gastos por categoría con barras y comparación con el mes anterior.

**Reglas de negocio**
- Las cantidades se guardan como **centavos enteros** (12.35 → 1235) para evitar errores de redondeo con decimales.
- Una cantidad válida es positiva, con hasta 9 dígitos enteros y hasta 2 decimales. Se acepta coma o punto (`12,50` = `12.50`). Se rechazan el campo vacío, `0`, `-5`, `abc` y `2.345`.
- El importe de un gasto se guarda positivo; el tipo (`ingreso` o `gasto`) decide si suma o resta en el balance.
- Al editar se reutiliza la misma clave de Hive (`put`), así que no se crean duplicados. Solo los movimientos nuevos usan `add`.
- Eliminar un movimiento pide confirmación.
- Las categorías no se repiten aunque cambien mayúsculas y minúsculas, y deben tener entre 1 y 40 caracteres. "Todas" está reservado para los filtros.
- El presupuesto es propio de cada mes y no se copia al mes siguiente. Si se supera, se muestra el exceso y el aviso "Has superado el presupuesto.", sin bloquear el registro. La barra se limita al 100%, pero el texto muestra el porcentaje real (por ejemplo, 112.5%).
- **Fórmulas:**
    - balance = ingresos − gastos
    - disponible = límite − gastos
    - porcentaje por categoría = gastos de la categoría / gastos totales × 100
    - diferencia mensual = gastos del mes − gastos del mes anterior
- Si un mes no tiene gastos, los reportes muestran un estado vacío y no dividen entre cero.

## 2. Versiones y plataforma probada

| Elemento | Versión |
|---|---|
| Flutter | 3.47.9 (stable) |
| Dart | 3.13.7 |
| hive / hive_flutter | 2.2.3 / 1.1.0 |
| Plataforma probada | Android 17 (API 37), emulador Pixel 10 Pro XL (x86_64) |
| Equipo de desarrollo | Windows 11 con Android Studio |

Se necesita Flutter 3.35 o posterior, porque el formulario usa `DropdownButtonFormField.initialValue`.

## 3. Instalación desde un clon limpio

```
git clone https://github.com/YeshuaCaceresMuniz/finanzas-personales-flutter-hive.git
cd finanzas-personales-flutter-hive
flutter pub get
flutter run
```

Antes de `flutter run`, inicia un emulador o conecta un teléfono con depuración USB. Para ver los dispositivos disponibles, usa `flutter devices`.

## 4. Estructura del proyecto y cajas Hive

```
lib/
  main.dart            Inicializa Hive, abre las cajas y arranca la app
  domain.dart          Modelo Movement, conversión a centavos, fechas y cálculos (totales, agrupación)
  store.dart           FinanceStore: repositorio que lee y escribe en Hive
  home.dart            Pantallas Inicio, Historial, Presupuesto y Reportes, con navegación inferior
  movement_form.dart   Formulario para crear y editar movimientos, con validación
test/
  domain_test.dart     Pruebas de conversión monetaria, filtros por mes y cálculos
  store_test.dart      Pruebas de CRUD, reapertura de Hive y categorías
  widget_test.dart     Prueba de interfaz: registrar un gasto y editarlo desde el historial
docs/
  entorno.md           Entorno de desarrollo y comandos
  diseno.md            Bocetos de pantallas e historias de usuario
  pruebas-manuales.md  Registro de pruebas manuales M01–M14
  reflexion.md         Reflexión individual
  capturas/            Capturas de pantalla usadas como evidencia
```

**Cajas Hive**
- `movements_v1`: un registro por movimiento. Hive asigna la clave entera automáticamente y el valor es un mapa con `type`, `cents`, `category`, `date` y `note`.
- `settings_v1`: configuración. La clave `categories` guarda la lista de categorías y cada clave `budget:AAAA-MM` guarda el presupuesto de ese mes en centavos.

La interfaz no escribe directamente en Hive: todo pasa por `FinanceStore`. Las pantallas se actualizan solas porque escuchan los cambios de ambas cajas (`ListenableBuilder` con `box.listenable()`).

## 5. Análisis y pruebas automatizadas

```
dart format lib test
flutter analyze
flutter test
```

Resultados reales (2026-12-06):
- `flutter analyze`: **No issues found!**
- `flutter test`: **+6: All tests passed!** (3 de dominio, 2 de repositorio y 1 de interfaz)

Las pruebas manuales M01–M14, con resultado real, fecha y evidencia, están en [docs/pruebas-manuales.md](docs/pruebas-manuales.md).

## 6. Capturas

| Inicio | Formulario | Historial con filtros |
|---|---|---|
| <img src="docs/capturas/datos-prueba.png" alt="Inicio" width="250"> | <img src="docs/capturas/formulario.png" alt="Formulario" width="250"> | <img src="docs/capturas/historial-filtros.png" alt="Historial" width="250"> |

| Presupuesto | Presupuesto superado | Reportes |
|---|---|---|
| <img src="docs/capturas/presupuesto.png" alt="Presupuesto" width="250"> | <img src="docs/capturas/presupuesto-excedido.png" alt="Exceso" width="250"> | <img src="docs/capturas/reportes.png" alt="Reportes" width="250"> |

El resto de las capturas está en [docs/capturas](docs/capturas).

## 7. Limitaciones y mejoras futuras

**Limitaciones**
- Solo se probó en Android (emulador). El proyecto incluye la carpeta iOS, pero no se ejecutó en iOS.
- Un solo presupuesto general por mes; no hay presupuesto por categoría.
- Una sola moneda (USD).
- Los datos viven solo en el dispositivo: si se desinstala la app o se pierde el teléfono, se pierden.
- No se pueden renombrar ni eliminar categorías personalizadas.

**Mejoras futuras**
- Exportar e importar un respaldo (por ejemplo, un archivo JSON) y sincronizar entre dispositivos.
- Presupuestos por categoría y alertas antes de llegar al límite.
- Gráficas más detalladas e historial de varios meses.
- Editar y eliminar categorías.

## 8. Créditos y fuentes

- El código de la aplicación y de las pruebas parte de la **solución de referencia del anexo** del documento del curso "MisFinanzas App – Flutter and Hive". Lo copié, ejecuté, probé y documenté siguiendo las lecciones.
- Me apoyé en un asistente de IA (Claude) como tutor para configurar el entorno (Flutter, PATH, emulador), entender cada paso y organizar las pruebas y la documentación.
- Documentación consultada: Flutter (docs.flutter.dev), incluida la referencia de Flutter CLI; los paquetes [hive](https://pub.dev/packages/hive) y [hive_flutter](https://pub.dev/packages/hive_flutter) en pub.dev; y la guía de GitHub para subir código local.

## 9. Video y entrega

- **Video de presentación:** [https://youtu.be/8xmMB0WX_Ac]
- **Etiqueta de entrega:** `v1.0.0`, en https://github.com/YeshuaCaceresMuniz/finanzas-personales-flutter-hive/releases/tag/v1.0.0

## Preguntas de comprensión

- **¿Por qué el importe de un gasto se guarda positivo aunque reduzca el balance?** Porque la cantidad y el tipo son datos distintos. El tipo dice si resta, y así no se mezclan signos al sumar por categoría ni al validar.
- **¿Qué diferencia tiene `add` frente a `put`?** `add` crea un registro nuevo con una clave automática; `put` escribe en una clave que ya existe. Si al editar se usara `add`, el movimiento quedaría duplicado.
- **¿Por qué se liberan los controladores de texto en `dispose()`?** Porque ocupan memoria y tienen oyentes. Si no se liberan al cerrar la pantalla, quedan vivos sin uso.
- **¿Qué sobrevive al reinicio?** Los movimientos, las categorías y los presupuestos, porque están en Hive. La búsqueda, los filtros y el mes seleccionado vuelven a sus valores iniciales, porque son estado de la interfaz.
- **¿Por qué los ingresos no cambian el porcentaje del presupuesto?** Porque el presupuesto limita cuánto se gasta: el porcentaje es gastos / límite. Un ingreso cambia el balance, no lo consumido.
