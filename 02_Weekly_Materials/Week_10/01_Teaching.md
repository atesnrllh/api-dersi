# Hafta 10 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) büyük resimle anlatır. Her bölümde üç şeyi söyler: Neredeydik, şimdi ne yapıyoruz ve neden yapıyoruz. Kısa cümlelerle yazıldı; sesli okumaya uygundur.

**Satır numaraları:** Kodu anlatırken satır numarası söylüyoruz. Bu numaralar föydeki kod kutularının solunda yazıyor ve her bölümde birden başlıyor. Okurken ya da dinlerken föyün aynı bölümünü yanında açık tut.

---

## Bölüm 0: Kim neyi yapabilir?

**Neredeydik?** Sunucu artık isteği kimin gönderdiğini biliyor. Ece'nin tokeni gelince tablosuna bakıyor, yanında 1 yazdığını görüyor: Ece. Bu bilgiyi şimdilik yalnızca yorumlarda kullanıyoruz. Örneğin Can, Ece'nin yorumunu silemiyor.

**Sorun ne?** Kitapları koruyan bir kural yok. Giriş yapmamış biri bile bütün kitapları silebilir.

**Geçen hafta bunu çözmemiş miydik?** Hayır. Geçen hafta yalnızca yorumları koruduk: Yorum yazmak için giriş gerekiyor, bir yorumu da yalnızca sahibi silebiliyor. Kitap işlemlerine hiç dokunmadık. Kitap silen işlem tokene bakmıyor; isteği kimin gönderdiğini sormadan kitabı siliyor.

**Nasıl çözüyoruz?** Önce kuralları yazıyoruz: Kim neyi yapabilir? Buna erişim denetimi deniyor. Üç tür kullanıcımız var:
- **Giriş yapmamış biri:** Kitapları ve yorumları okuyabilir. Başka bir şey yapamaz.
- **Okur, yani Ece ve Can:** Yorum da yazabilir. Yalnızca kendi yorumunu değiştirebilir ve silebilir.
- **Kütüphaneci, yani Selin:** Okurun yaptıklarını yapabilir. Ayrıca kitap ekleyebilir, değiştirebilir, silebilir ve kullanıcı listesini görebilir.

**Bir örnek: 57 numaralı kitabı silmek.** Aynı isteği üç kişi göndersin. Kurallara göre şöyle olmalı:
- **Giriş yapmamış biri:** Sunucu onu tanımıyor. 401.
- **Can:** Sunucu onu tanıyor, ama kütüphaneci değil. 403.
- **Selin:** Kütüphaneci. Kitap siliniyor, 204.

Bugün ise isteği kim gönderirse göndersin kitap siliniyor.

**Testlerde ne değişiyor?** Şimdiye kadar testler çoğunlukla "Bu işlem çalışıyor mu?" diye sordu. Bu hafta bir soru daha var: "Sunucu bu isteği reddediyor mu?" Güvenlik açıkları genellikle burada saklanır, çünkü reddedilmesi gereken isteği kimse denemez.

**Haftanın sorusu:** API'min yalnızca izin verdiğim istekleri yaptığından nasıl emin olurum?

**Akla gelen soru:**
- **Selin kütüphaneci. Başkasının yorumunu neden silemiyor?** Kuralı şimdilik böyle koyduk: Yorum, yazanın. Ödevde kütüphaneciye silme izni vereceksin.

### Haftanın planı

- **Deney 1:** İzni olmayan kişilerle kitap silmeyi ve değiştirmeyi deneyeceğiz. Sunucu üç isteği de kabul edecek. Yani açığı kendi gözümüzle göreceğiz.
- **Deney 2:** Kütüphaneci rolünü ekleyeceğiz. Artık kitapları yalnızca Selin değiştirebilecek.
- **Deney 3:** Yorum değiştiren yeni bir işlem gelecek. Giriş istiyor, ama Can yine de Ece'nin yorumunu değiştirebiliyor. Bunu düzelteceğiz.
- **Deney 4:** Kullanıcı listesini veren yeni bir işlem gelecek. Listeyi yalnızca Selin görebiliyor, ama içinde parola özetleri de var. Onları çıkaracağız.

**Hep aynı yolu izliyoruz:** Test yaz, kaldığını gör, kodu düzelt, testin geçtiğini gör.

**Ödev:** README belgesini güncelleyeceksin, kütüphaneciye yorum silme izni vereceksin ve tokenlere süre koyacaksın.

### Başlamadan önce: Birkaç kelime

- **Rol:** Kullanıcının türü. Bizde iki rol var: okur ve kütüphaneci.
- **401:** "Seni tanımıyorum." Token yok ya da geçersiz.
- **403:** "Seni tanıyorum, ama iznin yok." Can'ın kitap silmesi gibi.
- **Dekoratör:** Fonksiyonun hemen üstündeki, app ile başlayan satır. İşlemin adresi ve ayarları burada yazıyor.
- **Bağımlılık:** FastAPI'nin işlemden önce çalıştırdığı fonksiyon. Kodda Depends ile yazılıyor. Örneğin get_current_user, işlem başlamadan tokenin sahibini buluyor.
- **Yanıt modeli:** Yanıtta hangi alanların görüneceğini söylüyor. Modelde olmayan alan yanıta girmiyor. Kodda response_model diye yazılıyor.

