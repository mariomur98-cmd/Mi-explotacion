# Mi Explotación — proyecto Android inicial

Este es el primer esqueleto nativo de la aplicación **Mi Explotación**.

## Qué incluye esta primera base
- Aplicación Android en Kotlin y Jetpack Compose.
- Pantalla de resumen.
- Apartados iniciales de ingresos y gastos.
- Alta de movimientos con concepto, importe, categoría y observaciones.
- Base de datos local Room (`mi_explotacion.db`).
- Pestañas preparadas para Campo y Más.

## Qué NO está terminado todavía
Los apartados de Grupo AN (albaranes, anticipos, liquidaciones y cobros), parcelas, maquinaria, PAC, documentos, OCR, informes y nube aún están pendientes de implementar. Esta versión es un punto de partida, no la aplicación completa.

## Cómo abrirlo
1. Descarga y descomprime el ZIP.
2. Abre Android Studio.
3. Selecciona **Open** y elige la carpeta `MiExplotacion`.
4. Usa JDK 17 y deja que Gradle sincronice las dependencias.
5. Conecta un teléfono Android con depuración USB o usa un emulador.
6. Pulsa **Run**.

Para generar un APK desde Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Datos
Los movimientos se guardan localmente en el teléfono. Esta base todavía no incluye sincronización en la nube ni copias externas; conviene añadirlas antes de usarla como único registro contable.
