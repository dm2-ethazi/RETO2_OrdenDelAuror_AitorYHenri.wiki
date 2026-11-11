## Android

### Descifrar un TXT con César

1. Abrir Orden del Auror.
2. Entrar en la opción César.
3. Seleccionar un archivo `.txt`.
4. Introducir el desplazamiento entre 0 y 25.
5. Pulsar el botón de descifrado.
6. Esperar a que termine el procesamiento.
7. Consultar el resultado en la pantalla correspondiente.

El procesamiento valida la extensión y el desplazamiento. El texto se interpreta como UTF-8.

### Descifrar una imagen AES

1. Abrir la opción AES.
2. Seleccionar un archivo con extensión `.png.aes`.
3. Introducir la contraseña.
4. Pulsar descifrar.
5. Esperar al procesamiento.
6. Si la contraseña y el archivo son válidos, se abre la pantalla de resultado.

La aplicación escribe el resultado temporalmente en caché y comprueba que los datos puedan identificarse como una imagen antes de mostrarlo.

## JavaFX

La interfaz principal está definida en `main-view.fxml` y gestionada por `MainController`. El controlador conecta los controles de la vista con las operaciones de cifrado/descifrado y las utilidades de idioma y alertas. Para conocer los textos y controles exactos, consultar FXML y controlador de la rama `feature/javafx`.

## Python

La aplicación se inicia desde `src/main.py`. Las opciones y textos disponibles deben consultarse en el propio punto de entrada y en los ficheros de idioma.

## Unity

1. Iniciar el proyecto desde Unity.
2. En el menú principal, elegir jugar, instrucciones o idioma según las opciones disponibles.
3. Durante el minijuego, interactuar con el elemento que abre el acertijo.
4. Resolver el acertijo siguiendo las instrucciones en pantalla.
5. Evitar que el troll alcance la puerta.
6. Si se pierde, utilizar la opción de revancha o volver al menú.

Los nombres exactos de botones y condiciones dependen de los textos localizados y de la configuración de la escena.