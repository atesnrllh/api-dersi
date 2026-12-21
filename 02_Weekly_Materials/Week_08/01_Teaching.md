# Hafta 08 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) büyük resimle anlatır. Her bölümde üç şeyi söyler: Neredeydik, şimdi ne yapıyoruz ve neden yapıyoruz. Kodun satır satır açıklaması föyde ve ek notlarda. Kısa cümlelerle yazıldı; sesli okumaya uygundur.

---

## Bölüm 0: Yedi haftada ne kurduk?

**Neredeydik?** Yedi haftadır bir kitap kataloğu kuruyoruz. Her hafta ona bir parça ekledik. Föydeki tablo bunları sıralıyor: Hangi hafta ne eklendi ve o parça bugün hangi dosyada?
- **Hafta 1:** Kitapları okumak ve adında aramak; yol ve sorgu parametreleri. Bugün server.py dosyasında: get_books ve get_book fonksiyonları.
- **Hafta 2:** Kitap eklemek; istek gövdesi, 201 yanıtı ve Location başlığı. Bugün server.py dosyasında: create_book fonksiyonu ve BookCreate modeli.
- **Hafta 3:** Kaynaklara göre adresler, yorumlar ve README belgesi. Bugün server.py dosyasındaki yorum işlemlerinde ve README dosyasında.
- **Hafta 4:** Silmek, tümüyle değiştirmek ve kısmen değiştirmek, yani DELETE, PUT ve PATCH; bir de yanıt modelleri. Bugün server.py dosyasında: delete_book, replace_book ve update_book fonksiyonları ile BookPublic modeli.
- **Hafta 5:** Alan kuralları, 422 ve 409 yanıtları. Bugün server.py dosyasındaki modellerde: Field, Path ve ConfigDict.
- **Hafta 6:** Kalıcı veri: PostgreSQL ve SQLModel. Bugün database.py ve reset_db.py dosyalarında. Artık sunucu kapanınca hiçbir kayıt kaybolmuyor.
- **Hafta 7:** Otomatik testler: pytest. Bugün test_server.py dosyasında. On test, bütün sunucuyu iki saniyede kontrol ediyor.

**Bu hafta ne yapıyoruz?** Bu hafta bir tekrar haftası. Kataloğa yeni bir işlem eklemiyoruz, yeni bir araç da kurmuyoruz. Yedi haftada ayrı ayrı kurduğumuz parçalara bir bütün olarak bakıyoruz. Tek bir soruya cevap arıyoruz: Katalog, üstüne yeni şeyler eklemeye hazır mı?

**Neden bu soru?** Hafta 9'dan itibaren kataloğa yeni şeyler ekleyeceğiz. İlk sırada kullanıcılar ve giriş var. Hepsi bugünkü projenin üstüne gelecek. Bir binaya yeni bir kat çıkmadan önce alt katlara bakılır: Sağlam mı, eksiği var mı? Biz de aynısını yapıyoruz.

**Hazır olması için üç şey gerekiyor:**
- **Birincisi: Sunucunun bir isteğe nasıl yanıt verdiğini bilmelisin.** Her istek sunucuda aynı sırayla birkaç adımdan geçer ve yanıtı bu adımlardan biri verir. Örneğin iki 404 yanıtı çok farklı yerlerden gelebilir. Biri "böyle bir adres yok" der, öteki "böyle bir kitap yok". Deney 1'de bu adımları ve sıralarını göreceğiz. Hafta 9'da bu yola yeni bir kontrol ekleyeceğiz: Bu isteği kim gönderdi? Adımları bilirsen, yeni kontrolün nereye girdiğini kolayca görürsün.
- **İkincisi: Bir şeyi bozduğunda testlerin sana haber vermeli.** Yeni kod eklerken eski kodu bozmak kolaydır. Hafta 7'de on test yazdık ve hepsi geçiyor. Ama bir test yalnızca kontrol ettiği şeyi korur. Hafta 7'de testleri bir cevap anahtarına benzetmiştik. Cevap anahtarı yalnızca içindeki soruları puanlar. Anahtarda olmayan bir soru yanlış cevaplansa bile kimse fark etmez. Deney 2 ve Deney 3'te tam bunu göreceğiz: On testin hepsi geçecek, ama sunucuda bozuk davranışlar olacak. Onları bulacağız ve yakalayan testleri yazacağız.
- **Üçüncüsü: Kendi projen tam olmalı.** Bölüm 4'te, yedi haftanın ana becerilerini kendi projende bir kontrol listesiyle deneyeceksin. Eksik kalan adımları tamamlayacaksın.

**Hangi dosyaya ne yazacaksın?** Föydeki tabloda üç dosya var:
- **journey.py:** Yeni bir dosya. Deney 1'de on isteği gönderen kısa bir program.
- **test_server.py:** İki yeni test ekleyeceksin. Biri Deney 2'de, biri Deney 3'te.
- **server.py:** Yeni bir işlem yok. Deney 2'de üç satırını değiştireceksin. Sonra bu değişikliklerin bozduğu davranışları bulup satırları geri alacaksın: ikisini derste, üçüncüsünü ödevde.

Yani haftanın sonunda server.py başladığı hâline dönüyor. Bu hafta kataloğa bir şey eklemiyoruz; elimizdekini sınıyoruz.

**Haftanın sonunda şunları yapabileceksin:**
- Bir yanıtın durum koduna ve açıklamasına bakıp onu sunucuda hangi adımın verdiğini söylemek.
- Kullanıcının bildirdiği bir hatayı bir teste çevirmek, testin kaldığını görmek ve hatayı düzeltmek.
- Hangi işlemlerin testi olmadığını bir tabloyla bulmak ve eksik testi yazmak.
- Kendi projendeki eksik adımları bulup tamamlamak.

### Haftanın planı

Üç koşulu sırayla ele alıyoruz. Deney 1 birinci koşul için: isteğin yolu. Deney 2 ve Deney 3 ikinci koşul için: testler. Bölüm 4 üçüncü koşul için: kendi projen.
- **Deney 1:** On isteğin yanıtını önce tahmin edeceğiz, sonra göreceğiz. Her yanıtı sunucuda hangi adımın verdiğini bulacağız ve her isteği kodda adım adım izleyeceğiz.
- **Deney 2:** Bir ekip arkadaşımız üç satırı "sadeleştirecek" ve testlerin hepsi yine geçecek. Kodu bilerek bozuyoruz, çünkü gerçek projelerde kod çoğu zaman böyle, iyi niyetli küçük bir değişiklikle bozulur. Sonra bir kütüphaneci bir hata bildirecek. Hatayı bu bildirimden yola çıkarak bulacağız.
- **Deney 3:** Testlerin haritasını çıkaracağız. Testi olmayan bir işlem için test yazacağız. Bu test, ikinci bir hatayı yakalayacak.
- **Bölüm 4:** Projendeki eksikleri bir kontrol listesiyle bulacağız. Hafta 9 bu projenin üstüne kurulacak.

**Neden testler için iki deney var?** İkisinin yönü ters. Deney 2'de hatayı bir kullanıcı bildiriyor; biz arkasından test yazıyoruz. Deney 3'te kimse bir şey bildirmiyor; eksik testi biz arayıp buluyoruz. Yani hatayı kullanıcıdan önce buluyoruz.

**Ödev:** Üç parçası var. README belgesine hata yanıtlarını ekleyeceksin. Ekip arkadaşımızın üçüncü değişikliğini, bir okurun bildirdiği hatadan yola çıkarak bulacaksın. Deney 1'deki üç sonuç için de test yazacaksın.

### Başlamadan önce: Birkaç kelime

Bu hafta yeni bir araç yok. Ama birkaç kelimeyi sık duyacaksın. Hepsini burada bir kez tanıyalım.

- **İsteğin yolu ve adımlar:** Bir istek sunucuda sırayla dört aşamadan geçer. Bu sıraya isteğin yolu, her aşamaya adım diyoruz. Adımları Deney 1'de tek tek göreceğiz.
- **Hata bildirimi:** API'yi kullanan birinin yazdığı kısa not. Üç şey söyler: Hangi isteği gönderdim, ne bekliyordum, ne geldi. Arabanı tamirciye götürdüğünü düşün. "Sabah çalıştırınca bir ses geliyor" dersin. Tamirci önce o sesi kendisi duymak ister. Biz de bildirilen hatayı önce bir testle kendimiz göreceğiz.
- **Testlerin haritası:** Sunucunun her işlemini ve onu kontrol eden testleri yan yana yazdığımız tablo. Tablodaki boş bir yer, hiçbir testin korumadığı bir davranış demek.
- **Kapsam (coverage):** Testlerin kodun ne kadarını kontrol ettiği. Testlerin haritası, kapsamı gözle görmemizi sağlıyor. Bu kelimeyi Hafta 7'nin 7.3 alıştırmasının ek notunda görmüştük.

**Hatırlatma:** Hafta 7'den bir kelime bu hafta da çok geçecek: Bir testin **kalması**, geçmemesi demek. Bu hafta "test kaldı" dediğimizde hep bunu kastediyoruz.

### 0.1 Başlangıç dosyaları

**Ne yapıyoruz?** Hafta 7'nin sonundaki dört dosyayla başlıyoruz. Föydeki tablo, her dosyanın son hâlinin nerede olduğunu söylüyor. Kendi dosyandan emin değilsen oradaki hâliyle karşılaştırabilirsin:
- **server.py:** Hafta 6'nın 7.3 bölümünde. Hafta 7'de değişmedi.
- **database.py:** Hafta 7'nin 6.1 bölümünde.
- **reset_db.py:** Hafta 7'nin 6.2 bölümünde.
- **test_server.py:** Hafta 7'nin 6.3 bölümünde. İçinde on test var.

Karşılaştırmakla uğraşmak istemiyorsan haftanın başlangıç dosyalarını kullan; bağlantıları föyde. Föydeki çıktılar o dosyalarla alındı.

**Dikkat:** Hafta 6'nın Deney 6'sında database.py dosyasına "echo eşittir True" ayarını eklemiştik. Onu kaldırdığından emin ol. Bu ayar dururken Deney 2'de bir test kalırsa, aradığın satır yüzlerce SQL satırının arasında kaybolur. Satırın olması gereken hâli föyde yazıyor: create_engine'in parantezinde yalnızca DATABASE_URL olmalı.

**Hafta 7'nin ödevini yaptıysan:** 7.2 ve 7.3 alıştırmalarında eklediğin testleri silme. Yalnızca şunu bil: Senin test sayın föydekinden fazla görünecek, satır numaraları da farklı olacak. Bu bir hata değil. 7.3'te PUT için yazdığın test hakkında Deney 3'te ayrıca bir not var.

### 0.2 Veritabanını başlat ve testleri çalıştır

**Ne yapıyoruz?** İki komut çalıştırıyoruz:
1. docker start book-db. Testler Hafta 6'daki veritabanını kullanıyor; book-db kapsayıcısı çalışıyor olmalı.
2. python -m pytest. Sanal ortam etkinken, server.py ile aynı klasörde çalıştırıyoruz.

**Çıktıda neye bakıyoruz?** Föydeki çıktıda üç satır var:
- "collected 10 items": pytest on test buldu.
- test_server.py satırındaki on nokta: Her nokta, geçen bir test.
- En alttaki "10 passed": On testin hepsi geçti.

