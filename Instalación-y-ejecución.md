Esta página reúne los pasos de alto nivel para preparar cada módulo. Las versiones exactas deben tomarse de los archivos de configuración incluidos en cada rama.

## Requisitos generales

- Git.
- Python para el módulo Python y pre-commit.
- JDK y Maven Wrapper para JavaFX.
- Android Studio y Android SDK para Android.
- Unity Hub y una versión compatible del Editor para Unity.

## Clonar el repositorio

```bash
git clone https://github.com/dm2-ethazi/RETO2_OrdenDelAuror_AitorYHenri.git
cd RETO2_OrdenDelAuror_AitorYHenri
```

Para consultar ramas:

```bash
git branch -a
```

Cambiar a una rama funcional:

```bash
git switch --track origin/feature/python
```

Sustituir el nombre por `feature/javafx`, `feature/android`, `feature/unity` o `feature/ci-cd` según el módulo. Si la rama local ya existe, utilizar `git switch nombre-rama`.

## Python

```bash
cd PYTHON
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
python -m pip install -e .
python -m pytest
python src/main.py
```

## JavaFX

```powershell
cd JAVAFX
.\mvnw.cmd clean package
```

Para ejecutar la aplicación, comprobar los plugins y objetivos configurados en `pom.xml`. Si el plugin JavaFX está configurado, normalmente se podrá utilizar el objetivo `javafx:run`.

## Android

Abrir `ANDROID/` desde Android Studio, sincronizar Gradle y ejecutar la configuración `app` sobre un emulador o dispositivo compatible.

Compilación desde PowerShell:

```powershell
cd ANDROID
.\gradlew.bat assembleDebug
```

## Unity

Abrir `UNITY/` desde Unity Hub, esperar a la importación de assets, abrir la escena de inicio configurada y pulsar Play.

## Calidad local

Desde la raíz del repositorio:

```bash
python -m pip install pre-commit
python -m pre_commit install
python -m pre_commit run --all-files
```
