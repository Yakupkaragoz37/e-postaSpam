# Spam Tespit Sistemi Karar Kuralları

## Amaç
Bu dosyada, yapay zekâ destekli spam tespit sisteminin e-postaları hangi kurallara göre sınıflandıracağı açıklanmaktadır.

## Karar Kuralları

Sistem, her e-posta için bir spam olasılığı yüzdesi belirler. Bu yüzdeye göre aşağıdaki kararlar uygulanır:

| Spam Olasılığı | Sistem Kararı | Açıklama |
|---|---|---|
| %80 – %100 | Spam olarak işaretle | E-posta yüksek olasılıkla spamdır. |
| %50 – %79 | İnsan kontrolüne gönder | Karar vermek için ek inceleme gerekir. |
| %0 – %49 | Gelen kutusunda bırak | E-posta düşük olasılıkla spamdır. |

## Örnek E-posta Kararları

| E-posta | Spam Olasılığı | Karar |
|---|---:|---|
| E-posta A | %95 | Spam olarak işaretle |
| E-posta B | %72 | İnsan kontrolüne gönder |
| E-posta C | %42 | Gelen kutusunda bırak |
| E-posta D | %15 | Gelen kutusunda bırak |
| E-posta E | %83 | Spam olarak işaretle |

## Kuralların Değerlendirilmesi

- Spam olasılığı yüksek olan e-postalar doğrudan spam klasörüne gönderilir.
- Emin olunamayan e-postalar insan kontrolüne bırakılır.
- Spam olasılığı düşük olan e-postalar gelen kutusunda tutulur.
- Sistem karar verirken yalnızca yüzdeye değil, e-postanın içeriğine ve şüpheli işaretlerine de dikkat etmelidir.

## Sonuç

Bu karar kuralları, spam e-postaların daha kolay ayırt edilmesini sağlar. İnsan kontrolü seçeneği sayesinde önemli e-postaların yanlışlıkla spam olarak işaretlenmesi riski azaltılır. Yapay zekânın verdiği kararlar her zaman kesin doğru kabul edilmemelidir.
