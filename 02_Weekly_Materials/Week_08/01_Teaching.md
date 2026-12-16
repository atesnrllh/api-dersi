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

### Haftanın planı

Deney 1 birinci soruya, Deney 2 ve Deney 3 ikinci soruya cevap veriyor. Bölüm 4'te de projeni kontrol ediyorsun.
- **Deney 1:** On isteğin yanıtını önce tahmin edeceğiz, sonra göreceğiz. Her yanıtı sunucuda hangi adımın verdiğini bulacağız.
- **Deney 2:** Bir ekip arkadaşımız üç satırı "sadeleştirecek" ve testlerin hepsi yine geçecek. Kodu bilerek bozuyoruz, çünkü gerçek projelerde kod çoğu zaman böyle, iyi niyetli küçük bir değişiklikle bozulur. Sonra bir kütüphaneci bir hata bildirecek. Hatayı bu bildirimden yola çıkarak bulacağız.
- **Deney 3:** Testlerin haritasını çıkaracağız. Testi olmayan bir işlem için test yazacağız. Bu test, ikinci bir hatayı yakalayacak.
- **Bölüm 4:** Projendeki eksikleri bir kontrol listesiyle bulacağız. Hafta 9 bu projenin üstüne kurulacak.

**Ödev:** Üç parçası var. README belgesine hata yanıtlarını ekleyeceksin. Bir okurun bildirdiği üçüncü hatayı bulacaksın. Deney 1'deki üç sonuç için de test yazacaksın.

**Akılda kalsın:** Bu hafta server.py dosyasında üç satırı değiştireceğiz. Ama bu değişikliklerin hepsini geri alacağız: ikisini deneylerde, üçüncüsünü ödevde. Haftanın sonunda yalnızca test dosyası büyüyor; test_server.py dosyasına iki yeni test ekleniyor. Bir de journey.py adında geçici bir dosya yazacağız. Onu yalnızca Deney 1'de kullanacağız.

### Başlamadan önce: Birkaç kelime

Bu hafta yeni kavram yok. Ama bazı kelimeleri sık duyacaksın. Hepsini burada bir kez tanıyalım.

- **Hata bildirimi:** API'yi kullanan birinin yazdığı kısa not. Üç şey söyler: Hangi isteği gönderdim, ne bekliyordum, ne geldi. Arabanı tamirciye götürdüğünü düşün. "Sabah çalıştırınca bir ses geliyor" dersin. Tamirci önce o sesi kendisi duymak ister. Biz de bildirilen hatayı önce bir testle kendimiz göreceğiz.
- **Testlerin haritası:** Sunucunun her işlemini ve onu kontrol eden testleri yan yana yazdığımız tablo. Tablodaki boş bir yer, hiçbir testin korumadığı bir davranış demek.
- **Kapsam (coverage):** Testlerin kodun ne kadarını kontrol ettiği. Testlerin haritası, kapsamı gözle görmemizi sağlıyor. Bu kelimeyi Hafta 7'nin 7.3 alıştırmasının ek notunda görmüştük.

**Hatırlatma:** Hafta 7'den bir kelime bu hafta da çok geçecek: Bir testin **kalması**, geçmemesi demek. Bu hafta "test kaldı" dediğimizde hep bunu kastediyoruz.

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

### 1.3 Kararı hangi adım verdi?

**Ne yapıyoruz?** Çıktıdaki on yanıtın her birini, onu veren adımla eşleştireceğiz. Önce adımları tanıyalım.

**Dört adım:** Bir istek sunucuya geldiğinde FastAPI şu sırayla ilerler. Bir adım isteği reddederse sonraki adımlara hiç geçilmez. Her adımın hastanedeki karşılığı da var:
1. **Adresi ve metodu eşleştirmek; hastanedeki danışma.** İsteğin adresini ve metodunu karşılayan bir fonksiyon var mı? Bu soruyu dekoratörler cevaplar; örneğin kitap okuma fonksiyonunun üstündeki app.get satırı.
2. **Gelen değerleri kontrol etmek; hastanedeki hemşire.** Yoldaki değer, sorgudaki değer ve gövde, fonksiyonda yazılı türlere ve kurallara uyuyor mu? Gövdenin kuralları modelde yazılı. Hemşire gibi, bu adım da yalnızca gelen değerlere bakar; veritabanına bakmaz.
3. **Fonksiyonu çalıştırmak; hastanedeki doktor.** Bizim kodumuz çalışır. Kitap veritabanında var mı, bu okur bu kitaba daha önce yorum yazmış mı gibi, veriye bakan kurallar burada kontrol edilir. Doktor gibi, bu adım da dosyaya, yani veritabanına bakar.
4. **Yanıtı hazırlamak.** Fonksiyonun döndürdüğü kayıt, yanıt modeline göre JSON'a çevrilir ve gönderilir. Hastanede doktorun kararını rapora yazmak gibi.

