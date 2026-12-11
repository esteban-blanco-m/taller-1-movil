# Taller 1 – Computación Móvil

App Android en Kotlin y Jetpack Compose con dos módulos:

- **Pilotos de Fórmula 1:** lista de pilotos obtenida en vivo de la [API de OpenF1](https://openf1.org) y pantalla de detalle de cada uno.
- **Adivina el número:** juego donde el usuario intenta adivinar un número aleatorio.

```mermaid
flowchart LR
    H[Home] --> D[Pilotos]
    D --> DD[Detalle del piloto]
    H --> G[Adivina el número]
    D -. HTTP .-> API[(API OpenF1)]
```

**Ejecución:** abrir el proyecto en Android Studio y ejecutar la configuración `app`.

---

Taller de Computación Móvil, Pontificia Universidad Javeriana.
