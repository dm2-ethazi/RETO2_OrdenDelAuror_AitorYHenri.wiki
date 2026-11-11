## César en Android

La aplicación Android implementa descifrado César para letras latinas ASCII:
- Rango de desplazamiento: 0–25.
- Las mayúsculas y minúsculas conservan su caso.
- Los caracteres que no son letras ASCII permanecen sin cambios.
- Los archivos se leen como UTF-8 estricto.

César es un cifrado clásico de sustitución y no proporciona seguridad criptográfica moderna. En el contexto del proyecto sirve como algoritmo educativo/funcional, no para proteger información sensible.

## AES en Android

Configuración observada en `AESCrypto.kt`:
- Transformación: `AES/CBC/PKCS5Padding`.
- Clave: 16 bytes obtenidos mediante MD5 de la contraseña UTF-8.
- IV: 16 bytes iniciales del archivo.
- Contenido cifrado: bytes restantes.
- Procesamiento: streams con buffer de 64 KiB.

**Advertencia de seguridad:** MD5 directo como derivación de clave no es una práctica recomendada para sistemas nuevos. CBC tampoco autentica el contenido; el padding correcto no demuestra por sí solo integridad ni autenticidad. No utilizar este formato para proteger información sensible sin una revisión criptográfica.

## AES en JavaFX

En `AESService` se observa:
- `AES/CBC/PKCS5Padding`.
- Sal aleatoria.
- IV aleatorio.
- Derivación con `PBKDF2WithHmacSHA256`.
- Procesamiento mediante streams y callback de progreso.

Los parámetros exactos están definidos en las constantes de `AESService`.

## Compatibilidad entre AES Android y JavaFX

Las implementaciones observadas **no comparten el mismo formato de archivo**:
- Android espera 16 bytes de IV al inicio y deriva la clave mediante MD5 de la contraseña.
- JavaFX escribe una sal y un IV al inicio y deriva la clave con PBKDF2-HMAC-SHA256.

Por tanto, no debe asumirse que un archivo producido por JavaFX pueda descifrarse directamente con Android, ni al contrario. Para interoperabilidad habría que acordar un formato común versionado, KDF, parámetros, orden de cabecera y autenticación, y validarlo con vectores de prueba compartidos.

## Recomendaciones

- No guardar contraseñas ni claves en el repositorio.
- Preferir AES-GCM u otro modo autenticado en nuevos diseños.
- Si se mantiene CBC por compatibilidad, añadir autenticación criptográfica mediante un diseño revisado (por ejemplo, Encrypt-then-MAC).
- Utilizar una KDF apropiada para contraseñas, con sal aleatoria y parámetros documentados.
- Versionar el formato de archivo para poder evolucionarlo.
- No registrar contraseñas, claves ni contenido descifrado en logs.
