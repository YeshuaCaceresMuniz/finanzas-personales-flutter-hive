# Entorno de desarrollo

## Equipo y plataforma
- Sistema operativo: Windows 11 (26H2, versión 10.0.26300.9974)
- IDE: Android Studio Quail 4 (2026.1.4 Patch 1) con plugins Flutter y Dart
- Dispositivo de prueba: emulador Android **Pixel 10 Pro XL**, Android 17 (API 37), x86_64 (`emulator-5554`)
- Git: 2.56.0.windows.1

## Salida de `flutter --version`
```
Flutter 3.47.9 • channel stable • https://github.com/flutter/flutter.git
Framework • revision c197ca5199 (5 weeks ago) • 2026-10-29 10:10:20 -0400
Engine • hash 9e025265bef30b838c0c1b68cad19decf97048f2 (revision 89c39edfdf) (1 months ago) • 2026-10-27 19:51:20.000Z
Tools • Dart 3.13.7 • DevTools 2.60.0
```

## Salida de `flutter doctor`
```
[√] Flutter (Channel stable, 3.47.9, on Microsoft Windows [Version 10.0.26300.9974], locale en-PR)
[√] Windows Version (Windows 11 or higher, 26H2, 2009)
[√] Android toolchain - develop for Android devices (Android SDK version 36.0.0)
[√] Chrome - develop for the web
[√] Visual Studio - develop Windows apps (Visual Studio Community 2022 17.14.25 (January 2026))
[√] Connected device (3 available)
[√] Network resources

• No issues found!
```

## Comandos ejecutados
```
flutter --version
flutter doctor
flutter devices
flutter create --platforms=android,ios finanzas_personales
cd finanzas_personales
flutter run -d emulator-5554
flutter pub get
```

## Capturas
![flutter --version](capturas/entorno-flutter.png)

![flutter doctor](capturas/entorno-doctor.png)

!<img src="capturas/app-inicial.png" alt="Aplicación inicial en el emulador" width="250">

## Pregunta de comprensión
**¿Qué necesita internet durante la preparación y qué podrá funcionar sin internet después de instalar la aplicación?**

Durante la preparación se necesita internet para descargar el SDK de Flutter, el SDK de Android y la imagen del emulador, las dependencias de Gradle y los paquetes `hive` y `hive_flutter` desde pub.dev (`flutter pub get`). Una vez instalada, la aplicación funciona completamente sin conexión: los movimientos, categorías y presupuestos se guardan en el dispositivo con Hive, y no usa cuentas, servidores ni servicios externos.