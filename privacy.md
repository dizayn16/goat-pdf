---
title: Gizlilik Politikası · Privacy Policy
permalink: /privacy/
---

[Türkçe](#turkce) · [English](#english)

## GOAT PDF Gizlilik Politikası {#turkce}

Yürürlük: 25 Aralık 2026

Bu politika, GOAT PDF uygulamasında ("Uygulama") kişisel verilerin nasıl işlendiğini anlatır. Uygulamayı Kemal Ansar geliştirir ve yayımlar; veri sorumlusu odur. Politikadaki "biz", GOAT PDF'i anlatır. İletişim: [wp@dizayn16.com.tr](mailto:wp@dizayn16.com.tr)

### Kısaca
- **Belgeleriniz telefonunuzda kalır.** Açma, düzenleme, dönüştürme, tarama ve metin tanıma telefonunuzda yapılır. Belgeleriniz sunucularımıza yüklenmez, biz göremeyiz.
- **AI yalnızca izin verirseniz çalışır.** Bir AI özelliğini kullandığınızda yanıt için gereken metin, sunucumuz üzerinden Claude yapay zekâ modelinin şirketi Anthropic'e gönderilir. Sunucumuz bu metni ve yanıtı saklamaz.
- **Hesap yok.** Uygulama ad, e-posta ya da telefon numarası istemez.
- **Reklam yok.** Uygulama reklam göstermez, sizi başka uygulamalarda izlemez ve reklam kimliğini okumaz.
- **Bu politika 1.1.0 ve sonraki sürümler içindir.** Uygulama'yı henüz güncellemediyseniz [1.0.0 sürümü](#eski-surum) bölümüne de bakın.

### 1. İşlenen veriler ve amaçları

**a) Belgeler ve dosyalar.** Uygulama'ya eklediğiniz dosyalar telefonunuzdaki uygulama alanında saklanır. Aramada kullanılan dizin ve anlama göre arama modeli de telefonda çalışır. Bu veriler cihazınızdan çıkmaz ve uygulamayla birlikte silinir.

**b) AI özellikleri** (özet, belgeye soru, seçili metinle işlemler, veri çıkarma, ad ve etiket önerisi, çeviri). İlk kullanımda neyin ve kime (Anthropic) gönderildiğini anlatan bir izin ekranı gösterilir; izin vermeden hiçbir şey gönderilmez. İzin verirseniz:
- Belgenin metni (dosyanın kendisi değil), seçtiğiniz metin ve yazdığınız soru sunucumuza gönderilir. Taranmış sayfaların metni önce telefonda tanınır.
- Sunucumuz metni yanıt üretmesi için AI hizmet sağlayıcısına iletir ve yanıtı size döndürür.
- Sunucumuz metni ve yanıtı saklamaz. Kayıtlarında yalnızca istek bilgileri tutulur: anonim kullanıcı kimliği, hangi özellik, metin uzunluğu, kullanılan model, süre.
- AI hizmet sağlayıcısı (Anthropic) API verileriyle model eğitmez. Kendi politikasına göre API girdilerini ve çıktılarını 30 gün içinde siler. Kullanım politikasını ihlal ettiği için işaretlenen içeriği daha uzun, en çok 2 yıl saklayabilir.
- AI haklarını uygulamak ve maliyeti izlemek için anonim kullanıcı kimliğinizle sayaçlar tutulur: istek sayısı ve kullanılan miktar. Sayaçlar son değişikliklerinden 90 gün sonra silinir.
- Bir AI yanıtını bildirirseniz nedenini, yorumunuzu ve göndermeyi seçtiyseniz yanıtı 90 gün saklarız. Bunu yanıtları iyileştirmek ve kötüye kullanımı incelemek için yaparız. Belgenin metni bildirimle gönderilmez.

İzni Ayarlar > Yapay zekâ özellikleri'nden geri alabilirsiniz.
Hukuki sebep: açık rızanız (KVKK m. 5/1; GDPR m. 6/1-a).

