# Hafta 08 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) büyük resimle anlatır. Her bölümde üç şeyi söyler: Neredeydik, şimdi ne yapıyoruz ve neden yapıyoruz. Kodun satır satır açıklaması föyde ve ek notlarda. Kısa cümlelerle yazıldı; sesli okumaya uygundur.

---

## Bölüm 0: Yedi haftada ne kurduk?

**Neredeydik?** Yedi haftadır bir kitap kataloğu kuruyoruz. Her hafta ona bir parça ekledik:
- Hafta 1 ve 2'de kitapları okumayı ve yeni kitap eklemeyi öğrendik.
- Hafta 3'te adresleri kaynaklara göre düzenledik: kitaplar ve kitapların yorumları. İlk kullanım belgemizi, README dosyasını da o hafta yazdık.
- Hafta 4'te kitap silmeyi ve değiştirmeyi ekledik. Bir kitabı tümüyle değiştirmek için PUT, yalnızca bir kısmını değiştirmek için PATCH kullandık.
- Hafta 5'te alanlara kurallar yazdık. Kurala uymayan bir istek 422 yanıtı aldı. Aynı okurun aynı kitaba ikinci yorumu da 409 yanıtı aldı.
- Hafta 6'da kitapları PostgreSQL veritabanına taşıdık. Artık sunucu kapanınca hiçbir kayıt kaybolmuyor.
- Hafta 7'de testler yazdık. On test, bütün sunucuyu iki saniyede kontrol ediyor.

**Bu hafta ne yapıyoruz?** Bu hafta yeni bir araç ya da yeni bir kavram yok. Yedi haftada ayrı ayrı kurduğumuz parçaları birleştiriyoruz. Haftanın konusu iki soru:
- **Bir yanıtı sunucunun hangi parçası verdi?** Her istek sunucuda aynı sırayla birkaç adımdan geçer ve yanıtı bu adımlardan biri verir. Örneğin iki 404 yanıtı çok farklı yerlerden gelebilir. Biri "böyle bir adres yok" der, öteki "böyle bir kitap yok".
- **Testlerimiz neyi koruyor, neyi korumuyor?** Hafta 7'de on test yazdık ve hepsi geçiyor. Ama bir test yalnızca kontrol ettiği şeyi korur.

**Neden?** Hafta 7'de testleri bir cevap anahtarına benzetmiştik. Öğretmen, cevap anahtarıyla kâğıtları hızlı ve eksiksiz okur. Ama cevap anahtarı yalnızca içindeki soruları puanlar. Anahtarda olmayan bir soru yanlış cevaplansa bile kimse fark etmez. Bu hafta tam bunu göreceğiz: On testin hepsi geçecek, ama sunucuda bozuk davranışlar olacak. Sonra anahtarımızda hangi soruların eksik olduğunu bulacağız.

Bir neden daha var. Hafta 9'da isteğin yoluna yeni bir kontrol ekleyeceğiz: Bu isteği kim gönderdi? Bu kontrol, bizim fonksiyonumuz çalışmadan önce yapılacak. Bu hafta yolun adımlarını öğrenirsen, yeni kontrolün nereye girdiğini kolayca görürsün. Ayrıca projeye yeni şeyler eklemeden önce elimizdekini bir bütün olarak anlamalı ve eksiklerini tamamlamalıyız.

**Haftanın sonunda şunları yapabileceksin:**
- Bir yanıtın durum koduna ve açıklamasına bakıp onu sunucuda hangi adımın verdiğini söylemek.
- Kullanıcının bildirdiği bir hatayı bir teste çevirmek, testin kaldığını görmek ve hatayı düzeltmek.
- Hangi işlemlerin testi olmadığını bir tabloyla bulmak ve eksik testi yazmak.

### Başlamadan önce: Birkaç kelime

Bu hafta yeni kavram yok. Ama bazı kelimeleri sık duyacaksın. Hepsini burada bir kez tanıyalım.