**Bu sıra nereden geliyor?** Sırayı FastAPI belirliyor. Ama ezberlemen gerekmiyor; 1.2'deki çıktı da bunu gösteriyor. 4. istekte kitap yoktu, yine de yanıt 404 değil 422 oldu. Demek ki gövde, kitaba bakılmadan önce kontrol edildi.

**4. adım ne zaman karar verir?** Bu on istekte hiç vermiyor. Bu adımda bir sorun çıkarsa yanıt 500 olur. Hafta 5'in 3.3 bölümünü hatırla: BookPublic modeli internal_note alanını reddetmiş, yanıt hazırlanamamış ve istemciye 500 gitmişti.

**On yanıt, adım adım:** Föydeki tabloyu okumadan önce, her yanıt için hangi adımın karar verdiğini kendin söylemeye çalış. Sonra tabloyla karşılaştır. Tablonun son sütunu, o yanıtı ilk gördüğümüz haftayı gösteriyor; anlamadığın bir satır olursa o haftaya dön.

Şimdi on yanıtı adımlara göre gruplayalım. Her isteğin server.py dosyasında vardığı satırlar föyün 1.4 bölümünde, "Kodda nereye vardı?" başlığı altında. Orada kararı veren yer, ok işaretli bir yorumla gösteriliyor.

**Danışmada geri dönenler, yani 1. adım:**
- **2. istek** 404 aldı; açıklaması "Not Found". server.py dosyasındaki sekiz dekoratörün hiçbirinde tekil "book" adresi yok. Hafta 1 ve 2'de bu tekil adresi kullanmıştık; Hafta 3'te onu "books" yaptık. Bu açıklamayı biz yazmadık, FastAPI yazdı. Bizim fonksiyonlarımızın hiçbiri çalışmadı.
- **3. istek** 405 aldı. Kitaplar adresi dekoratörlerde var, ama yalnızca get ve post ile, yani okumak ve eklemek için. delete yalnızca tek kitabın adresi için yazılmış.

**Hemşirede geri dönenler, yani 2. adım:** Dördü de 422 aldı. Yanıttaki yer bilgisi, sorunun nerede olduğunu söylüyor: "path" yol, "query" sorgu, "body" gövde demek.
- **1. istek:** Yol, get_book fonksiyonuyla eşleşti. Parametredeki int, kimliğin tam sayı olmasını istiyor; "abc" bir tam sayıya çevrilemez. Yer: yol.
- **8. istek:** Yol, get_books fonksiyonuyla eşleşti. Parametredeki bool, mantıksal bir değer istiyor. "hayır" kelimesi True ya da False değerine çevrilemez. "false", "0" ya da "no" gönderilseydi kabul edilirdi. Yer: sorgu.
- **4. istek:** Yol, update_book fonksiyonuyla eşleşti. Gövde, BookUpdate modeline göre kontrol edildi. Modeldeki "le eşittir 5" kuralı, puanın en fazla 5 olmasını istiyor; 9 reddedildi. Yer: gövde. Kitap yoktu, ama bunu söyleyecek olan fonksiyon hiç çalışmadı.
- **6. istek:** Yol, create_review fonksiyonuyla eşleşti. Gövde, ReviewCreate modeline göre kontrol edildi. Modeldeki "min_length eşittir 1" kuralı, yorumun en az bir karakter olmasını istiyor; boş yorum reddedildi. Yer: gövde. Ece'nin bu kitaba zaten yorumu vardı, yani istek 409 da alabilirdi. Ama boş yorum, fonksiyon çalışmadan reddedildi.

