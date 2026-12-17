# OGAYS ilk prototip

## Çalıştırma
1. `index.html` dosyasını Chrome, Safari veya Edge ile açın.
2. Güvenlik ekranından demo alarmı başlatın.
3. Personel ekranına geçin, farklı personelleri seçerek "Bildirimi aldım" teyidi verin.
4. Yönetici panelinde teyit durumlarını ve olay geçmişini görüntüleyin.
5. Olayı yönetici ekranından sonlandırın.

Bu sürüm tek tarayıcı içinde çalışan arayüz/akış prototipidir. Gerçek cihazlara push bildirim, SMS, anons veya çok kullanıcılı veri eşitlemesi yapmaz. Veriler tarayıcı oturumu boyunca bellekte tutulur; kalıcı ve merkezi kayıt değildir.

## Önerilen üretim mimarisi
- Flutter: Android ve iOS uygulaması
- Firebase Authentication: personel hesabı ve rol
- Cloud Firestore: olay, personel, teyit ve denetim kayıtları
- Cloud Functions: yetki kontrollü alarm oluşturma ve bildirim orkestrasyonu
- Firebase Cloud Messaging: mobil push
- SMS sağlayıcısı: yedek SMS (ayrı sözleşme ve maliyet)
- Okul anons sistemi: üretici/API veya yetkili donanım entegrasyonu; otomatik tetikleme ancak kurum onayı ve güvenlik testinden sonra

## Güvenlik ve işletim notları
- Alarm başlatma yalnızca yetkili rollere açık olmalı.
- Alarm sonlandırma, alarm başlatandan ayrı bir yönetici onayı gerektirebilir.
- Teyit, yalnızca bildirimin görüldüğünü ifade etmeli; personelin güvende veya görevini tamamlamış olduğunu göstermemeli.
- Bildirim teslimatı, uygulamanın ekranda görünmesi ve personelin teyidi ayrı durumlar olarak izlenmeli.
- Push tek başına kritik haberleşme kanalı sayılmamalı; SMS/anons yedekleri, internet/elektrik kesintisi senaryoları ve tatbikatlar test edilmeli.
- Gerçek olaylarda uygulama, okulun onaylı acil durum planının ve 112 prosedürlerinin yerine geçmez.
- KVKK kapsamında asgari veri toplanmalı; erişim, saklama süresi, loglama ve aydınlatma süreçleri kurum tarafından belirlenmeli.
