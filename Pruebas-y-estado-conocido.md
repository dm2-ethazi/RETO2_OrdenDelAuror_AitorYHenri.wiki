## Inventario de pruebas en la exportación

| Módulo | Pruebas encontradas |
|---|---|
| Python | `test_encrypt_utils.py`, `test_files_utils.py`, `test_general_utils.py`, `test_main.py` |
| Android | `ExampleUnitTest.kt` y `ExampleInstrumentedTest.kt` de ejemplo |
| JavaFX | No se identificó una carpeta de tests en la instantánea de la rama |
| Unity | No se identificó una suite de Unity Test Framework en los archivos de la instantánea |
| CI | Workflow de estructura y pre-commit; no ejecuta actualmente las suites de cada módulo |

## Ejecutar Python

Desde `PYTHON/`:

```bash
python -m pytest
```

## Ejecutar Android

Desde Android Studio, ejecutar las pruebas unitarias o instrumentadas desde las carpetas `app/src/test` y `app/src/androidTest`. También puede utilizarse Gradle:

```powershell
.\gradlew.bat test
.\gradlew.bat connectedAndroidTest
```

La segunda orden requiere un dispositivo o emulador conectado.

## Estado de CI documentado

La guía `docs/config-git.md` indica que el workflow inicial fallaba por rutas que no coincidían con la estructura real y que quedaba pendiente integrar tests reales y cobertura. La configuración `tests.yml` incluida en la rama exportada confirma que el workflow actual solo valida la estructura y ejecuta pre-commit.

## Cobertura

El pliego establece un objetivo de cobertura del 80 %, según la documentación de configuración del propio repositorio. En la instantánea no se ha encontrado evidencia suficiente para afirmar que se haya alcanzado. Debe medirse y publicarse un informe antes de declarar cumplido ese requisito.

## Lista de verificación recomendada

- [ ] Ejecutar todas las pruebas Python y guardar el resultado.
- [ ] Añadir pruebas específicas de los algoritmos Android y ejecutarlas.
- [ ] Crear pruebas unitarias del servicio AES JavaFX.
- [ ] Añadir tests de Unity Test Framework para lógica independiente de la escena.
- [ ] Configurar los jobs de cada tecnología en GitHub Actions.
- [ ] Medir cobertura con herramientas adecuadas para cada lenguaje.
- [ ] Configurar status checks obligatorios después de estabilizar el workflow.