### 0.1 Başlangıç dosyaları

**Ne yapıyoruz?** Hafta 9'un sonundaki altı dosyayla başlıyoruz: server.py, database.py, reset_db.py, passwords.py, auth.py ve test_server.py. Test dosyasında on altı test var.

**Dosyalarından emin değil misin?** Bu haftanın Starting_Code klasöründekileri al. Föydeki çıktılar o dosyalarla alındı.

**Geçen haftanın ödevini yaptıysan:** Yazdığın işlemler ve testler kalabilir. Yalnızca test sayın föydekinden fazla çıkar.

### 0.2 Veritabanını başlat

**Ne yapıyoruz?** 1. satırdaki komutla veritabanını başlatıyoruz. Bu hafta yeni paket kurmuyoruz.

**Akla gelen soru:**
- **Sunucuyu neden başlatmıyoruz?** Deneylerde bütün istekleri testler gönderiyor. Testler server.py dosyasındaki uygulamayı kendileri çalıştırıyor. Ama veritabanı gerçek; o yüzden onun açık olması gerekiyor.

---

## Deney 1 — Başarısız olması gereken istekler

**Neredeydik?** Kuralları yazdık. Föydeki tabloda duruyorlar. Örneğin kitabı yalnızca kütüphaneci silebilir.

**Sorun ne?** Kurallar yalnızca kâğıt üzerinde. Sunucunun onlardan haberi yok.

**Nasıl göreceğiz?** Yasak olan üç isteği gerçekten gönderiyoruz:
1. Giriş yapmamış biri 57 numaralı kitabı silmek istiyor.
2. Can aynı kitabı silmek istiyor.
3. Can kitabın adını değiştirmek istiyor.

Her istek için bir test yazıyoruz. Test, sunucudan "hayır" cevabını bekliyor.

**Bu deneyde ne yapacağız?**
- **1.1:** Üç testi yazacağız.
- **1.2:** Çalıştıracağız ve üçünün de kaldığını göreceğiz.

**Deneyin sonunda:** Sunucunun hangi kurallara uymadığını testlerle görmüş olacağız. Kodu Deney 2'de düzelteceğiz.

### 1.1 Üç test

**Neredeyiz?** Yasak olan üç isteği seçtik. Şimdi her biri için test dosyasının sonuna bir test ekliyoruz. Üçü de 57 numaralı kitapla ilgili.

**Birinci test: Giriş yapmamış biri kitabı siliyor.**
- **3. satır:** Silme isteği gidiyor. İçinde token yok.
- **4. satır:** 401 bekliyoruz: "Seni tanımıyorum."

**İkinci test: Can kitabı siliyor.**
- **12. satır:** Aynı istek, bu kez Can'ın tokeniyle gidiyor.
- **13. satır:** 403 bekliyoruz: "Seni tanıyorum, ama iznin yok."
  - **Doğrusu:** Bu isteği Selin göndermeli. O zaman kitap silinir ve yanıt 204 olur. Selin'i Deney 2'de ekleyeceğiz.

**Üçüncü test: Can kitabın adını değiştiriyor.**
- **21. satır:** Can yeni ad olarak "Değişti" gönderiyor.
- **22. satır:** Yine 403 bekliyoruz.
  - **Doğrusu:** Adı da Selin değiştirmeli. O zaman yanıt 200 olur.

**Her test sonunda bir de kitaba bakıyor.** 7 ve 16. satır kitabın hâlâ yerinde olduğunu, 25. satır adının değişmediğini kontrol ediyor. Çünkü sunucu "hayır" deyip kitabı yine de silmiş olabilir. Yalnızca yanıta bakarsak bunu fark etmeyiz.

**Bölümün sonunda:** Üç kuralı test olarak yazdık. Sunucunun bunlara uyup uymadığını 1.2'de göreceğiz.

**Akla gelen iki soru:**
- **Kodu düzeltmeden neden test yazıyoruz?** Test bugün kalır, düzeltmeden sonra geçerse kuralı gerçekten kontrol ettiğini biliriz.
- **İlk test kitabı silerse ikinci test onu nasıl buluyor?** Her testten önce veritabanı başlangıç hâline dönüyor. Kitap yeniden yerinde oluyor.

### 1.2 Çalıştır

**Ne yapıyoruz?** 1. satırdaki komutla bütün testleri çalıştırıyoruz.

**Çıktı ne diyor?** 2. satırda on altı nokta ve üç F var. Noktalar geçen eski testler, F'ler kalan yeni testler. Nedenlerine bakalım; soldaki sayı gelen yanıt, sağdaki beklediğimiz:
- **8. satır:** 204 geldi, 401 bekliyorduk. Giriş yapmamış biri kitabı sildi.
- **13. satır:** 204 geldi, 403 bekliyorduk. Can kitabı sildi.
- **18. satır:** 200 geldi, 403 bekliyorduk. Can kitabın adını değiştirdi.

