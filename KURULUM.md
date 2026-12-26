# Aurelia Planner kurulumu

Her adım ücretsizdir. Kart bilgisi isteyen bir ekran çıkarsa dur, bu kurulum için gerekmez.

## 1. Uygulamayı adresine koy (GitHub Pages)
1. github.com üzerinde yeni bir **Public** depo aç (ör. `cam-bahce`).
   Kullanıcı adın adreste görünür; istemezsen adını içermeyen bir kullanıcı adı seç.
2. "uploading an existing file" bağlantısına bas, bu klasördeki tüm dosyaları sürükle, kaydet.
3. Settings > Pages > Branch: `main`, klasör `/ (root)` seç, Save.
4. Birkaç dakika sonra adresin hazır olur: `https://KULLANICI-ADIN.github.io/cam-bahce/`

Bu depoya yalnızca uygulamanın dosyaları konur. Kimsenin kaydı buraya gitmez.
**Yedek (JSON) dosyanı bu depoya yükleme**, içinde kişisel kayıtların olur.

## 2. Telefona ekle (sen ve arkadaşların)
- **iPhone:** adresi Safari'de aç, Paylaş > Ana Ekrana Ekle.
- **Android:** adresi Chrome'da aç, menü > Ana ekrana ekle / Uygulamayı yükle.

İlk açılıştan sonra internetsiz de çalışır.

## 3. Google Takvim (isteğe bağlı, yalnızca sen, bir kez)
Google ekranlarının adları zamanla değişebilir.
1. console.cloud.google.com adresinde yeni bir proje aç. Ücretli deneme teklifini kabul etme.
2. APIs & Services > Library: **Google Calendar API**'yi etkinleştir.
3. Google Auth Platform: uygulama adını ve e-postanı yaz, kullanıcı türü **External**.
4. Audience: **Publish app** seçeneğini kullan. Böylece e-posta listesi gerekmez.
   Doğrulanmamış uygulama olarak en fazla 100 kişi bağlanabilir ve ilk bağlanışta uyarı ekranı çıkar.
   Google ek bilgi isterse Testing'de bırakıp arkadaşlarının Gmail adreslerini Test users'a ekle.
5. Clients > Create client > **Web application**.
   Authorized JavaScript origins: `https://KULLANICI-ADIN.github.io` (sonunda / olmadan).
6. Sana verdiği **Client ID**'yi (`...apps.googleusercontent.com`) Claude'a gönder. Bu kimlik gizli değildir.
   **Client secret'i kimseyle paylaşma**, uygulama onu kullanmaz.

## Yeni sürüm gelince
Aynı depoya yeni dosyaları yükle, eskilerin üzerine yazılsın. Kayıtlar silinmez.
Yine de önce Ayarlar > JSON olarak dışa aktar ile yedek al.
