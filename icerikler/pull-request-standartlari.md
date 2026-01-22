---
description: >-
  BtcTurk Android projelerinde pull request (PR) süreçlerini düzenlemek ve ekip
  içi iş birliğini kolaylaştırmak için belirlenen standartları içerir.
icon: network-wired
---

# Pull Request Standartları

<figure><img src="../.gitbook/assets/maxresdefault (1).jpg" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
### Kod Açıklamaları (KDoc)

KDoc, Kotlin'de kodun işlevini açıklamak için kullanılan resmi dokümantasyon standardıdır. PR'lerde kod açıklamalarının eksiksiz olması, ekibin diğer üyelerinin kodu daha iyi anlamasını sağlar.

* **KDoc Nerelerde Kullanılmalı?**
  * **Fonksiyonlar:** Her fonksiyonun ne yaptığı, parametreleri ve dönüş değeri açıklanmalı.
  * **Sınıflar ve Nesneler:** Sınıfın amacı ve kullanım şekli belirtilmeli.
  * **Değişkenler ve Özellikler:** Özellikle public olan değişkenlerin neyi temsil ettiği açıklanmalı.

```kotlin
/**
 * Kullanıcı bilgilerini temsil eden bir model.
 *
 * @property userId Kullanıcının benzersiz kimliği.
 * @property userName Kullanıcının adı.
 * @property walletBalance Kullanıcının cüzdanındaki bakiye.
 */
data class UserModel(
    val userId: String,
    val userName: String,
    val walletBalance: Double
)

/**
 * Kullanıcının cüzdan bakiyesini günceller.
 *
 * @param userId Kullanıcının kimliği.
 * @param newBalance Yeni bakiye miktarı.
 * @return Güncelleme başarılı ise true, aksi halde false.
 */
fun updateWalletBalance(userId: String, newBalance: Double):
Boolean {
    // İşlem mantığı
    return true
}
```
{% endstep %}

{% step %}
### Lint ve Format Kontrolü

Kodun temiz ve standart bir formatta tutulması, ekibin genel üretkenliğini artırır. Kotlin Linting ve Formatting araçları, kodun belirli kurallara uygun olmasını sağlar.

**Lint ve Format Kontrolü Neden Önemli?**

* Kod standardizasyonu sağlar.
* PR'lerde zaman kaybını önler.
* Okunabilirliği artırır.
* Potansiyel hataları erkenden yakalar.

**Manuel Kontrol Yerine Otomasyon**

Lint ve format kontrolünü manuel yapmak yerine, otomasyon araçları kullanarak CI/CD süreçlerine entegre edilmelidir.
{% endstep %}

{% step %}
### Önerilen Araçlar

* Ktlint, Kotlin kodunu formatlamak ve temiz bir standart sağlamak için en çok kullanılan araçtır.

**Kullanım:**

```kotlin
./gradlew ktlintCheck
./gradlew ktlintFormat
```

* Detekt, Kotlin kodunda potansiyel hataları ve kod\
  kokularını bulmak için kullanılır.

**Kullanım:**

```kotlin
./gradlew detekt
```
{% endstep %}

{% step %}
### PR Açarken Dikkat Edilecekler

* **Kod Açıklamaları:** KDoc eklenmeli.
* **Lint ve Format:** ktlintCheck ve detekt sonuçları\
  temiz olmalı.
* **Commit Mesajları:** Açıklayıcı ve net olmalı.
{% endstep %}
{% endstepper %}