**Hatırlatma: Bir test ne yapıyordu?** Hafta 7'de gördüğümüz gibi bir test, bir istek gönderen ve yanıtı kendisi kontrol eden küçük bir fonksiyondur. Kontrolü assert satırları yapar: Her assert, yanıttan gelen değeri bizim beklediğimiz değerle karşılaştırır. Föy bunu test_server.py dosyasındaki ilk testte, test_get_book testinde gösteriyor. Test, 42 numaralı kitabı okuyan isteği gönderiyor. Sonra iki şeyi kontrol ediyor: Gelen durum kodu, beklediğimiz 200 mü? Gelen ad, beklediğimiz ad mı?
- assert satırlarının hepsi doğruysa test geçer. Çıktıda bir nokta görünür.
- Bir assert yanlışsa test o satırda kalır. Çıktıda F harfi görünür ve pytest, gelen değerle beklenen değeri yan yana gösterir.
- Her testten önce veritabanı başlangıç hâline getirilir. Bunu Hafta 7'nin 2.3 bölümünde kurmuştuk. Bu yüzden beklediğimiz değerleri önceden biliyoruz.

Çıktıdaki on nokta, on testin onunun da geçtiğini gösteriyor. On test geçiyorsa başlamaya hazırsın. Geçmeyen bir test varsa önce onu Hafta 7'deki adımlarla düzelt.

**Neden?** Bu hafta testlere hem güveneceğiz hem de onları sorgulayacağız. Deney 2'de "Testler geçiyor, ama bir şey bozuk" diyeceğiz. Bunu diyebilmek için önce testlerin gerçekten geçtiğini görmeliyiz.

**Akılda kalsın:**
- Bilgisayarını kapatıp açtıysan önce Hafta 6'nın yeniden başlatma ek notundaki dört adımı izle. En çok unutulan adım: docker start book-db.
- Deneylerde uvicorn ile sunucu başlatmıyoruz. Hafta 7'deki gibi, istekleri TestClient doğrudan uygulamaya iletiyor. Deney 1'deki istekler de böyle gidiyor. Sunucuyu yalnızca Bölüm 4'teki kontrol listesinde başlatacağız.

**Bölüm 0'ın sonunda:** Elimizde on testi geçen bir proje var. Şimdi birinci koşula geçiyoruz: Sunucu bir isteğe nasıl yanıt veriyor?

---

## Deney 1: Yanıtı kim verdi?

**Neredeydik?** Bölüm 0'da haftanın sorusunu sorduk: Katalog, üstüne yeni şeyler eklemeye hazır mı? Birinci koşul şuydu: Sunucunun bir isteğe nasıl yanıt verdiğini bilmelisin. Yedi haftada çok sayıda istek gönderdik ve yanıtlarını okuduk. Ama her yanıta tek başına baktık. Hiç şunu sormadık: Bu yanıtı sunucunun hangi parçası verdi?

**Bu deneyde ne yapıyoruz?** On istek göndereceğiz. Her birinin yanıtını önce tahmin edeceğiz, sonra göreceğiz. Sonra her yanıtı sunucuda hangi adımın verdiğini bulacağız. En son da her isteği kodda baştan sona izleyeceğiz: Hangi adımlardan geçti, hangi satırda döndü?

**Neden?** Bir hastaneyi düşün. Hasta önce danışmaya gelir. Danışma onu doğru bölüme yönlendirir. Öyle bir bölüm yoksa hasta daha kapıda geri döner. Sonra hemşire ateşini ve tansiyonunu ölçer. Bir değer eksikse doktora hiç geçilmez. En son doktor muayene eder, dosyaya bakar ve kararı verir.

Hasta geri çevrildiğinde "Beni kim geri çevirdi?" diye sorabilir. Cevap danışma, hemşire ya da doktor olabilir. Sunucu da böyle çalışıyor. Bir yanıtın hangi adımdan geldiğini bilirsen, sorunun nerede olduğunu da bilirsin. Bu adımları 1.3'te tek tek göreceğiz.

### 1.1 Önce tahmin et

**Ne yapıyoruz?** Föyde on isteklik bir tablo var. Her istek için yalnızca durum kodunu tahmin ediyorsun. Föy ekranda açık olduğu için tabloya yazamazsın. İstek numaralarını defterine ya da bir not dosyasına yaz ve tahminlerini karşılarına ekle.

**Tablonun sütunları:** Beş sütun var: isteğin numarası, isteğin kendisi, varsa gövdesi ve isteğin neyi denediği. Son sütun, "Tahminin", boş. Onu sen dolduracaksın.

**Başlangıç durumu:** Veritabanı başlangıç hâlinde. 42, 57 ve 73 numaralı kitaplar var; 43 numaralı bir kitap yok. 42 numaralı kitabın Ece'den bir yorumu var. İstekler sırayla gönderilecek. Yani bir isteğin yaptığı değişiklik, sonraki istekleri etkileyebilir.

**Seçenekler:** Tahmin ederken şimdiye kadar gördüğümüz durum kodlarını hatırla:
- 200: İstek başarılı, yanıtta veri var.
- 201: Yeni bir kayıt oluşturuldu.
- 204: İstek başarılı, ama yanıtın gövdesi yok. Silmede görmüştük.
- 404: Aranan şey bulunamadı.
- 405: Adres var, ama bu metotla yapılan bir işlem yok.
- 409: İstek, sunucudaki veriyle çatışıyor. Aynı okurun ikinci yorumunda görmüştük.
- 422: İstek, alan kurallarına uymuyor.

**On istek neyi deniyor?** Tablonun dördüncü sütunu bunu söylüyor. Cevabı söylemeden satır satır okuyalım:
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
- **Farklı adımlarda dönen istekler.** Bir istek sunucuda sırayla birkaç adımdan geçer. Bu adımları 1.3'te göreceğiz. İstekleri, farklı adımlarda dönsünler diye seçtik. Bazıları ilk adımda, bazıları ikinci adımda, bazıları üçüncü adımda geri çevriliyor. Biri de bütün adımlardan geçiyor.
- **Şimdiye kadar gördüğümüz her durum kodu.** 404, 405, 409, 422 ve başarılı bir silmenin 204'ü. Hepsini önceki haftalarda ayrı ayrı görmüştük. Burada yan yana geliyorlar.
- **Yalnızca bir yeri farklı istek çiftleri.** 4. ve 5. istekler yalnızca puanda farklı. 6. ve 7. istekler yalnızca yorumda farklı. 9. ve 10. istekler ise tamamen aynı. Bir çiftte yanıt değişiyorsa, nedeni o tek farktır.

**Düşünmen gereken soru:** Bazı istekler iki ayrı nedenle reddedilebilir gibi görünüyor. 4. istekte hem kitap yok hem de puan kurala uymuyor. 6. istekte hem yorum boş hem de Ece'nin bu kitaba zaten bir yorumu var. Böyle bir istekte hangi kontrol önce yapılır? Hastanedeki gibi düşün: Hemşire mi önce geri çevirir, doktor mu?

**Neden önce tahmin?** Tahmin etmeden çıktıya bakarsan her yanıt sana mantıklı gelir. Önce tahmin edersen yanıldığın yerleri görürsün. Asıl öğrenme o yerlerde olur. Bu yüzden on tahminin hepsini yazmadan 1.2'ye geçme.

### 1.2 İstekleri gönder

**Ne yapıyoruz?** server.py ile aynı klasörde journey.py adında küçük bir dosya yazıyoruz. Dosya on isteği sırayla gönderiyor ve her yanıtı tek satırda yazıyor. Sunucu başlatmaya gerek yok. Hafta 7'deki gibi, TestClient istekleri doğrudan uygulamaya iletiyor.

**Bu bir test mi?** Hayır. journey.py, Hafta 1'den beri yazdığımız client.py gibi bir istemci. İstekleri gönderir ve yanıtları ekrana yazar. İçinde assert yok, pytest de onu çalıştırmaz. Yanıtlara biz bakıyoruz. TestClient'ı yalnızca sunucu başlatmadan istek gönderebilmek için kullanıyoruz. Bu deneyde yanıtları kontrol etmiyoruz, anlamaya çalışıyoruz: Her yanıtı hangi adım verdi? Testler Deney 2'de geri geliyor. Ödevde de Deney 1'deki üç sonucu testlere çevireceksin.

**Kodda üç parça var.** Föyde kodun altındaki tablo bu üç parçayı açıklıyor:
- **show fonksiyonu:** Bir yanıtı tek satırda yazar. 204 No Content, "işlem başarılı, ama yanıtın gövdesi yok" demektir. Silinen kitap artık olmadığı için sunucunun geri gönderecek bir şeyi yoktur. Bunu Hafta 4'ün Deney 1'inde görmüştük. Gövde boş olduğu için yanıtı JSON olarak okumak hata verir. Bu yüzden show fonksiyonu 204 yanıtında yalnızca durum kodunu yazar. 422 yanıtında yalnızca ilk hatanın yerini yazar, çünkü hatanın tamamı uzundur. Öteki yanıtlarda gövdenin tamamını yazar.
- **reset_database satırı:** İsteklerden önce veritabanını başlangıç hâline getirir. Hafta 7'de testlerin başında yaptığımızın aynısı. Böylece tahmin ederken düşündüğümüz durumla başlarız: 42, 57 ve 73 numaralı kitaplar ve Ece'nin yorumu.
- **On istek satırı:** Her satır bir istek gönderir ve yanıtı hemen show fonksiyonuna verir. Satırın başındaki etiket, isteğin numarası. İlk dokuz etikette iki noktadan sonra bir boşluk var; çıktıdaki sütunlar onuncu satırla hizalansın diye.

**Çalıştır:** Dosyayı python journey.py komutuyla çalıştırıyoruz. On satırlık bir çıktı geliyor.

**Çıktıyı okumak:** Her satırda isteğin numarası, durum kodu ve yanıtın özeti var. Üç örnek:
- **1. satır:** 422, sonra hatanın yeri: path ve book_id.
- **2. satır:** 404, sonra yanıtın gövdesi: "Not Found".
- **9. satır:** Yalnızca 204. Bu yanıtın gövdesi yok.

**Karşılaştır:** Şimdi kendi tahminlerini bu çıktıyla karşılaştır ve yanıldığın satırları işaretle. İki satıra özellikle bak: 4. ve 6. satırlar. 1.1'in sonundaki sorunun cevabı orada.

**Sırada ne var?** Çıktı bize yalnızca sonucu söylüyor. Her yanıtın nedenini 1.3'te birlikte bulacağız.

### 1.3 Kararı hangi adım verdi?

**Ne yapıyoruz?** Çıktıdaki on yanıtın her birini, onu veren adımla eşleştireceğiz. Önce adımları tanıyalım.

