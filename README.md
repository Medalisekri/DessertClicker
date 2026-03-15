# Dessert Clicker 

Une application Android de type **clicker** où l'on vend des desserts 
en cliquant dessus, développée avec **Jetpack Compose**.

## Fonctionnalités

-  Cliquer sur le dessert pour le **vendre** et gagner de l'argent
-  Les desserts évoluent automatiquement selon le **nombre de ventes**
-  Affichage du **chiffre d'affaires** et du **nombre de desserts vendus**
-  Partage des statistiques via l'intent **ACTION_SEND**
-  Sauvegarde de l'état avec `rememberSaveable` (rotation d'écran)
-  Support bord à bord (Edge-to-Edge)



## Technologies utilisées

- **Langage :** Kotlin
- **Framework UI :** Jetpack Compose & Material 3
- **État :** `rememberSaveable` pour la persistance lors des changements de config
- **SDK minimum :** 21+

## Cycle de vie

Tous les callbacks du cycle de vie sont loggués avec `Log.d` pour faciliter le débogage :

| Méthode | Log |
|---|---|
| `onCreate` | `"onCreate Called"` |
| `onStart` | `"onStart Called"` |
| `onResume` | `"onResume Called"` |
| `onRestart` | `"onRestart Called"` |
| `onPause` | `"onPause Called"` |
| `onStop` | `"onStop Called"` |
| `onDestroy` | `"onDestroy Called"` |

## Structure du projet
```
com.example.dessertclicker/
├── MainActivity.kt           # Point d'entrée + cycle de vie
├── data/
│   └── Datasource.kt         # Liste des desserts
├── model/
│   └── Dessert.kt            # Modèle de données
└── ui/theme/
    └── DessertClickerTheme.kt
```

## Composables principaux

| Composable | Description |
|---|---|
| `DessertClickerApp` | Écran principal avec état global |
| `DessertClickerAppBar` | Barre avec titre et bouton de partage |
| `DessertClickerScreen` | Zone de jeu avec image cliquable |
| `TransactionInfo` | Panneau des statistiques |
| `RevenueInfo` | Affichage du chiffre d'affaires |
| `DessertsSoldInfo` | Affichage du nombre de ventes |

## Modèle de données
```kotlin
data class Dessert(
    @DrawableRes val imageId: Int,      // Image du dessert
    val price: Int,                      // Prix unitaire
    val startProductionAmount: Int       // Seuil de ventes pour débloquer
)
```

## Logique de progression
```
0 ventes     →  Cupcake      (pas cher)
X ventes     →  Donut        (prix moyen)
XX ventes    →  Gâteau       (plus cher)
...
```
> Les desserts sont triés par `startProductionAmount` dans `Datasource`.

## Captures d'écran


