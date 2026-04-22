# Pokédex Flutter

App Pokédex convertida de HTML/JS a Flutter. Consume la API pública [PokéAPI](https://pokeapi.co/).

## Funcionalidades

- 🔍 **Buscar** cualquier Pokémon por nombre o número
- 🕓 **Recientes** — chips con las últimas 8 búsquedas (guardadas con SharedPreferences)
- ✨ **Modo shiny** — alterna entre sprite normal y shiny
- 📊 **Estadísticas** — barras animadas con total
- ℹ️ **Info** — altura, peso, exp. base, habilidades (ocultas marcadas con ★)
- ⚔️ **Movimientos** — hasta 48 movimientos
- 🔗 **Cadena evolutiva** — imágenes clicables que cargan el Pokémon
- 🎨 **Colores por tipo** — 18 tipos con sus colores reales

## Estructura

```
lib/
├── main.dart
├── models/
│   ├── pokemon_model.dart   # Clases de datos
│   └── constants.dart       # Colores por tipo y estadística
├── services/
│   └── pokeapi_service.dart # Llamadas a PokéAPI
├── screens/
│   └── pokedex_screen.dart  # Pantalla principal
└── widgets/
    ├── pokemon_card.dart    # Tarjeta con tabs
    └── stat_bar.dart        # Barra de estadística animada
```

## Cómo ejecutar

```bash
flutter pub get
flutter run
```

## Requisitos

- Flutter SDK ≥ 3.0.0
- Conexión a internet (consume PokéAPI)
