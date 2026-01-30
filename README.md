# AppFileRouge

Application Android développée avec Jetpack Compose.

## Concepts Jetpack Compose utilisés

### 1. **Composables** 
- `@Composable` - Fonctions qui définissent l'UI 
- Composables personnalisés : `MyApp`, `Greeting`, `CardContent`, `OnboardingScreen`, `Greetings`

### 2. **State Management**
- `remember` - État local non persistant
- `rememberSaveable` - État persistant entre recompositions et changements de configuration
- `mutableStateOf` - État mutable
- Délégués de propriété `by` pour l'état

### 3. **Layouts**
- `Column` - Layout vertical
- `Row` - Layout horizontal  
- `LazyColumn` - Liste scrollable performante pour grandes collections
- `Scaffold` - Structure de page Material Design

### 4. **Material Design 3**
- `MaterialTheme` - Système de thème complet
- `Card` - Composant carte avec élévation
- `Button` - Bouton Material
- `Surface` - Surface Material avec gestion des couleurs
- `Icon` & `IconButton` - Icônes Material avec interactions

### 5. **Theming**
- **Couleurs** : Schémas de couleurs light/dark personnalisés
- **Typographie** : Styles de texte Material Design
- **Thème dynamique** : Support des couleurs système Android 12+

### 6. **Animations**
- `animateContentSize` - Animation automatique lors du changement de taille
- `spring` - Animations avec ressort physique
- Paramètres d'animation : `dampingRatio` et `stiffness`

### 7. **Previews**
- `@Preview` - Aperçus dans Android Studio
- Préviews multiples : mode sombre, tailles d'écran personnalisées
- Préviews paramétrées pour différents états

### 8. **Gestion des événements**
- Callbacks avec expressions lambda
- États interactifs (expand/collapse)
- Navigation entre écrans

### 9. **Modifiers**
- Système de `Modifier` pour l'apparence et le comportement
- Modifiers courants : `padding`, `fillMaxSize`, `weight`
- Chaînage de modifiers pour compositions complexes

### 10. **Performance**
- `LazyColumn` optimisée pour le rendu de grandes listes
- État sauvegardable pour la survie aux changements de configuration
- Recomposition optimisée avec `remember`

## Fonctionnalités

- Écran d'onboarding avec navigation
- Liste de salutations avec expand/collapse
- Thème Material Design 3 adaptatif
- Support du mode sombre
- Animations fluides et réactives