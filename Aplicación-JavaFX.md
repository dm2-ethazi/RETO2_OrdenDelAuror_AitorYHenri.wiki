## Tecnologías y estructura

La aplicación de escritorio se encuentra en `JAVAFX/` y utiliza Maven. El `pom.xml` declara las dependencias y configuración de compilación. La interfaz se organiza mediante FXML y CSS.

Clases identificadas:

| Clase | Responsabilidad observada |
|---|---|
| `Main` | Arranque de la aplicación JavaFX |
| `MainController` | Controlador principal de la interfaz |
| `AESService` | Cifrado/descifrado AES de archivos |
| `ProgressCallback` | Comunicación del progreso del proceso |
| `LanguageManager` | Selección y acceso a recursos de idioma |
| `LanguageOption` | Modelo/opción de idioma |
| `AlertUtils` | Utilidades para mostrar alertas |

Recursos:
- `view/main-view.fxml`: vista principal.
- `css/style.css`: estilos.
- `lang/messages_es.properties`, `messages_en.properties`, `messages_eus.properties`: textos localizados.
- `logback.xml`: configuración de logging.

## Servicio AES

`AESService` trabaja con archivos mediante streams y buffers, evitando cargar el archivo completo en memoria. Durante el cifrado escribe primero una sal y un IV en la salida; durante el descifrado los recupera para reconstruir la clave y configurar el descifrador.

La implementación usa `AES/CBC/PKCS5Padding` y deriva la clave mediante `PBKDF2WithHmacSHA256`. Los parámetros concretos (longitud de sal, IV, iteraciones, tamaño de clave y buffer) están definidos como constantes en la clase y deben consultarse allí al implementar compatibilidad con otros módulos.

El servicio recibe un `ProgressCallback` para comunicar bytes procesados y tamaño total.

## Internacionalización

`LanguageManager` carga recursos con la base `lang.messages` y permite cambiar el idioma mediante un código de idioma. Los ficheros disponibles en la rama son español (`es`), inglés (`en`) y euskera (`eus`). En el código revisado el idioma inicial se establece explícitamente a español; no se debe asumir detección automática del idioma del sistema.

## Instalación y ejecución

Requisitos: JDK compatible con la configuración Maven y Maven Wrapper incluido (`mvnw` / `mvnw.cmd`).

Desde `JAVAFX/`, en Windows:

```powershell
.\mvnw.cmd clean javafx:run
```

Si el objetivo `javafx:run` no estuviera configurado en el `pom.xml`, consultar sus plugins y objetivos Maven y utilizar el método de ejecución definido allí.

Compilación:

```powershell
.\mvnw.cmd clean package
```

## Consideraciones

- Revisar `pom.xml` para las versiones exactas de Java, JavaFX y bibliotecas.
- No almacenar contraseñas reales ni secretos en el repositorio.
- La compatibilidad del formato AES con Android debe comprobarse con archivos de prueba comunes: las dos implementaciones observadas no utilizan el mismo formato de cabecera ni la misma derivación de clave.
