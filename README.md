# Crazy Risk - Multijugador en Red (C# / WPF)

Implementación de escritorio del juego de estrategia **Crazy Risk** desarrollada en **C#** con interfaz gráfica en **WPF (XAML)** y soporte para partidas multijugador en red local o remota mediante arquitectura **Cliente-Servidor** por sockets/puertos.

## Características principales
- **Multijugador en red (`Server.cs`, `client.cs`, `Comms.cs`):** Sincronización de turnos, ataques, refuerzos y estado del tablero entre múltiples computadoras conectadas por puertos.
- **Tablero interactivo (`mapa.xaml`, `maplogic.cs`):** Visualización de territorios, selección de regiones, despliegue de tropas y resolución de combates.
- **Estructuras de datos propias (`lista.cs`):** Manejo dinámico de jugadores, territorios, cartas y estado de la partida.
- **Arquitectura documentada:** Incluye el diagrama de clases completo del sistema (`UML Crazy Risk.png`).
