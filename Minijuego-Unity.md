## Descripción general

El proyecto Unity contiene un minijuego basado en un enfrentamiento entre una paloma y un troll, con acertijos, movimiento, una puerta como condición de derrota, barra de vida y menús.

Los scripts principales están en `UNITY/Assets/Scripts/`. Los textos localizados se encuentran en `UNITY/Assets/Localization/`.

## Scripts y responsabilidades

| Script | Función observada |
|---|---|
| `MenuPrincipalController` | Gestiona menú principal, paneles, inicio y reinicio de partida, instrucciones, idioma y estados de victoria/derrota |
| `GestorAcertijo` | Gestiona el acertijo y el proceso de respuesta |
| `ControlAbecedario` | Control de los elementos del abecedario |
| `GestorIdiomas` | Carga y aplica textos localizados |
| `MovimientoPaloma` | Controla el movimiento de la paloma |
| `MovimientoTroll` | Controla el movimiento del troll |
| `VidaTroll` | Gestiona la vida del troll y el estado de victoria |
| `CollisionPuerta` | Detecta el solapamiento del troll con la puerta y gestiona la derrota/reinicio |
| `AbrirAcertijo` | Pausa/oculta la paloma y abre el panel de acertijo |

## Flujo de partida

```mermaid
stateDiagram-v2
    [*] --> Menu
    Menu --> Partida: Jugar
    Partida --> Acertijo: Abrir acertijo
    Acertijo --> Partida: Resolver / cerrar
    Partida --> Derrota: Troll alcanza la puerta
    Partida --> Victoria: Condición de victoria
    Derrota --> Partida: Revancha
    Victoria --> Menu: Volver al menú
    Partida --> Menu: Confirmar salida
```

El flujo es conceptual y resume los estados y métodos identificados en los scripts. La condición exacta de victoria debe contrastarse con la configuración de escenas y eventos del proyecto Unity.

## Colisión con la puerta y derrota

`CollisionPuerta` obtiene las esquinas de los `RectTransform` del troll y de la puerta, construye rectángulos en coordenadas de mundo y comprueba si se solapan. Al detectar la colisión:
- Evita procesar la derrota más de una vez.
- Detiene el movimiento del troll.
- Oculta el panel de acertijo y elementos de partida.
- Muestra el panel de derrota.

`ReiniciarPartida` restaura posición, rotación y escala iniciales del troll, reinicia el movimiento, oculta el panel de derrota y reactiva los elementos.

## Localización

`GestorIdiomas` y los JSON de `Assets/Localization/` proporcionan textos en:
- `textos_es.json`: español.
- `textos_en.json`: inglés.
- `textos_eu.json`: euskera.

## Recursos y ejecución

El proyecto incluye `Packages/manifest.json`, escenas/recursos, animaciones y configuración de Unity. Para abrirlo:
1. Instalar una versión de Unity compatible con la versión del proyecto.
2. Abrir la carpeta `UNITY/` desde Unity Hub.
3. Esperar a que Unity importe los recursos.
4. Abrir la escena principal configurada en el proyecto.
5. Ejecutar con Play.

La instantánea exportada no permite confirmar qué escena debe considerarse la escena de inicio ni todas las referencias serializadas del Inspector. Consultar Build Settings y la escena de entrada del proyecto.