**Dört adım:** Bir istek sunucuya geldiğinde FastAPI şu sırayla ilerler. Bir adım isteği reddederse sonraki adımlara hiç geçilmez. Her adımın hastanedeki karşılığı da var:
1. **Yolu ve metodu eşleştirmek; hastanedeki danışma.** İsteğin yolunu ve metodunu karşılayan bir fonksiyon var mı? Bu soruyu dekoratörler cevaplar; örneğin kitap okuma fonksiyonunun üstündeki app.get satırı.
2. **Parametreleri ve gövdeyi kontrol etmek; hastanedeki hemşire.** Yol parametresi, sorgu parametresi ve gövde, fonksiyonun parametrelerinde yazılı türlere ve kurallara uyuyor mu? Gövdenin kuralları, parametrenin türü olan modelde yazılı. Hemşire gibi, bu adım da yalnızca gelen değerlere bakar; veritabanına bakmaz.
3. **Fonksiyonu çalıştırmak; hastanedeki doktor.** Bizim kodumuz çalışır. Kitap veritabanında var mı, bu okur bu kitaba daha önce yorum yazmış mı gibi, veriye bakan kurallar burada kontrol edilir. Doktor gibi, bu adım da dosyaya, yani veritabanına bakar.
4. **Yanıtı hazırlamak.** Fonksiyonun döndürdüğü nesne, yanıt modeline göre JSON'a çevrilir ve durum koduyla gönderilir. Hastanede doktorun kararını rapora yazmak gibi.

**Bu sıra nereden geliyor?** Sırayı FastAPI belirliyor. Ama ezberlemen gerekmiyor; 1.2'deki çıktı da bunu gösteriyor. 4. istekte kitap yoktu, yine de yanıt 404 değil 422 oldu. Demek ki gövde, kitaba bakılmadan önce kontrol edildi.

**4. adım ne zaman karar verir?** Bu on istekte hiç vermiyor. Bu adımda bir sorun çıkarsa yanıt 500 olur. Hafta 5'in 3.3 bölümünü hatırla: BookPublic modeli internal_note alanını reddetmiş, yanıt hazırlanamamış ve istemciye 500 gitmişti.

**Föydeki tablo:** On yanıtın her biri bir satır. Beş sütun var:
- **No:** İsteğin numarası.
- **Yanıt:** 1.2'deki çıktının o satırı.
- **Kararı veren adım:** Dört adımdan hangisi.
- **Neden:** O adımın neden böyle karar verdiği.
- **İlk gördüğümüz yer:** O yanıtı ilk gördüğümüz hafta. Anlamadığın bir satır olursa o haftaya dön.

Tabloyu okumadan önce, her yanıt için hangi adımın karar verdiğini kendin söylemeye çalış. Sonra tabloyla karşılaştır.

**Tabloyu birlikte okuyalım.** Satırları "Kararı veren adım" sütununa göre grupluyorum.

**1. adım, tablodaki adıyla Eşleştirme; yani danışmada geri dönenler:**
- **2. satır:** 404, açıklaması "Not Found". Tekil "book" yolunu karşılayan bir fonksiyon yok. Hafta 1 ve 2'de bu tekil adresi kullanmıştık; Hafta 3'te onu "books" yaptık. Açıklama bizim yazdığımız "Book not found" değil, FastAPI'nin "Not Found" yanıtı. Fonksiyonlarımızın hiçbiri çalışmadı.
- **3. satır:** 405, açıklaması "Method Not Allowed". Kitaplar yolu var, ama yalnızca GET ve POST için. Koleksiyonun tamamını silen bir fonksiyon yazmadık.

**2. adım; yani hemşirede geri dönenler.** Tabloda bu adım iki adla geçiyor: "Parametreler" ve "Gövde". Dördü de 422 aldı. Yanıttaki yer bilgisi, sorunun nerede olduğunu söylüyor: "path" yol, "query" sorgu, "body" gövde demek.
- **1. satır, Parametreler:** "abc" bir tam sayıya çevrilemez. Hatanın yeri yol parametresi.
- **8. satır, Parametreler:** "hayır" bir mantıksal değere, yani True ya da False değerine çevrilemez. "false", "0" ya da "no" gönderilseydi kabul edilirdi. Hatanın yeri sorgu parametresi.
- **4. satır, Gövde:** 43 numaralı kitap yok, ama bunu söyleyecek olan fonksiyon hiç çalışmadı. Gövdedeki puan, fonksiyon çağrılmadan önce reddedildi.
- **6. satır, Gövde:** Ece'nin bu kitaba zaten yorumu var, yani istek 409 alabilirdi. Ama boş yorum, fonksiyon çalışmadan reddedildi.

**3. adım, tablodaki adıyla Fonksiyon; yani doktorda karar verilenler:**
- **5. satır:** 404, açıklaması "Book not found". Gövde bu kez kurallara uyuyor. Fonksiyon çalıştı, kitabı veritabanında bulamadı ve bizim HTTPException satırımız yanıt verdi.
- **7. satır:** 409. Gövde kurallara uyuyor. Fonksiyon, Ece'nin bu kitaba yazdığı yorumu veritabanında buldu.
- **9. satır:** 204. Kitap silindi. Yanıtın gövdesi yok.
- **10. satır:** 404, açıklaması "Book not found". Aynı istek ikinci kez geldi; silinecek kitap artık yok.

**Tablodan üç sonuç çıkıyor:**
- **Aynı durum kodunu farklı adımlar verebilir.** 2. ve 5. isteklerin ikisi de 404 aldı. 2. istekte danışma, yani FastAPI, "bu yol yok" dedi. 5. istekte doktor, yani bizim fonksiyonumuz, "bu kitap yok" dedi. Açıklamaya bakmadan ikisini ayıramazsın.
- **Bir istek iki kuralı birden çiğnediğinde, önce 2. adımın kuralı yanıt verir.** 4. ve 6. isteklerde fonksiyonun kontrol edeceği kurallar, yani 404 ve 409, hiç sorulmadı. Hafta 5'te kuralları iki yere yazmıştık: Değerin kendisine bakan kurallar modele ya da parametreye, veriye bakan kurallar fonksiyona. Bu ayrım, kuralların hangi sırayla kontrol edileceğini de belirliyor. Hastanedeki gibi: Hemşire geri çevirirse doktora hiç gidilmez.
- **Aynı istek farklı yanıt alabilir.** 9. ve 10. istekler tamamen aynı, ama biri 204, öteki 404 aldı. Yanıt, isteğin yanında sunucudaki veriye de bağlı.

**Sırada ne var?** Tablo bize hangi adımın karar verdiğini söyledi. Peki o adım kodun neresi? 1.4'te buna bakacağız.

### 1.4 Kodda nereye vardı?

**Ne yapıyoruz?** 1.3'teki tablo her yanıtı hangi adımın verdiğini söyledi. Şimdi her isteği server.py dosyasında baştan sona izliyoruz: Hangi adımlardan geçti, hangi satırda döndü ve neden o durum kodunu aldı?

**Bunu neden yapıyoruz?** Bir yanıtı koddaki bir satıra bağlayabilirsen, o yanıtı değiştirmek gerektiğinde nereye gideceğini bilirsin.

**Adımlar kodda nerede?** Föydeki küçük tablo, dört adımın kodda nerede durduğunu söylüyor:
- **Birinci adım, yolu ve metodu eşleştirmek:** Dekoratörlerde. Yani app.get gibi satırlarda.
- **İkinci adım, parametreleri ve gövdeyi kontrol etmek:** Fonksiyonun def satırındaki parametrelerde ve gövdenin modelinde.
- **Üçüncü adım, fonksiyonu çalıştırmak:** Fonksiyonun içindeki satırlarda.
- **Dördüncü adım, yanıtı hazırlamak:** Dekoratördeki status_code ve response_model ayarlarında.

**Birinci adımın baktığı yer:** server.py dosyasındaki sekiz dekoratör; föyde alt alta yazıyorlar. FastAPI, gelen her isteğin metodunu ve yolunu bu sekiz satırla karşılaştırır. Bu karşılaştırma yalnızca yolun biçimine bakar; veritabanına bakmaz. Süslü parantez içindeki book_id bir yol parametresidir: O parçaya ne yazılırsa yazılsın yol uyar. 42 de uyar, 43 de, "abc" de. Yazılan değerin bir tam sayı olup olmadığına ikinci adımda, o numarada bir kitap olup olmadığına üçüncü adımda bakılır.

**Föy nasıl gösteriyor?** Her istek için üç şey var: isteğin izi, kodda uğradığı satırlar ve durum kodunun nedeni. Satırlar isteğin uğradığı sırayla yazılı; fonksiyonun geri kalanı yok. Yorum satırları adımı söylüyor. Aşağı bakan ok altındaki satırı, sola bakan ok kendi satırını gösterir. "Burada döndü" yazan yer, yanıtın verildiği satır; istek ondan sonraki satırlara ulaşmadı.

**On isteğin izi:**
- **1. istek, kitap numarası yerine "abc":** Birinci adım geçti: Yol ve metot, get_book fonksiyonunun dekoratörüyle eşleşti. İkinci adımda döndü. Neden 422? "abc" bir tam sayıya çevrilemedi. Parametrenin türüne ya da kuralına uymayan istek 422 alır; fonksiyonun içi hiç çalışmaz.
- **2. istek, tekil "book" yolu:** Birinci adımda döndü. Neden 404? Sekiz dekoratörün yollarının hepsi "books" ile başlıyor; tekil "book" yolu hiçbirine uymuyor. İsteğin yolu hiçbir dekoratöre uymazsa FastAPI 404 Not Found verir. Fonksiyonlarımızın hiçbiri çalışmadı.
- **3. istek, kitaplar yoluna DELETE:** Yine birinci adımda döndü. Neden 405, neden 404 değil? Bu kez yol uyuyor: Kitaplar yolu iki dekoratörde var. Ama o iki satırın metotları get ve post; delete değil. İsteğin yolu uyar ama metodu uymazsa FastAPI 405 Method Not Allowed verir. Fonksiyonlarımızın hiçbiri çalışmadı.
- **4. istek, olmayan kitaba puan 9:** Birinci adım geçti: update_book fonksiyonuyla eşleşti. İkinci adımda döndü. Kimlik geçerliydi: 43 bir tam sayı ve sıfırdan büyük. Ama gövde BookUpdate modeline göre kontrol edildi ve modeldeki "le eşittir 5" kuralı, yani "en fazla 5", 9'u reddetti. Neden 422, neden 404 değil? Kitabın olup olmadığına üçüncü adımda, fonksiyonun içinde bakılır. İstek oraya ulaşmadı.
- **5. istek, olmayan kitaba puan 4:** İlk iki adım geçti: Kimlik geçerli, puan kurala uyuyor. Üçüncü adımda döndü: Fonksiyon çalıştı, kitabı arayan satır None buldu ve "if book is None" satırının altındaki raise yanıt verdi. Neden 404? 4. istekle tek farkı puan. Puan kurala uyduğu için istek bu kez üçüncü adıma ulaştı ve fonksiyon kitabı bulamadı. 2. istekteki 404 ile durum kodu aynı, ama yeri farklı: Orada FastAPI "böyle bir yol yok" dedi; burada bizim kodumuz "böyle bir kitap yok" diyor.
- **6. istek, Ece'nin boş yorumu:** Birinci adım geçti: create_review fonksiyonuyla eşleşti. İkinci adımda döndü. Kimlik geçerliydi. Ama gövde ReviewCreate modeline göre kontrol edildi ve modeldeki "min_length eşittir 1" kuralı, yani "en az bir karakter", boş yorumu reddetti. Neden 422, neden 409 değil? Ece'nin eski yorumuna üçüncü adımda, fonksiyonun içinde bakılır. İstek oraya ulaşmadı.
- **7. istek, Ece'nin dolu yorumu:** İlk iki adım geçti: Kimlik geçerli, gövde kurallara uyuyor. Üçüncü adımda fonksiyon çalıştı ve iki kontrol yaptı. Önce: Kitap var mı? 42 var; devam etti. Sonra: Bu kitapta Ece'nin yorumu var mı? Var. Neden 409? 6. istekle tek farkı yorum. Yorum kurala uyduğu için istek bu kez üçüncü adıma ulaştı. Ama Ece'nin bu kitaba zaten bir yorumu var; istek sunucudaki veriyle çatıştı. 409 satırı yanıt verdi; yorumu veritabanına yazan satırlara ulaşılmadı.
- **8. istek, available için "hayır":** Birinci adım geçti: get_books fonksiyonuyla eşleşti. İkinci adımda döndü. Neden 422? 1. istekteki nedenle: "hayır" mantıksal bir değere çevrilemedi. Parametrenin türüne uymayan istek 422 alır; fonksiyonun içi hiç çalışmaz.
- **9. istek, 57 numaralı kitabı silmek:** Dört adımın hepsinden geçti. Birinci adım: delete_book fonksiyonuyla eşleşti. İkinci adım: 57 bir tam sayı ve sıfırdan büyük. Üçüncü adım: Fonksiyon kitabı buldu ve sildi. Neden 204? Hiçbir adım isteği geri çevirmedi ve geri gönderilecek bir şey kalmadı. Yanıt dördüncü adımda, dekoratördeki status_code ile 204 olarak ve gövdesiz gönderildi. On istek içinde dört adımın hepsinden geçen tek istek bu.
- **10. istek, aynı silme isteği:** İlk iki adım 9. istekle aynı. Üçüncü adımda döndü. Neden 404? İstek aynı, ama kitap artık yok. Kitabı arayan satır None buldu ve raise yanıt verdi. Kitabı silen satırlara ulaşılmadı.