**c) Anonim kullanıcı kimliği ve uygulamanın doğrulanması.** AI ve satın alma özellikleri için Firebase Authentication'da size anonim bir kimlik oluşturulur. Bu kimlik ad ya da e-posta içermez. İsteklerin gerçekten Uygulama'dan geldiğini doğrulamak için Firebase App Check kullanılır: Android'de Play Integrity, iOS'ta App Attest ve DeviceCheck.
Amaç: AI haklarını uygulamak, Premium'u tanımak, kötüye kullanımı önlemek.
Hukuki sebep: sözleşmenin ifası ve meşru menfaat (KVKK m. 5/2-c ve f; GDPR m. 6/1-b ve f).

**d) Satın almalar.** Premium, App Store ya da Google Play üzerinden satın alınır; ödeme bilgileriniz bize gelmez. Satın almayı doğrulamak ve cihazlar arasında geri yüklemek için RevenueCat kullanılır. RevenueCat'e satın alma geçmişiniz (denemede olup olmadığınız dahil) ve anonim kullanıcı kimliğiniz gider.
Android'de bir Premium kodu kullanırsanız Premium yine RevenueCat üzerinden verilir. Aynı kodun ikinci kez kullanılmaması için sunucumuz kodu kullandığınızı anonim kullanıcı kimliğiniz ve tarihle, kodun süresi bitene kadar saklar. Kodların tahmin edilmesini önlemek için yanlış kod denemeleri iki gün tutulur.
Hukuki sebep: sözleşmenin ifası.

**e) Kullanım istatistikleri (Google Analytics for Firebase).** Uygulamanın hangi ekranlarının ve araçlarının kullanıldığını, araçların başarısını ve süresini ölçeriz. Bu ölçüm belge adı, belge metni ya da dosya yolu içermez. Firebase ayrıca cihaz bilgilerini (model, işletim sistemi, dil), bir uygulama örneği kimliğini ve IP adresinden çıkarılan yaklaşık konumu işler. Reklam kimliğiniz okunmaz.
Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre'de istatistikler başta kapalıdır; ancak Ayarlar > Gizlilik'ten açarsanız gönderilir. Başka yerlerde aynı yerden kapatabilirsiniz.
Hukuki sebep: meşru menfaat; onay gereken yerde açık rıza.

**f) Çökme raporları (Firebase Crashlytics).** Uygulama çökerse ya da beklenmeyen bir hata olursa teknik bir rapor gönderilir. Rapor hatanın ayrıntılarını, cihaz modelini, işletim sistemini, bellek ve disk durumunu ve bir kurulum kimliğini içerir; belge içeriği içermez.
Ayarlar > Gizlilik'ten kapatabilirsiniz.
Hukuki sebep: meşru menfaat.

**g) Uygulama ayarları (Firebase Remote Config).** Uygulamanın bazı ayarları, örneğin hangi araçların abonelik istediği, sunucudan alınır. Bunun için bir kurulum kimliği kullanılır.

**h) Metin tanıma ve belge tarayıcı (Android).** Android'de metin tanıma ve belge tarayıcı, Google'ın ML Kit'iyle telefonda çalışır. Görüntüler ve tanınan metin Google'a gönderilmez. ML Kit, özelliklerin nasıl çalıştığını ölçmek için Google'a kullanım ve tanılama bilgileri gönderir: cihaz bilgisi, uygulama sürümü, gecikme, hata kodları ve bir kurulum kimliği. iOS'ta Apple'ın telefondaki araçları kullanılır; bunlar veri göndermez.

