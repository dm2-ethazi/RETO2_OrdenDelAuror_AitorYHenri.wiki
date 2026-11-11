## Workflow de GitHub Actions

En la rama `feature/ci-cd` se encuentra `.github/workflows/tests.yml`.

El workflow:
- Se llama `Tests del Reto 2`.
- Se activa en eventos `push` y `pull_request`.
- Se ejecuta en `ubuntu-latest`.
- Declara permiso `contents: read`.
- Descarga el repositorio con `actions/checkout@v4`.
- Comprueba que existen `.github/workflows` y `.pre-commit-config.yaml`.
- Configura Python 3.12 mediante `actions/setup-python@v5`.
- Instala `pre-commit`.
- Ejecuta `python -m pre_commit run --all-files`.

**Importante:** el YAML incluido en la rama exportada no ejecuta `pytest`, Maven ni tests de Unity. Su trabajo actual es validar estructura y ejecutar los hooks pre-commit.

## Hooks pre-commit

`.pre-commit-config.yaml` utiliza `pre-commit-hooks` versión `v5.0.0`:

| Hook | Función |
|---|---|
| `trailing-whitespace` | Detecta/elimina espacios finales |
| `end-of-file-fixer` | Normaliza el final de los archivos |
| `check-yaml` | Valida sintaxis YAML |
| `check-merge-conflict` | Detecta marcadores de conflicto |

Instalación:

```bash
python -m pip install pre-commit
python -m pre_commit install
```

Ejecución manual:

```bash
python -m pre_commit run --all-files
```

## Reglas de ramas documentadas

El archivo `docs/config-git.md` describe rulesets para `main` y `develop`:
- Restringir la eliminación.
- Exigir Pull Request antes de integrar.
- Bloquear force pushes.

El documento indica que `Require status checks to pass` se dejó desactivado temporalmente porque el workflow todavía no funcionaba correctamente. La configuración real vigente debe comprobarse en Settings → Rules → Rulesets de GitHub.

## Hook pre-push

La guía documenta un hook local `.git/hooks/pre-push` que impide hacer push directo cuando la rama actual es `main` o `develop`. Este hook no se versiona automáticamente porque vive dentro de `.git/hooks`; cada integrante debe instalarlo localmente. No sustituye a las reglas del servidor.

## Pendientes declarados en la documentación de CI

El documento `docs/config-git.md` señala como pendientes:
- Corregir rutas del workflow para los proyectos.
- Ejecutar tests reales de Python y Java.
- Configurar tests de Unity.
- Verificar cobertura mínima del 80 % indicada por el pliego.
- Hacer que las comprobaciones pasen en Pull Requests.
- Activar los status checks obligatorios cuando el workflow funcione.
- Compartir instrucciones de instalación de hooks.
- Añadir capturas de evidencia.

## Diferencia entre documentación y workflow

`docs/config-git.md` menciona trabajos de tests de Python y Java preparados, pero el `tests.yml` exportado contiene un único job de validación inicial y pre-commit. Para evitar confusiones, esta Wiki describe el YAML real y deja constancia de la diferencia.