**Fonksiyonun içinde de bir sıra var.** 7. isteğin kodunda görüldüğü gibi, create_review önce kitabın var olup olmadığına bakıyor. Kitap yoksa okurun yorumlarına hiç bakmadan 404 döner. Bu sırayı FastAPI değil, biz belirliyoruz: Kodda hangi kontrol önce yazıldıysa o önce yapılır. Ayrıntılar kontrollerin sırası ek notunda; bir istekte birden fazla 422 hatası olduğunda ne olduğu da orada.

**Ana fikir:** Bir istek sırasıyla yol ve metot eşleştirmesinden, parametre ve gövde kontrolünden ve bizim fonksiyonumuzdan geçer; en son yanıt hazırlanır. 404 Not Found ve 405 ilk adımdan, 422 ikinci adımdan, 404 Book not found ve 409 bizim fonksiyonumuzdan gelir. Bir istek birden fazla kuralı çiğnediğinde, yanıtı ilk sıradaki adım verir.

**Deney 1'in sonunda:** Birinci koşul tamam: Sunucunun bir isteğe nasıl yanıt verdiğini biliyoruz. Bir yanıta bakıp onu hangi adımın ve kodun hangi satırının verdiğini söyleyebiliyoruz. Deney 2'de ikinci koşula geçiyoruz: Bir şeyi bozduğumuzda testler haber veriyor mu?

---

## Deney 2: Testler geçiyor, ama…

**Neredeydik?** Deney 1'de birinci koşulu tamamladık: Sunucunun bir isteğe nasıl yanıt verdiğini biliyoruz. Şimdi ikinci koşuldayız: Bir şeyi bozduğunda testlerin sana haber vermeli.

**Hangi dosyadayız?** Deney 1'de journey.py dosyasıyla istek gönderdik ve yanıtlara yalnızca baktık; orada test yoktu. O dosyayla işimiz bitti. Şimdi Hafta 7'deki test dosyamıza, test_server.py dosyasına dönüyoruz. Bu dosyada on test var ve hepsi geçiyor. Testleri yine python -m pytest ile çalıştıracağız. Bu komut, adı test ile başlayan dosyalardaki testleri çalıştırır; journey.py dosyasını çalıştırmaz.

**Bu deneyde ne yapıyoruz?** Bir ekip arkadaşımız kodda üç küçük "sadeleştirme" yapacak. Testlerin hepsi yine geçecek. Bir hafta sonra bir kütüphaneci bir hata bildirecek. Bu bildirimden yola çıkarak hatayı bulacak ve düzelteceğiz.

**Neden?** Ekip arkadaşımız şunu diyecek: "Testler geçiyor, demek ki bir şey bozulmadı." Bu cümle yanlış. Testler yalnızca kontrol ettikleri şeyi korur. Cevap anahtarını hatırla: Anahtarda olmayan bir soru yanlış cevaplansa bile kimse fark etmez. Bu deneyde anahtarda olmayan bir soruyu, bir kullanıcının şikâyeti sayesinde bulacağız.

Hata ayıklamayı Hafta 7'de öğrenmiştik. Bu kez yolun başına bir adım daha ekleyeceğiz: Önce bildirimi bir teste çevireceğiz. Tamirci örneğini hatırla: Tamirci önce sesi kendisi duymak ister. Biz de hatayı önce bir testle kendimiz göreceğiz.

### 2.1 Üç "sadeleştirme"

**Ne yapıyoruz?** Bir ekip arkadaşımız server.py dosyasını okuyor ve üç satırı "sadeleştirmeyi" öneriyor: ikisini kısaltmayı, birini de update_book fonksiyonundaki satıra benzetmeyi. Bu üç değişikliği sırayla yapıyoruz, sonra testleri çalıştırıyoruz.

**Neden kodu bilerek bozuyoruz?** Gerçek projelerde kod çoğu zaman böyle bozulur: İyi niyetli, mantıklı görünen küçük bir değişiklikle. Bu üç değişiklik üç kurala göre seçildi:
- Her birinin akla yatkın bir gerekçesi var.
- Üçü de on testi geçiyor.
- Her biri farklı bir yoldan bulunacak. Birini bu deneyde kullanıcının bildirimiyle, birini Deney 3'te testlerin haritasıyla, birini de ödevde, 6.2 alıştırmasında bulacağız.

**Üç değişiklik:** Föyde her değişiklik için beş şey var: arkadaşımızın gerekçesi, eski satır, yeni satır, farkı söyleyen bir cümle ve bu farkın neyi değiştirdiği. Üçü de üçüncü adımda, yani fonksiyonların içinde. Dekoratörlere ve modellere dokunmuyoruz.

- **Birincisi get_books fonksiyonunda, yani kitap listesini veren GET isteğinde.** Gerekçe: "is not None yazmaya gerek yok." Eski satır "if available is not None" idi. Yeni satır yalnızca "if available". Fark: "is not None" silindi. Ne değişir?
  - Eski satır şunu soruyordu: İstekte available var mı? Varsa yalnızca uyan kitaplar dönüyordu. available true ise ödünçte olmayanlar, false ise ödünçte olanlar.
  - Yeni satır şunu soruyor: available değeri True mu?
  - available true isteğinde bir şey değişmez.
  - available false isteğinde değer False olduğu için if satırının altındaki satır çalışmaz ve sorguya koşul eklenmez. Bu yüzden ödünçte olan ve olmayan bütün kitaplar gelir: üç kitabın üçü de.

- **İkincisi replace_book fonksiyonunda, yani PUT işleminde.** Gerekçe: "update_book fonksiyonunda böyle yazdık; iki fonksiyon aynı olsun." Fark: model_dump'ın parantezine "exclude_unset eşittir True" eklendi. Ne değişir?
  - Eski satır gövdedeki bütün alanları kitaba yazıyordu. İstemci puanı göndermezse puan None olarak yazılıyordu.
  - Yeni satır yalnızca istemcinin gönderdiği alanları yazıyor.
  - Puan gönderilen istekte bir şey değişmez.
  - Puan gönderilmeyen istekte puan yazılmaz. Kitabın eski puanı yerinde kalır.
  - Yani PUT artık PATCH gibi çalışıyor. Oysa Hafta 4'te gördüğümüz gibi PUT, kitabın tamamını gönderilen hâliyle değiştirmeli.

- **Üçüncüsü create_review fonksiyonunda, yani yorum ekleyen POST isteğinde.** Gerekçe: "Okurun adına bakmak yeterli." Fark: Okurun eski yorumunu arayan sorgudan kitap koşulu silindi. Ne değişir?
  - Eski sorgu şunu soruyordu: Bu okurun bu kitapta yorumu var mı? Varsa yanıt 409 oluyordu.
  - Yeni sorgu şunu soruyor: Bu okurun herhangi bir kitapta yorumu var mı?
  - Okur aynı kitaba ikinci kez yorum yazarsa bir şey değişmez: Yine 409 alır.
  - Okur başka bir kitaba ilk yorumunu yazarsa da artık 409 alır. Örneğin 42 numaralı kitaba yorum yazmış olan Ece, 73 numaralı kitaba yorum yazamaz.

**Sonuç:** Hafta 7'de öğrendiğimiz gibi, değişiklikten sonra testleri çalıştırıyoruz: python -m pytest. Çıktı 0.2'dekiyle aynı: on nokta ve "10 passed". On testin hepsi geçti. Oysa üç değişikliğin üçü de sunucunun bir davranışını değiştirdi. Ekip arkadaşımız "Testler geçiyor, demek ki bir şey bozulmadı" diyor. Testlerin bu değişiklikleri neden yakalamadığını bu deneyin ve Deney 3'ün sonunda göreceğiz. Şimdilik değişiklikler kodda kalsın.

### 2.2 Bir hata bildirimi

**Ne oldu?** Bir hafta sonra kataloğu kullanan bir kütüphaneci şunu bildiriyor: "Ödünç verilmiş kitapları görmek için kitap listesini available eşittir false ile istedim. Üç kitabın üçü de geldi. Oysa ödünçte yalnızca 57 numaralı kitap var."

**Neden önce test?** Hafta 7'de hatayı bulmanın ilk adımının onu tekrar üretmek olduğunu görmüştük. Bunun en iyi yolu, bildirilen davranışı kontrol eden bir test yazmak. Test, hata düzelene kadar kalacak. Düzeldikten sonra da dosyada duracak: Hata geri dönerse test yine kalacak.

**Ne yapıyoruz?** Föydeki test_filter_not_available testini test_server.py dosyasının sonuna ekliyoruz. Testin iki parçası da bildirimden geliyor:
- **client satırı:** Kütüphanecinin gönderdiği istek. Kitap listesini, available değeri False olarak istiyoruz. params içine Python'un False değerini yazıyoruz; adreste "available eşittir false" olarak gidiyor.
- **assert satırı:** Kütüphanecinin beklediği sonuç. Kimlik listesi yalnızca 57'den oluşmalı, çünkü başlangıç veritabanında ödünçte olan tek kitap o.

Aradaki üç satır, gelen kitapların kimliklerini bir listeye topluyor. Hafta 7'deki test_search_books testinde de böyle yapmıştık.

**Çalıştır:** Yalnızca bu testi çalıştırıyoruz: python -m pytest -k not_available. Hafta 7'nin 4.2 bölümünden hatırla: -k, adında bu ifade geçen testi seçer. Test kalıyor.