**Doktorda karar verilenler, yani 3. adım:**
- **5. istek** 404 aldı; açıklaması "Book not found". Gövde bu kez kurallara uyuyordu, bu yüzden update_book fonksiyonu çalıştı. Kitabı veritabanında arayan satır bir şey bulamadı. "if book is None" satırının altındaki raise, yani bizim yazdığımız satır yanıt verdi.
- **7. istek** 409 aldı. Gövde kurallara uyuyordu, bu yüzden create_review fonksiyonu çalıştı. Önce kitaba baktı: 42 numaralı kitap var. Sonra sorgu, Ece'nin bu kitaba yazdığı yorumu buldu ve 409 satırı yanıt verdi.
- **9. istek** 204 aldı. delete_book fonksiyonu kitabı buldu ve sildi. Yanıtın 204 olmasını dekoratördeki status_code sağladı. Yanıtın gövdesi yok.
- **10. istek** 404 aldı. Aynı istek ikinci kez geldi. delete_book yine çalıştı, ama kitap artık yok. "if book is None" satırının altındaki raise yanıt verdi.

**Tablodan üç sonuç çıkıyor:**
- **Aynı durum kodunu farklı adımlar verebilir.** 2. ve 5. isteklerin ikisi de 404 aldı. 2. istekte danışma "bu adres yok" dedi. 5. istekte doktor, yani bizim fonksiyonumuz, "bu kitap yok" dedi. Açıklamaya bakmadan ikisini ayıramazsın.
- **Bir istek iki kuralı birden çiğnediğinde, önce 2. adımın kuralı yanıt verir.** 4. ve 6. isteklerde fonksiyonun kontrol edeceği kurallar, yani 404 ve 409, hiç sorulmadı. Hafta 5'te kuralları iki yere yazmıştık: Değerin kendisine bakan kurallar modele ya da parametreye, veriye bakan kurallar fonksiyona. Bu ayrım, kuralların hangi sırayla kontrol edileceğini de belirliyor. Hastanedeki gibi: Hemşire geri çevirirse doktora hiç gidilmez.
- **Aynı istek farklı yanıt alabilir.** 9. ve 10. istekler tamamen aynı, ama biri 204, öteki 404 aldı. Yanıt, isteğin yanında sunucudaki veriye de bağlı.

**Fonksiyonun içinde de bir sıra var.** 7. isteğin kodunda görüldüğü gibi, yorum ekleyen fonksiyon önce kitabın var olup olmadığına bakıyor. Kitap yoksa okurun yorumlarına hiç bakmadan 404 döner. Bu sırayı FastAPI değil, biz belirliyoruz: Kodda hangi kontrol önce yazıldıysa o önce yapılır. Ayrıntılar kontrollerin sırası ek notunda.

**Ana fikir:** Bir istek sırasıyla üç adımdan geçer: adres ve metot eşleştirmesi, gelen değerlerin kontrolü ve bizim fonksiyonumuz. 404 Not Found ve 405 ilk adımdan, 422 ikinci adımdan, 404 Book not found ve 409 bizim fonksiyonumuzdan gelir. Bir istek birden fazla kuralı çiğnediğinde, yanıtı ilk sıradaki adım verir.

**Deney 1'in sonunda:** Artık bir yanıta bakıp onu hangi adımın verdiğini söyleyebiliyoruz. Deney 2'de testlere dönüyoruz.

---

## Deney 2: Testler geçiyor, ama…

**Neredeydik?** Deney 1'de journey.py dosyasıyla istek gönderdik ve yanıtlara yalnızca baktık; orada test yoktu. Şimdi Hafta 7'deki test dosyamıza, test_server.py dosyasına dönüyoruz. Bu dosyada on test var ve hepsi geçiyor. journey.py dosyasını bundan sonra kullanmıyoruz.

**Bu deneyde ne yapıyoruz?** Bir ekip arkadaşımız kodda üç küçük "sadeleştirme" yapacak. Testlerin hepsi yine geçecek. Bir hafta sonra bir kütüphaneci bir hata bildirecek. Bu bildirimden yola çıkarak hatayı bulacak ve düzelteceğiz.

**Neden?** Ekip arkadaşımız şunu diyecek: "Testler geçiyor, demek ki bir şey bozulmadı." Bu cümle yanlış. Testler yalnızca kontrol ettikleri şeyi korur. Cevap anahtarını hatırla: Anahtarda olmayan bir soru yanlış cevaplansa bile kimse fark etmez. Bu deneyde anahtarda olmayan bir soruyu, bir kullanıcının şikâyeti sayesinde bulacağız.

