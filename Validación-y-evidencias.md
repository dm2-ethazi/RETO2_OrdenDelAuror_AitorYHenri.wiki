Esta página define cómo demostrar el funcionamiento del proyecto y qué evidencias conviene conservar para la entrega. Distingue entre pruebas presentes en el repositorio y pruebas de aceptación que todavía deben ejecutarse y documentarse.

## 1. Objetivo de validación

La validación debe demostrar que:
- Las operaciones de cifrado y descifrado producen resultados correctos.
- El archivo recuperado conserva exactamente el contenido original.
- Los errores se controlan sin cerrar inesperadamente la aplicación.
- Los archivos de diferentes tamaños se procesan sin sobrescribir indebidamente el original.
- Las pruebas automatizadas se ejecutan en el flujo CI/CD.

El pliego establece comprobar el proceso AES con archivos de 0 bytes (aceptación válida o rechazo controlado y justificado), 1 byte, 1 MiB y al menos 20 MiB. También exige justificar cómo se tratan archivos de diferentes tamaños y documentar limitaciones. 

## 2. Pruebas automatizadas identificadas

### Python

En `PYTHON/tests/` se encuentran:
- `test_encrypt_utils.py`
- `test_files_utils.py`
- `test_general_utils.py`
- `test_main.py`

En `test_encrypt_utils.py` hay casos para cifrado y descifrado Vigenère, mensajes con espacios y un caso de descifrado con una clave de un carácter. La existencia de estos tests no indica el resultado de la última ejecución; se debe ejecutar y guardar el informe.

Comando desde `PYTHON/`:

```bash
python -m pytest
```

### Android

La rama contiene:
- `app/src/test/.../ExampleUnitTest.kt`
- `app/src/androidTest/.../ExampleInstrumentedTest.kt`

Son pruebas de ejemplo de Android. Para acreditar correctamente el comportamiento de César, AES y gestión de archivos, conviene añadir pruebas específicas de esos componentes.

Comandos desde `ANDROID/`:

```powershell
.\gradlew.bat test
.\gradlew.bat connectedAndroidTest
```

La segunda orden necesita un emulador o dispositivo conectado.

### JavaFX y Unity

En la exportación revisada no se ha identificado una suite de pruebas automatizadas específica para `AESService` ni una suite de Unity Test Framework. No se debe afirmar que estos módulos tienen cobertura de tests hasta añadirlos y ejecutarlos.

## 3. Matriz de pruebas de aceptación AES

Preparar archivos de prueba independientes y conservar el original sin modificar.

| Caso | Tamaño | Resultado esperado |
|---|---:|---|
| AES-00 | 0 bytes | Resultado válido o rechazo controlado y justificado |
| AES-01 | 1 byte | Descifrado correcto o rechazo documentado si el formato no admite el caso |
| AES-02 | 1 MiB | El archivo descifrado coincide byte a byte con el original |
| AES-03 | ≥20 MiB | El archivo descifrado coincide byte a byte con el original |
| AES-04 | Contraseña incorrecta | Mensaje de error; no se presenta un resultado válido |
| AES-05 | Archivo truncado/corrupto | Error controlado; original preservado |
| AES-06 | Ruta sin permisos | Aviso comprensible y sin cierre inesperado |

Para comprobar que el contenido se recupera exactamente, comparar hashes SHA-256 de los archivos original y descifrado:

```powershell
Get-FileHash .\original.bin -Algorithm SHA256
Get-FileHash .\recuperado.bin -Algorithm SHA256
```

Los valores `Hash` deben coincidir. Guardar ambos resultados como evidencia.

## 4. Pruebas funcionales por módulo

### Vigenère (Python)

- Cifrar un mensaje conocido y comprobar el resultado esperado.
- Descifrarlo con la misma clave y comprobar que se recupera el texto original.
- Repetir con espacios.
- Probar los caracteres admitidos por los alfabetos de español, inglés y euskera.
- Comprobar el comportamiento ante clave vacía y caracteres no incluidos en el alfabeto.

### Android: César

- Probar desplazamientos 0 y 25.
- Probar mayúsculas, minúsculas, espacios, números y puntuación.
- Probar archivo UTF-8 válido y archivo con codificación no válida.
- Probar extensión incorrecta y archivo vacío.
- Verificar que el resultado se muestra y/o guarda según el flujo implementado.

### Android: AES

- Probar archivo cifrado válido con contraseña correcta.
- Probar contraseña incorrecta.
- Probar archivo vacío, truncado y con longitud no válida.
- Comprobar que el archivo temporal se elimina cuando falla el proceso.
- Verificar que la imagen resultante puede visualizarse.

### JavaFX

- Cifrar y descifrar archivos de los tamaños de la matriz AES.
- Comprobar el avance informado por `ProgressCallback`.
- Probar contraseña incorrecta y archivo dañado.
- Comprobar que la ruta de salida no sobrescribe el original por accidente.

### Unity

- Comprobar el inicio de partida.
- Resolver y fallar acertijos.
- Verificar los estados de victoria y derrota.
- Comprobar la colisión con la puerta y el reinicio.
- Probar los idiomas disponibles.
- Comprobar que los paneles y elementos de juego se muestran/ocultan correctamente.

## 5. Cobertura de código

El pliego fija una cobertura mínima del 80 %. La exportación contiene tests Python y tests de ejemplo Android, pero no aporta un informe consolidado que permita confirmar que se ha alcanzado ese porcentaje en el proyecto.

Para demostrar cobertura:
1. Ejecutar las suites de pruebas.
2. Generar el informe de cobertura con la herramienta correspondiente a cada lenguaje.
3. Guardar el porcentaje, el comando utilizado y el informe.
4. Configurar el pipeline para publicar/validar la cobertura.
5. No declarar cumplido el 80 % hasta disponer de un resultado verificable y explicar qué código queda excluido, si existe alguna exclusión.

## 6. Evidencias que conviene adjuntar

| ID | Evidencia |
|---|---|
| EV-01 | Ejecución correcta de las pruebas Python |
| EV-02 | Ejecución de pruebas Android |
| EV-03 | Compilación correcta de JavaFX |
| EV-04 | Ejecución del minijuego Unity |
| EV-05 | Cifrado y descifrado de un archivo pequeño |
| EV-06 | Cifrado y descifrado de un archivo de 1 MiB |
| EV-07 | Cifrado y descifrado de un archivo de al menos 20 MiB |
| EV-08 | Comparación SHA-256 del original y el recuperado |
| EV-09 | Contraseña incorrecta o archivo corrupto gestionado correctamente |
| EV-10 | Ejecución del workflow en GitHub Actions |
| EV-11 | Informe de cobertura que acredite el mínimo exigido |
| EV-12 | Pull Request integrada con revisión de otro integrante |

Las capturas deben mostrar el contexto suficiente: comando o pantalla, resultado y, cuando proceda, nombre/tamaño del archivo probado. No incluir contraseñas reales, claves ni datos sensibles.

## 7. Estado de la evidencia en esta Wiki

Esta página es un plan de validación y una lista de evidencias pendientes de recopilar. No contiene resultados de ejecución ni porcentajes de cobertura inventados. Actualizar las tablas cuando se hayan ejecutado las pruebas y sustituir los estados pendientes por resultados comprobables.