**Çıktıyı okumak:** Föyde çıktının altında beş satırlık bir tablo var. Tablonun her satırı, çıktıdaki bir satırın ne dediğini açıklıyor:
- **"collected 11 items, 10 deselected, 1 selected":** On bir testten onu seçilmedi, biri seçildi. -k yalnızca bu testi çalıştırdı.
- **assert satırı; solda 42, 57, 73, sağda 57:** En önemli satır bu. Solda yanıttan gelen kimlikler, sağda beklediğimiz. Üç kitabın üçü de gelmiş; kütüphanecinin gördüğünün aynısı.
- **"At index 0 diff":** pytest listeleri öğe öğe karşılaştırır. İlk öğeler farklı: 42 ve 57.
- **"Left contains 2 more items, first extra item: 57":** Soldaki listede iki öğe fazla. Bu satır yanıltıcı olabilir. pytest listeleri sıra numarasıyla eşleştirir; sağda tek öğe olduğu için soldaki 57 ve 73 değerlerini "fazla" sayar. Gerçekte fazla olan kimlikler 42 ve 73. Bunu ilk satırdaki iki listeyi karşılaştırarak görürüz.
- **"Use -v to get more diff":** -v ile daha ayrıntılı bir karşılaştırma gösterilir. Burada ilk satır yeterli.

**Sonuç:** Hata artık elimizde; her çalıştırmada tekrar üretilebiliyor.

### 2.3 Bak: fonksiyona ne geldi?

**Neredeyiz?** Test kaldı, ama hata izinde server.py dosyası hiç geçmiyor. Sunucu hata vermedi; yalnızca yanlış bir liste döndürdü. Hafta 7'nin Deney 4'ündeki durumun aynısı: Hata yok, sonuç yanlış.

**Ne yapıyoruz?** get_books fonksiyonunun ilk satırına geçici bir print ekliyoruz. Satırın yeri föydeki kodda görünüyor. Bu print, available parametresinin fonksiyona hangi değerle geldiğini yazıyor. Hafta 7'de print satırını testin içine koymuştuk. Bu kez sunucudaki fonksiyonun içine koyuyoruz, çünkü merak ettiğimiz şey fonksiyona ne geldiği.

print satırında repr kullanıyoruz. repr, değeri Python'da yazıldığı gibi gösterir; Hafta 5'te boş metni görmek için kullanmıştık. Burada False değerini, tırnak içindeki false metninden ayırmamızı sağlıyor.

**Ne gördük?** Testi yeniden çalıştırıyoruz. Test hâlâ kalıyor; bu yüzden pytest, print satırının çıktısını da gösteriyor. Bunu Hafta 7'nin 4.3 bölümünde görmüştük. Çıktının "Captured stdout call" bölümünde "available: False" yazıyor. Yani parametre doğru gelmiş. Testte Python'un False değerini yazdık; 2.2'de gördüğümüz gibi bu değer adreste küçük harfle yazılmış false metni olarak gitti. FastAPI bu metni yeniden False değerine çevirdi. Deney 1'deki adımlarla söylersek ikinci adım doğru çalıştı. Sorun üçüncü adımda, yani fonksiyonun içinde olmalı.

**İsteğin izi:** Föy bu isteği 1.4'teki gibi baştan sona izliyor:
- **Birinci adım geçti:** Yol ve metot, get_books fonksiyonuyla eşleşti.
- **İkinci adım geçti:** Adresteki false metni False değerine çevrildi.
- **Üçüncü adımda hata var:** Fonksiyon çalıştı. Ama available False olduğu için "if available" satırındaki koşul sağlanmadı ve altındaki süzme satırı atlandı. Fonksiyon süzülmemiş listeyi, yani üç kitabın üçünü de döndürdü.
- **Dördüncü adım:** Liste 200 ile gönderildi.

Deney 1'deki on isteğin dokuzu bir adımda geri çevrilmişti. Bu istek hiçbir adımda geri çevrilmedi: Dört adımdan da geçti ve 200 aldı. Hata durum kodunda değil, yanıtın içeriğinde. Bu yüzden onu yalnızca içeriği kontrol eden bir test yakalayabildi.

**Koşul neden sağlanmadı?** Python'da if satırı, koşul olarak yazılan değer False ya da None ise altındaki satırı çalıştırmaz. Sıfır, boş metin ve boş liste de aynı şekilde "yanlış" sayılır.

**Föydeki tablo:** available üç değer alabiliyor. Tablonun her satırı bu değerlerden biri. Son iki sütun, aynı satırın iki yazımını yan yana koyuyor: kısa yazım "if available" ve uzun yazım "if available is not None".
- **1. satır, parametre hiç gönderilmedi:** available None olur. İki yazım da süzmüyor; bütün kitaplar geliyor. İkisi de doğru.
- **2. satır, true gönderildi:** available True olur. İki yazım da süzüyor; 42 ve 73 numaralı kitaplar geliyor. İkisi de doğru.
- **3. satır, false gönderildi:** available False olur. Kısa yazım süzmüyor; bütün kitaplar geliyor. Bu yanlış. Uzun yazım süzüyor; yalnızca 57 geliyor. Bu doğru.

İki yazım yalnızca üçüncü satırda ayrılıyor. Kütüphanecinin gönderdiği istek de tam o satır.

**Doğrusu ne?** Kısa yazım, False ile None değerini ayıramıyor. "is not None" ise başka bir soru soruyor: Parametre gönderildi mi? False gönderildiğinde de cevap "evet" olduğu için süzme yapılıyor. Hafta 1'de available parametresini tam bu üç durumu ayırmak için yazmıştık. Hafta 6'daki "is not None" satırı da aynı ayrımı koruyordu. Ekip arkadaşımızın "gereksiz" dediği üç kelime, aslında False ile None değerini birbirinden ayıran kelimelerdi.

### 2.4 Düzelt ve bütün testleri çalıştır

**Ne yapıyoruz?** Hatayı düzeltiyoruz. İki şey yapıyoruz:
1. print satırını siliyoruz.
2. "if available" satırını "if available is not None" olarak geri alıyoruz.

Düzeltmeden sonra get_books fonksiyonu Hafta 7'deki hâline dönüyor; fonksiyonun tamamı föyde. Öteki iki değişiklik şimdilik kodda kalsın: Deney 3 ve 6.2 alıştırması onlarla ilgili.

**Sonuç:** Bütün testleri python -m pytest ile çalıştırıyoruz. On bir test geçiyor. Yeni testi silmiyoruz: Bu satırı biri yine "sadeleştirirse" test kalacak.

**Testler bu hatayı neden yakalamadı?** Başlangıçtaki on testin hiçbiri kitap listesini available parametresiyle istemiyordu. Bozulan satır yalnızca available false geldiğinde çalışıyor. Testler o satıra hiç uğramadığı için hepsi geçti.

Testler bir hatanın olmadığını kanıtlamaz; yalnızca kontrol ettikleri durumları korur. Bütün durumların testini yazamayız, ama üç şey yapabiliriz:
- Önemli davranışların testini yazarız.
- Kodu değiştirmeden önce, değişikliğin etkilediği durumların testi var mı diye bakarız. Yoksa önce testi yazarız. "if available" satırını değiştiren biri bu soruyu sorsaydı, false durumunun testi olmadığını görürdü.
- Gözden kaçan bir hata bulunduğunda onu bir teste çeviririz. Böylece aynı hata ikinci kez gözden kaçmaz.

Deney 3'te testi olmayan durumları, bir kullanıcının bildirmesini beklemeden bulacağız.

**Deney 2'nin özeti: altı adım.** Föydeki tablo, Deney 2'de yaptığımız her şeyi adım adım özetliyor. Bir hata bildirildiğinde izleyeceğin yol bu. Tablonun üç sütunu var: adım, o adımı attığımız bölüm ve Deney 2'de ne yaptığımız. Adımların beşini Hafta 7'nin 4.4 bölümünden biliyoruz; birinci adım yeni. Tabloyu birlikte okuyalım:
1. **Bildirimi teste çevir.** Yeni adım bu. 2.2'de kütüphanecinin isteğini ve beklediği sonucu bir teste yazdık.
2. **Hatayı tekrar üret.** Yine 2.2'de: Test kaldı; yanıtta 42, 57 ve 73 numaralı kitaplar geldi. Kütüphanecinin gördüğünü biz de gördük.
3. **Daralt.** Yine 2.2'de: -k not_available ile yalnızca bu testi çalıştırdık.
4. **Bak, yani değeri yazdır.** 2.3'te: print ile fonksiyona gelen değeri gördük: False.
5. **Tahmin et ve dene.** Yine 2.3'te: Parametre doğru geldiğine göre sorun onu kullanan "if available" satırında olmalı dedik. Satırın üç değerle ne yaptığını tabloda inceledik: False ile None değerini ayırmıyor.
6. **Düzelt ve bütün testleri çalıştır.** Bu bölümde: "if available is not None" yazımına döndük; on bir test geçti.

**Neden önce test, sonra düzeltme?** Hatayı önce düzeltip sonra test yazsaydık, testin bu hatayı gerçekten yakalayıp yakalamadığını hiç görmezdik. Önce kalan, düzeltmeden sonra geçen bir test, hem hatayı hem de düzeltmeyi kanıtlar.

**Ana fikir:** Bütün testlerin geçmesi, yalnızca testlerin kontrol ettiği davranışların bozulmadığını gösterir. Bir hata bildirildiğinde önce bildirimi bir teste çeviririz ve testin kaldığını görürüz; sonra hatayı düzeltiriz. Testi silmeyiz: Aynı hata geri dönerse test yine kalır.

**Deney 2'nin sonunda:** Ekip arkadaşımızın üç değişikliğinden birini bulduk; onu bir kullanıcı bildirdi. Daha iyisi, hatayı kullanıcıdan önce bulmak. Deney 3'te bunu deneyeceğiz.

---

## Deney 3: Hangi davranışın testi yok?

**Neredeydik?** Hâlâ ikinci koşuldayız: Bir şeyi bozduğunda testlerin sana haber vermeli. Deney 2'de ekip arkadaşımızın üç değişikliğinden birini bulduk. Ama onu biz bulmadık; bir kullanıcı bildirdi. Yani hata bize ulaşmadan önce kullanıcıya ulaştı.

**Bu deneyde ne yapıyoruz?** Hatayı kullanıcıdan önce bulmaya çalışacağız. Önce testlerin haritasını çıkaracağız: Sunucunun her işlemini ve onu kontrol eden testleri bir tabloda eşleştireceğiz. Sonra testi olmayan bir işlem için test yazacağız. Bu test, ekip arkadaşımızın ikinci değişikliğini yakalayacak.

**Neden?** Testlerin kodun ne kadarını kontrol ettiğine kapsam diyoruz. Bir test yalnızca kontrol ettiği şeyi korur. Hangi davranışların hiç testi olmadığını görmeden, hangi hataların gözden kaçabileceğini bilemeyiz. Cevap anahtarını hatırla: Önce anahtarda hangi soruların eksik olduğunu bulacağız, sonra eksik soruyu anahtara ekleyeceğiz.

### 3.1 Testlerin haritası

**Bu bölümde iki tablo var.** Birincisi boş; onu sen dolduracaksın. İkincisi aynı tablonun doldurulmuş hâli; kendi tablonu onunla karşılaştıracaksın. İkisi de yeni tablolar; Deney 1'deki ve Deney 2'deki tablolarla ilgileri yok. Tablonun sorduğu soru şu: Hangi işlemi hangi test kontrol ediyor?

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