Hata ayıklamayı Hafta 7'de öğrenmiştik. Bu kez yolun başına bir adım daha ekleyeceğiz: Önce bildirimi bir teste çevireceğiz. Tamirci örneğini hatırla: Tamirci önce sesi kendisi duymak ister. Biz de hatayı önce bir testle kendimiz göreceğiz.

### 2.1 Üç "sadeleştirme"

**Ne yapıyoruz?** Ekip arkadaşımızın önerdiği üç değişikliği server.py dosyasına yapıyoruz. Sonra test_server.py dosyasındaki on testi çalıştırıyoruz. Komut Hafta 7'deki gibi: python -m pytest. Bu komut, adı test ile başlayan dosyaları bulur ve içlerindeki testleri çalıştırır; journey.py dosyasını çalıştırmaz. Satırların eski ve yeni hâlleri föyde.

**Üç değişiklik ve gerekçeleri:**
- **Kitap listesinde:** "if available is not None" satırı kısalıp "if available" oluyor. Arkadaşımızın gerekçesi: "is not None yazmaya gerek yok."
- **Kitabı tümüyle değiştirmede, yani PUT işleminde:** Gövdeden sözlük oluşturan satıra exclude_unset eşittir True ekleniyor. Gerekçe: "PATCH fonksiyonunda böyle yazdık; iki fonksiyon aynı olsun."
- **Yorum eklemede:** Okurun eski yorumunu arayan sorgudan kitap koşulu çıkarılıyor; artık yalnızca okurun adına bakılıyor. Gerekçe: "Okurun adına bakmak yeterli."

**Neden kodu bilerek bozuyoruz?** Gerçek projelerde kod çoğu zaman böyle bozulur: İyi niyetli, mantıklı görünen küçük bir değişiklikle. Bu üç değişiklik üç kurala göre seçildi:
- Her birinin akla yatkın bir gerekçesi var.
- Üçü de on testi geçiyor.
- Her biri farklı bir yoldan bulunacak. Birini bu deneyde kullanıcının bildirimiyle, birini Deney 3'te testlerin haritasıyla, birini de ödevde bulacağız.

**Sonuç:** Testleri python -m pytest ile çalıştırıyoruz. On testin hepsi geçiyor. Ekip arkadaşımız "Testler geçiyor, demek ki bir şey bozulmadı" diyor. Bu cümlenin neden yanlış olduğunu bu deneyin ve Deney 3'ün sonunda göreceğiz. Şimdilik değişiklikler kodda kalsın.

### 2.2 Bir hata bildirimi

**Ne oldu?** Bir hafta sonra kataloğu kullanan bir kütüphaneci şunu bildiriyor: "Ödünç verilmiş kitapları görmek için kitap listesini available eşittir false ile istedim. Üç kitabın üçü de geldi. Oysa ödünçte yalnızca 57 numaralı kitap var."

**Ne yapıyoruz?** Bildirimi bir teste çeviriyor ve test_server.py dosyasının sonuna ekliyoruz. Testin iki parçası da bildirimden geliyor:
- **İstek:** Kütüphanecinin gönderdiği istek. Kitap listesini, available değeri False olarak istiyoruz.
- **Beklenen sonuç:** Kütüphanecinin beklediği sonuç. Yalnızca 57 numaralı kitap gelmeli, çünkü başlangıç veritabanında ödünçte olan tek kitap o.

Test, gelen kitapların kimliklerini bir listeye topluyor; Hafta 7'deki arama testinde de böyle yapmıştık. Sonra listenin yalnızca 57'den oluştuğunu kontrol ediyor.

**Neden önce test?** Hafta 7'de hatayı bulmanın ilk adımının onu tekrar üretmek olduğunu görmüştük. Bir test, hatayı her çalıştırmada yeniden gösterir. Hata düzelene kadar test kalır. Düzeldikten sonra da dosyada durur ve hatanın geri dönmesini önler.

**Çalıştır:** Yalnızca bu testi çalıştırıyoruz: python -m pytest -k not_available. Hafta 7'den hatırla: -k, adında bu ifade geçen testi seçer. Test kalıyor.