**Kod mu yanlış, test mi?** Bu kez kod yanlış. Testler istediğimiz kuralı söylüyor, sunucu ona uymuyor. O yüzden testleri değil, kodu düzelteceğiz.

**Testlerin kalması neden iyi haber?** Sunucu hiçbir hata vermedi. Yapmaması gereken işi sessizce yaptı. Bu testler olmasaydı açığı bir gün başkası bulurdu.

**Deney 1'in sonunda:**
- Erişim kuralları da test edilir. Test, "Bu istek reddedilmeli" der.
- Böyle bir test iki şeye bakar: Sunucu reddetti mi, veri aynı kaldı mı?

**Akla gelen iki soru:**
- **Eski on altı test geçiyordu. Bu açığı neden göstermediler?** Hiçbiri "Bu kitap isteği reddedilmeli" demiyordu. Tersine, dördü kitapları token olmadan ekliyor, değiştiriyor ya da siliyor ve bunun çalışmasını bekliyordu.
- **Testin kitaba baktığı satırlar çıktıda neden yok?** Test ilk tutmayan kontrolde duruyor. Yanıt yanlış gelince kitaba bakmaya sıra gelmedi.

---

## Deney 2 — Kütüphaneci rolü

**Neredeydik?** Deney 1'de üç test kaldı. Giriş yapmamış biri de, Can da kitabı silebildi.

**Sorun ne?** Can kitabı silmek istediğinde sunucu tokenden numarasını bulabilir: 2, yani Can. Ama Can'ın kitap silmeye izni var mı? Bunu söyleyen bir bilgi hiçbir yerde yazmıyor.

**Nasıl çözüyoruz?** Üç adımda:
1. **Rolü yazıyoruz.** Kullanıcı tablosunda her kişinin yanında "Kütüphaneci mi?" bilgisi olacak. Ece ve Can için hayır, Selin için evet.
2. **Rolü soruyoruz.** Bir fonksiyon bu bilgiye bakacak. Cevap hayırsa 403 dönecek.
3. **Soruyu kitap işlemlerine ekliyoruz.** Kitap eklemeden, değiştirmeden ya da silmeden önce bu fonksiyon çalışacak.

**Bu deneyde ne yapacağız?**
- **2.1:** Rol alanını ve Selin'i ekleyeceğiz.
- **2.2:** Rolü soran fonksiyonu yazacağız.
- **2.3:** Bu fonksiyonu kitap işlemlerine bağlayacağız.
- **2.4:** Testleri çalıştıracağız ve eski testleri yeni kurala göre güncelleyeceğiz.

**Deneyin sonunda:** Kitapları yalnızca Selin değiştirebilecek. Deney 1'de kalan üç test de geçecek.

### 2.1 Rol bir alan

**Neredeyiz?** Birinci adımdayız: rolü yazmak. Sunucu Can'ın kim olduğunu biliyor, ama kütüphaneci olup olmadığını bilmiyor. Bu bilgiyi kullanıcı tablosuna ekliyoruz.

**Ne değişiyor?**
- **8. satır:** Kullanıcı tablosuna yeni bir alan geliyor: is_librarian. Anlamı "Kütüphaneci mi?" Cevap True ya da False, yani evet ya da hayır. Bir şey yazmazsak False oluyor.
- **9. satır:** Selin'i ekliyoruz. Onun için True yazıyoruz.
- **10. satır:** reset_db.py dosyasının son satırı. Artık iki değil, üç kullanıcı diyor.

**Tablo şimdi şöyle:**
- **1, Ece:** Kütüphaneci değil.
- **2, Can:** Kütüphaneci değil.
- **3, Selin:** Kütüphaneci.

Ece ve Can'ın satırlarına dokunmadık. Bir şey yazmadığımız için ikisi de okur olarak kaldı.

**Çalıştıralım.** 11. satırdaki komut veritabanını sıfırlıyor. 12. satırda sonucu görüyoruz: üç kullanıcı.

**Bölümün sonunda:** Kimin kütüphaneci olduğu artık tabloda yazıyor. Ama kimse bu bilgiye bakmıyor; Can hâlâ kitap silebilir. Bakan fonksiyonu 2.2'de yazacağız.

**Akla gelen iki soru:**
- **Boş bırakınca neden False oluyor?** Yeni bir kullanıcı eklerken bu alanı unutabiliriz. False ise kişi okur kalır, bir zararı olmaz. True olsaydı, unuttuğumuz herkes kitapları silebilirdi.
- **Veritabanını neden sıfırlıyoruz?** Eski tabloda bu sütun yok. Sıfırlama tabloları silip yeni hâliyle kuruyor.

### 2.2 "Bu kullanıcı kütüphaneci mi?"

**Neredeyiz?** İkinci adımdayız: rolü sormak. Bilgi tabloda duruyor, şimdi ona bakan fonksiyonu yazıyoruz. Adı get_current_librarian. auth.py dosyasının sonuna ekliyoruz.

**Fonksiyon iki soru soruyor:**
1. **Bu isteği kim gönderdi?** 2. satırdaki Depends, önce get_current_user fonksiyonunu çalıştırıyor. O da tokenden kişiyi buluyor. Token yoksa ya da geçersizse istek burada 401 alıyor ve bitiyor.
2. **Bu kişi kütüphaneci mi?** 3. satır kişinin is_librarian bilgisine bakıyor. Cevap hayırsa 4. satır 403 dönüyor.