**Bir testi hangi hücreye yazarız?** Testin içindeki iki satıra bakarız. client satırı, testin tablodaki hangi satıra gideceğini söyler: metot ve yol. assert satırı, hangi sütuna gideceğini söyler: beklenen durum kodu. Föy bunu test_get_book testinde ok işaretleriyle gösteriyor. Bu test, 42 numaralı kitaba GET isteği gönderiyor ve 200 bekliyor. Bu yüzden GET /books/{book_id} satırının "Başarılı istek" sütununa yazılır. test_get_missing_book da aynı satıra gidiyor, ama 404 beklediği için "Hatalı istek" sütununa yazılır.

İki durum daha var:
- **Durum kodunu hiç kontrol etmeyen testler:** Örneğin test_search_books yalnızca gelen kitapların kimliklerine bakıyor. Başarılı bir yanıtın içeriğini kontrol ettiği için "Başarılı istek" sütununa yazılır.
- **Birden fazla istek gönderen testler:** Kontrol ettikleri asıl işlemin satırına yazılır. Örneğin test_create_book sonda bir de GET isteği gönderiyor, ama asıl kontrol ettiği işlem POST.

**Şimdi sen doldur:** test_server.py dosyasındaki on bir testin her birini oku ve adını tabloda yerine yaz. Föy ekranda açık olduğu için tabloya yazamazsın. Boş tabloyu defterine ya da bir not dosyasına kopyala ve orada doldur. Bitirmeden doldurulmuş tabloya bakma.

**Doldurulmuş tablo:** İkinci tabloyu satır satır okuyalım. Hatalı istek sütununda, testin beklediği durum kodu da yazıyor:
- **GET /books:** Başarılı istek sütununda test_search_books ve test_filter_not_available var. Hatalı istek sütununda test yok.
- **GET /books/{book_id}:** Başarılı istek sütununda test_get_book var. Hatalı istek sütununda iki test var: test_get_missing_book 404 bekliyor, test_negative_book_id 422 bekliyor.
- **POST /books:** Başarılı istek sütununda test_create_book var. Hatalı istek sütununda test_rating_out_of_range var; 422 bekliyor.
- **PUT /books/{book_id}:** İki sütunda da test yok.
- **PATCH /books/{book_id}:** Başarılı istek sütununda test_patch_rating var. Hatalı istek sütununda test_patch_null_title var; 422 bekliyor.
- **DELETE /books/{book_id}:** Başarılı istek sütununda test_delete_book_deletes_reviews var. Hatalı istek sütununda test yok.
- **GET /books/{book_id}/reviews:** İki sütunda da test yok.
- **POST /books/{book_id}/reviews:** Başarılı istek sütununda test yok. Hatalı istek sütununda test_second_review_conflict var; 409 bekliyor.

**Tablodan ne çıkıyor?** Boş hücreler, hiçbir testin korumadığı davranışlar. İki satırın iki sütunu da boş: PUT ve yorumları okumak. Bu iki işlemin hiç testi yok. Föydeki tabloda bu iki satır kalın yazıyla işaretli.

**Hangisinden başlıyoruz?** Yakın zamanda değiştirilen koddan: Değişen kod bozulmuş olabilir. PUT, ekip arkadaşımızın Deney 2'de değiştirdiği fonksiyonlardan biri ve onu hiçbir test kontrol etmiyor. Yorumları okuma işlemine kimse dokunmadı; onun testi Hafta 7'nin 7.2 alıştırmasında.

**Hafta 7'nin ödevini yaptıysan:** Senin tablon farklı: 7.2'nin testleri yorum satırlarını, 7.3'ün test_replace_book testi de PUT satırını dolduruyor. Ama bir testin var olması yetmez; neyi kontrol ettiği de önemli. 7.3'teki test yalnızca kitabın adına bakıyor. 3.2'de bunun neden yetmediğini göreceğiz.

### 3.2 PUT için bir test

**Ne yapıyoruz?** Haritada boş kalan PUT satırı için bir test yazıyoruz. Önce testin neyi kontrol etmesi gerektiğine karar vermeliyiz. Bunu Hafta 4'te yazdığımız PUT kuralı söylüyor.

**PUT'un kuralı:** Hafta 4'te şöyle yazmıştık: PUT, kitabın tamamını gövdede gönderilen hâliyle değiştirir. Gönderilmeyen alan eski değerini korumaz. Alan zorunluysa istek reddedilir, yani 422 alır. Varsayılan değeri varsa o değer yazılır.

**Test neden puana bakıyor?** replace_book fonksiyonu gövdeyi BookCreate modeline göre alıyor. Föy bu modeli gösteriyor; ok işaretli satır rating, yani puan. Varsayılan değeri olan tek alan o. Öteki alanlar zorunlu, yani her PUT isteğinde gönderiliyorlar. Bu yüzden Deney 2'deki değişiklik yalnızca puan gönderilmediğinde fark yaratır. Testimiz de tam bu yüzden puana bakıyor.

73 numaralı kitabın puanı 4,5. Testlerde kullandığımız new_book sözlüğü, test_server.py dosyasının başında duruyor. Bu sözlük veritabanındaki bir kitap değil; testlerin istek gövdesi olarak gönderdiği kitap. Föyde gösterilen hâlinin sonundaki not "rating yok" diyor. Kurala göre, new_book ile PUT isteği gönderilince kitabın puanı None olmalı.

**Test ne yapıyor?** Föydeki test_replace_book testini test_server.py dosyasının sonuna ekliyoruz. Testin client satırı, 73 numaralı kitaba new_book ile bir PUT isteği gönderiyor. Sonra üç assert satırı geliyor:
- Durum kodu 200 olmalı.
- Kitabın adı "Test Kitabı" olmalı; yani kitap gerçekten değişmiş olmalı.
- Puan None olmalı. Bu satırdaki "is None", değerin None olup olmadığını kontrol eder. Yanıttaki null, Python'da None olarak okunur.

3.1'deki kurala göre bu test, PUT /books/{book_id} satırının "Başarılı istek" sütununa yazılır, çünkü 200 bekliyor.

**Hafta 7'nin 7.3 alıştırmasını yaptıysan:** Dosyanda zaten test_replace_book adlı bir test var. Aynı adla ikinci bir fonksiyon yazma: Python'da aynı adlı ikinci fonksiyon birincinin yerine geçer ve pytest yalnızca birini çalıştırır. Bunun yerine, var olan testine son assert satırını, yani puan satırını ekle. O testin Deney 2'deki değişiklikten sonra neden geçtiğini de düşün: Yalnızca adı kontrol ediyordu.

**Çalıştır:** Bütün testleri python -m pytest ile çalıştırıyoruz. Bu kez on iki test var. Çıktıda on bir nokta ve bir F harfi görünüyor: On biri geçti, yeni test kaldı.

**Çıktıyı okumak:** Föydeki çıktıda üç yere bakıyoruz:
- **Büyüktür işaretli satır:** Testin kaldığı satır. Puanın None olmasını bekleyen son assert satırı.
- **E ile başlayan satır:** "assert 4,5 is None". Yanıttaki puan 4,5; biz None bekliyorduk.
- **Satır numarası:** test_server.py dosyasının 138. satırı. Hafta 7'nin ödevini yaptıysan sende farklı bir numara görünür.

İlk iki assert satırı ise geçti: Durum kodu 200 ve kitabın adı değişmiş. Ama puanı hâlâ 4,5.

**İsteğin izi:** Föy bu isteği de baştan sona izliyor:
- **Birinci adım geçti:** Yol ve metot, replace_book fonksiyonuyla eşleşti.
- **İkinci adım geçti:** 73 geçerli bir kimlik. Gövde de BookCreate kurallarına uyuyor, çünkü puan zorunlu değil.
- **Üçüncü adımda hata var:** Fonksiyon çalıştı ve 73 numaralı kitabı buldu. Ama kitabı güncelleyen satırda, gönderilmeyen puan sözlüğe girmedi. Kitaptaki 4,5 yerinde kaldı.
- **Dördüncü adım:** Kitap 200 ile gönderildi: adı yeni, puanı eski.

Deney 2'deki istek gibi bu istek de hiçbir adımda geri çevrilmedi ve 200 aldı. Hata yine yanıtın içeriğinde; onu puanı kontrol eden assert satırı yakaladı.

**Puan neden 4,5 kaldı?** Sorun, 2.1'de replace_book fonksiyonunda değiştirdiğimiz satırda. Föy, eski satırla yeni satırın aynı istekte ne yaptığını yan yana gösteriyor. İstek gövdesi new_book; içinde puan yok.
- **Eski satır:** Parantezi boş olan model_dump. Modeldeki bütün alanları sözlüğe koyar. Gönderilmeyen puan da varsayılan değeri None ile sözlüğe girer. sqlmodel_update sözlükteki her alanı kitaba yazar ve kitabın puanı None olur. PUT kuralına uyan sonuç bu.
- **Yeni satır:** Parantezinde "exclude_unset eşittir True" olan model_dump. Yalnızca gönderilen alanları sözlüğe koyar; bunu Hafta 4'ün Deney 3'ünde görmüştük. Puan gönderilmediği için sözlükte yok. sqlmodel_update yalnızca sözlükteki alanları kitaba yazar. Kitabın puanı değişmez ve 4,5 olarak kalır.

Föydeki iki sözlüğe bakarsan aralarındaki tek fark, sondaki "rating: None" parçası. Test de tam bu farkı yakaladı.

**PATCH ile PUT'un farkı:** Bu davranış PATCH için doğru, PUT için yanlış. Ekip arkadaşımızın "iki fonksiyon aynı olsun" gerekçesi, iki işlemin farkını gözden kaçırıyor. PATCH "yalnızca gönderdiğimi değiştir" der. PUT ise "kitap artık tam olarak bu olsun" der.

### 3.3 Düzelt

**Ne yapıyoruz?** replace_book fonksiyonundaki satırı eski hâline getiriyoruz: model_dump'ın parantezindeki "exclude_unset eşittir True" kısmını siliyoruz. Satırın düzeltilmiş hâli föyde.

**Sonuç:** Testleri python -m pytest ile çalıştırıyoruz. On iki testin hepsi geçiyor.

**Neredeyiz?** Ekip arkadaşımızın üç değişikliğinden ikisini bulduk. Birini Deney 2'de bir kullanıcı bildirdi. Ötekini Deney 3'te, kullanıcıdan önce, testlerin haritasıyla bulduk. Üçüncüsü, yorumlardaki değişiklik, hâlâ kodda. Hiçbir test onu yakalamıyor ve henüz kimse bildirmedi. Onu ödevde, 6.2 alıştırmasında bulacaksın.

**Ana fikir:** Testlerin kapsamını, yani her işlemi ve her önemli durumu kontrol edip etmediklerini görmek için işlemleri ve testleri bir tabloda eşleştiririz. Boş kalan hücreler, hiçbir testin korumadığı davranışlardır. Bir test, kontrol etmediği alandaki hatayı yakalamaz: Yalnızca adı kontrol eden bir PUT testi, puandaki hatayı görmez.

**Deney 3'ün sonunda:** İkinci koşulda neredeyiz? Testlerimiz artık bu iki hatayı da yakalıyor. Ama her şeyi korumuyorlar: Haritada hâlâ boş hücreler var. Bir testin var olması da yetmiyor; neyi kontrol ettiği önemli. Sırada üçüncü koşul var: Kendi projen tam olmalı.

---

## Bölüm 4: Projen tam mı?

