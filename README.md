# Woof 🐾 — Temas de Material y animación simple con Jetpack Compose

App Android de ejemplo del curso oficial **Android Basics with Compose**
(Unidad 3 · Ruta 3: *Compila apps fabulosas*). Muestra una lista de perros con
su foto, nombre y edad, a la que se le aplica un tema de Material 3 completo y una
animación de expansión para ver el pasatiempo de cada perro.

Este repositorio cubre **dos ejercicios** de la ruta, que comparten la misma app:

1. **Temas de Material con Jetpack Compose** (color, tipografía, formas y barra superior).
2. **Animación simple con Jetpack Compose** (elemento de lista expandible animado).

---

## ¿Qué hace la app?

- Renderiza una `LazyColumn` con la lista de perros definida en `data/Dog.kt`.
- Cada perro se muestra en un `Card` con su foto recortada, nombre y edad.
- Una barra superior (`CenterAlignedTopAppBar`) muestra el logo y el nombre de la app.
- Al tocar el botón de cada tarjeta, esta se expande para mostrar el pasatiempo
  del perro; la expansión/contracción está animada.
- Soporta tema claro y oscuro (se conmuta según el sistema).

---

## Qué se implementó en cada ejercicio

### Ejercicio 2 — Temas de Material con Jetpack Compose

Se construyó el tema de Material 3 de la app, sección por sección del codelab:

- **Esquema de color** — `ui/theme/Color.kt` con la paleta completa de tokens
  (`md_theme_light_*` / `md_theme_dark_*`) generada con Material Theme Builder, y
  `ui/theme/Theme.kt` (`WoofTheme`) armando `LightColors` / `DarkColors`. El color
  dinámico queda desactivado a propósito para mostrar siempre la paleta de marca.
- **Tipografía** — fuentes Abril Fatface y Montserrat en `res/font/`, con la escala
  tipográfica en `ui/theme/Type.kt` (`displayLarge`, `displayMedium`, `labelSmall`,
  `bodyLarge`). Se aplican los estilos a los textos de `DogInformation`.
- **Formas** — `ui/theme/Shape.kt` agrega la forma `medium`; cada elemento se
  envuelve en un `Card` y `DogIcon` recorta la foto con `MaterialTheme.shapes.small`
  y `ContentScale.Crop`.
- **Barra superior** — `WoofApp` pasa a usar `Scaffold` con `WoofTopAppBar`
  (`CenterAlignedTopAppBar`) que muestra `ic_woof_logo` y el nombre con `displayLarge`.

Composables/clases clave: `WoofTheme`, `WoofApp`, `WoofTopAppBar`, `DogItem`,
`DogIcon`, `DogInformation`.

### Ejercicio 3 — Animación simple con Jetpack Compose

- **Elemento expandible** — `DogItem` mantiene el estado `expanded`
  (`remember { mutableStateOf(false) }`). Se agrega `DogItemButton` (un `IconButton`
  con `Icons.Filled.ExpandMore` / `ExpandLess`) y el composable `DogHobby`, que al
  expandir muestra "About:" (`labelSmall`) y el pasatiempo del perro (`bodyLarge`).
- **Animación** — la `Column` interna usa `Modifier.animateContentSize` con un
  `spring(dampingRatio = DampingRatioNoBouncy, stiffness = StiffnessMedium)`, de modo
  que la tarjeta crece y se encoge con una transición suave.

Composables/clases clave: `DogItem`, `DogItemButton`, `DogHobby`.

---

## Requisitos

- **Android Studio** (versión reciente, p. ej. Ladybug o posterior).
- **JDK 17** o superior.
- **Android Gradle Plugin** 8.7.3 · **Kotlin** 2.1.0 · **Gradle** 8.11.1
  (vía wrapper, no hace falta instalarlo).
- **Jetpack Compose BOM** 2024.11.00.
- SDKs: `compileSdk = 35`, `targetSdk = 35`, `minSdk = 24`.

## Cómo correrlo

1. Cloná el repositorio.
2. Abrilo en Android Studio (`File > Open`) y dejá que sincronice Gradle.
3. Ejecutá en un emulador o dispositivo con Android 7.0 (API 24) o superior con el
   botón **Run ▶**.

Desde la línea de comandos (con el Android SDK configurado):

```bash
./gradlew installDebug    # instala en el dispositivo/emulador conectado
./gradlew assembleDebug   # genera el APK de debug
```

## Estructura del proyecto

```
app/src/main/
├── AndroidManifest.xml
├── java/com/example/woof/
│   ├── MainActivity.kt          # WoofApp, WoofTopAppBar, DogItem, DogItemButton,
│   │                            # DogIcon, DogInformation, DogHobby, previews
│   ├── data/
│   │   └── Dog.kt               # data class Dog + lista 'dogs'
│   └── ui/theme/
│       ├── Color.kt             # paleta Material 3
│       ├── Theme.kt             # WoofTheme
│       ├── Type.kt              # tipografía (Abril Fatface, Montserrat)
│       └── Shape.kt             # formas
└── res/
    ├── drawable/                # fotos de los perros, logo, iconos
    ├── font/                    # abril_fatface, montserrat
    ├── mipmap-*/                # iconos de launcher
    └── values/                  # strings, dimens, colors, themes
```

## Créditos y licencia

Basado en el material del curso oficial **Android Basics with Compose** de Google
(`google-developer-training/basic-android-kotlin-compose-training-woof`), distribuido
bajo la licencia **Apache 2.0**. Se conservan las cabeceras de licencia en cada
archivo y el archivo [`LICENSE`](LICENSE). Las imágenes y demás recursos se rigen por
[`ASSETS_LICENSE.txt`](ASSETS_LICENSE.txt).

Entrega académica para la cátedra (curso `ipdm-oto-2025`). Alumno: `__ALUMNO__`.