Cevap evetse 6. satır kişiyi döndürüyor ve istek yoluna devam ediyor.

**Üç kişiyle deneyelim:**
- **Giriş yapmamış biri:** Birinci soruda kalıyor. 401.
- **Can:** Sunucu onu tanıyor, numarası 2. Ama is_librarian False. 403.
- **Selin:** Numarası 3, is_librarian True. İkisinden de geçiyor.

**Bölümün sonunda:** Soruyu soran fonksiyon hazır. Ama hiçbir işlem onu henüz kullanmıyor, yani Can hâlâ kitap silebilir. 2.3'te kitap işlemlerine bağlayacağız.

**Akla gelen iki soru:**
- **Neden önce "kim", sonra "kütüphaneci mi"?** Kim olduğunu bilmediğimiz birinin rolüne bakamayız.
- **get_current_user fonksiyonunu neden değiştirmedik?** Onu yorum yazan okurlar da kullanıyor. Rol sorusunu oraya koysaydık Ece ve Can yorum yazamazdı.

### 2.3 Kitap işlemlerini koru

**Neredeyiz?** Üçüncü adımdayız: soruyu kitap işlemlerine bağlamak. Fonksiyon hazır, ama henüz onu çağıran yok.

**Ne değişiyor?** Yalnızca server.py dosyası. İki iş yapıyoruz:
1. **Import satırı:** get_current_librarian adını ekliyoruz.
2. **Dört dekoratör:** Kitap ekleyen, silen, tümüyle değiştiren ve kısmen değiştiren işlemlere aynı ayarı yazıyoruz. Yeni hâlleri föydeki tabloda.

Kitapları okuyan işlemlere dokunmuyoruz, çünkü okumak herkese açık.

**Eklediğimiz ayar ne diyor?** Adı dependencies. İçinde get_current_librarian var. Anlamı şu: "Bu işleme başlamadan önce kütüphaneci mi diye sor."

**Can yine 57 numaralı kitabı silmek istesin:**
1. İstek geliyor. FastAPI önce get_current_librarian fonksiyonunu çalıştırıyor.
2. Tokenden Can bulunuyor. Kütüphaneci değil, yanıt 403.
3. Kitabı silen delete_book hiç çalışmıyor. Kitap yerinde kalıyor.

Aynı isteği Selin gönderirse kontrolden geçiyor. O zaman delete_book çalışıyor ve kitap siliniyor.

**Bölümün sonunda:** Dört kitap işlemi de artık kütüphaneci istiyor. Fonksiyonların içinde tek satır bile değişmedi. Testlerin ne diyeceğine 2.4'te bakacağız.

**Akla gelen soru:**
- **Yorum yazan işlemde Depends parametrede duruyordu. Burada neden dekoratörde?** Yorum yazarken kişinin kendisi gerekiyordu, çünkü yoruma onun adını yazıyorduk. Kitap silerken yalnızca izni var mı diye bakıyoruz. Kontrol yine önce çalışıyor, ama kişi fonksiyona verilmiyor.

### 2.4 Testler

**Neredeyiz?** Üç adım da bitti. Şimdi kuralların çalışıp çalışmadığına bakıyoruz.

**Çalıştıralım.** 1. satırdaki komut bu kez yalnızca kalan testlerin kısa listesini veriyor.

**İyi haber:** 2. satırın sonundaki üç nokta, Deney 1'de kalan üç test. Artık geçiyorlar.

**Ama altı eski test kaldı.** Hepsi aynı yanıtı aldı: 401. Bu testler kitaplara dokunuyor, ama token göndermiyor. Eskiden bu serbestti.
- **5. satır:** Kitap eklemek. 201 bekliyordu.
- **6. satır:** Puanı 7 olan bir kitap eklemek. 422 bekliyordu.
- **7. satır:** Kitabın puanını değiştirmek. 200 bekliyordu.
- **8. satır:** Kitabın adını null yapmak. 422 bekliyordu.
- **9. satır:** Kitap silmek. 204 bekliyordu.
- **10. satır:** Kitabın tamamını değiştirmek. 200 bekliyordu.

**Kod mu yanlış, test mi?** Bu kez testler eski. Kuralı bilerek değiştirdik; testler hâlâ "Kitapları herkes değiştirebilir" diyor.

**Doğrusu:** Kitap isteğini Selin göndermeli. Altı testte de isteğe Selin'in başlığını ekliyoruz. Başlığı login_as hazırlıyor. Yeni satırlar föydeki tabloda. O zaman her test beklediği yanıtı alıyor.

Sonuç 12. satırda: On dokuz test de geçti.

**Deney 2'nin sonunda:**
- Rol, kullanıcının yanında yazan bir bilgi. Bir şey yazılmazsa kişi okur.
- Önce "kim", sonra "kütüphaneci mi" diye soruyoruz. İlkinde kalan 401, ikincide kalan 403 alıyor.

