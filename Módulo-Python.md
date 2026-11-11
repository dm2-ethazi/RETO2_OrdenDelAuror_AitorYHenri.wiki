## Propósito y estructura

El proyecto Python se encuentra en `PYTHON/`. Su estructura incluye un punto de entrada, utilidades separadas por responsabilidad, recursos de idioma y pruebas.

```text
PYTHON/
├── pyproject.toml
├── README.md
├── src/
│   ├── main.py
│   ├── locales/
│   │   ├── en.json
│   │   ├── es.json
│   │   └── eus.json
│   └── utilities/
│       ├── LanguageManager.py
│       ├── encrypt_utils.py
│       ├── files_utils.py
│       └── general_utils.py
└── tests/
    ├── test_encrypt_utils.py
    ├── test_files_utils.py
    ├── test_general_utils.py
    └── test_main.py
```

## Responsabilidades

- `main.py`: punto de entrada de la aplicación.
- `encrypt_utils.py`: funciones relacionadas con operaciones criptográficas.
- `files_utils.py`: operaciones de lectura, escritura o tratamiento de archivos.
- `general_utils.py`: funciones auxiliares generales.
- `LanguageManager.py`: gestión de idioma.
- `locales/*.json`: textos en inglés, español y euskera.

## Dependencias y configuración

La configuración del proyecto se declara en `pyproject.toml`. Consultar ese archivo como fuente de verdad para las dependencias, herramientas y metadatos de la versión concreta que se vaya a ejecutar.

## Instalación orientativa

Desde la carpeta `PYTHON/`:

```bash
python -m venv .venv
```

Activación en Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Instalación de dependencias según el proyecto:

```bash
python -m pip install -e .
```

Ejecución de pruebas, si `pytest` está instalado:

```bash
python -m pytest
```

Ejecución de la aplicación:

```bash
python src/main.py
```

La orden de ejecución puede depender del directorio de trabajo y de la configuración de paquetes. Si falla, revisar el README del módulo y `pyproject.toml`.

## Pruebas

Se incluyen pruebas para cifrado, archivos, utilidades generales y punto de entrada. La presencia de los archivos de test no implica por sí sola que el pipeline de GitHub Actions los esté ejecutando; véase [[Integración continua y calidad]].