**Neredeydik?** Üç deneyde kataloğa baştan sona baktık. Bir isteğin sunucudaki yolunu izledik. Testlerin neyi koruyup neyi korumadığını gördük. İlk iki koşul tamam. Sırada üçüncüsü var: Kendi projen tam olmalı.

**Proje ne demek?** Buradaki proje, yedi haftada yazdığın kitap kataloğu. Yani server.py, database.py, test_server.py ve README.md dosyaların.

**Bu bölümde ne yapıyoruz?** Bu bölümde yeni bir şey öğrenmiyorsun. Föyde dört tablo var ve her biri bir soru soruyor:
- Projen çalışıyor mu?
- İstek ve yanıtı açıklayabiliyor musun?
- Kodu değiştirip kontrol edebiliyor musun?
- Belgen tam mı?

Tabloların her satırı, bir haftanın ana becerisi. Her satır için üç şey yapıyorsun:
1. Örnek sütunundakini föye bakmadan yap ya da cevapla.
2. Sonucu föydeki cevapla karşılaştır.
3. Yapamadıysan ya da sonucun farklıysa, Eksikse sütunundaki bölüme dön ve o adımı şimdi tamamla.

Dört tablonun bütün satırlarını yapabildiğinde Hafta 9'a hazırsın.

**Neden?** Hafta 9'da bu kodun üstüne kullanıcı girişi ekleyeceğiz. Temelde bir eksik varsa, üstüne eklenen her şey de sallanır. Bu yüzden eksikleri şimdi kapatıyoruz.

**Bir uyarı:** Ekip arkadaşımızın üçüncü değişikliği, yorumlardaki değişiklik, hâlâ kodda. Onu 6.2 alıştırmasında düzelteceksin. Bu bölümdeki kontroller yorum eklemiyor, bu yüzden sonuçlarını değiştirmiyor. Ama 4.2'deki "bir okur bir kitaba yalnızca bir yorum yazabilir" kuralının kodda şu an bozuk olduğunu unutma.

### 4.1 Proje çalışıyor mu?

Föydeki ilk tabloda dört kontrol var. Her satırın üç sütunu var: kontrol, nasıl yapılacağı ve eksikse nereye dönüleceği.
- **Veritabanı çalışıyor ve sıfırlanabiliyor.** docker start book-db ile veritabanını başlatıyorsun, sonra python reset_db.py çalıştırıyorsun. Ekranda "Database reset: 3 books, 1 review" yazmalı. Bu komut, sonradan eklenen kitapları ve yorumları siler. Eksikse: Hafta 6'nın yeniden başlatma ek notu, 1.2 ve 5.1 bölümleri.
- **Sunucu başlıyor.** python -m uvicorn server:app ile sunucuyu başlatıyorsun, sonra tarayıcıda föydeki adresle docs sayfasını açıyorsun. Eksikse: Hafta 1; docs sayfası için Hafta 3'ün 8.2 bölümü.
- **Bütün testler geçiyor.** python -m pytest ile kontrol ediyorsun. Eksikse: Hafta 7.
- **Sunucu yeniden başlayınca eklenen kitap silinmiyor.** Bir kitap ekle, sunucuyu durdurup yeniden başlat, sonra kitabı oku. Eksikse: Hafta 6, 4.3.

### 4.2 İstek ve yanıtı açıklayabiliyor musun?

**Ne yapıyoruz?** İkinci tabloda kod yazmıyorsun. Bir isteğe ve yanıtına bakıp ne gördüğünü açıklıyorsun. Tabloda altı satır var. Her satırın üç sütunu var: yapabilmen gereken, bir örnek ve eksikse nereye dönüleceği.

- **1. satır: Bir isteğin metodunu, yolunu, sorgu parametrelerini ve gövdesini ayırmak.** Föyde iki örnek istek var. Birincisi kitapları arayan bir GET isteği: Yol /books, soru işaretinden sonra "search eşittir api" yazıyor. İkincisi 57 numaralı kitaba giden bir PATCH isteği; gövdesinde puan 3 yazıyor. Soru şu: Yol, sorgu parametresi ve gövde hangisi? Cevap föyde: Yollar /books ve /books/57. Sorgu parametresi, soru işaretinden sonraki "search eşittir api". Gövde, PATCH isteğiyle gönderilen puan. Metotlar da GET ve PATCH. Eksikse: Hafta 1, Hafta 2 ve Hafta 3.
- **2. satır: Bir isteği curl ile göndermek ve yanıtın başlıklarını görmek.** Örnek, sunucu çalışırken terminalde yazılan bir curl komutu: 57 numaralı kitaba DELETE isteği gönderiyor. Komuttaki "eksi i" seçeneği, yanıtın başlıklarını da gösterir. "Eksi X" seçeneği metodu belirler. Çıktının ilk satırında 204 No Content yazmalı. Altında başlıklar var, gövde yok. Dikkat: Bu istek 57 numaralı kitabı gerçekten siler. Denedikten sonra python reset_db.py çalıştır. Eksikse: Hafta 4, 5.1.
- **3. satır: Bir yanıtın durum kodunu ve gövdesini, onu hangi adımın verdiğiyle birlikte açıklamak.** Örnek, Deney 1'in on isteği; yani bugün yaptığımız iş. Örneğin 5. istek için şunu söyleyebilmelisin: Durum kodu 404. Gövdede "Book not found" yazıyor. Yanıtı üçüncü adım, yani fonksiyon verdi; çünkü 43 numaralı kitap yok. Eksikse: Bu haftanın Deney 1'i.
- **4. satır: PUT ile PATCH arasındaki farkı bir örnekle göstermek.** Örnek, Deney 3. Orada 73 numaralı kitaba içinde puan olmayan bir PUT isteği gönderdik. PUT "kitap artık tam olarak bu olsun" der; gönderilmeyen puan None olur. PATCH ise "yalnızca gönderdiğimi değiştir" der; gönderilmeyen puan olduğu gibi kalır. Eksikse: Hafta 4.
- **5. satır: Bir 422 yanıtında hatanın yerini ve nedenini okumak.** Yanıttaki "loc" alanı hatanın yerini, "msg" alanı nedenini söyler. Föydeki örnek: body, rating. Bu, "hata gövdede, rating alanında" demek. Bunu Deney 1'in 4. isteğinde gördük: Puan olarak 9 göndermiştik. Eksikse: Hafta 5.
- **6. satır: Bir kuralın modele mi, fonksiyona mı yazılacağına karar vermek.** Föyde iki örnek kural var. Birincisi: Yorumdaki score alanı 1 ile 5 arasında olmalı. İkincisi: Bir okur bir kitaba yalnızca bir yorum yazabilir. Karar verirken şunu sor: Kuralı kontrol etmek için değerin kendisine bakmak yetiyor mu, yoksa sunucudaki veriye de bakmak gerekiyor mu? Birinci kural için değere bakmak yeter. Bu yüzden modele yazılır ve uymayan istek 422 alır. İkinci kural için veritabanındaki yorumlara bakmak gerekir. Bu yüzden fonksiyona yazılır ve uymayan istek 409 alır. Eksikse: Hafta 5, Deney 5.

### 4.3 Kodu değiştirip kontrol edebiliyor musun?

**Ne yapıyoruz?** Üçüncü tablo iki şeyi soruyor: Kodu değiştirebiliyor musun? Değişikliğin doğru çalıştığını kontrol edebiliyor musun? Tabloda beş satır var. Sütunlar 4.2'deki gibi: yapabilmen gereken, bir örnek ve eksikse nereye dönüleceği.

- **1. satır: Modele yeni bir alan ya da kural eklemek ve geçerli ve geçersiz değerlerle denemek.** Kuralı yazmak işin yarısı. Öteki yarısı denemek. Föydeki örnek: Puan en fazla 5 olabilir; 4 kabul edilmeli, 9 ise 422 almalı. Yalnızca geçerli değeri denersen kuralın çalışıp çalışmadığını bilemezsin. Eksikse: Hafta 5.
- **2. satır: Tablo modeline bir alan ekledikten sonra veritabanını sıfırlamak gerektiğini bilmek.** Tablo modelleri, database.py dosyasındaki Book ve Review sınıfları. Python sınıfını değiştirmek, veritabanındaki tabloyu değiştirmez. Föydeki örnek: Book sınıfına pages, yani sayfa sayısı alanını eklemek. python reset_db.py çalıştırılmazsa ilk istek 500 alır, çünkü tabloda o sütun yoktur. Sıfırlayınca tablolar silinir ve yeni sınıfa göre yeniden oluşturulur. Eksikse: Hafta 6'nın 8.3 alıştırması.
- **3. satır: Bir davranış için test yazmak: hazırlık, istek, kontrol.** Bir testin üç bölümü var. Hazırlık: Veritabanını başlangıç hâline getirmek. Bunu Hafta 7'nin 2.3 bölümünden beri hazırlık fonksiyonu her testten önce kendiliğinden yapıyor. İstek: client ile isteği göndermek. Kontrol: assert ile yanıta bakmak. Föydeki örnek, bu haftanın iki testi: test_filter_not_available ve test_replace_book. İkisi de böyle kurulu. Eksikse: Hafta 7, Deney 1 ve Deney 2.
- **4. satır: Kalan bir testin çıktısında beklenen ve gelen değeri, hatanın satırını bulmak.** Çıktıda üç yere bakarsın. Büyüktür işaretiyle başlayan satır, testin kaldığı assert satırıdır. E ile başlayan satır, gelen değerle beklenen değeri yan yana gösterir. Dosya adının yanındaki sayı, satır numarasıdır. Föydeki örnek, Deney 3'teki çıktı: "assert 4,5 is None" satırında gelen değer 4,5, beklenen değer None; satır numarası 138. Eksikse: Hafta 7, 1.3 ve 3.2.
- **5. satır: Hata vermeden yanlış sonuç üreten bir kodun yerini daraltarak bulmak.** En zor satır bu. Ekranda bir hata mesajı yok; yalnızca sonuç yanlış. İzlenecek yol belli: Hatayı tekrar üret. Daralt, yani yalnızca ilgili testi çalıştır. Bak, yani print ile değeri gör. Bir tahmin yürüt ve dene. Sonra düzelt ve bütün testleri çalıştır. Föydeki örnek, Deney 2'deki süzme: available eşittir false isteği hata vermiyordu, ama üç kitabın üçünü de döndürüyordu. Eksikse: Hafta 7, Deney 4 ve bu haftanın Deney 2'si.

### 4.4 Belgen tam mı?

**Ne yapıyoruz?** Son tablo README belgen için. README, API'yi kullanacak birinin ilk okuduğu belge. Bu kişi sunucunun kodunu görmüyor; API'yi yalnızca bu belgeden öğreniyor. Belgeyi tasarlarken onun soracağı soruları sırayla düşünürüz. Föydeki tabloda yedi bölüm var ve her bölüm bir soruyu cevaplıyor:
1. **Başlık:** Bu hangi API, isteklerimi nereye göndereceğim? İçinde API'nin adı ve sunucunun adresi var.
2. **İşlemler:** Bu API ile neler yapabilirim? İçinde sekiz işlemin tablosu var: HTTP metodu, yol ve ne yaptığı.
3. **Örnekler:** Bir isteği tam olarak nasıl yazarım, ne cevap gelir? Her işlem için curl komutu, durum kodu, yanıt gövdesi ve hata durumları var.
4. **Alan kuralları:** İsteğim neden reddedildi? Alanların kuralları ve kurala uymayan isteğin aldığı 422 var.
5. **Veritabanı:** Projeyi kendi bilgisayarımda nasıl çalıştırırım? Veritabanını başlatma, sıfırlama ve sunucuyu başlatma komutları var.
6. **Hata yanıtları:** Aldığım hata ne demek? Hata durum kodları ve anlamları var.
7. **Testler:** Bir değişiklikten sonra her şeyin çalıştığını nasıl kontrol ederim? Testleri çalıştırma komutu var.