- **Hata bildirimi:** API'yi kullanan birinin yazdığı kısa not. Üç şey söyler: Hangi isteği gönderdim, ne bekliyordum, ne geldi. Arabanı tamirciye götürdüğünü düşün. "Sabah çalıştırınca bir ses geliyor" dersin. Tamirci önce o sesi kendisi duymak ister. Biz de bildirilen hatayı önce bir testle kendimiz göreceğiz.
- **Testlerin haritası:** Sunucunun her işlemini ve onu kontrol eden testleri yan yana yazdığımız tablo. Tablodaki boş bir yer, hiçbir testin korumadığı bir davranış demek.
- **Kapsam (coverage):** Testlerin kodun ne kadarını kontrol ettiği. Testlerin haritası, kapsamı gözle görmemizi sağlıyor. Bu kelimeyi Hafta 7'nin 7.3 alıştırmasının ek notunda görmüştük.

**Hatırlatma:** Hafta 7'den bir kelime bu hafta da çok geçecek: Bir testin **kalması**, geçmemesi demek. Bu hafta "test kaldı" dediğimizde hep bunu kastediyoruz.

**Akılda kalsın:** Bu hafta server.py dosyasında üç satırı değiştireceğiz. Ama bu değişikliklerin hepsini geri alacağız: ikisini deneylerde, üçüncüsünü ödevde. Haftanın sonunda yalnızca test dosyası büyüyor; test_server.py dosyasına iki yeni test ekleniyor. Bir de journey.py adında geçici bir dosya yazacağız. Onu yalnızca Deney 1'de kullanacağız.

**Haftanın planı:** Deney 1 birinci soruya, Deney 2 ve Deney 3 ikinci soruya cevap veriyor. Bölüm 4'te de projeni kontrol ediyorsun.
- **Deney 1:** On isteğin yanıtını önce tahmin edeceğiz, sonra göreceğiz. Her yanıtı sunucuda hangi adımın verdiğini bulacağız.
- **Deney 2:** Bir ekip arkadaşımız üç satırı "sadeleştirecek" ve testlerin hepsi yine geçecek. Kodu bilerek bozuyoruz, çünkü gerçek projelerde kod çoğu zaman böyle, iyi niyetli küçük bir değişiklikle bozulur. Sonra bir kütüphaneci bir hata bildirecek. Hatayı bu bildirimden yola çıkarak bulacağız.
- **Deney 3:** Testlerin haritasını çıkaracağız. Testi olmayan bir işlem için test yazacağız. Bu test, ikinci bir hatayı yakalayacak.
- **Bölüm 4:** Projendeki eksikleri bir kontrol listesiyle bulacağız. Hafta 9 bu projenin üstüne kurulacak.

**Ödev:** Üç parçası var. README belgesine hata yanıtlarını ekleyeceksin. Bir okurun bildirdiği üçüncü hatayı bulacaksın. Deney 1'deki üç sonuç için de test yazacaksın.

### 0.1 Başlangıç dosyaları

**Ne yapıyoruz?** Hafta 7'nin sonundaki dört dosyayla başlıyoruz: server.py, database.py, reset_db.py ve test_server.py. Kendi dosyalarından emin değilsen haftanın başlangıç dosyalarını kullan. Föydeki çıktılar o dosyalarla alındı.

**Hafta 7'nin ödevini yaptıysan:** Eklediğin testleri silme. Yalnızca şunu bil: Senin test sayın föydekinden fazla görünecek, satır numaraları da farklı olacak. Bu bir hata değil. Hafta 7'nin 7.3 alıştırmasında PUT için yazdığın test hakkında Deney 3'te ayrıca bir not var.

**Dikkat:** Hafta 7'de söylediğimiz gibi, database.py dosyasında echo eşittir True ayarı olmamalı. Bu ayar dururken Deney 2'de bir test kalırsa, aradığın tek satır yüzlerce SQL satırının arasında kaybolur.

### 0.2 Veritabanını başlat ve testleri çalıştır

**Ne yapıyoruz?** Önce veritabanını başlatıyoruz: docker start book-db. Sonra sanal ortam etkinken bütün testleri çalıştırıyoruz: python -m pytest. On testin hepsi geçmeli.

**Neden?** Bu hafta testlere hem güveneceğiz hem de onları sorgulayacağız. Deney 2'de "Testler geçiyor, ama bir şey bozuk" diyeceğiz. Bunu diyebilmek için önce testlerin gerçekten geçtiğini görmeliyiz. Geçmeyen bir test varsa önce onu Hafta 7'deki adımlarla düzelt.

