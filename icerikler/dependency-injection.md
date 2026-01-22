---
description: >-
  BtcTurk Android projelerinde bağımlılık yönetimini kolaylaştırmak ve modüler
  bir mimari sağlamak için kullanılan Dependency Injection (DI) yaklaşımını
  içerir.
icon: virus-covid
---

# Dependency Injection

<figure><img src="../.gitbook/assets/Dependency_Injection.png" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
### Hilt Temelleri

*   Hilt, modüller (Modules), kapsama alanları (Scopes),\
    bileşenler (Components) ve bağımlılık grafiği\
    oluşturma mantığıyla çalışır.

    **Temel anotasyonlar:**

    * **@HiltAndroidApp:** Uygulama sınıfında Hilt'i başlatır.
    * **@HiltViewModel:** ViewModel sınıflarında Hilt'e bağımlılık enjeksiyonu yapar.
    * **@Inject:** Hilt'in bağımlılıkları oluşturmak için kullandığı anotasyon.
    * **@Provides:** Modüllerde bağımlılıkların nasıl sağlanacağını belirtir.
    * **@Singleton:** Tek bir örneğin kullanılmasını sağlar.
{% endstep %}

{% step %}
### Hilt ile Uygulama Kurulumu

* build.gradle dosyasında gerekli bağımlılıkları ekleyin:

```kotlin
plugins { // build.gradle (Project)
    id 'com.android.application'
    id 'kotlin-android'
    id 'kotlin-kapt'
    id 'dagger.hilt.android.plugin'
}

dependencies { // build.gradle (Module)
    implementation "com.google.dagger:hilt-android:2.50"
    kapt "com.google.dagger:hilt-compiler:2.50"
}
```

* Hilt'i Uygulama Sınıfında Başlatma

```kotlin
@HiltAndroidApp
class CryptoApp : Application()
```

* Hilt ile ViewModel'ler @HiltViewModel ile işaretlenmeli ve bağımlılıklar @Inject edilmelidir.

```kotlin
@HiltViewModel
class WalletViewModel @Inject constructor(
    private val repository: CryptoRepository,
    private val preferencesManager:PreferencesManager
) : ViewModel() {
    val walletBalance = MutableLiveData<Double>()
    fun loadWalletBalance() {
        walletBalance.value = repository.getWalletBalance()
    }
}
```

* Fragment'te ViewModel kullanımı için hiltViewModel() yardımıyla Hilt'in oluşturduğu ViewModel örneği alınır.

```kotlin
@Composable
fun WalletScreen(
    viewModel: WalletViewModel = hiltViewModel()
) {
    val walletBalance by viewModel.walletBalance.observeAsState(0.0)
    Text("Balance: $walletBalance USD")
}
```

* Modüller ile bağımlılıkları Hilt'e tanıtmak için @Module ve @Provides anotasyonları kullanılır.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    @Provides
    @Singleton
    fun provideCryptoRepository(apiService: CryptoApiService): CryptoRepository {
        return CryptoRepositoryImpl(apiService)
    }

    @Provides
    @Singleton
    fun provideApiService(): CryptoApiService {
        return Retrofit.Builder()
            .baseUrl(BASE_API)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(CryptoApiService::class.java)
    }
}
```

* Hilt ile her bileşen için bir kapsam tanımlanabilir:
  * **SingletonComponent:** Tüm uygulama boyunca tek bir örnek.
  * **ActivityRetainedComponent:** Activity'nin yaşam döngüsü boyunca tek bir örnek.
  * **ViewModelComponent:** ViewModel'in yaşam döngüsü boyunca tek bir örnek.

```kotlin
@Module
@InstallIn(ViewModelComponent::class)
object ViewModelModule {

    @Provides
    fun provideFormatter(): CurrencyFormatter {
        return CurrencyFormatter()
    }
}
```
{% endstep %}

{% step %}
### Common Mistakes ve İpuçları

* Bağımlılık döngülerine dikkat edin: Bağımlılıkları tanımlarken bağımlılık döngülerinden kaçının.
* Kapsama alanına dikkat edin: Yanlış kapsama alanı seçimi performans sorunlarına neden olabilir.
* Interface kullanımını tercih edin: Sınıflar yerine Interface kullanarak bağımlılıkları test edilebilir hale getirin.
{% endstep %}
{% endstepper %}

