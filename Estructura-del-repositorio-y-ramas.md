Ramas incluidas en la exportación

| Rama remota | Contenido principal |
|---|---|
| `main` | Marcadores `.gitkeep` para las carpetas de módulos |
| `develop` | Configuración inicial, workflow y documentación Git |
| `feature/python` | Proyecto Python y pruebas |
| `feature/javafx` | Proyecto JavaFX y copia de los archivos Python |
| `feature/android` | Proyecto Android |
| `feature/unity` | Proyecto Unity |
| `feature/ci-cd` | Workflow, configuración pre-commit y guía Git |

## Organización por módulo

### Python
- `PYTHON/src/main.py`: punto de entrada.
- `PYTHON/src/utilities/`: utilidades de cifrado, archivos, idioma y funciones generales.
- `PYTHON/src/locales/`: traducciones JSON para inglés, español y euskera.
- `PYTHON/tests/`: pruebas automatizadas.

### JavaFX
- `JAVAFX/pom.xml`: configuración Maven.
- `JAVAFX/src/main/java/`: clases de aplicación, controlador, criptografía y utilidades.
- `JAVAFX/src/main/resources/view/`: vista FXML.
- `JAVAFX/src/main/resources/css/`: estilos.
- `JAVAFX/src/main/resources/lang/`: recursos de idioma.

### Android
- `ANDROID/app/src/main/java/`: actividades, criptografía, gestión de archivos y utilidades.
- `ANDROID/app/src/main/res/layout/`: interfaces XML en orientación vertical.
- `ANDROID/app/src/main/res/layout-land/`: variantes horizontales.
- `ANDROID/app/src/main/res/values*/`: cadenas, colores y temas por idioma o configuración.
- `ANDROID/app/src/test/` y `androidTest/`: ubicaciones de pruebas.

### Unity
- `UNITY/Assets/Scripts/`: scripts C#.
- `UNITY/Assets/Localization/`: ficheros JSON de traducción.
- `UNITY/Assets/Animations/`: animaciones y recursos.
- `UNITY/Packages/`: dependencias del proyecto.

## Convención de trabajo recomendada

El documento `docs/config-git.md` identifica `main` como rama principal y `develop` como rama de integración. Las funcionalidades se trabajan en ramas `feature/*` y se integran mediante Pull Requests. Esta es la estrategia documentada en el repositorio; comprueba las reglas vigentes de GitHub antes de asumir que siguen activas.