### 2. Verilerin aktarıldığı taraflar
Veriler yalnızca yukarıdaki amaçlarla, bizim adımıza hizmet veren şu sağlayıcılara aktarılır:
- **Google:** Firebase (sunucu, kimlik, istatistik, çökme raporları, ayarlar) ve ML Kit (Android'de metin tanıma ölçümleri).
- **AI hizmet sağlayıcısı:** Anthropic, PBC (ABD).
- **RevenueCat:** satın almalar ve Premium kodları.
- **Apple ve Google:** mağaza satın almaları, kendi koşullarıyla.

Bu sağlayıcılar verileri bizimle yaptıkları sözleşmeler ve veri işleme şartları gereği yalnızca bu amaçlarla işler ve bu politikada anlatılanla aynı ya da eşdeğer düzeyde korur.

Verileri satmayız. Yasal bir zorunluluk olduğunda yetkili makamlara bilgi verebiliriz.

### 3. Yurt dışına aktarım
- Sunucumuz Google Cloud'un Avrupa bölgesinde (Belçika, europe-west1) çalışır.
- AI hizmet sağlayıcısı ve RevenueCat Amerika Birleşik Devletleri'ndedir.
- Google'ın hizmetleri verileri farklı ülkelerde işleyebilir.

Bu aktarımlar KVKK m. 9 ve GDPR'ın V. bölümündeki güvencelerle yapılır: hizmet sağlayıcıların standart sözleşmeleri ve gerektiğinde açık rızanız.

### 4. Saklama süreleri
- Belgeler: telefonunuzda, siz silene kadar; silinenler telefondaki çöp kutusunda 30 gün daha kalır (isterseniz hemen boşaltabilirsiniz).
- AI metni: sunucumuzda saklanmaz. AI hizmet sağlayıcısında en çok 30 gün; ihlal için işaretlenen içerik en çok 2 yıl.
- AI sayaçları: son değişiklikten 90 gün sonra.
- AI yanıt bildirimleri: 90 gün.
- Sunucu kayıtları (yalnızca istek bilgileri): 30 gün.
- Kullanım istatistikleri: en çok 14 ay. Çökme raporları: 90 gün.
- Satın alma kayıtları: yasaların öngördüğü süre boyunca.
- Premium kodu kullanımları: kodun süresi bitene kadar. Yanlış kod denemeleri: 2 gün.

### 5. Haklarınız
KVKK m. 11 ve GDPR uyarınca şu haklara sahipsiniz:
- verilerinizin işlenip işlenmediğini öğrenme, bilgi isteme, düzeltilmesini ya da silinmesini isteme;
- işlemeye itiraz etme, verilerinizin bir kopyasını isteme;
- rızanızı geri alma.

Başvurunuzu [wp@dizayn16.com.tr](mailto:wp@dizayn16.com.tr) adresine gönderebilirsiniz. Uygulamada hesap olmadığı için sunucudaki kayıtlar adınızla ya da e-postanızla eşleşmez; bu kayıtlar yukarıdaki sürelerde kendiliğinden silinir. Telefondaki verileriniz uygulamayla birlikte silinir. Ayrıca Kişisel Verileri Koruma Kurulu'na ya da bulunduğunuz ülkenin veri koruma otoritesine şikâyette bulunabilirsiniz.

### 6. Çocuklar
Uygulama 13 yaşından küçük çocuklara yönelik değildir. Bu yaştaki çocuklardan bilerek veri toplamayız.

### 7. Güvenlik
- Sunucuyla bütün iletişim şifrelidir (TLS).
- Sunucu yalnızca doğrulanmış Uygulama'dan gelen istekleri kabul eder.
- Uygulama kilidi açıksa Uygulama yüz, parmak izi ya da telefonun şifresiyle doğrulamayla açılır.

### 8. Değişiklikler
Bu politikayı güncelleyebiliriz. Önemli değişiklikleri Uygulama'da duyururuz.

### 9. İletişim
Kemal Ansar · [wp@dizayn16.com.tr](mailto:wp@dizayn16.com.tr)

### 1.0.0 sürümü {#eski-surum}
Uygulama'nın 1.0.0 sürümü, siz güncelleyene kadar ücretsiz kullanımda Google AdMob reklamları gösterir. Google reklam sunmak, ölçmek ve dolandırıcılığı önlemek için reklam kimliğini, IP adresini ve buradan çıkarılan yaklaşık konumu, cihaz bilgilerini ve reklam etkileşimlerini işler. Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre'de önce Google'ın onay formu gösterilir; seçiminizi Ayarlar > Gizlilik > Reklam gizlilik seçenekleri'nden değiştirebilirsiniz. Hukuki sebep: açık rıza; kişiselleştirilmemiş reklamlar için meşru menfaat. 1.1.0'a güncellediğinizde reklamlar ve bu veri işleme sona erer.

[Kullanım Şartları](../terms/) · [Destek](../support/)

---

## GOAT PDF Privacy Policy {#english}

Effective: December 25, 2026

This policy explains how personal data is processed in the GOAT PDF app (the "App"). The App is developed and published by Kemal Ansar, who is the data controller. "We" in this policy means GOAT PDF. Contact: [wp@dizayn16.com.tr](mailto:wp@dizayn16.com.tr)

### In short
- **Your documents stay on your phone.** Opening, editing, converting, scanning and text recognition run on your phone. Your documents are not uploaded to our servers, and we can't see them.
- **AI works only with your permission.** When you use an AI feature, the text needed for the answer is sent through our server to Anthropic, the company behind the Claude AI model. Our server doesn't keep that text or the answer.
- **No account.** The App doesn't ask for your name, e-mail address or phone number.
- **No ads.** The App shows no ads, doesn't track you in other apps and doesn't read the advertising ID.
- **This policy is for version 1.1.0 and later.** If you haven't updated the App yet, see [Version 1.0.0](#old-version) too.

### 1. The data, and what it is for

**a) Documents and files.** Files you add to the App are stored in the App's space on your phone. The search index and the search-by-meaning model run on the phone too. This data doesn't leave your device, and it is deleted with the App.