**Akla gelen soru:**
- **6 ve 8. satırdaki isteklerin gövdesi hatalıydı. Neden 422 değil de 401 geldi?** Sunucu önce tokene bakıyor. Token olmayınca gövdeye hiç bakmadı. Selin'in tokeniyle gövdeye sıra geliyor ve 422 dönüyor.

---

## Deney 3 — Giriş yapmak yetmez

**Neredeydik?** Kitapları koruduk. Orada iki soru yetiyordu: Bu kişi kim ve kütüphaneci mi?

**Sorun ne?** Yorumlarda rol işe yaramıyor. Ece de Can da okur, yani rolleri aynı. Ama Can, Ece'nin yorumunu değiştirememeli. Burada başka bir soru gerekiyor: Bu yorum onun mu?

**Ne ekliyoruz?** Okurlar yorumlarını düzeltebilsin diye yeni bir işlem. Giriş istiyor. Peki bu, Can'ı durdurmaya yeter mi? Deneyip göreceğiz.

**Bu deneyde ne yapacağız?**
- **3.1:** Yeni işlemi ekleyip kodunu okuyacağız.
- **3.2:** Can'ın tokeniyle Ece'nin yorumunu değiştirmeyi deneyeceğiz.
- **3.3:** Eksik soruyu koda ekleyeceğiz.

**Deneyin sonunda:** Bir yorumu yalnızca sahibi değiştirebilecek. Ece kendi yorumunu değiştirince 200, Can onunkini değiştirmek isteyince 403 alacak.

### 3.1 Yorumu değiştirme işlemi

**Neden gerekiyor?** Ece yorumuna 5 puan verdi, sonra 4 vermek istedi. Bugün bunu düzeltemiyor. Tek yolu yorumu silip baştan yazmak. Bu yüzden yorumu değiştiren bir işlem ekliyoruz.

**Ne ekliyoruz?** Kod föyde hazır. server.py dosyasına iki parça geliyor: bir model ve bir işlem. Dikkat: Kodda bilerek bırakılmış bir eksik var. Okurken onu bulmaya çalış.

**Model, ReviewUpdate:** İstemcinin neyi değiştirebileceğini söylüyor.
- **4. satır:** Yorumun metni.
- **5. satır:** Puan, 1 ile 5 arasında.

İkisini birden göndermek zorunlu değil. Ece yalnızca puanı gönderebilir.

**İşlem, update_review:** Ece'nin isteğini izleyelim:
1. **8. satır:** Token kontrol ediliyor ve Ece bulunuyor. Token yoksa 401.
2. **10. satır:** 1 numaralı yorum aranıyor. Yoksa 13. satır 404 dönüyor.
3. **15. satır:** Yalnızca gönderilen alan değişiyor. Puan 4 oluyor, yorumun metni aynı kalıyor.
4. **16. satır:** Değişiklik veritabanına yazılıyor.
5. **18. satır:** Yorumun yeni hâli dönüyor. Yanıt 200.

**Eksiği buldun mu?** İpucu: 8. satırda user geliyor, yani isteği gönderen kişi. Aşağıdaki satırlarda onu ara. Bir yerde kullanılıyor mu?

**Bölümün sonunda:** İşlem çalışıyor ve giriş istiyor. Bunun güvenli olmaya yetip yetmediğini 3.2'de Can'la deneyeceğiz.

**Akla gelen soru:**
- **12. satır neden kitabın numarasına da bakıyor?** Adreste hem kitap hem yorum numarası var. 1 numaralı yorum 42 numaralı kitabın. Biri onu 57 numaralı kitabın altında ararsa 404 alıyor.

### 3.2 Erişim tablosunu teste çevir

**Neredeyiz?** İşlem Ece için çalışıyor. Şimdi aynı isteği Can göndersin. Kurala göre yorumu yalnızca sahibi değiştirebilir, yani Can'ın isteği reddedilmeli.

**Test ne yapıyor?**
- **3. satır:** Can, Ece'nin yorumunun puanını 1 yapmak istiyor.
- **4. satır:** 403 bekliyoruz: "Seni tanıyorum, ama iznin yok."
  - **Doğrusu:** İsteği yorumun sahibi göndermeli. Ece gönderirse yanıt 200 olur ve puan değişir.
- **7. satır:** Puanın hâlâ 5 olduğuna bakıyoruz.

**Çalıştıralım.** 8. satırdaki komutla. Test kaldı. Nedeni 15. satırda: 200 geldi, 403 bekliyorduk.

**Test kaldıysa Can yorumu nasıl değiştirdi?** Kalan şey Can'ın isteği değil, bizim beklentimiz:
- **Can'ın isteği başarılı oldu.** Sunucu 200 döndü. Ece'nin puanı 5'ten 1'e indi.
- **Test bu yüzden kaldı.** Test, sunucunun Can'ı reddetmesini bekliyordu. Sunucu reddetmedi.

3.3'te kodu düzeltince tersi olacak: Can'ın isteği reddedilecek, test geçecek.

**Nasıl oldu?** İşlem yalnızca "Kim gönderdi?" diye sordu. Can'ın tokeni geçerliydi, cevap Can. "Bu yorum Can'ın mı?" diye soran olmadı. 3.1'deki eksik buydu: user geliyordu, ama hiçbir yerde kullanılmıyordu.