**Akılda kalsın:**
- Bilgisayarı kapatıp açtıysan önce Hafta 6'nın yeniden başlatma notundaki adımları yap. En çok unutulan adım: docker start book-db.
- Bu hafta da uvicorn ile sunucu başlatmıyoruz. Hafta 7'deki gibi, istekleri TestClient doğrudan uygulamaya iletiyor. Deney 1'deki istekler de böyle gidiyor.

**Bölüm 0'ın sonunda:** Elimizde on testi geçen bir proje var. Şimdi bu projeye istek göndermeye ve yanıtlarını okumaya başlıyoruz.

---

## Deney 1: Yanıtı kim verdi?

**Neredeydik?** Yedi haftada çok sayıda istek gönderdik ve yanıtlarını okuduk. Ama her yanıta tek başına baktık. Hiç şunu sormadık: Bu yanıtı sunucunun hangi parçası verdi?

**Bu deneyde ne yapıyoruz?** On istek göndereceğiz. Her birinin yanıtını önce tahmin edeceğiz, sonra göreceğiz. Sonra da her yanıtı sunucuda hangi adımın verdiğini bulacağız.

**Neden?** Bir hastaneyi düşün. Hasta önce danışmaya gelir. Danışma onu doğru bölüme yönlendirir. Öyle bir bölüm yoksa hasta daha kapıda geri döner. Sonra hemşire ateşini ve tansiyonunu ölçer. Bir değer eksikse doktora hiç geçilmez. En son doktor muayene eder, dosyaya bakar ve kararı verir.

Hasta geri çevrildiğinde "Beni kim geri çevirdi?" diye sorabilir. Cevap danışma, hemşire ya da doktor olabilir. Sunucu da böyle çalışıyor. Bir yanıtın hangi adımdan geldiğini bilirsen, sorunun nerede olduğunu da bilirsin. Bu adımları 1.3'te tek tek göreceğiz.

### 1.1 Önce tahmin et

**Ne yapıyoruz?** Föyde on isteklik bir tablo var. Her satırda bir istek ve varsa gövdesi yazıyor. Son sütun boş; oraya senin tahminin gelecek. Her istek için yalnızca durum kodunu tahmin ediyorsun.

**Seçenekler:** Tahmin ederken şimdiye kadar gördüğümüz durum kodlarını hatırla:
- 200: İstek başarılı, yanıtta veri var.
- 201: Yeni bir kayıt oluşturuldu.
- 204: İstek başarılı, ama yanıtın gövdesi yok. Silmede görmüştük.
- 404: Aranan şey bulunamadı.
- 405: Adres var, ama bu metotla yapılan bir işlem yok.
- 409: İstek, sunucudaki veriyle çatışıyor. Aynı okurun ikinci yorumunda görmüştük.
- 422: İstek, alan kurallarına uymuyor.

**Başlangıç durumu:** Veritabanı başlangıç hâlinde. 42, 57 ve 73 numaralı kitaplar var; 43 numaralı bir kitap yok. 42 numaralı kitabın Ece'den bir yorumu var. İstekler sırayla gönderiliyor. Yani bir isteğin yaptığı değişiklik, sonraki istekleri etkileyebilir.

**On istek neyi deniyor?** Cevabı söylemeden, her isteğe birlikte bakalım:
- **1. istek:** Bir kitabı okumak istiyor, ama kitap numarası yerine "abc" yazıyor.
- **2. istek:** 42 numaralı kitabı okumak istiyor, ama adreste "books" yerine tekil "book" var. Bu bir yazım hatası değil; bilerek yazıldı.
- **3. istek:** Tek bir kitabı değil, bütün kitaplar adresini silmeye çalışıyor.
- **4. istek:** 43 numaralı kitabın puanını 9 yapmak istiyor. Ama 43 numaralı kitap yok, puan da en fazla 5 olabilir.
- **5. istek:** Yine 43 numaralı kitap, ama bu kez puan 4. Puan kurala uyuyor; kitap ise hâlâ yok.
- **6. istek:** Ece, 42 numaralı kitaba boş bir yorum yazmaya çalışıyor. Hatırla: Ece'nin bu kitaba zaten bir yorumu var.
- **7. istek:** Ece aynı kitaba bu kez dolu bir yorum yazıyor.
- **8. istek:** Kitap listesini ödünç durumuna göre süzmek istiyor. Ama değer olarak Türkçe "hayır" kelimesini gönderiyor.
- **9. istek:** 57 numaralı kitabı siliyor.
- **10. istek:** Aynı silme isteğini bir kez daha gönderiyor.

