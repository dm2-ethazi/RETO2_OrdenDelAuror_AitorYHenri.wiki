## Android: archivo no válido

- César: comprobar que el archivo termina en `.txt`, contiene texto UTF-8 válido y el desplazamiento está entre 0 y 25.
- AES: comprobar que el archivo termina en `.png.aes`, contiene al menos un IV completo y bloques cifrados válidos.

## Android: contraseña incorrecta o archivo dañado

El descifrado AES puede producir `BadPaddingException` cuando la contraseña no es correcta o el archivo está dañado. La aplicación elimina el archivo temporal en los casos de error y muestra un mensaje.

## Android: no se puede abrir o guardar un archivo

Comprobar que el proveedor de documentos sigue dando acceso al URI seleccionado y que la ubicación de destino permite escritura. La aplicación utiliza Storage Access Framework y `ContentResolver`.

## JavaFX: error de compilación

1. Comprobar que hay un JDK instalado y seleccionado.
2. Ejecutar desde la carpeta `JAVAFX/`.
3. Probar `.\mvnw.cmd clean package`.
4. Revisar el mensaje de Maven y las versiones declaradas en `pom.xml`.

## Python: no se encuentra un módulo

1. Activar el entorno virtual.
2. Instalar el proyecto desde `PYTHON/` con `python -m pip install -e .`.
3. Ejecutar desde el directorio adecuado.
4. Revisar imports y configuración de `pyproject.toml`.

## Unity: referencias sin asignar

Los scripts utilizan campos serializados (`[SerializeField]`) para conectar objetos y componentes. Si aparece un `NullReferenceException`, revisar las referencias en el Inspector y comprobar que los objetos necesarios están asignados.

## GitHub Actions falla

En la rama exportada, el workflow ejecuta comprobación de estructura y pre-commit. Consultar la pestaña Actions y revisar el paso que falla. No asumir que se están ejecutando tests Python/Java/Unity: el YAML actual no contiene esos pasos.