**Neden tehlikeli?** Can'ın özel bir araca ihtiyacı yok. Adresin sonunda yorumun numarası var. O sayıyı 1, 2, 3 diye değiştirerek herkesin yorumuna ulaşabilir. Bu açığın adı nesne düzeyinde yetki hatası. API'lerde en sık görülen açık bu.

**Bölümün sonunda:** Giriş istemek yetmedi. Eksik soruyu 3.3'te ekleyeceğiz.

**Akla gelen soru:**
- **"Nesne düzeyinde" ne demek?** Nesne burada tek bir kayıt, örneğin 1 numaralı yorum. Can yorum değiştirme işlemini kullanabilir. Ama bu yorumu değiştiremez. İznin her kayıt için ayrıca sorulması gerekiyor.

### 3.3 Düzelt

**Neredeyiz?** Can, Ece'nin yorumunu değiştirebiliyor, çünkü işlem "Bu yorum onun mu?" diye sormuyor. Şimdi bu soruyu ekliyoruz. Yorum silen işlemde zaten var; aynısını yorum değiştiren işleme de yazıyoruz.

**Nereye?** Yorumu bulduktan sonra, değiştirmeden önce. Yani 404 kontrolünün hemen altına.
- **1. satır:** İki numarayı karşılaştırıyor: yorumun sahibi ve isteği gönderen.
- **2. satır:** Numaralar farklıysa 403 dönüyor. Yorum değişmiyor.
- **3. satır:** Fonksiyonun üstündeki açıklamayı da yeni kurala göre yazıyoruz.

**İki kişiyle deneyelim.** Yorumun sahibi 1, yani Ece:
- **Can:** Numarası 2. 1 ile 2 farklı, 403 alıyor. Puan 5 kalıyor.
- **Ece:** Numarası 1. 1 ile 1 aynı, puanını değiştirebiliyor. Yanıt 200.

**Testler ne diyor?** Can'ın isteği artık reddediliyor. Test de bunu bekliyordu, o yüzden geçiyor. Sonuç 4. satırda: Yirmi test de geçti.

**Deney 3'ün sonunda:** Bir kaydı değiştiren ya da silen işlem üç şey sormalı:
- **Bu isteği kim gönderdi?** Bilinmiyorsa 401.
- **Böyle bir kayıt var mı?** Yoksa 404.
- **Bu kayıt onun mu?** Değilse 403.

**Akla gelen soru:**
- **Ece'nin kendi yorumunu değiştirdiği bir test bu açığı bulur muydu?** Hayır. Ece'nin isteği bu kontrol olmadan da başarılı oluyordu. Açığı görmek için isteği başka biri göndermeli.

---

## Deney 4 — Yanıtta ne var?

**Neredeydik?** Şimdiye kadar hep isteğe baktık: Kim gönderdi, bunu yapmaya izni var mı? İzni yoksa reddettik.

**Bu kez ne farklı?** İsteği gönderen kişi doğru, izni de var. Ama sunucu ona fazla bilgi verebilir.

**Bir örnek:** Selin kütüphaneci. Kimlerin kayıtlı olduğunu görmek istiyor. Bunun için kullanıcı listesini veren bir işlem ekliyoruz. Selin'in görmesi gereken şu:
- 1, Ece
- 2, Can
- 3, Selin

Ama kullanıcı tablosunda bir bilgi daha var: parolaların özetleri. Bunlar Selin'e bile gitmemeli.

**Bu deneyde ne yapacağız?**
- **4.1:** Kullanıcı listesini veren işlemi ekleyip kodunu okuyacağız. Bunda da bilerek bırakılmış bir eksik var.
- **4.2:** Selin'e giden yanıtta parola özeti var mı, testle bakacağız.
- **4.3:** Eksiği tamamlayıp özetleri yanıttan çıkaracağız.

**Deneyin sonunda:** Selin listede yalnızca numaraları ve adları görecek.

### 4.1 Kullanıcı listesi

**Ne ekliyoruz?** Selin'in kullanıcı listesini görmesi için get_users adlı işlemi. server.py dosyasının sonuna ekliyoruz. Kısa bir kod:
- **2. satır:** İşlemin adresi users. Kütüphaneci kontrolü de burada; kitap işlemlerine yazdığımız ayarın aynısı.
- **5. satır:** Bütün kullanıcıları numara sırasıyla istiyor.
- **6. satır:** Bulduğu kullanıcıları olduğu gibi döndürüyor.

**Doğru kişi mi görüyor?** Evet:
- **Giriş yapmamış biri:** 401.
- **Can:** 403.
- **Selin:** Listeyi görüyor, 200.

**Eksiği buldun mu?** İpucu: 2. satırı, giriş yapan kişinin bilgisini döndüren read_me işleminin dekoratörüyle karşılaştır. Orada olup burada olmayan ne?

**Bölümün sonunda:** Listeyi yalnızca Selin görüyor. Ama listede tam olarak ne gördüğüne henüz bakmadık. Bunu 4.2'de yapacağız.

