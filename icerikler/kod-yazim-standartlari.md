---
description: >-
  BtcTurk Android projelerinde tutarlı, okunabilir ve sürdürülebilir kod
  yazımını sağlamak için benimsenen standartları içerir.
icon: code
---

# Kod Yazım Standartları

<figure><img src="../.gitbook/assets/26-Importance-of-Coding-Standard-and-Code-Quality-in-Software-Development.webp" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
### Değişken ve Fonksiyon İsimlendirme

* Anlamlı ve açıklayıcı isimler kullanılmalı.

```kotlin
// Kötü Örnek
val x = 100

// İyi Örnek
val transactionLimit = 100
```

* CamelCase formatı kullanılmalı.

**Değişkenler ve fonksiyonlar:** lowerCamelCase

```kotlin
// Değişken
val userBalance = 0.0

// Fonksiyon
fun fetchMarketData() {}
```

&#x20;**Sabitler:** UPPER\_SNAKE\_CASE

```kotlin
val BASE_URL = "https://example.com"
```

* Fonksiyon isimleri bir eylem belirtmeli.

<pre class="language-kotlin"><code class="lang-kotlin"><strong>fun calculateTransactionFee() {}
</strong></code></pre>
{% endstep %}

{% step %}
### Sınıf ve Dosya Organizasyonu

Bir sınıf/bileşen bir dosyada yer almalı.

Örneğin, WalletFragment sınıfı sadece WalletFragment.kt dosyasında bulunmalı.

* **Dosya isimlendirme:** Sınıf isimleriyle aynı olmalı.

**Örnek:**

```kotlin
WalletFragment.kt
PriceFilterViewModel.kt
```
{% endstep %}

{% step %}
### Kod Biçimlendirme

* **Tab genişliği:** 4 boşluk kullanılmalı.
* **Maksimum satır uzunluğu:** 100 karakter ile sınırlandırılmalı.
* **Parantez yerleşimi:** Açılış parantezi ({) aynı satırda olmalı.

```kotlin
// Örnek
if (isMarketOpen) {
    fetchMarketData()
}
```
{% endstep %}

{% step %}
### Kotlin Özelliklerinin Kullanımı

* v**al ve var kullanımı:** Varsayılan olarak val kullanılmalı. Yalnızca değişebilir değerler için var tercih edilmeli.

```kotlin
val userName = "btcturk"  // Değişmez
var userBalance = 0.0      // Değişebilir
```

* **when ifadesi:** Uzun if-else blokları yerine kullanılmalı.

```kotlin
when (transactionType) {
    "BUY" -> handleBuy()
    "SELL" -> handleSell()
    else -> handleError()
}
```
{% endstep %}

{% step %}
### Loglama ve Hata Yönetimi

Hatalar net bir şekilde loglanmalı ve kullanıcıya uygun bir mesaj gösterilmeli.
{% endstep %}
{% endstepper %}
