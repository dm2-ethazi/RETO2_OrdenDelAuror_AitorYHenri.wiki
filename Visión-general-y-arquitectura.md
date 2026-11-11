## Visión funcional

El repositorio contiene cuatro áreas funcionales:

1. **Python:** utilidades y aplicación relacionadas con cifrado, gestión de archivos y funciones generales.
2. **JavaFX:** aplicación de escritorio con una interfaz controlada por JavaFX y un servicio AES basado en archivos.
3. **Android:** aplicación Kotlin que ofrece descifrado César de archivos de texto y descifrado AES de archivos de imagen.
4. **Unity:** minijuego con menú, acertijos, personajes, sistema de vida, condiciones de victoria/derrota y textos localizados.

Además, hay una rama para configuración de calidad del repositorio y automatización mediante GitHub Actions.

## Vista lógica

```mermaid
flowchart TB
    U[Usuario]
    U --> PY[Herramientas Python]
    U --> FX[Aplicación JavaFX]
    U --> AND[Aplicación Android]
    U --> UNI[Minijuego Unity]
    PY --> CR[Operaciones criptográficas y archivos]
    FX --> AES[Servicio AES]
    AND --> AES2[Descifrado AES]
    AND --> CES[Descifrado César]
    UNI --> GAME[Gestión del minijuego]
    CI[GitHub Actions y pre-commit] --> REPO[Repositorio]
```

El diagrama representa módulos independientes del repositorio, no una comunicación de red entre ellos. En el código revisado no se ha encontrado evidencia suficiente para afirmar que las cuatro aplicaciones se comuniquen entre sí mediante una API.

## Flujo Android verificado

```mermaid
flowchart TD
    A[Menú principal] --> B{Operación}
    B -->|AES| C[Seleccionar archivo .png.aes]
    C --> D[Introducir contraseña]
    D --> E[Descifrado por streams]
    E --> F[Validar dimensiones de imagen]
    F --> G[Mostrar resultado]
    B -->|César| H[Seleccionar TXT]
    H --> I[Introducir desplazamiento 0-25]
    I --> J[Descifrado UTF-8 por bloques]
    J --> K[Mostrar resultado]
```

## Límites de la revisión

- La exportación recibida contiene una instantánea de cada rama, no el historial completo de commits.
- La rama `feature/javafx` incluye también archivos de Python en la instantánea.
- La rama `feature/ci-cd` contiene un workflow cuyo contenido real se describe en [[Integración continua y calidad]]; el documento `docs/config-git.md` menciona una configuración de tests preparada que no coincide completamente con el YAML incluido en esa rama.
- No se han inferido protocolos de intercambio entre aplicaciones cuando no aparecen en el código.