**Çıktıyı okumak:** En önemli satır şu: assert, köşeli parantez içinde 42, 57, 73, eşittir eşittir, köşeli parantez içinde 57. Solda yanıttan gelen kimlikler var, sağda beklediğimiz. Üç kitabın üçü de gelmiş; kütüphanecinin gördüğünün aynısı. Altındaki satırlarda pytest iki listeyi öğe öğe karşılaştırıyor. Bir satırda 57 fazlaymış gibi görünüyor; bu yanıltıcı. Hangi kimliklerin fazla olduğunu ilk satırdaki iki listeden okuruz: 42 ve 73.

**Sonuç:** Hata artık elimizde; her çalıştırmada tekrar üretilebiliyor.

### 2.3 Bak: fonksiyona ne geldi?

**Neredeyiz?** Test kaldı, ama hata izinde server.py dosyası hiç geçmiyor. Sunucu hata vermedi; yalnızca yanlış bir liste döndürdü. Hafta 7'nin Deney 4'ündeki durumun aynısı: Hata yok, sonuç yanlış.

**Ne yapıyoruz?** Fonksiyonun içine bakıyoruz. Kitap listesi fonksiyonunun ilk satırına geçici bir print ekliyoruz. Bu print, available parametresinin fonksiyona hangi değerle geldiğini yazıyor. Hafta 7'de print satırını testin içine koymuştuk. Bu kez sunucudaki fonksiyonun içine koyuyoruz, çünkü merak ettiğimiz şey fonksiyona ne geldiği.

print satırında repr kullanıyoruz. repr, değeri Python'da yazıldığı gibi gösterir. Böylece False değerini, tırnak içindeki false metninden ayırabiliriz.

**Ne gördük?** Testi yeniden çalıştırıyoruz. Test hâlâ kalıyor, bu yüzden pytest print çıktısını da gösteriyor. Çıktıda "available: False" yazıyor. Yani parametre doğru gelmiş: FastAPI, adresteki false metnini False değerine çevirmiş. Demek ki sorun parametrede değil, onu kullanan satırda. available, fonksiyonda yalnızca bir yerde kullanılıyor: "if available" satırında.

**Sorun ne?** Python'da if satırı, koşul False ya da None ise altındaki satırı çalıştırmaz. available ise üç değer alabiliyor:
- **Hiç gönderilmezse None olur.** Süzme yapılmamalı; bütün kitaplar gelmeli. "if available" burada doğru çalışıyor.
- **true gönderilirse True olur.** Yalnızca ödünçte olmayan kitaplar, yani 42 ve 73 gelmeli. Burada da doğru çalışıyor.
- **false gönderilirse False olur.** Yalnızca ödünçteki kitap, yani 57 gelmeli. Ama "if available" satırı False değerini None gibi görüyor ve süzmeyi atlıyor. Bütün kitaplar geliyor. Hata tam burada.

**Doğrusu ne?** "is not None" yazımı başka bir soru soruyor: Parametre gönderildi mi? False gönderildiğinde de cevap "evet" olduğu için süzme yapılıyor. Hafta 1'de available parametresini tam bu üç durumu ayırmak için yazmıştık. Ekip arkadaşımızın "gereksiz" dediği iki kelime, aslında False ile None değerini birbirinden ayıran kelimelerdi.

### 2.4 Düzelt ve bütün testleri çalıştır

**Ne yapıyoruz?** Hatayı düzeltiyoruz. İki şey yapıyoruz:
1. print satırını siliyoruz.
2. "if available" satırını "if available is not None" olarak geri alıyoruz.

Öteki iki değişiklik şimdilik kodda kalsın: Deney 3 ve 6.2 alıştırması onlarla ilgili. Fonksiyonun düzeltilmiş hâli föyde.

**Sonuç:** Bütün testleri python -m pytest ile çalıştırıyoruz. On bir test geçiyor. Yeni testi silmiyoruz: Bu satırı biri yine "sadeleştirirse" test kalacak.

**Deney 2'nin özeti: altı adım.** Föydeki tablo, Deney 2'de yaptığımız her şeyi adım adım özetliyor. Bir hata bildirildiğinde izleyeceğin yol bu. Adımların beşini Hafta 7'nin 4.4 bölümünden biliyoruz; birinci adım yeni. Tabloyu birlikte okuyalım:
1. **Bildirimi teste çevir.** Yeni adım bu. 2.2'de kütüphanecinin isteğini ve beklediği sonucu bir teste yazdık.
2. **Hatayı tekrar üret.** Yine 2.2'de: Test kaldı; yanıtta 42, 57 ve 73 numaralı kitaplar geldi. Kütüphanecinin gördüğünü biz de gördük.
3. **Daralt.** Yine 2.2'de: -k not_available ile yalnızca bu testi çalıştırdık.
4. **Bak.** 2.3'te: print ile fonksiyona gelen değeri gördük: False.
5. **Tahmin et ve dene.** Yine 2.3'te: Parametre doğru geldiğine göre sorun onu kullanan "if available" satırında olmalı dedik. Satırın üç değerle ne yaptığını inceledik: False ile None değerini ayırmıyor.
6. **Düzelt ve bütün testleri çalıştır.** Bu bölümde: "if available is not None" yazımına döndük; on bir test geçti.

