# 30 Cüz Hatim Takip (Android başlangıç projesi)

## Özellikler
- Tek Android telefonda yerel kayıt (internet gerekmez).
- En fazla 30 kişi ekleme ve silme.
- Cüzler haftalık döngüyle kayar: her yeni hafta her kişi bir sonraki cüzü alır.
- Okunan cüzleri işaretleme.
- Haftalık dağıtımı gerçek `.xlsx` Excel dosyası olarak dışa aktarma.

## İlk hafta
Uygulama ilk açıldığında başlangıç tarihi olarak bugünün Perşembe günü değilse bir sonraki Perşembe seçilir; Perşembe ise bugünü seçer.

## APK oluşturma
1. Android Studio'yu bilgisayara kurun.
2. Bu ZIP dosyasını açın ve `HatimTakip` klasörünü Android Studio ile açın.
3. Gradle senkronizasyonunu tamamlayın.
4. Build > Build Bundle(s) / APK(s) > Build APK(s) seçin.

Not: Bu paket Android Studio kaynak projesidir; doğrudan kurulabilir APK değildir.
