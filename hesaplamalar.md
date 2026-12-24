# Hesaplamalar

## Verilen Veri Tablosu

| E-posta Türü | Spam Olarak İşaretlenen | Spam Olarak İşaretlenmeyen | Toplam |
|---|---:|---:|---:|
| Gerçek spam | 30 | 10 | 40 |
| Normal e-posta | 16 | 144 | 160 |
| **Toplam** | **46** | **154** | **200** |

## 1. Rastgele Seçilen Bir E-postanın Spam Olma Olasılığı

Toplam e-posta sayısı 200, gerçek spam e-posta sayısı 40'tır.

**Formül:**

P(Spam) = Gerçek spam sayısı / Toplam e-posta sayısı

**İşlem:**

P(Spam) = 40 / 200 = 0,20

0,20 × 100 = %20

**Sonuç:** Rastgele seçilen bir e-postanın gerçek spam olma olasılığı %20'dir.

## 2. Gerçek Bir Spam E-postanın Sistem Tarafından Spam Olarak İşaretlenme Olasılığı

Gerçek spam e-posta sayısı 40, sistem tarafından doğru şekilde spam olarak işaretlenen e-posta sayısı 30'dur.

**Formül:**

P = Doğru tespit edilen spam sayısı / Gerçek spam sayısı

**İşlem:**

P = 30 / 40 = 0,75

0,75 × 100 = %75

**Sonuç:** Sistem gerçek spam e-postaların %75'ini doğru şekilde tespit etmiştir. Bu ölçüme Duyarlılık (Recall) denir.

## 3. Normal Bir E-postanın Yanlışlıkla Spam Olarak İşaretlenme Olasılığı

Normal e-posta sayısı 160, yanlışlıkla spam olarak işaretlenen normal e-posta sayısı 16'dır.

**Formül:**

P = Yanlışlıkla spam işaretlenen normal e-posta sayısı / Toplam normal e-posta sayısı

**İşlem:**

P = 16 / 160 = 0,10

0,10 × 100 = %10

**Sonuç:** Normal e-postaların %10'u sistem tarafından yanlışlıkla spam olarak işaretlenmiştir. Bu hata türüne Yanlış Pozitif (False Positive) denir.

## 4. Spam Olarak İşaretlenen Bir E-postanın Gerçekten Spam Olma Olasılığı

Sistem tarafından spam olarak işaretlenen toplam e-posta sayısı 46, bunlardan gerçekten spam olanların sayısı 30'dur.

**Formül:**

P = Gerçek spam olarak tespit edilen e-posta sayısı / Spam olarak işaretlenen toplam e-posta sayısı

**İşlem:**

P = 30 / 46 = 0,65217

0,65217 × 100 ≈ %65,2

**Sonuç:** Sistem tarafından spam olarak işaretlenen e-postaların yaklaşık %65,2'si gerçekten spamdir. Bu ölçüme Kesinlik (Precision) denir.

## 5. Genel Değerlendirme

Yapılan hesaplamalara göre sistem gerçek spam e-postaların %75'ini doğru şekilde tespit etmiştir. Normal e-postaların %10'unu ise yanlışlıkla spam olarak işaretlemiştir.

Spam olarak işaretlenen e-postaların yaklaşık %65,2'sinin gerçekten spam olduğu görülmüştür.

Bu sonuçlar sistemin spam tespitinde başarılı olduğunu ancak bazı hatalı kararlar verdiğini göstermektedir. Özellikle normal e-postaların yanlışlıkla spam klasörüne gönderilmesini önlemek için sistemin geliştirilmesi ve gerektiğinde insan kontrolünün kullanılması önemlidir.