**Neden önce test, sonra düzeltme?** Hatayı önce düzeltip sonra test yazsaydık, testin bu hatayı gerçekten yakalayıp yakalamadığını hiç görmezdik. Önce kalan, düzeltmeden sonra geçen bir test, hem hatayı hem de düzeltmeyi kanıtlar.

**Ana fikir:** Bütün testlerin geçmesi, yalnızca testlerin kontrol ettiği davranışların bozulmadığını gösterir. Bir hata bildirildiğinde önce bildirimi bir teste çeviririz ve testin kaldığını görürüz; sonra hatayı düzeltiriz. Testi silmeyiz: Aynı hata geri dönerse test yine kalır.

**Deney 2'nin sonunda:** Ekip arkadaşımızın üç değişikliğinden birini bulduk; onu bir kullanıcı bildirdi. Daha iyisi, hatayı kullanıcıdan önce bulmak. Deney 3'te bunu deneyeceğiz.

---

## Deney 3: Hangi davranışın testi yok?

**Neredeydik?** Deney 2'de ekip arkadaşımızın üç değişikliğinden birini bulduk. Ama onu biz bulmadık; bir kullanıcı bildirdi. Yani hata bize ulaşmadan önce kullanıcıya ulaştı.

**Bu deneyde ne yapıyoruz?** Hatayı kullanıcıdan önce bulmaya çalışacağız. Önce testlerin haritasını çıkaracağız: Sunucunun her işlemini ve onu kontrol eden testleri bir tabloda eşleştireceğiz. Sonra testi olmayan bir işlem için test yazacağız. Bu test, ekip arkadaşımızın ikinci değişikliğini yakalayacak.

**Neden?** Testlerin kodun ne kadarını kontrol ettiğine kapsam diyoruz. Bir test yalnızca kontrol ettiği şeyi korur. Hangi davranışların hiç testi olmadığını görmeden, hangi hataların gözden kaçabileceğini bilemeyiz. Cevap anahtarını hatırla: Önce anahtarda hangi soruların eksik olduğunu bulacağız, sonra eksik soruyu anahtara ekleyeceğiz.

### 3.1 Testlerin haritası

**Bu bölümde iki tablo var.** Birincisi boş; onu sen dolduracaksın. İkincisi aynı tablonun doldurulmuş hâli; kendi tablonu onunla karşılaştıracaksın. İkisi de yeni tablolar; Deney 1'deki ve Deney 2'deki tablolarla ilgileri yok.

**Tablonun satırları:** Sunucunun sekiz işlemi. Her satır bir metot ve bir yolla yazılmış:
- GET /books: kitap listesini okumak.
- GET /books/{book_id}: tek bir kitabı okumak.
- POST /books: yeni kitap eklemek.
- PUT /books/{book_id}: bir kitabı tümüyle değiştirmek.
- PATCH /books/{book_id}: bir kitabın bir kısmını değiştirmek.
- DELETE /books/{book_id}: bir kitabı silmek.
- GET /books/{book_id}/reviews: bir kitabın yorumlarını okumak.
- POST /books/{book_id}/reviews: bir kitaba yorum eklemek.

**Tablonun sütunları:** "Başarılı istek" ve "Hatalı istek". Başarılı istek sütununa, 2 ile başlayan bir durum kodu bekleyen testler yazılır: 200, 201 ya da 204. Hatalı istek sütununa, 4 ile başlayan bir durum kodu bekleyen testler yazılır: 404, 409 ya da 422.

