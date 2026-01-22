# Compose Test ID Kullanımı

Jetpack Compose ile UI otomasyon testleri yaparken, bileşenlere test ID atamak için **testId** adlı ortak bir `Modifier` extension fonksiyonu kullanıyoruz.

#### Kullanım

Bu extension, **`Modifier.semantics`** API'sini kullanarak her bileşene test etiketini (`testTag`) atar ve **`testTagsAsResourceId`** değerini **true** yaparak, bu ID'lerin otomasyon testlerinde görünmesini sağlar:

```
OptIn(ExperimentalComposeUiApi::class) fun Modifier.testId(id: String)
    : Modifier {
  return this.semantics { testTagsAsResourceId = true testTag = id }
}
```

Bu fonksiyon sayesinde, her bir Compose bileşeni için test ID'leri tanımlanabilir ve testler sırasında kolayca erişilebilir hale gelir.

#### Örnek

Aşağıdaki gibi bir bileşende test ID kullanımını görebilirsiniz:

```
@Composable fun USDFundingHeaderTexts(title : String, subTitle : String, ) {
  Text(modifier = Modifier.fillMaxWidth().testId(
           USDFundingHeaderTextsTestTags.HEADER_TITLE),
       text = title,
       style = BtcTurkInvestTheme.typography.title02.SemiBold.textStyle,
       color = BtcTurkInvestTheme.colors.textFocus.color, )

      Text(
          modifier = Modifier.fillMaxWidth()
                         .padding(top = 8.dp, bottom = 24.dp)
                         .testId(USDFundingHeaderTextsTestTags.HEADER_SUBTITLE),
          text = subTitle,
          style = BtcTurkInvestTheme.typography.callOut.Regular.textStyle,
          color = BtcTurkInvestTheme.colors.textSecondary.color, )
}
```

Burada **`USDFundingHeaderTextsTestTags`** nesnesi, test ID'leri merkezi bir noktadan yönetmek için kullanılmıştır:

```
 USDFundingHeaderTextsTestTags {
  const val HEADER_TITLE = "header_title_text" 
  const val HEADER_SUBTITLE = "header_subtitle_text" 
  }
```

Bu yöntem sayesinde, testlerde **Compose UI bileşenleri için ID'ler tutarlı bir şekilde yönetilebilir** ve otomasyon testlerinde bu ID'ler kullanılarak bileşenler kolayca seçilebilir.

**Ortak Test Etiketleri**

Ortak bileşenler için test etiketlerini merkezi bir noktadan yönetmek amacıyla CommonTestTags nesnesini kullanıyoruz:

```
package com.btcturk.invest.ui.common

object CommonTestTags {
    const val BACK_BUTTON = "back_button"
}
```

Bu yapı, uygulamadaki geri butonu gibi ortak bileşenler için test ID'lerini tanımlayarak testlerde tekrar kullanılabilirliği artırır.