**Akla gelen soru:**
- **6. satırda "olduğu gibi" ne demek?** Tablodaki kaydın bütün alanlarıyla. Ece için bu dört bilgi demek: numarası, adı, parolasının özeti ve kütüphaneci olup olmadığı.

### 4.2 Yanıtı teste çevir

**Neredeyiz?** Listeyi yalnızca Selin görebiliyor. Şimdi ona giden yanıtın içine bakıyoruz: Parola özeti var mı?

**Test ne yapıyor?**
- **3. satır:** Selin listeyi istiyor.
- **4. satır:** 200 bekliyoruz, çünkü Selin'in izni var.
- **6 ve 7. satır:** Listedeki kişilere tek tek bakıyor. Hiçbirinde password_hash, yani parola özeti olmamalı.

**Çalıştıralım.** 8. satırdaki komutla. Test kaldı. Nedeni 15. satırda: Ece'nin kaydında password_hash var.

**İstek başarılıydı, test neden kaldı?** Selin'in isteği sorunsuz: 200 geldi, 4. satır geçti. Test 7. satırda kaldı, çünkü yanıtın içinde olmaması gereken bir bilgi vardı.

**Ece için yanıt nasıl olmalıydı?**
- **Gelen:** numara 1, ad Ece, parola özeti, kütüphaneci mi bilgisi.
- **Doğrusu:** numara 1, ad Ece. Bu kadar.

**Neden oldu?** 4.1'deki eksik buydu: İşlemin yanıt modeli yok. Yani "yalnızca şu alanları gönder" diyen bir şey yok. O zaman FastAPI kaydın bütün alanlarını gönderiyor, gizli olanları da.

**Bölümün sonunda:** Kişi doğruydu, yanıt yanlıştı. 4.3'te düzelteceğiz.

**Akla gelen iki soru:**
- **Özet parola değil ki. Görünse ne olur?** Özetten parolaya dönülemez, ama tahmin yapılabilir. Biri Selin'in hesabını ele geçirirse bu listeyi alır. Bir parola seçer, özetini hesaplar, listedekiyle karşılaştırır. Tutmazsa sıradakini dener.
- **Çıktıda neden yalnızca Ece var?** Test listeye baştan bakıyor. Ece ilk sırada ve test orada kaldı. Can ile Selin'e sıra gelmedi.

### 4.3 Düzelt

**Neredeyiz?** Selin'e giden listede parola özetleri de var. Çünkü işleme hangi alanları göndereceğini söylemedik. Şimdi söylüyoruz.

**Ne değişiyor?** Yalnızca bir satır. 1. satırda dekoratöre yanıt modelini ekliyoruz: list[UserPublic]. Anlamı şu: "Kullanıcılardan oluşan bir liste gönder. Her kullanıcıda yalnızca UserPublic modelindeki alanlar olsun."

**UserPublic modelinde iki alan var:** numara ve ad. Parola özeti bu modelde yok, o yüzden yanıta girmiyor.

**Selin'in gördüğü liste nasıl değişti?** Ece'ye bakalım:
- **Önce:** numara 1, ad Ece, parola özeti, kütüphaneci mi bilgisi.
- **Şimdi:** numara 1, ad Ece.

Tabloda bir şey silinmedi. Özet hâlâ orada duruyor; yalnızca yanıta konmuyor.

**Testler ne diyor?** Yanıtta parola özeti kalmadı. Test de bunu bekliyordu, o yüzden geçiyor. Sonuç 2. satırda: Yirmi bir test de geçti.

**Deney 3 ile Deney 4'ün farkı:**
- **Deney 3:** Kişi yanlıştı. Can, Ece'nin yorumunu değiştirebiliyordu.
- **Deney 4:** Kişi doğruydu, yanıt yanlıştı. Selin'e gizli bir bilgi gidiyordu.

**Deney 4'ün sonunda:** Bir işlem yazarken iki şey soruyoruz:
- **Bunu kim yapabilir?** Cevabı kütüphaneci ve sahip kontrolleri veriyor.
- **Yanıtta ne görünecek?** Cevabı yanıt modeli veriyor.

---

## Bölüm 5: Bu haftanın sonundaki dosyalar

**Neredeyiz?** Deneyler bitti, yirmi bir test de geçiyor. Şimdi kendi dosyalarını kontrol ediyorsun. Bu hafta her birinde ne değişti?
- **database.py:** Kullanıcı tablosuna is_librarian alanı ve başlangıç kullanıcılarına Selin eklendi.
- **reset_db.py:** Yalnızca son satırı değişti; artık üç kullanıcı sayıyor.
- **auth.py:** Kütüphaneci kontrolü, yani get_current_librarian eklendi.
- **server.py:** Dört kitap işlemi artık kütüphaneci istiyor. Yorum değiştirme ve kullanıcı listesi işlemleri eklendi.
- **test_server.py:** Beş yeni test yazıldı, altı eski test güncellendi.
- **passwords.py:** Hiç değişmedi.

**Nasıl kontrol edeceksin?** Önce testleri çalıştır. Geçmeyen varsa dosyanı ek nottaki tam hâliyle karşılaştır. Bir başka ek not da bu hafta gördüğümüz açıkların bilinen adlarını anlatıyor.