**Bir testi hangi hücreye yazarız?** Testin içindeki iki satıra bakarız. client satırı, testin hangi satıra gideceğini söyler: metot ve yol. assert satırı, hangi sütuna gideceğini söyler: beklenen durum kodu. Örneğin test_get_book, 42 numaralı kitaba GET isteği gönderiyor ve 200 bekliyor. Bu yüzden GET /books/{book_id} satırının "Başarılı istek" sütununa yazılır. test_get_missing_book da aynı satıra gidiyor, ama 404 beklediği için "Hatalı istek" sütununa yazılır.

İki durum daha var:
- **Durum kodunu hiç kontrol etmeyen testler:** Örneğin test_search_books yalnızca gelen kitapların kimliklerine bakıyor. Başarılı bir yanıtın içeriğini kontrol ettiği için "Başarılı istek" sütununa yazılır.
- **Birden fazla istek gönderen testler:** Kontrol ettikleri asıl işlemin satırına yazılır. Örneğin test_create_book sonda bir de okuma isteği gönderiyor, ama asıl kontrol ettiği işlem POST /books.

**Doldurulmuş tablo:** İkinci tabloyu satır satır okuyalım:
- **GET /books:** Başarılı istek sütununda test_search_books ve test_filter_not_available var. Hatalı istek sütunu boş.
- **GET /books/{book_id}:** Başarılı istek sütununda test_get_book; hatalı istek sütununda test_get_missing_book ve test_negative_book_id var.
- **POST /books:** Başarılı istek sütununda test_create_book; hatalı istek sütununda test_rating_out_of_range var.
- **PUT /books/{book_id}:** İki sütun da boş.
- **PATCH /books/{book_id}:** Başarılı istek sütununda test_patch_rating; hatalı istek sütununda test_patch_null_title var.
- **DELETE /books/{book_id}:** Başarılı istek sütununda test_delete_book_deletes_reviews var. Hatalı istek sütunu boş.
- **GET /books/{book_id}/reviews:** İki sütun da boş.
- **POST /books/{book_id}/reviews:** Başarılı istek sütunu boş. Hatalı istek sütununda test_second_review_conflict var.

**Tablodan ne çıkıyor?** Boş hücreler, hiçbir testin korumadığı davranışlar. İki satırın iki sütunu da boş: PUT ve yorumları okumak. Bu iki işlemin hiç testi yok.

**Hangisinden başlıyoruz?** Önce, yakın zamanda değiştirilen koda dokunan boşluğu doldururuz. PUT, ekip arkadaşımızın Deney 2'de değiştirdiği fonksiyonlardan biri ve onu hiçbir test kontrol etmiyor. Yorumları okuma işlemine kimse dokunmadı; onun testi Hafta 7'nin 7.2 alıştırmasında.

**Hafta 7'nin ödevini yaptıysan:** Senin tablon farklı: 7.2'nin testleri yorum satırlarını, 7.3'ün test_replace_book testi de PUT satırını dolduruyor. Ama bir testin var olması yetmez; neyi kontrol ettiği de önemli. 7.3'teki test yalnızca kitabın adına bakıyor. 3.2'de bunun neden yetmediğini göreceğiz.

### 3.2 PUT için bir test

**Ne yapıyoruz?** Haritada boş kalan PUT satırı için bir test yazıyoruz. Önce testin neyi kontrol etmesi gerektiğine karar vermeliyiz. Bunu Hafta 4'te yazdığımız PUT kuralı söylüyor.

**PUT'un kuralı:** Hafta 4'te şöyle yazmıştık: PUT, kitabın tamamını gövdede gönderilen hâliyle değiştirir. Gönderilmeyen alan eski değerini korumaz. Alan zorunluysa istek reddedilir, yani 422 alır. Varsayılan değeri varsa o değer yazılır.

**Test neden puana bakıyor?** BookCreate modelinde varsayılan değeri olan tek alan rating, yani puan. Öteki alanlar zorunlu; bu yüzden her PUT isteğinde gönderiliyorlar. Deney 2'deki değişiklik de ancak puan gönderilmediğinde fark yaratır. 73 numaralı kitabın puanı 4,5. Testlerde kullandığımız new_book sözlüğünde ise puan yok. Kurala göre, new_book ile PUT isteği gönderilince kitabın puanı None olmalı.

**Test ne yapıyor?** Föydeki test_replace_book testini test_server.py dosyasının sonuna ekliyoruz. Testin client satırı, 73 numaralı kitaba new_book ile bir PUT isteği gönderiyor. Sonra üç assert satırı geliyor:
- Durum kodu 200 olmalı.
- Kitabın adı "Test Kitabı" olmalı; yani kitap gerçekten değişmiş olmalı.
- Puan None olmalı. Bu satırdaki "is None", değerin None olup olmadığını kontrol eder. Yanıttaki null, Python'da None olarak okunur.

