# NULL Deneyi

## Deney 1
* **Tahminim:** `COUNT(*)` tüm 8 satırı sayacağı için 8, `COUNT(phone)` ise yalnızca boş olmayan telefonları sayacağı için 5 çıkacaktır.
* **Sonuç:** `count`: 8, `count`: 5
* **Yorum:** Tahminim tuttu. `COUNT(*)` satır sayısını verirken `COUNT(phone)` `NULL` değerleri yok sayar; bu nedenle telefon numarası olmayan 3 müşteri sayımın dışında kaldı.

## Deney 2
* **Tahminim:** `AVG(age)` dolu 6 kişinin yaş ortalamasını (yaklaşık 20.17) verirken, `SUM(age) / COUNT(*)` toplam yaşı (121) tüm 8 kişiye böleceği için daha düşük bir sayı (15.125 veya tamsayı bölmesiyle 15) verecektir.
* **Sonuç:** `avg`: 20.1666666666666667, `?column?`: 15
* **Yorum:** Tahminim büyük ölçüde tuttu; `AVG(age)` `NULL` yaşları atlayarak yaklaşık 20.17 üretti. `SUM(age) / COUNT(*)` ise paydayı 8 aldı ve iki tamsayının (`integer`) bölünmesi nedeniyle sonuç 15 göründü.
