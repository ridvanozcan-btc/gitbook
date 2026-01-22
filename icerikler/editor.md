---
description: BtcTurk Android uygulamalarında kullanılan mimari yapılandırmayı içerir.
icon: reflect-both
---

# Proje Yapılandırması

<figure><img src="../.gitbook/assets/unnamed (1).png" alt=""><figcaption></figcaption></figure>

### Paketleme Standardı

`├── ui`

`├── data`

`│ ├── model`

`│ ├── repository`

`├── domain`

`│ ├── usecase`

`│ ├── mapper`

`├── di`

`├── utils`

### Katmanlı Mimari

{% stepper %}
{% step %}
### Ui Paketi (Kullanıcı Arayüzü)

Bu paket, uygulamanın görsel katmanını içerir. Jetpack Compose ile oluşturulan ekranlar, bileşenler ve temalar burada yer alır.

* **Screen (Ekranlar):** Her bir ekran, kendi Composable fonksiyonlarını içerir. Örneğin, LoginScreen, ProfileScreen.
* **Components (Bileşenler):** Uygulamanın ortak kullanılan arayüz parçaları. Örneğin, bir Button, Toolbar, veya LoadingIndicator.
* **Theme:** Uygulamanın renk, yazı tipi ve stil ayarları (Compose'da MaterialTheme ile). Örneğin: Color.kt: Renk paleti, Typography.kt: Yazı stili ayarları, Shapes.kt: Buton gibi öğelerin köşe kesimleri vb.

**Örnek Yapı:**

`├── theme`

`│ ├── Color.kt`

`│ ├── Typography.kt`

`│ ├── Shape.kt`

`├── components`

`│ ├── AppButton.kt`

`│ ├── AppTopBar.kt`

`├── screens`

`│ ├── HomeScreen.kt`

`│ ├── DetailScreen.kt`


{% endstep %}

{% step %}
### Data Paketi (Veri Katmanı)&#x20;

Bu paket, uygulamanın remote veya local db den veri alıp/verdiği kısmıdır. Örneğin, API istekleri, Room veritabanı işlemleri ve modellemeler.

* **Model:** API veya veritabanından gelen/verilen veriler için kullanılan veri sınıfları. (Örn: User, Post).Genelde data sınıfları (data class) olarak yazılır.
* **Repository:** Verilerin kaynağıyla iletişim kurar. Bu katman, ViewModel'e veri sağlamak için API, veritabanı veya önbellek gibi kaynaklardan veri çeker.

{% code fullWidth="false" %}
```kotlin
class MarketRepository(private val apiService: ApiService) {
           suspend fun getCoins(): List<Coin> {
               return apiService.getCoins()
            }
 }
```
{% endcode %}

* **API:** Retrofit veya başka bir HTTP istemcisiyle çalışan servisler.

<pre class="language-kotlin"><code class="lang-kotlin"><strong>interface ApiService {
</strong>    @GET("/coins")
    suspend fun getCoins(): List&#x3C;CoinApiModel>
}
</code></pre>

**Örnek Yapı:**

`├── model`

`│ ├── Coin.kt`

`│ ├── Wallet.kt`

`├── repository`

`│ ├── MarketRepository.kt`

`│ ├── WalletRepository.kt`

`├── api`

`│ ├── ApiService.kt`

`│ ├── RetrofitClient.kt`
{% endstep %}

{% step %}
### Domain Paketi (İş Mantığı)

Temel iş kuralları ve senaryolar burada yer alır.

* **UseCase (Kullanım Senaryoları):** Uygulamanın iş mantığını temsil eden fonksiyonlar.

```kotlin
class GetCoinPricesUseCase(private val marketRepository: MarketRepository) {
    suspend operator fun invoke(): List<Coin> {
        return marketRepository.getCoins()
    }
}

class CalculatePortfolioValueUseCase(private val walletRepository: WalletRepository) {
    suspend operator fun invoke(): Double {
        val wallet = walletRepository.getWallet()
        return wallet.sumOf { it.valueInUsd }
    }
}
```

* **Mapper:** API veya veritabanı verilerini UI için dönüştürmek.

```kotlin
fun CoinDto.toDomainModel(): Coin {
              return Coin(
                   id = this.id,
                   name = this.name,
                   symbol = this.symbol,
                   price = this.price,
                   changePercentage = this.changePercentage
               )
}
```

**Örnek Yapı:**

`├── usecase`

`│ ├── GetCoinPricesUseCase.kt`

`│ ├── CalculatePortfolioValueUseCase.kt`

`├── mapper`

`│ ├── CoinMapper.kt`
{% endstep %}

{% step %}
### Dİ Paketi (Bağımlılık Enjeksiyonu)

Uygulamada kullanılan bağımlılıkları (örneğin, ApiService, Repository nesneleri) sağlar.

* **Hilt Modülleri:** API servislerini, repository sınıflarını ve diğer bağımlılıkları yönetir.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object AppModule {
    @Provides
    fun provideApiService(): ApiService {
        return Retrofit.Builder()
            .baseUrl(BASE_URL)
            .build()
            .create(ApiService::class.java)
    }
}
```
{% endstep %}

{% step %}
### Utils Paketi (Yardımcı Sınıflar ve Fonksiyonlar)

Tekrar kullanılan genel işlevler ve sabitler burada yer alır.

* **Extensions:** Kripto para ile ilgili uzantı fonksiyonları.

```kotlin
fun Double.formatAsCurrency(): String {
    return "$${"%.2f".format(this)}"
}
```

* **Constants:** Uygulamanın sabit değerleri. Örneğin, API anahtarları veya URL’ler.

```kotlin
object Constants {
    const val BASE_URL = "https://api.btcturk.com"
}
```

**Örnek Yapı:**

`├── Extensions.kt`

`├── Constants.kt`

`├── DateHelper.kt`

**Tam Yapı:**

`com.btcturk.app`

`├── ui`

`│ ├── theme`

`│ ├── components`

`│ ├── screens`

`├── data`

`│ ├── model`

`│ ├── repository`

`│ ├── api`

`├── domain`

`│ ├── usecase`

`│ ├── mapper`

`├── di`

`├── utils`
{% endstep %}
{% endstepper %}