**b) AI features** (summaries, asking a document, working with selected text, data extraction, name and tag suggestions, translation). Before the first use, a consent screen explains what is sent and to whom (Anthropic); nothing is sent without your permission. If you agree:
- The document's text (not the file itself), the text you select and the question you type are sent to our server. The text of scanned pages is recognized on the phone first.
- Our server passes the text to the AI service provider to generate the answer, and returns the answer to you.
- Our server does not keep the text or the answer. Its logs hold only request details: the anonymous user ID, which feature, text length, the model used, duration.
- The AI service provider (Anthropic) doesn't train models on API data. Under its own policy it deletes API inputs and outputs within 30 days. Content flagged for violating its usage policy may be kept longer, for up to 2 years.
- Counters are kept under your anonymous user ID to apply the AI allowance and track costs: the number of requests and the amount used. They are deleted 90 days after they last change.
- If you report an AI answer, we keep the reason, your comment and, if you chose to send it, the answer for 90 days. We use this to improve answers and review abuse. The document's text is not sent with a report.

You can withdraw consent in Settings > AI features.
Legal basis: your explicit consent (KVKK Art. 5(1); GDPR Art. 6(1)(a)).

**c) Anonymous user ID and app verification.** For AI and purchases, an anonymous ID is created for you in Firebase Authentication. It contains no name or e-mail address. Firebase App Check verifies that requests really come from the App: Play Integrity on Android, App Attest and DeviceCheck on iOS.
Purpose: enforcing AI allowances, recognizing Premium, preventing abuse.
Legal basis: performance of the contract and legitimate interest (KVKK Art. 5(2)(c) and (f); GDPR Art. 6(1)(b) and (f)).

**d) Purchases.** Premium is bought through the App Store or Google Play; we never receive your payment details. RevenueCat verifies purchases and restores them across devices. It receives your purchase history (including whether you are in a trial) and your anonymous user ID.
If you use a Premium code on Android, Premium is given through RevenueCat too. So that a code can't be used twice, our server keeps a record that you used it, with your anonymous user ID and the date, until the code expires. Failed code attempts are kept for two days, so that codes can't be guessed.
Legal basis: performance of the contract.

**e) Usage statistics (Google Analytics for Firebase).** We measure which screens and tools are used, and whether tools succeed and how long they take. This never includes document names, document text or file paths. Firebase also processes device details (model, operating system, language), an app instance ID and an approximate location derived from the IP address. Your advertising ID is not read.
In the European Economic Area, the UK and Switzerland, statistics are off at first and are sent only if you turn them on in Settings > Privacy. Elsewhere you can turn them off there.
Legal basis: legitimate interest; consent where required.

