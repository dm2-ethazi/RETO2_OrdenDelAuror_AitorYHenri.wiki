## Descripción

La aplicación Android está desarrollada en Kotlin. Su actividad principal permite acceder a dos herramientas:

- Descifrado de archivos de texto `.txt` mediante César.
- Descifrado de imágenes `.png.aes` mediante AES.

También existe una pantalla de ajustes y recursos de interfaz localizados.

## Configuración técnica

La configuración de Gradle (`ANDROID/app/build.gradle.kts`) declara:
- `namespace`: `com.dm2.orden_del_auror`.
- `applicationId`: `com.dm2.orden_del_auror`.
- `minSdk`: 26.
- `targetSdk`: 37.
- `compileSdk`: 37.
- Compatibilidad de código Java: 11.
- Dependencias AndroidX, AppCompat, ConstraintLayout, Material, SplashScreen y Lifecycle Runtime KTX.
- JUnit y AndroidX Test para pruebas.

## Navegación

`MainActivity` configura tres accesos:
- AES → `AesActivity`.
- César → `CesarActivity`.
- Ajustes → actividad de configuración.

La aplicación utiliza Activities separadas para selección, procesamiento y presentación del resultado.

## Descifrado César

`CesarCrypto` permite descifrar texto en memoria y archivos mediante streams.

Reglas observadas:
- Desplazamiento admitido: de 0 a 25.
- Se transforman letras ASCII `A-Z` y `a-z`.
- Se conserva el resto de caracteres (números, espacios, puntuación y otros caracteres).
- El desplazamiento se aplica en sentido inverso para recuperar el texto original.
- Los archivos se leen como UTF-8 estricto.
- Se rechazan caracteres de control no permitidos y archivos sin contenido.
- El procesamiento por bloques evita cargar el archivo entero en memoria.

La pantalla `CesarActivity` valida que el nombre termine en `.txt`, comprueba el desplazamiento y procesa el archivo en una corrutina usando `Dispatchers.IO`.

## Descifrado AES

`AESCrypto` descifra archivos mediante `AES/CBC/PKCS5Padding`.

Formato de entrada que espera esta implementación:
1. Primeros 16 bytes: IV.
2. Bytes restantes: contenido cifrado por bloques.

La clave se obtiene aplicando MD5 a la contraseña codificada en UTF-8 y utilizando los 16 bytes resultantes como clave AES-128.

El método `descifrarArchivo`:
- Lee el IV completo.
- Procesa el contenido con un buffer de 64 KiB.
- Comprueba que haya contenido cifrado y que su tamaño sea múltiplo del bloque AES.
- Finaliza el descifrado y valida el padding.
- Escribe el resultado al stream de salida.

`AesActivity` filtra archivos con extensión `.png.aes`, solicita la contraseña, descifra en segundo plano a un archivo temporal y valida las dimensiones de la imagen sin decodificar todos sus píxeles. Si el descifrado falla, elimina el temporal y muestra un mensaje de error.

## Gestión de archivos

`FileManager` centraliza:
- Lectura y escritura mediante `ContentResolver`.
- Obtención del nombre mostrado por el proveedor de documentos.
- Generación de nombres para los resultados.
- Obtención del tipo MIME.
- Copia por bloques de archivos grandes.
- Preparación de archivos/URI compartibles mediante `FileProvider`.

Para archivos grandes se prioriza el uso de streams frente a `readBytes()`.

## Idiomas e interfaz

Hay recursos de cadenas para español, inglés y euskera en `res/values`, `res/values-en` y `res/values-eu`. Existen layouts alternativos para orientación horizontal (`layout-land`).

## Compilación

Desde la carpeta `ANDROID/`, abrir el proyecto con Android Studio y sincronizar Gradle.

Por terminal, si el wrapper está disponible:

```powershell
.\gradlew.bat assembleDebug
```

El APK de depuración se genera bajo `app/build/outputs/apk/debug/` cuando la compilación termina correctamente.

## Pruebas

La rama incluye archivos de ejemplo en `app/src/test` y `app/src/androidTest`. En la instantánea revisada no se han identificado suites extensas específicas para todos los algoritmos; verificar los tests reales antes de afirmar cobertura.
