# Orden del Auror — Wiki del proyecto

Bienvenido a la documentación técnica y funcional de **Orden del Auror**, proyecto del Reto 2 desarrollado por Aitor y Henri.

## Objetivo

El repositorio reúne varias aplicaciones y componentes relacionados con el tratamiento de archivos y el descifrado de información mediante distintos algoritmos. La documentación de esta Wiki se ha elaborado a partir del código incluido en las ramas exportadas del repositorio.

## Módulos identificados

| Módulo | Tecnología | Rama de referencia | Responsabilidad observada |
|---|---|---|---|
| Herramientas de cifrado | Python | `feature/python` | Utilidades de cifrado, archivos, interfaz y pruebas |
| Aplicación de escritorio | JavaFX / Maven | `feature/javafx` | Interfaz de escritorio y servicio AES |
| Aplicación móvil | Kotlin / Android | `feature/android` | Descifrado de archivos TXT con César y archivos `.png.aes` con AES |
| Minijuego | Unity / C# | `feature/unity` | Menús, acertijos, movimiento, vida y localización |
| Calidad e integración | GitHub Actions | `feature/ci-cd` | Workflow, hooks y documentación de Git |

> **Nota sobre las ramas:** `main` y `develop` del ZIP exportado contienen únicamente archivos mínimos de estructura (`.gitkeep`) y configuración/documentación de Git. El código de los módulos aparece en las ramas `feature/*`. Por ello, esta Wiki documenta las ramas de funcionalidad y no presupone que todo esté integrado en `main`.

## Navegación

- [[Visión general y arquitectura]]
- [[Estructura del repositorio y ramas]]
- [[Módulo Python]]
- [[Aplicación JavaFX]]
- [[Aplicación Android]]
- [[Minijuego Unity]]
- [[Integración continua y calidad]]
- [[Instalación y ejecución]]
- [[Manual de usuario]]
- [[Pruebas y estado conocido]]
- [[Seguridad y formatos criptográficos]]
- [[Solución de problemas]]

## Estado y alcance de esta documentación

La Wiki describe lo que se ha podido verificar en los archivos fuente de las ramas exportadas. No se han ejecutado todas las aplicaciones ni se han validado todos los flujos en dispositivos reales. Las cuestiones pendientes o no verificables se indican expresamente.