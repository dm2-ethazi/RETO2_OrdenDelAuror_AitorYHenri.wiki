Esta página recoge las decisiones técnicas que se pueden justificar a partir de la implementación presente en las ramas exportadas. Cuando una decisión es una recomendación de mejora y no una característica actual, se indica expresamente.

## 1. Organización por módulos y tecnologías

El repositorio separa el trabajo en módulos con tecnologías adecuadas a sus objetivos:

| Módulo | Tecnología | Justificación funcional |
|---|---|---|
| Cifrado de mensajes | Python | Implementa las operaciones Vigenère y dispone de utilidades y pruebas específicas |
| Cliente de escritorio | JavaFX | Proporciona una interfaz de escritorio y permite seleccionar y procesar archivos |
| Cliente móvil | Kotlin / Android | Permite recibir/seleccionar archivos en un dispositivo y realizar descifrados sobre el terreno |
| Minijuego | Unity / C# | Representa la mecánica del reto mediante una experiencia 2D interactiva |
| Automatización | GitHub Actions | Permite ejecutar validaciones del repositorio en eventos de push y Pull Request |

Los módulos aparecen en ramas funcionales independientes (`feature/python`, `feature/javafx`, `feature/android`, `feature/unity` y `feature/ci-cd`). La exportación revisada no demuestra por sí sola que todos estén integrados en una única aplicación o que intercambien datos automáticamente.

## 2. Cifrado Vigenère en Python

La implementación se encuentra en `PYTHON/src/utilities/encrypt_utils.py`.

### Funcionamiento

Para cada carácter procesado, se obtiene el índice del carácter del mensaje y el de la clave dentro del alfabeto gestionado por las utilidades generales. El cifrado suma ambos índices módulo el número de caracteres del alfabeto; el descifrado resta el índice de la clave.

\[
C_i = (T_i + K_i) \bmod N
\]

\[
T_i = (C_i - K_i) \bmod N
\]

Donde:
- \(T_i\) es el índice del texto original.
- \(K_i\) es el índice de la clave.
- \(C_i\) es el índice cifrado.
- \(N\) es el número de caracteres del alfabeto configurado.

### Tratamiento de espacios y clave

El código conserva los espacios del texto y no avanza el índice de la clave cuando encuentra un espacio. Los espacios de la clave se eliminan antes de procesarla. La gestión del alfabeto y la conversión entre índice y carácter se delegan en `general_utils.py`.

Los símbolos y caracteres especiales dependen de las funciones `index_letra`, `obtener_letra` y `length_chars`; por tanto, su comportamiento debe describirse y probarse conforme a ese alfabeto, no suponerse equivalente al alfabeto inglés de 26 letras.

## 3. AES en JavaFX

La implementación se encuentra en `JAVAFX/src/main/java/com/ordenDelAuror/aescipher/crypto/AESService.java`.

Parámetros observados:
- Transformación: `AES/CBC/PKCS5Padding`.
- Derivación de clave: `PBKDF2WithHmacSHA256`.
- Sal: 16 bytes aleatorios.
- IV: 16 bytes aleatorios.
- Iteraciones PBKDF2: 65 536.
- Longitud de clave: 256 bits.
- Buffer de lectura: 8 192 bytes.

El archivo cifrado se construye escribiendo primero la sal, después el IV y finalmente el contenido cifrado. El descifrado lee esa cabecera, deriva de nuevo la clave y procesa el resto del archivo.

La lectura y escritura se realizan con streams (`FileInputStream`, `FileOutputStream`, `CipherInputStream` y `CipherOutputStream`) para no necesitar cargar el archivo completo en memoria. El callback `ProgressCallback` informa del avance del proceso.

## 4. AES en Android

La implementación está en `ANDROID/app/src/main/java/com/dm2/orden_del_auror/crypto/AEScrypto.kt`.

Parámetros observados:
- Transformación: `AES/CBC/PKCS5Padding`.
- Clave AES de 128 bits derivada mediante MD5 de la contraseña codificada en UTF-8.
- IV de 16 bytes almacenado al principio del archivo.
- Buffer de procesamiento de 64 KiB.

La implementación Android espera una cabecera diferente a la de JavaFX y utiliza un mecanismo distinto de derivación de clave.

## 5. Compatibilidad entre los formatos AES

**Los formatos AES de Android y JavaFX no son compatibles directamente en el estado observado.**

| Característica | JavaFX | Android |
|---|---|---|
| Modo | AES/CBC/PKCS5Padding | AES/CBC/PKCS5Padding |
| Derivación | PBKDF2-HMAC-SHA256 | MD5 de la contraseña |
| Cabecera | Sal de 16 bytes + IV de 16 bytes | IV de 16 bytes |
| Clave | 256 bits | 128 bits |

Por tanto, no se debe afirmar que un archivo cifrado por uno de estos módulos pueda descifrarse con el otro sin una adaptación. Si el requisito del proyecto es intercambiar archivos entre clientes, hace falta acordar un formato común y realizar pruebas cruzadas de cifrado y descifrado.

## 6. Procesamiento de archivos

Las implementaciones AES trabajan por bloques/streams:
- JavaFX usa un buffer de 8 KiB.
- Android usa un buffer de 64 KiB.
- La implementación César de Android también procesa el texto mediante streams.

Esta elección reduce el consumo de memoria frente a cargar archivos grandes completos. No obstante, el uso de streams no sustituye a las pruebas de aceptación con archivos de distintos tamaños.

## 7. Seguridad: alcance y mejoras

Los algoritmos implementados cumplen una finalidad funcional y didáctica dentro del reto. Hay limitaciones importantes que deben tenerse presentes:

- Vigenère y César son cifrados clásicos y no son adecuados para proteger información sensible.
- MD5 no es una función apropiada para derivar claves a partir de contraseñas en un sistema nuevo.
- AES-CBC no autentica el contenido: un descifrado sin error no garantiza por sí solo que el archivo no haya sido manipulado.

Como mejora futura, se recomienda acordar un formato interoperable, utilizar una KDF resistente para contraseñas y un modo autenticado como AES-GCM. Cualquier cambio debe implementarse y probarse antes de documentarlo como funcionalidad existente.

## 8. Decisión de arquitectura y mantenimiento

La separación por módulos facilita que cada parte tenga sus propias dependencias, interfaz y pruebas. Para mantener una entrega reproducible, cada módulo debe documentar:
- Versión de herramientas necesaria.
- Comando de compilación/ejecución.
- Formato de entrada y salida.
- Errores esperables.
- Pruebas que verifican su comportamiento.

La integración entre módulos debe quedar demostrada mediante un flujo real y pruebas de interoperabilidad; la mera existencia de ramas separadas no demuestra esa integración.

## 9. Diagrama de Casos de Uso

Se adjunta el diagrama de Casos de Uso del proyecto.
![alt](images/casos_uso.png)
