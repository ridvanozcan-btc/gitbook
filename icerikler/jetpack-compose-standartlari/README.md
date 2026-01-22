---
description: >-
  BtcTurk Android projelerinde Jetpack Compose kullanırken takip edilmesi
  gereken standartları ve en iyi uygulamaları içerir.
icon: web-awesome
---

# Jetpack Compose Standartları

<figure><img src="../../.gitbook/assets/0_mVo_vBWOSQ0uWAb5.webp" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
### Bileşen Yazımı

* Her bileşen tek bir sorumluluk üstlenmeli. Karmaşık UI'ler küçük ve yeniden kullanılabilir bileşenlere bölünmeli.

```kotlin
@Composable
fun WalletScreen() {
    Column {
        WalletHeader()
        TransactionList()
    }
}

@Composable
fun WalletHeader() {}

@Composable
fun TransactionList() {}
```

* Her bileşen ihtiyacı olan veriyle beslenmeli. Gereksiz parametrelerden kaçınılmalı.

```kotlin
@Composable
fun CryptoCard(name: String, price: Int) {
    Text("$name: $price USD")
}


```
{% endstep %}

{% step %}
### State Yönetimi

* UI state yalnızca ViewModel'den alınmalı ve UI'de doğru bir şekilde kullanılmalı

```kotlin
@Composable
fun WalletScreen(viewModel: WalletViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    WalletContent(uiState)
}

@Composable
fun WalletContent(uiState: WalletUiState) {
    Column {
        Text("Balance: ${uiState.balance}")
    }
}
```

* Geçici UI state'ler için remember kullanılmalı. Uygulama yeniden başlatıldığında state'in korunması gerekiyorsa rememberSaveable tercih edilmeli.

```kotlin
val searchText = remember { mutableStateOf("") }

val selectedTab = rememberSaveable { mutableStateOf(0) }
```
{% endstep %}

{% step %}
### Temalar ve Renkler

* Renkler, tipografi ve şekiller için uygulamanın Theme dosyası kullanılmalı.

```kotlin
MaterialTheme(
    colors = AppColors,
    typography = AppTypography,
    shapes = AppShapes
) {
    WalletScreen()
}
```

* Karanlık mod desteklenmeli.

```kotlin
@Composable
fun AppTheme(darkTheme: Boolean =
isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val colors = if (darkTheme) DarkColorPalette else LightColorPalette
    MaterialTheme(colors = colors, content = content)
}
```

* Renkler doğrudan kullanılmamalı, temada tanımlanmış renklerden çağrılmalı.

```kotlin
// Kötü Örnek
Text("Bitcoin", color = Color(0xFFFFA726))

// İyi Örnek
Text("Bitcoin", color = MaterialTheme.colors.primary)
```
{% endstep %}

{% step %}
### Performans ve İyileştirmeler

* LazyColumn, LazyRow gibi bileşenlerde performansı artırmak için key kullanılmalı.

```kotlin
LazyColumn {
    items(cryptoList, key = { it.id }) { crypto ->
        CryptoCard(crypto)
    }
}
```

* Bileşenlerin yeniden çizimlerini önlemek için remember kullanılmalı.

```kotlin
val cryptoData = remember { fetchCryptoData() }
```
{% endstep %}

{% step %}
### Animasyon Kullanımı

* String v.s değişimleri görselleştirmek için animasyonlar tercih edilmeli.

```kotlin
val priceChange = animateFloatAsState(targetValue = newPrice)
Text("Price: $${priceChange.value}")
```
{% endstep %}
{% endstepper %}