3.1'deki kurala göre bu test, PUT /books/{book_id} satırının "Başarılı istek" sütununa yazılır, çünkü 200 bekliyor.

**Hafta 7'nin 7.3 alıştırmasını yaptıysan:** Dosyanda zaten test_replace_book adlı bir test var. Aynı adla ikinci bir fonksiyon yazma: Python'da aynı adlı ikinci fonksiyon birincinin yerine geçer ve pytest yalnızca birini çalıştırır. Bunun yerine, var olan testine son assert satırını, yani puan satırını ekle. O testin Deney 2'deki değişiklikten sonra neden geçtiğini de düşün: Yalnızca adı kontrol ediyordu.

**Çalıştır:** Bütün testleri python -m pytest ile çalıştırıyoruz. Bu kez on iki test var. On biri geçiyor, yeni test kalıyor.

**Çıktıyı okumak:** Föydeki çıktıda üç yere bakıyoruz:
- **Büyüktür işaretli satır:** Testin kaldığı satır. Puanın None olmasını bekleyen son assert satırı.
- **E ile başlayan satır:** "assert 4,5 is None". Yanıttaki puan 4,5; biz None bekliyorduk.
- **Satır numarası:** test_server.py dosyasının 138. satırı. Hafta 7'nin ödevini yaptıysan sende farklı bir numara görünür.

İlk iki assert satırı ise geçti: Durum kodu 200 ve kitabın adı değişmiş. Yani kitap değişti, ama puanı hâlâ 4,5.

**Neden 4,5 kaldı?** Sorun, 2.1'de replace_book fonksiyonunda değiştirdiğimiz satırda. Föyde bu satır burada yeniden gösteriliyor. Ok işaretli yorum, gönderilmeyen puanın sözlüğe girmediğini söylüyor. Adım adım:
- İstek gövdesinde puan yok.
- "exclude_unset eşittir True" ile model_dump, gönderilmeyen alanları sözlüğe koymaz. Bunu Hafta 4'ün Deney 3'ünde görmüştük.
- sqlmodel_update, yalnızca sözlükteki alanları kitaba yazar. Sözlükte puan olmadığı için kitabın puanı değişmez.

**PATCH ile PUT'un farkı:** Bu davranış PATCH için doğru, PUT için yanlış. Ekip arkadaşımızın "iki fonksiyon aynı olsun" gerekçesi, iki işlemin farkını gözden kaçırıyor. PATCH "yalnızca gönderdiğimi değiştir" der. PUT ise "kitap artık tam olarak bu olsun" der.

### 3.3 Düzelt

**Ne yapıyoruz?** replace_book fonksiyonundaki satırı eski hâline getiriyoruz: model_dump'ın içindeki "exclude_unset eşittir True" kısmını siliyoruz. Satırın düzeltilmiş hâli föyde.

**Sonuç:** Testleri python -m pytest ile çalıştırıyoruz. On iki testin hepsi geçiyor.

**Neredeyiz?** Ekip arkadaşımızın üç değişikliğinden ikisini bulduk. Birini Deney 2'de bir kullanıcı bildirdi. Ötekini Deney 3'te, kullanıcıdan önce, testlerin haritasıyla bulduk. Üçüncüsü, yorumlardaki değişiklik, hâlâ kodda. Hiçbir test onu yakalamıyor ve henüz kimse bildirmedi. Onu ödevde, 6.2 alıştırmasında bulacaksın.

**Ana fikir:** Testlerin kapsamını, yani her işlemi ve her önemli durumu kontrol edip etmediklerini görmek için işlemleri ve testleri bir tabloda eşleştiririz. Boş kalan hücreler, hiçbir testin korumadığı davranışlardır. Bir test, kontrol etmediği alandaki hatayı yakalamaz: Yalnızca adı kontrol eden bir PUT testi, puandaki hatayı görmez.

**Deney 3'ün sonunda:** Testlerin haritası, hangi davranışların korunmadığını gösterdi. Bir testin var olması da yetmiyor; neyi kontrol ettiği önemli. Bölüm 4'te kendi projeni bir kontrol listesiyle gözden geçireceksin.

---