---

## Bölüm 6: Ödev

**Neredeyiz?** Kod yeni kurallarla çalışıyor. Ama belge eski kuralları anlatıyor ve tokenlerin süresi hiç dolmuyor.

**Ödevin üç parçası var:**
- **6.1:** README belgesini güncelleyeceksin.
- **6.2:** Kütüphaneciye yorum silme izni vereceksin.
- **6.3:** Tokenlere bir saatlik süre koyacaksın.

### 6.1 README belgesini güncellemek

**Neden?** Belgeyi okuyan biri kitap eklemenin hâlâ herkese açık olduğunu sanır. Belgedeki komutu gönderince 401 alır.

**Ne değişecek?** Beş bölüm:
- **İşlemler:** Bu haftanın iki yeni işlemi eklenecek: yorumu değiştirmek ve kullanıcıları listelemek.
- **Kimlik doğrulama:** Tablonun yerine föyün başındaki erişim tablosu gelecek. Başlangıç kullanıcılarına Selin eklenecek.
- **Örnekler:** Kitap ekleyen, değiştiren ve silen komutlar artık token istiyor. Token Selin'in olmalı.
- **Veritabanı:** Sıfırlama artık iki değil, üç kullanıcı yazıyor.
- **Hata yanıtları:** 403 satırına bu haftanın iki yeni açıklaması eklenecek.

### 6.2 Kendin yaz: kütüphaneci yorum silebilsin

**Neden?** Kurallara aykırı bir yorumu birinin silebilmesi gerekiyor. Bu kişi kütüphaneci olacak. Ama yorumu değiştiremeyecek. Değiştirebilseydi, Ece'nin söylemediği bir şeyi Ece'nin adıyla yazabilirdi.

**İstenenler:**
1. **delete_review fonksiyonunu değiştir.** Yorumu sahibi de kütüphaneci de silebilsin. Can için kural aynı kalsın.
2. **test_librarian_can_delete_any_review testini yaz.** Selin, Ece'nin yorumunu silsin ve 204 alsın. Sonra 42 numaralı kitabın yorum listesi boş olsun.
3. **update_review fonksiyonuna dokunma.** Can için yazdığın testler geçmeye devam etmeli.

**İpucu:** Yalnızca 403 dönen if satırı değişecek. Şimdi "sahibi değilse" diyor. Yeni hâli şöyle olmalı: Sahibi değilse ve kütüphaneci de değilse.

**Kontrol et:** Sonuç 22 passed olmalı. Önceki haftaların ödev testleri varsa sayı daha fazla çıkar.

### 6.3 Kendin yaz: tokenin süresi dolsun

**Neden?** Şu an bir token silinene kadar geçerli. Çalınan bir token aylar sonra bile kullanılabilir.

**İstenenler:**
1. **Token tablosuna created_at alanını ekle.** Tokenin ne zaman üretildiğini tutsun.
2. **get_current_user fonksiyonunu değiştir.** Token bir saatten eskiyse 401 dönsün, açıklaması "Token expired" olsun.
3. **test_expired_token testini yaz.** Ece giriş yapsın. Tokenin üretildiği zamanı veritabanında iki saat geriye al. Aynı tokenle me adresini iste ve 401 bekle.

**İpucu:** Testte iki saat beklemiyoruz; kaydı değiştirip token iki saat önce üretilmiş gibi gösteriyoruz. Zamanı veren ve süreyi hesaplayan Python parçaları föyün ipucunda.

**Kontrol et:** 6.2 ile birlikte sonuç 23 passed olmalı.

Cevaplar iki ek notta. Önce kendin dene, sonra karşılaştır.

---

## Bölüm 7: Haftanın sonu

Föyün 7. bölümünde yedi soru var. Cevapları 7.1'de; önce kendin cevapla.

**Haftanın sorusuna dönelim:** API'min yalnızca izin verdiğim istekleri yaptığından nasıl emin olurum? Cevap üç parçalı:
- **Kuralları yaz.** Kim neyi yapabilir, kim neyi görebilir? Bu haftaki tablo bunun için.
- **Her "Hayır" için bir test yaz.** Yalnızca doğru istekleri denersen açıkları göremezsin.
- **Her işlemde doğru soruları sor.** Kim gönderdi, rolü uygun mu, kayıt onun mu, yanıtta ne görünüyor?

**Bu hafta üç açık kapattık:**
- **Deney 1 ve 2:** Herkes kitap silebiliyordu. Rol kontrolü ekledik.
- **Deney 3:** Can, Ece'nin yorumunu değiştirebiliyordu. Sahip kontrolü ekledik.
- **Deney 4:** Kullanıcı listesinde parola özetleri görünüyordu. Yanıt modeli ekledik.

**Hafta 11'de ne var?** Uygulamamız şimdiye kadar yalnızca kendi bilgisayarımızda çalıştı. Hafta 11'de onu yayına alacağız ve çalıştığını nasıl izleyeceğimizi göreceğiz.

Föyün son bölümünde resmî belgelerin bağlantıları var. Merak ettiğin konuyu oradan okuyabilirsin.
