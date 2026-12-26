# Jetpack Compose Material 3

## Setup

Copy the five generated files, adjust `package`, then wrap the app with `CdTheme`:

```bash
cp android/CdColor.kt android/CdType.kt android/CdShape.kt android/CdSemantic.kt android/CdTheme.kt \
    app/src/main/kotlin/<your-package>/corporatedesign/
```

Long version:
<https://github.com/mbT-Solutions/corporate-design/blob/main/Readme.md#android-jetpack-compose-material-3>

```kotlin
// One wrapper applies CdLightColors/CdDarkColors, CdTypography and CdShapes
CdTheme {
    AppNavHost()
}
```

## Recipes

Inside a screen under `CdTheme`, use `cdSemanticColors()` or `LocalCdSemanticColors.current`
for semantic colors outside `ColorScheme`.

```kotlin
// why: the single orange CTA; onTertiary is black, never white
Button(
    onClick = { save() },
    colors = ButtonDefaults.buttonColors(
        containerColor = MaterialTheme.colorScheme.tertiary,
        contentColor = MaterialTheme.colorScheme.onTertiary,
    ),
) {
    Text("Continue")
}
// why: status/link colors are outside ColorScheme; tinted container + dark text
val cd = cdSemanticColors()
Surface(color = cd.successContainer, contentColor = cd.onSuccessContainer, shape = RoundedCornerShape(50)) {
    Text("Online", style = MaterialTheme.typography.labelSmall)
}
```