**Bu istekler neden seçildi?** Bu on istek rastgele seçilmedi. Üç kurala göre seçildi:
- **Her adımdan en az bir istek.** Bir istek sunucuda sırayla birkaç adımdan geçer. Bu adımları 1.3'te göreceğiz. Her adımın yanıt verdiği en az bir istek var.
- **Şimdiye kadar gördüğümüz her durum kodu.** 404, 405, 409, 422 ve başarılı bir silmenin 204'ü. Hepsini önceki haftalarda ayrı ayrı görmüştük. Burada yan yana geliyorlar.
- **Yalnızca bir yeri farklı istek çiftleri.** 4. ve 5. istekler yalnızca puanda farklı. 6. ve 7. istekler yalnızca yorumda farklı. 9. ve 10. istekler ise tamamen aynı. Bir çiftte yanıt değişiyorsa, nedeni o tek farktır.

**Neden önce tahmin?** Tahmin etmeden çıktıya bakarsan her yanıt sana mantıklı gelir. Önce tahmin edersen yanıldığın yerleri görürsün. Asıl öğrenme o yerlerde olur. Bu yüzden tablonun tamamını doldurmadan 1.2'ye geçme.

**Düşünmen gereken soru:** 4. ve 6. istekler iki ayrı nedenle reddedilebilir gibi görünüyor. Böyle bir istekte hangi kontrol önce yapılır? Hastanedeki gibi düşün: Hemşire mi önce geri çevirir, doktor mu?

### 1.2 İstekleri gönder

**Ne yapıyoruz?** journey.py adında küçük bir dosya yazıyoruz. Dosya on isteği sırayla gönderiyor ve her yanıtı tek satırda yazıyor. Sunucu başlatmaya gerek yok. Hafta 7'deki gibi, TestClient istekleri doğrudan uygulamaya iletiyor.

**Bu bir test mi?** Hayır. journey.py, Hafta 1'den beri yazdığımız client.py gibi bir istemci. İstekleri gönderir ve yanıtları ekrana yazar. İçinde assert yok, pytest de onu çalıştırmaz. Yanıtlara biz bakıyoruz. TestClient'ı yalnızca sunucu başlatmadan istek gönderebilmek için kullanıyoruz. Bu deneyde amacımız yanıtları kontrol etmek değil, anlamak: Her yanıtı hangi adım verdi? Testler Deney 2'de geri geliyor. Ödevde de Deney 1'deki üç sonucu testlere çevireceksin.

**Dosyada üç parça var:**
- **Sıfırlama:** reset_database fonksiyonu, isteklerden önce veritabanını başlangıç hâline getirir. Böylece tahmin ederken düşündüğümüz durumla başlarız: 42, 57 ve 73 numaralı kitaplar ve Ece'nin yorumu.
- **show fonksiyonu:** Her yanıtı tek satırda yazar. 204 yanıtının gövdesi olmadığı için yalnızca durum kodunu yazar. 422 yanıtında yalnızca hatanın yerini yazar, çünkü hatanın tamamı uzundur. Öteki yanıtlarda gövdenin tamamını yazar.
- **On istek satırı:** Her satır bir istek gönderir ve yanıtı hemen show fonksiyonuna verir.

**Çalıştır ve karşılaştır:** Dosyayı python journey.py komutuyla çalıştırıyoruz. On satırlık bir çıktı geliyor. Şimdi kendi tahminlerini bu çıktıyla karşılaştır ve yanıldığın satırları işaretle. İki satıra özellikle bak: 4. ve 6. satırlar. 1.1'deki sorunun cevabı orada.

**Sırada ne var?** Çıktı bize yalnızca sonucu söylüyor. Her yanıtın nedenini 1.3'te birlikte bulacağız.
