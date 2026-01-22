---
description: >-
  BtcTurk Android projelerinde, Gitflow akışlarının standardını belirlemek,
  geliştirme sürecinin daha düzenli, anlaşılır ve etkin bir şekilde
  yönetilmesini sağlar.
icon: code-pull-request
---

# Gitflow Akışları

<figure><img src="../.gitbook/assets/maxresdefault (2).jpg" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
### Branch Yapıları

* **`master`**
  * **Amacı**: Yayındaki stabil kodun bulunduğu ana branch.
  * **Kurallar**:
    * Doğrudan commit/push yapılmaz.
    * Sadece onaylı **release branch**'lerden merge edilir.
* **`release`**
  * **Amacı**: Yayın öncesinde test edilen ve stabil hale getirilen sürüm kodları.
  * **Kurallar**:
    * Doğrudan commit veya push **yapılamaz**.
    * Merge işlemleri için **Ekipten 1 kişinin** onayı gereklidir.
* **Feature Branch (`feature/`)**
  * **Amacı**: Yeni özellik geliştirmeleri.
  * **Branch İsmi Örneği**: `feature/TL-1234-add-login-page`
  * **Kurallar**:
    * `master` branch’inden oluşturulur ve tamamlanınca `release` branch’ine merge edilir.
    * Kodlar mutlaka PR üzerinden gözden geçirilir.(Ekipten en az 1 kişinin onayı gerekli)
* **Bugfix Branch (`bug/`)**
  * **Amacı**: Mevcut hataların düzeltilmesi.
  * **Branch İsmi Örneği**: `bug/TL-9999-route-wallet`
  * **Kurallar**:
    * Hata düzeltmesi **kritikse (regresyon sürecinde karşılaşıldıysa)**, doğrudan **`release`** branch’inden oluşturulur.
    * Tamamlandıktan sonra  ilgili `release` branchine merge edilir.(Ekipten en az 1 kişinin onayı gerekli)
* **Draft Branch (`draft/`)**
  * **Amacı**: Yarıda kalan veya deneme amaçlı yapılan geliştirmeler.
  * **Branch İsmi Örneği**: `draft/TL-5678-early-design`
  * **Kurallar**:
    * Tamamlandıktan sonra gerekirse `feature` branch'ine dönüştürülür.
{% endstep %}

{% step %}
### Gitglow Kuralları ve PR Süreçleri

**Branch İsimlendirme Standartları**

* Branch adları, **açıklayıcı ve takip edilebilir** olmalıdır.
* Format: `<type>/TL-<Jira ID>-<kısa açıklama>`
* Örnek:
  * `feature/TL-1010-create-dashboard`
  * `bug/TL-9999-fix-login-crash`



**Pull Request (PR) Süreci**

* Her branch, hedef release branch’e PR ile merge edilir.
* PR oluşturulmadan önce şunlar kontrol edilmelidir:
  * Kodlar test edilmiş olmalı.
  * Linter ve formatter kontrollerinden geçmeli.
* PR Açıklaması:
  * JIRA ticket’ine bağlantı.
  * Değişikliklerin kısa özeti.

**Onay Süreci**

* **release** branch’ine merge için ekipten 1 kişinin onayı zorunludur.
* Diğer branch'lerde minimum 1 kod inceleme onayı gerekir.
{% endstep %}

{% step %}
### Özet Akış Diyagramı

1. Yeni geliştirme:
   * `feature/TL-1234-add-login-page` → PR → `release`
2. Hata düzeltmesi:
   * Kritik değilse: `bug/TL-9999-route-wallet` → PR → `release`
   * Kritikse: `release` → `bug/TL-9999-route-wallet` → PR → `release`
3. Yayın:
   * `release/TL-20240101-version-2.0` → Test → PR → `master`

Bu akışlar ve kurallar, hem kod kalitesini artırmayı hem de ekip içi iletişim ve iş birliğini güçlendirmeyi hedefler.
{% endstep %}
{% endstepper %}