**Neden bu sıra?** Belge, okuyanın ihtiyaç sırasını izler. Önce API'nin ne yaptığı ve nasıl kullanıldığı gelir; ilk üç bölüm bu. API'yi yalnızca kullanan biri bu üç bölümle işini görür. Sonra bir isteğin neden reddedilebileceği gelir. En sonda da projeyi kendi bilgisayarında çalıştıracak ya da değiştirecek biri için bilgiler durur.

**Belgeyi yazarken üç kural:**
- **Her örnek gerçek olmalı.** Komutu kendin gönder ve gelen yanıtı olduğu gibi belgeye koy.
- **Hata durumlarını da yaz.** Okuyan kişi yalnızca başarılı yanıtı değil, ne zaman 404, 409 ya da 422 alacağını da bilmeli.
- **Belge kodla aynı kalmalı.** Kodu değiştirdiğinde belgeyi de değiştir. Belge ile kod arasındaki fark da bir hatadır. Belgeyi okuyup istek gönderen biri, yazanı değil kodun yaptığını görür.

**Belgende şimdi ne olmalı?** Hata yanıtları dışındaki bölümler. O bölümü 6.1 ödevinde ekleyeceksin. Belgen yoksa ya da bir bölümü eksikse, README ek notunu izle. Ek not, belgeyi boş bir dosyadan başlayıp bölüm bölüm yazdırıyor. Örneklerindeki yanıtlar bu haftanın koduna gerçekten gönderilmiş isteklerden alındı.

Son olarak belgedeki her örnek isteği bir kez gönder ve yanıtın belgedeki gibi olduğunu kontrol et.

**Bölüm 4'ün sonunda:** Dört tablonun her maddesini kendi projende denedin. İlk üç tabloda eksik kalan bir adım varsa, yeri Eksikse sütununda yazıyor. Belgende eksik varsa ek not var. Bunları tamamladığında üçüncü koşul da yerine geliyor: Projen tam.

---

## Bölüm 5: Bu haftanın sonundaki dosyalar

**Ne yapıyoruz?** Kendi dosyalarını föyün 5. bölümüyle karşılaştırıyorsun. Dosyaların haftanın sonundaki durumu şöyle:
- **database.py ve reset_db.py:** Bu hafta değişmedi.
- **server.py:** Haftanın sonunda Hafta 7'nin sonundaki hâline dönüyor. Ekip arkadaşımızın iki değişikliğini Deney 2'de ve Deney 3'te geri aldık. Üçüncüsünü 6.2 alıştırmasında geri alacaksın.
- **test_server.py:** On iki test var. Hafta 7'nin on testinin altında bu haftanın iki testi duruyor: test_filter_not_available ve test_replace_book. İkisi de föyde yeniden yazılı.
- **journey.py:** Onu Hafta 9'da kullanmayacağız.

**Dikkat:** Hafta 9'a bu dosyalarla ve 6.2 alıştırmasında düzelttiğin server.py ile başlayacağız. 6.2'yi atlama. Üçüncü değişiklik kodda kalırsa Hafta 9'un ilk isteği föydeki 201 yerine 409 alır. O istek, Ece'nin 73 numaralı kitaba yazdığı bir yorum; yani tam da üçüncü değişikliğin bozduğu davranış.

---

## Bölüm 6: Ödev

**Neredeydik?** On iki testimiz var ve hepsi geçiyor. Ama kodda ekip arkadaşımızın üçüncü değişikliği duruyor; belgemizde de hata yanıtları eksik.

**Ne yapıyoruz?** Ödevin üç parçası var. Her biri haftanın bir koşuluna bağlanıyor:
- **6.1, belge:** Projenin eksik kalan parçasını tamamlıyor. Üçüncü koşul.
- **6.2, bildirilen hata:** Deney 2'deki yolu bu kez tek başına yürüyorsun. İkinci koşul.
- **6.3, Deney 1'in testleri:** Deney 1'de öğrendiklerini testlerle koruyorsun. Birinci ve ikinci koşul birlikte.

### 6.1 README belgesine hata yanıtlarını eklemek

**Ne yapıyoruz?** README belgesinde "Testler" bölümünün üstüne "Hata yanıtları" bölümünü ekliyorsun. Bölümün metni föyde hazır.

**Neden?** Deney 1'de aynı durum kodunun farklı nedenlerle gelebildiğini gördük. API'yi kullanan biri, aldığı hatanın ne anlama geldiğini belgeden öğrenebilmeli.

**Bölümdeki tablo:** Beş satır var. Her satırda durum kodu, yanıttaki detail metni ve anlamı yazıyor:
- **404, "Not Found":** Böyle bir yol yok. Adresi kontrol et; koleksiyonun adı books.
- **404, "Book not found":** Yol doğru, ama bu kimlikle bir kitap yok.
- **405, "Method Not Allowed":** Yol var, ama bu HTTP metoduyla bir işlem yok.
- **409, "This reader has already reviewed this book":** Bu okur bu kitaba daha önce yorum yazmış.
- **422, hata listesi:** İstek alan kurallarına uymuyor. Ayrıntısı belgenin "Alan kuralları" bölümünde.

Tablonun altında bir cümle daha var: Yol ve metot doğru, ama istek birden fazla kurala uymuyorsa önce 422 döner. Bu, Deney 1'in ikinci sonucu: Gövde ve parametreler, kitabın var olup olmadığına bakılmadan kontrol edilir.

### 6.2 Kendin yaz: bildirilen ikinci hata

**Ne oldu?** Ekip arkadaşımızın üçüncü değişikliği hâlâ kodda. Bu kez bir okur, Ece, şunu bildiriyor: "42 numaralı kitaba yorum yazmıştım. Şimdi 73 numaralı kitaba ilk yorumumu yazmak istedim, ama 409 aldım. Bu okur bu kitaba zaten yorum yazmış diyor. Ben bu kitaba hiç yorum yazmadım."

**İstenenler:** Dört iş var:
1. Bildirimi bir teste çevir: test_review_other_book. Test, Ece'nin 73 numaralı kitaba yorumunu göndersin. Yanıtın 201 olduğunu ve yorumun kitabının 73 olduğunu kontrol etsin.
2. Testin kaldığını gör. Çıktıdaki assert satırında hangi durum kodu görünüyor? Ece'nin bildirdiği kodla aynı mı?
3. Hatanın yerini bul ve düzelt. Bütün testleri çalıştır.
4. Hafta 7'nin 7.2 alıştırmasındaki test_create_review testi bu hatayı neden yakalamadı? Bir cümleyle açıkla. O testte Can, 42 numaralı kitaba yorum yazıyordu. 7.2'yi yapmadıysan test, Hafta 7'nin 7.2 ek notunda.

**İpucu:** Yorumun kitabı, yanıttaki book_id alanında. 409 yanıtını yalnızca bir satır veriyor. O satıra hangi koşulda gelindiğini oku: Sorgu, Ece'nin yorumlarından hangilerini buluyor?

**Kontrol et:** Düzeltmeden sonra sonuç "13 passed" olmalı. Hafta 7'nin 7.2 ve 7.3 testlerini yazdıysan sayı daha fazla çıkar.

**Bu alıştırma nereye bağlanıyor?** Deney 2'nin altı adımına. Orada adımları birlikte attık; burada sen atıyorsun: Bildirimi teste çevir, hatayı tekrar üret, daralt, bak, tahmin et ve dene, düzelt.

### 6.3 Kendin yaz: Deney 1'in testleri

**Ne yapıyoruz?** Deney 1'in isteklerinden birçoğunun testi yok. Bu ödevde üçünü seçiyoruz, çünkü Deney 1'in iki ana sonucunu bunlar koruyor: ilk adımın verdiği iki yanıt ve kontrollerin sırası.

**İstenenler:** Bu üç davranış için birer test yazıyorsun:
1. **test_wrong_path:** Tekil "book" yoluyla 42 numaralı kitabı isteyen GET isteği 404 alır. Gövde de tam olarak detail, "Not Found" olur. Bu, Deney 1'in 2. isteği.
2. **test_method_not_allowed:** DELETE /books isteği 405 alır. Bu, 3. istek.
3. **test_invalid_body_before_missing_book:** 43 numaralı kitaba puan olarak 9 gönderen PATCH isteği 404 değil 422 alır. Hatanın yeri body, rating olur. Bu, 4. istek.

**İpucu:** Testlerin her biri Hafta 7'deki test_get_missing_book ve test_negative_book_id testlerine benziyor. Birinci testteki gövde kontrolü, "Book not found" ile "Not Found" yanıtlarını birbirinden ayırıyor. Neden önemli olduğunu Deney 1'deki 2. ve 5. isteklerde gördük.

**Kontrol et:** Sonuç "16 passed" olmalı. 7.2 ve 7.3 testlerin varsa daha fazla.

Cevaplar iki ek notta: 6.2'nin cevabı ve 6.3'ün cevabı. Önce kendin dene, sonra karşılaştır.

---

## Bölüm 7: Haftanın sonu

Föyün 7. bölümünde yedi soru var. İlk dördü Deney 1'le, beşincisi ve altıncısı Deney 2'yle, yedincisi Deney 3'le ilgili. Cevapları 7.1'de; önce kendin cevapla.

Sorulara geçmeden önce haftanın sorusuna dönelim: **Katalog, üstüne yeni şeyler eklemeye hazır mı?** Üç koşula tek tek bakalım:
- **Sunucunun bir isteğe nasıl yanıt verdiğini biliyoruz.** Dört adım var: yol ve metot eşleştirmesi, parametre ve gövde kontrolü, fonksiyonumuz ve yanıtın hazırlanması. 404 Not Found ve 405 ilk adımdan, 422 ikinci adımdan, 404 Book not found ve 409 fonksiyonumuzdan gelir.
- **Testlerimizin neyi haber verdiğini, neyi vermediğini biliyoruz.** Bütün testlerin geçmesi, yalnızca kontrol edilen davranışların bozulmadığını gösterir. Bir hata bildirilince önce test yazarız. Bildirim beklemeden de testlerin haritasına bakıp boş hücreleri buluruz.
- **Kendi projeni bir kontrol listesiyle denedin.** Eksik kalan adımı ve ödevi tamamladığında projen tam.

Yani cevap: Evet, ödevi bitirdiğinde hazır.

**Hafta 9'da ne var?** Şu an kataloğa herkes, herkesin adıyla yorum yazabiliyor. Hafta 9'un sorusu şu: Bu isteği kim gönderdi? Kullanıcıları, girişi ve tokeni ekleyeceğiz. İsteğin yoluna yeni bir kontrol girecek: kimlik kontrolü. Bu kontrol ikinci adımda, fonksiyonumuz çalışmadan önce yapılacak. Bu hafta öğrendiğin sıra orada işine yarayacak.

Föyün son bölümünde resmî belgelerin bağlantıları var. Merak ettiğin konuyu oradan okuyabilirsin.