**f) Crash reports (Firebase Crashlytics).** If the App crashes or hits an unexpected error, a technical report is sent. It includes the error's details, the device model, the operating system, memory and disk state, and an installation ID; it doesn't include document content.
You can turn crash reports off in Settings > Privacy.
Legal basis: legitimate interest.

**g) App settings (Firebase Remote Config).** Some of the App's settings, such as which tools need a subscription, come from the server. An installation ID is used for this.

**h) Text recognition and the document scanner (Android).** On Android, text recognition and the document scanner run on the phone with Google's ML Kit. Images and recognized text are not sent to Google. ML Kit sends Google usage and diagnostic information to measure how its features work: device details, the app version, latency, error codes and an installation ID. On iOS, Apple's on-device tools are used, which send nothing.

### 2. Who receives data
Data is shared only for the purposes above, with these providers acting on our behalf:
- **Google:** Firebase (server, identity, statistics, crash reports, settings) and ML Kit (text recognition metrics on Android).
- **The AI service provider:** Anthropic, PBC (United States).
- **RevenueCat:** purchases and Premium codes.
- **Apple and Google:** store purchases, under their own terms.

These providers process the data under their contracts and data processing terms with us, only for these purposes, and protect it to the same or an equal standard as this policy describes.

We don't sell data. We may disclose information to authorities where the law requires it.

### 3. International transfers
- Our server runs in Google Cloud's European region (Belgium, europe-west1).
- The AI service provider and RevenueCat are in the United States.
- Google's services may process data in several countries.

These transfers rely on the safeguards in KVKK Art. 9 and Chapter V of the GDPR: the providers' standard contractual clauses and, where needed, your explicit consent.

### 4. Retention
- Documents: on your phone until you delete them; deleted ones stay in the trash on your phone for 30 more days (you can empty it at once).
- AI text: not kept on our server. At the AI service provider, up to 30 days; content flagged for a violation, up to 2 years.
- AI counters: 90 days after they last change.
- Reports of AI answers: 90 days.
- Server logs (request details only): 30 days.
- Usage statistics: up to 14 months. Crash reports: 90 days.
- Purchase records: as long as the law requires.
- Premium code uses: until the code expires. Failed code attempts: 2 days.

### 5. Your rights
Under KVKK Art. 11 and the GDPR you have these rights:
- to know whether your data is processed, to ask for information, to have it corrected or deleted;
- to object to processing and to ask for a copy of your data;
- to withdraw consent.

Send your request to [wp@dizayn16.com.tr](mailto:wp@dizayn16.com.tr). As the App has no accounts, the records on our server can't be matched to your name or e-mail address; they are deleted on their own after the periods above. The data on your phone is deleted with the App. You can also complain to the Turkish Personal Data Protection Authority or to the data protection authority where you live.

### 6. Children
The App is not directed at children under 13, and we don't knowingly collect data from them.

### 7. Security
- All communication with our server is encrypted (TLS).
- The server accepts requests only from the verified App.
- If App lock is on, the App opens with your face, your fingerprint or the phone's passcode.

### 8. Changes
We may update this policy and will announce significant changes in the App.

### 9. Contact
Kemal Ansar · [wp@dizayn16.com.tr](mailto:wp@dizayn16.com.tr)

### Version 1.0.0 {#old-version}
Until you update it, version 1.0.0 of the App shows Google AdMob ads in free use. To serve and measure ads and to prevent fraud, Google processes the advertising ID, the IP address and an approximate location derived from it, device details and ad interactions. In the European Economic Area, the United Kingdom and Switzerland, Google's consent form is shown first; you can change your choice in Settings > Privacy > Ad privacy choices. Legal basis: consent; legitimate interest for non-personalized ads. The ads and this processing end when you update to 1.1.0.

[Terms of Use](../terms/#english) · [Support](../support/#english)
