# Hafta 09 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) büyük resimle anlatır. Her bölümde üç şeyi söyler: Neredeydik, şimdi ne yapıyoruz ve neden yapıyoruz. Kısa cümlelerle yazıldı; sesli okumaya uygundur.

**Satır numaraları:** Kodu anlatırken satır numarası söylüyoruz. Bu numaralar föydeki kod kutularının solunda yazıyor ve her bölümde birden başlıyor. Okurken ya da dinlerken föyün aynı bölümünü yanında açık tut.

---

## Bölüm 0: Bu isteği kim gönderdi?

**Neredeydik?** Elimizde çalışan bir kitap kataloğu var. Kitap ekleyebiliyor, arayabiliyor, değiştirebiliyor ve silebiliyoruz. Kitaplara yorum yazılabiliyor. Kayıtlar veritabanında duruyor, testlerimiz de var. Ama sunucu kimseyi tanımıyor: Kullanıcı yok, giriş yok. Bu hafta bu eksiği gideriyoruz.

**Bir sorun var.** Föy bir istekle başlıyor. 10. satırda isteğin gövdesi var: okurun adı Ece, yorum "Hiç beğenmedim", puan 1. 11. satır bu gövdeyi 73 numaralı kitaba yorum olarak gönderiyor. Yanıt 13. satırda: Sunucu yorumu kabul ediyor ve 201 dönüyor. Bu kodu şimdilik yalnızca okuyoruz. Benzer bir isteği Deney 3'te kendimiz göndereceğiz.

Peki bu isteği gerçekten Ece mi gönderdi? Belki gönderen Can'dı. Sunucu bunu bilemez. Okurun adı 10. satırda, yani gövdede; gövdeye de herkes istediği adı yazabilir. İstekte, gönderenin kim olduğunu kanıtlayan hiçbir şey yok.

**Bu hafta ne yapıyoruz?** İki soruyu birbirinden ayıracağız. Föydeki tablo ikisini yan yana gösteriyor:
- **Birinci soru: Bu isteği gönderen kim?** Bu sorunun adı kimlik doğrulama; İngilizcesi authentication. Sunucu bu soruya cevap veremezse 401 döner. Anlamı: Sunucu seni tanımıyor.
- **İkinci soru: Bu kişi bu işlemi yapabilir mi?** Bu sorunun adı yetkilendirme; İngilizcesi authorization. Cevap "hayır" ise sunucu 403 döner. Anlamı: Sunucu seni tanıyor, ama bu işlemi yapamazsın.

Sıra önemli. Önce kim olduğunu bilmek gerekir. Kim olduğunu bilmediğin biri için "bu işlemi yapabilir mi?" diye soramazsın.

**Kimlik nasıl kanıtlanır?** Önce bir şeyi bilmek gerekiyor: Sunucu bir önceki isteği hatırlamaz. Her isteğe ilk kez geliyormuş gibi bakar. Ece bir dakika önce kimliğini kanıtlamış olsa bile, yeni gelen istekte bunu gösteren bir bilgi yoksa sunucu onu tanımaz. Demek ki kimliği gösteren bilgi her istekte gönderilmeli.

Bu bilgi parola olabilirdi. Ama biz parolayı yalnızca bir kez, girişte göndereceğiz. Sonraki isteklerde onun yerine token kullanacağız. Token, sunucunun rastgele ürettiği uzun bir metin. Föydeki tablo iki adımı gösteriyor:
1. **Giriş, bir kez:** İstemci kullanıcı adını ve parolayı gönderir. Sunucu parolayı doğrular ve bir token üretir. Tokeni kime verdiğini tablosuna yazar, sonra tokeni istemciye gönderir.
2. **Sonraki her istek:** İstemci yalnızca tokeni gönderir. Sunucu tokeni tablosunda arar ve kime ait olduğunu bulur.

Parola varken neden bir de token kullanıyoruz? Bu sorunun cevabını 2.1'de küçük bir örnekle göreceğiz.

**401 ile 403 karışmasın.** Yorum silmeyi düşünelim:
- Token göndermeyen ya da uydurma bir token gönderen kişi 401 alır. Sunucu onun kim olduğunu bilmiyor.
- Can kendi tokeniyle Ece'nin yorumunu silmek isterse 403 alır. Sunucu onun Can olduğunu biliyor, ama buna izin vermiyor.

**Haftanın sorusu:** Föy, haftanın sonunda cevap verebileceğin soruyu yazıyor: Sunucu, bir isteği kimin gönderdiğini nasıl bilir? Bir kaydı yalnızca sahibinin değiştirmesini nasıl sağlar? Bu haftaki her deney, bu sorunun bir parçasına cevap veriyor.

### Haftanın planı

Föy beş deneyi sırayla veriyor. İlk üçü birinci soru için: Bu isteği gönderen kim? Dördüncüsü ikinci soru için: Bu kişi bu işlemi yapabilir mi? Beşincisi testler için.
- **Deney 1:** Kullanıcı tablosunu ekleyeceğiz. Parolanın kendisini değil, özetini saklayacağız. Kimliği kanıtlamak için önce kullanıcıları ve parolalarını bir yerde tutmamız gerekiyor.
- **Deney 2:** Giriş yapıp token alacağız. Sonra tokenle sunucuya "Ben kimim?" diye soracağız. Sunucu bizi tokenden tanıyacak.
- **Deney 3:** Yorum yazmayı koruyacağız. Okurun adı artık gövdeden değil, tokenden gelecek. Bölüm 0'daki sorun burada çözülüyor.
- **Deney 4:** Yorum silme işlemini ekleyeceğiz. Bir yorumu yalnızca onu yazan silebilecek. Bu, haftanın ilk yetkilendirme kuralı. 401 ile 403'ün farkını burada göreceğiz.
- **Deney 5:** Testleri yeni kurallara göre güncelleyeceğiz. Yorum yazmak artık giriş istediği için eski bir test kalacak. Bu kez test bir hata yakalamıyor. Kural değiştiği için testin de değişmesi gerekiyor. Yeni kurallar için de dört test yazacağız.

**Neden bu sıra?** Her deney bir öncekinin üstüne kuruluyor:
- Giriş için kullanıcılar gerekiyor.
- Yorumu korumak için giriş gerekiyor.
- Yorumun sahibini bilmek için okurun tokenden gelmesi gerekiyor.
- Testler en sonda, çünkü kurallar değişmeden testleri güncelleyemeyiz.

**Ödev:** Üç parçası var:
- README belgesini bu haftanın değişikliklerine göre güncelleyeceksin.
- Çıkış işlemini yazacaksın: Token silinecek ve bir daha çalışmayacak.
- Giriş yapan kullanıcının bütün yorumlarını getiren bir işlem yazacaksın.

### Başlamadan önce: Birkaç kelime

Bu hafta birkaç yeni kelimeyi sık duyacaksın. Hepsini burada bir kez tanıyalım. Kodlarını deneylerde göreceğiz.

- **Özet (hash):** Bir metinden hesaplanan bir değer. Aynı metin her seferinde aynı özeti verir, ama özetten metne geri dönülemez. Parolanın kendisini değil, özetini saklayacağız. Örneğin 123456 metninin özeti her bilgisayarda aynı 64 karakter. Ama o 64 karaktere bakıp 123456'yı hesaplayamazsın. Bunu 1.1'de deneyeceğiz.
- **Tuz (salt):** Parola özetlenmeden önce ona eklenen rastgele bir metin. Tuz sayesinde iki kullanıcının parolası aynı olsa bile özetleri farklı olur. Bunu da Deney 1'de göreceğiz.
- **Token:** Sunucunun girişte rastgele üretip istemciye verdiği metin. Paroladan hesaplanmaz; kime ait olduğu sunucunun tablosunda yazar. Deney 2'nin konusu.
- **Authorization başlığı:** İstemci tokeni isteğe bu başlıkla ekler. Başlık, isteğin gövdesinden ayrı taşınan kısa bir bilgi: bir ad ve bir değer. Bu başlığın değeri "Bearer" kelimesiyle başlar, ardından bir boşluk ve token gelir. Bearer "taşıyıcı" demek: Bu tokeni taşıyan, o kullanıcı sayılır. Deney 2'de curl komutlarına bu başlığı kendimiz ekleyeceğiz.
- **Bağımlılık (dependency):** FastAPI'de bir parametrenin değerini başka bir fonksiyonun üretmesi. Kodda Depends olarak yazılır. FastAPI, işlemin fonksiyonunu çağırmadan önce o fonksiyonu çalıştırır. Token kontrolünü bir kez yazacağız ve korumak istediğimiz her işlemde bağımlılık olarak kullanacağız. Projeye kurulan paketlere de bağımlılık denir; bu hafta kelimeyi o anlamda kullanmıyoruz.
- **Kaydın sahibi:** Bir kaydı oluşturan kullanıcı. Bir yorumun sahibi, onu yazan kullanıcıdır. Deney 4'teki kural buna dayanıyor: Bir yorumu yalnızca sahibi silebilir.

**İsteğin yolu:** Bir istek sunucuda sırayla dört adımdan geçer. Bu sıra bu hafta çok geçecek:
1. Yolu ve metodu eşleştirmek.
2. Parametreleri ve gövdeyi kontrol etmek.
3. Fonksiyonu çalıştırmak.
4. Yanıtı hazırlamak.

Bir adım isteği reddederse sonraki adımlara geçilmez. Bu hafta bu yola yeni bir kontrol giriyor: token. Token, 2. adımın başında, gövdeden ve parametrelerden önce kontrol ediliyor. Bunu Deney 2'de ve Deney 5'te göreceğiz.

### 0.1 Başlangıç dosyaları

**Ne yapıyoruz?** Geçen haftanın sonundaki dört dosyayla başlıyoruz: server.py, database.py, reset_db.py ve test_server.py. test_server.py dosyasında on iki test var.

Bu hafta bunlara iki hazır dosya ekliyoruz. Bu iki dosyayı sıfırdan yazmayacağız. Ne yaptıklarını okuyup kullanacağız. Föydeki tablo ikisinin görevini söylüyor:
- **passwords.py:** Parolanın özetini üretir. Girişte gönderilen parolayı da kayıtlı özetle karşılaştırır. Bu dosyayı Deney 1'de okuyacağız.
- **auth.py:** Bir isteğin tokeninden, isteği gönderen kullanıcıyı bulur. Bu dosyayı Deney 2'de okuyacağız.

İki dosyayı başlangıç klasöründen alıp server.py ile aynı klasöre koy. Bağlantılar föyde. Kendi dosyalarından emin değilsen öteki dört dosyayı da oradan alabilirsin. Föydeki çıktılar o dosyalarla alındı.

**Neden hazır?** Bu haftanın sorusu, sunucunun bu iki dosyayı nasıl kullandığı: Kim giriş yapıyor, hangi işlem korunuyor? Parolanın nasıl özetlendiği ise her projede aynı iş. Gerçek projelerde bu iş genellikle hazır bir paketle yapılır. Hazır dosyaların neyi basit tuttuğunu haftanın bir ek notu anlatıyor.

**Hafta 7 ve Hafta 8'in ödevlerini yaptıysan:** Bu ödevlerde eklediğin testler dosyanda durabilir: Hafta 7'nin 7.2 ve 7.3, Hafta 8'in 6.2 ve 6.3 alıştırmalarındaki testler. O zaman Deney 5'teki test sayın föydekinden farklı olacak. Yorum gönderen testler bu hafta geçmeyecek, çünkü yorum yazmak artık giriş istiyor. Onları Deney 5'te öteki testlerle birlikte güncelleyeceğiz.

### 0.2 Veritabanını başlat

**Ne yapıyoruz?** Tek bir komut çalıştırıyoruz: docker start book-db. Kullanıcıları ve tokenleri de kitapların ve yorumların durduğu veritabanında tutacağız. Bu yüzden book-db kapsayıcısı çalışıyor olmalı.

**Yeni paket yok.** Bu hafta bir şey kurmuyoruz. Kullanacağımız her şey zaten elimizde:
- **hashlib ve secrets:** Python'la birlikte gelen iki modül. Parolanın özetini ve tokeni bunlarla üreteceğiz.
- **FastAPI'nin kendi parçaları:** Tokeni istekten bunlarla okuyacağız. FastAPI zaten kurulu.

**Akılda kalsın:**
- Bilgisayarını kapatıp açtıysan önce Hafta 6'nın yeniden başlatma ek notundaki dört adımı izle. En çok unutulan adım docker start book-db.
- Sunucuyu yalnızca Deney 2'de, curl ile denerken başlatacağız. Öteki deneylerde sunucuyu başlatmıyoruz; TestClient, istekleri doğrudan uygulamaya iletiyor.

**Bölüm 0'ın sonunda:** Elimizde geçen haftanın projesi ve iki hazır dosya var. Şimdi birinci soruya geçiyoruz: Bu isteği gönderen kim? İlk adım, kullanıcıları bir yerde tutmak.

---

## Deney 1 — Kullanıcılar: parolanın kendisi değil, özeti

**Neredeydik?** Bölüm 0'da haftanın iki sorusunu ayırdık. Birinci soru şuydu: Bu isteği gönderen kim? Kimliği parolayla kanıtlayacağımızı söyledik. Ama şu an sunucuda kullanıcı diye bir şey yok. Veritabanında yalnızca kitaplar ve yorumlar var. Yorumdaki okur adı da gövdeden gelen sıradan bir metin.

**Bu deneyde ne yapıyoruz?** Föy amacı şöyle yazıyor: Kullanıcıları veritabanına eklemek ve parolanın neden olduğu gibi saklanmadığını görmek. Föy deneyi beş alt bölüme ayırıyor:
- **1.1:** Parolayı neden olduğu gibi saklamadığımızı konuşacağız.
- **1.2:** Hazır passwords.py dosyasını okuyacağız.
- **1.3:** database.py dosyasına iki tablo ekleyeceğiz: kullanıcı tablosu ve token tablosu. Yorum tablosuna da yorumu yazan kullanıcıyı bağlayacağız. Token tablosunu şimdi kuruyoruz, ama ilk tokeni Deney 2'de üreteceğiz.
- **1.4:** İki başlangıç kullanıcısı ekleyeceğiz: Ece ve Can.
- **1.5:** Kullanıcı tablosuna bakacağız ve parolaların orada olmadığını göreceğiz.

**Neden?** Giriş yapabilmek için sunucunun iki şeyi bilmesi gerekiyor: Hangi kullanıcılar var ve her birinin parolası ne? Sunucu bunu bir yerde tutmalı. Bu yer veritabanı. Ama parolayı tabloya olduğu gibi yazmak tehlikeli. Deneyin adı da bunu söylüyor: Parolanın kendisi değil, özeti.

### 1.1 Parolayı neden olduğu gibi saklamıyoruz?

**Ne yapıyoruz?** Bir soruya cevap veriyoruz: Parolayı tabloya neden olduğu gibi yazmıyoruz? Sonra özetin ne olduğunu üç satırlık bir örnekle görüyoruz.

**Sorun ne?** Föy şöyle başlıyor: Veritabanı bir gün başkasının eline geçebilir. Föy bunun için iki örnek veriyor:
- Bir yedek dosyası yanlış yere konur.
- Bir sunucuya izinsiz girilir.

Parolalar tabloda olduğu gibi duruyorsa, tabloyu ele geçiren kişi bütün parolaları okur. Zarar yalnızca bizim kataloğumuzla da sınırlı kalmaz, çünkü insanlar aynı parolayı birçok yerde kullanıyor. Ece'nin katalogdaki parolası, e-postasının parolasıyla aynı olabilir.

**Çözüm: özet.** Parolanın kendisini değil, özetini saklıyoruz. Bu kelimeyi haftanın başında tanımıştık. Föy özetin iki özelliğini yazıyor ve ikisi de burada işimize yarıyor:
- **Aynı metin her seferinde aynı özeti verir.** Giriş bu özelliğe dayanıyor. Kullanıcı giriş yaparken parolasını gönderir. Sunucu gönderilen parolanın özetini hesaplar ve tablodaki özetle karşılaştırır. İkisi aynıysa parola doğrudur. Yani sunucunun parolayı doğrulamak için parolanın kendisini saklaması gerekmiyor.
- **Özetten metne geri dönülemez.** Güvenlik bu özelliğe dayanıyor. Tabloyu ele geçiren kişi yalnızca özetleri görür, parolaları göremez.

**İki özelliği örnekte görelim.** hash_example.py dosyası üç metni özetliyor:
- **3 ve 4. satır** aynı metni özetliyor: 123456. Sonuçlar 7 ve 8. satırda ve birbirinin aynısı. Senin bilgisayarında da aynı değerler çıkacak.
- **5. satırda** yalnızca son rakam değişti: 123457. Sonuç 9. satırda ve bambaşka. Yani özete bakıp "parola buna yakın bir şey" bile diyemezsin.

**Peki tabloyu ele geçiren kişi ne yapabilir?** 7. satırdaki özeti 123456'ya çeviren bir işlem yok. Tek yolu tahmin etmek: Bir parola seçer, özetini hesaplar ve tablodakiyle karşılaştırır. Kısa ve yaygın parolalar böyle bulunabilir. 1.2'deki passwords.py bu tahmini iki yolla zorlaştırıyor: tuz ve yavaşlık.

**Akılda kalsın:** Sunucu parolanı bilmez, yalnızca doğru olup olmadığını kontrol edebilir.

### 1.2 passwords.py

**Ne yapıyoruz?** Hazır passwords.py dosyasını okuyoruz. İçinde iki fonksiyon var. 6. satırda hash_password başlıyor: Yeni bir kullanıcının parolasını özetler. 14. satırda verify_password başlıyor: Girişte gönderilen parolanın doğru olup olmadığını söyler.

**hash_password ne yapıyor?**
- **7 ve 8. satır:** Tuz verilmediyse yeni bir tuz üretiyor. Tuz, rastgele seçilen 32 karakterlik bir metin.
- **9. satır:** Parolayı tuzla birlikte özetliyor.
- **10. satır:** Özeti 64 karakterlik bir metne çeviriyor. Sonra üç parçayı birleştirip döndürüyor: tuz, bir dolar işareti ve özet.

Tabloya 10. satırın döndürdüğü bu metin yazılıyor. Yani tabloda tuz da özet de var, parola yok. Tuz gizli değil, çünkü girişte ona ihtiyacımız var.

**8. satırdaki tuz neden var?** 1.1'de gördük: 123456 parolasının özeti herkeste aynı çıkıyor. Saldırgan sık kullanılan parolaların özetlerini bir kez hesaplayıp liste yapar. Sonra tabloda bu değerleri arar. Ece ile Can aynı parolayı seçtiyse ikisini birden bulur.

Tuz olunca parola tek başına değil, tuzla birlikte özetleniyor. Her kullanıcının tuzu farklı. Bu yüzden aynı parola farklı özetler veriyor ve hazır liste işe yaramıyor.

**Girişte verify_password ne yapıyor?**
- **15. satır:** Kayıtlı metnin dolar işaretinden önceki kısmını, yani tuzu alıyor.
- **16. satır:** Gönderilen parolayı bu tuzla yeniden özetliyor ve sonucu kayıtla karşılaştırıyor. İkisi aynıysa parola doğru. Bu kez tuzu hash_password'a kendisi veriyor. Bu yüzden 8. satır çalışmıyor ve yeni tuz üretilmiyor.

Kısacası: Aynı parola, aynı tuzla, her seferinde aynı özeti verir.

**9. satırdaki yüz bin ne?** Özetleme yüz bin kez tekrarlanıyor, yani bilerek yavaş. Bu yavaşlık, tablonun çalındığı gün için. O gün saldırgan bizim giriş ekranımızı kullanmıyor. Tabloyu kendi bilgisayarında açıyor ve 15 ile 16. satırın yaptığını kendisi yapıyor: Bir parola seçiyor, tablodaki tuzla özetliyor ve tablodaki özetle karşılaştırıyor. Tutmazsa sıradakini deniyor. Onu durduran bir sınır yok; tek engel her denemenin süresi. Giriş yapan kullanıcı ise yalnızca bir kez bekliyor ve bunu fark etmiyor.

Giriş ekranından art arda parola denemek ayrı bir konu. Onu yanlış denemeleri sınırlayarak durduruyoruz; Hafta 10'da buna döneceğiz.

**Dene.** passwords.py ile aynı klasörde password_check.py dosyasını oluşturuyoruz. Kodu 17. satırda başlıyor. 35. satırdaki komutla çalıştırıyoruz. Çıktıyı kodla eşleştirelim:
- **22 ve 23. satır** aynı parolayı iki kez özetliyor. Sonuçlar 36 ve 37. satırda. İkisi farklı, çünkü tuzları farklı. Senin değerlerin başka olacak.
- **28. satır** doğru parolayı deniyor. Çıktısı 38. satırda: True.
- **29. satır** yanlış parolayı deniyor. Çıktısı 39. satırda: False.
- **32, 33 ve 34. satır** tek bir özetlemenin süresini ölçüyor. Sonuç 40. satırda: yaklaşık 0,047 saniye.

Bu süreyle bir kullanıcı için bir milyon tahmin yaklaşık 13 saat sürer. 9. satırdaki tekrar sayısı bir olsaydı aynı iş üç saniyede biterdi. Deneme bitince password_check.py dosyasını silebilirsin.

### 1.3 Kullanıcı tablosu

**Ne yapıyoruz?** Giriş yapabilmek için sunucunun kullanıcıları ve parolalarının özetlerini bir yerde tutması gerekiyor. Her yorumun kime ait olduğu da belli olmalı. Bu yüzden database.py dosyasında üç değişiklik yapıyoruz:
- **1. satır:** hash_password'u içe aktarıyoruz. 1.4'te başlangıç kullanıcılarının parolalarını onunla özetleyeceğiz.
- **2. satırdan 14. satıra kadar:** Kullanıcı ve token tablolarını ekliyoruz. Girişte gönderilen parolayı, kullanıcının kayıtlı özetiyle karşılaştıracağız. Girişte vereceğimiz tokenler de bir yerde durmalı.
- **19. satır:** Yorum tablosuna user_id ekliyoruz. Deney 4'teki "bir yorumu yalnızca sahibi silebilir" kuralı bu sütuna dayanacak.

**Kullanıcı tablosu, 3. satırda başlıyor:**
- **4. satır:** Tablonun adını users yapıyor, çünkü user kelimesi PostgreSQL'de başka bir anlama geliyor.
- **6. satır:** Kullanıcının numarası.
- **7. satır:** Kullanıcı adı. unique, yani tekil: İki tane Ece olamaz.
- **8. satır:** 1.2'deki tuzlu özet. Parolanın kendisi için bir sütun yok.

**Token tablosu, 12. satırda başlıyor:**
- **13. satır:** Tokenin kendisi.
- **14. satır:** Tokenin kime ait olduğu. Yabancı anahtarda sınıfın değil, tablonun adını yazıyoruz: users.id.

İlk tokeni Deney 2'de, giriş yaparken üreteceğiz.

**8. satırdaki password_hash ile 13. satırdaki token farklı şeyler.** password_hash parolanın özeti. Yalnızca girişte parolayı doğrulamak için kullanılıyor ve istemciye hiç gönderilmiyor. Token ise girişte rastgele üretiliyor; parolayla bir ilgisi yok. İstemciye veriliyor ve sonraki isteklerde kimliği kanıtlıyor.

**Yorum tablosunda neden hem ad hem numara var?** 20. satırdaki reader yerinde duruyor, çünkü okurun adını yanıtlarda göstermeye devam edeceğiz. Ama yorumun sahibi 19. satırdaki user_id. Yorumlar kitaplara da numarayla bağlı: 18. satırdaki book_id. Nedeni aynı: Ad değişebilir, numara değişmez.

**Üç tablo birbirine nasıl bağlanıyor?** Föydeki örnek, Ece giriş yaptıktan sonra tablolarda ne duracağını gösteriyor. 26. satırı soldan sağa okuyalım:
- Kullanıcı tablosunda Ece'nin numarası 1.
- Token tablosunda Ece'nin tokeni var, yanında user_id 1.
- Yorum tablosunda 42 numaralı kitabın yorumu var, onun da user_id'si 1.

Üçünü bağlayan bu 1 numarası. Yorum tablosunun ilk sütununda da bir 1 var, ama o yorumun kendi numarası; Ece ile ilgisi yok. Token gelince sunucu yanındaki 1'e bakıyor ve isteğin Ece'den geldiğini anlıyor. Yorumdaki 1'e bakınca da yorumun Ece'nin olduğunu biliyor. Deney 3 ve Deney 4'teki kontroller bu numaraya bakacak.

**Dikkat:** Bu değişiklikten sonra yorum ekleme Deney 3'e kadar çalışmıyor ve 500 dönüyor. Çünkü 19. satır user_id'yi zorunlu tutuyor, create_review ise bu alanı doldurmuyor. Deney 3'te bunu düzelteceğiz.

### 1.4 Başlangıç kullanıcıları

**Ne yapıyoruz?** Veritabanına iki kullanıcı ekliyoruz: Ece ve Can. Bunu reset_database fonksiyonunda yapıyoruz, böylece her sıfırlamada ikisi de yeniden yazılıyor.

**Neden iki kullanıcı?** Deney 3'te iki kişi aynı yorumu gönderecek ve okur adlarının farklı çıktığını göreceğiz. Deney 4'te de biri ötekinin yorumunu silmeye çalışacak.

**Kodu okuyalım:**
- **1 ve 2. satır:** Ece'yi ve Can'ı ekliyor. Parolalarını hash_password ile özetliyor. Tabloya parola değil, 1.2'deki tuzlu özet gidiyor. Kullanıcılara numara vermiyoruz; veritabanı sırayla veriyor: Ece 1, Can 2.
- **3. satır:** İki kullanıcıyı yorumdan önce, ayrı bir commit ile yazıyor. Çünkü birazdan yorumu Ece'ye bağlayacağız; bunun için Ece'nin tabloda olması gerekiyor.
- **5. satırdan 12. satıra kadar:** Ece'nin yorumunu ekliyor. Yeni olan 8. satır: user_id 1, yani yorumun sahibi Ece.

1 ve 2. satırda parolalar açıkça duruyor, çünkü bunlar yalnızca deneme kullanıcıları. Gerçek bir uygulamada kullanıcılar parolalarını bir kayıt işlemiyle kendileri seçer.

**Çalıştır.** 13. satır, reset_db.py dosyasının yeni son satırı. 14. satırdaki komutla dosyayı çalıştırıyoruz. Çıktı 15. satırda: Artık iki kullanıcıyı da sayıyor.

### 1.5 Tabloya bak

**Ne yapıyoruz?** 1.4'te iki kullanıcıyı yazdık. Şimdi veritabanına doğrudan bakıyoruz. 1. satırdaki komut, kapsayıcının içindeki psql programını çalıştırıp users tablosunun bütün satırlarını istiyor.

**Çıktıda ne görüyoruz?**
- **4. satır:** Ece 1 numarayı almış. **5. satır:** Can 2 numarayı almış.
- Bu iki satırın son sütunu password_hash. İçinde parola yok. Dolar işaretinden önceki 32 karakter tuz, sonraki 64 karakter özet. 1.2'nin 10. satırındaki metin bu.
- Senin tablonda bu değerler farklı olacak, çünkü tuz her sıfırlamada yeniden seçiliyor. reset_db.py'yi bir kez daha çalıştırıp yeniden bakarsan, parolalar aynı kaldığı hâlde özetlerin değiştiğini görürsün.

**Deney 1'in sonunda:** Föyün "Ana fikir" kutusu deneyi üç cümlede topluyor:
- Parolanın kendisi değil, tuzla hesaplanmış özeti saklanıyor.
- Girişte gönderilen parola aynı tuzla yeniden özetleniyor ve kayıtlı özetle karşılaştırılıyor.
- Kayıtların sahibini adıyla değil, değişmeyen numarasıyla, yani user_id ile tutuyoruz.

---

## Deney 2 — Giriş ve token

**Neredeydik?** Deney 1'de kullanıcıları veritabanına ekledik. Ece'nin numarası 1, Can'ın numarası 2. Tabloda parolalarının kendisi değil, tuzlu özeti duruyor. Token tablosunu da kurduk, ama içi henüz boş.

**Eksik olan ne?** Sunucu artık Ece diye bir kullanıcı olduğunu biliyor. Ama bir istek geldiğinde, onu Ece'nin gönderip göndermediğini bilmiyor. İstekte bunu kanıtlayan bir şey yok. Yani tablodaki Ece ile gelen istek arasında bir bağ yok. Bu deneyde o bağı kuruyoruz.

**Bağı nasıl kuruyoruz?** İki adımda:
1. **Giriş, bir kez.** Ece kullanıcı adını ve parolasını gönderiyor. Sunucu parolayı tablodaki özetle kontrol ediyor. Parola doğruysa rastgele bir token üretiyor. Token tablosuna şunu yazıyor: Bu token, 1 numaralı kullanıcının. Sonra tokeni Ece'ye veriyor.
2. **Sonraki her istek.** Ece artık parolasını değil, tokeni gönderiyor. Sunucu tokeni tabloda arıyor ve yanında 1 yazdığını görüyor. 1 numara Ece. Demek ki bu isteği Ece gönderdi.

**Bu deneyde sırayla ne yapıyoruz?**
- **2.1'de** şu soruya cevap veriyoruz: Ece'nin zaten bir parolası var, o zaman token neden gerekli? Cevabı küçük bir örnekle görüyoruz.
- **2.2'de** birinci adımı yazıyoruz: giriş işlemi. Parola yanlışsa sunucu token vermiyor, 401 dönüyor.
- **2.3'te** ikinci adımı yazıyoruz: tokenden kullanıcıyı bulmak. Bunu denemek için "Ben kimim?" diye soran küçük bir işlem ekliyoruz.
- **2.4'te** sunucuyu başlatıp ikisini de deniyoruz.

**Deneyin sonunda ne değişecek?** Sunucu, haftanın birinci sorusuna ilk kez cevap verebilecek: Bu isteği gönderen kim? Token yoksa ya da tabloda bulunmuyorsa cevap veremeyecek ve 401 dönecek. Deney 3'te yorumu yazan okurun adını da bu yolla bulacağız.

### 2.1 Parola varken token neden var?

**Neredeyiz?** Deney 2'nin girişinde iki adım gördük. Ece girişte parolasını gönderiyor. Sonraki isteklerde ise parolasını değil, tokeni gönderiyor. Bu bölümde ikinci adıma bakıyoruz: Sonraki isteklerde neden parola değil de token gidiyor? Sunucuya henüz dokunmuyoruz.

**Önce şunu bilelim: Her istekte kanıt gerekiyor.** Sunucu bir önceki isteği hatırlamıyor. Ece giriş yaptı ve bir saniye sonra yorum gönderiyor. Sunucu için bu yepyeni bir istek. İçinde Ece'yi gösteren bir kanıt yoksa, sunucu onun Ece'den geldiğini bilemez.

**Bu kanıt parola olsaydı ne olurdu?** Çalışırdı. Ece her isteğe parolasını eklerdi, sunucu da her seferinde kontrol ederdi. Ama üç sorun çıkardı:
- **Parola hep elde tutulurdu.** Ece'nin kullandığı uygulama, parolayı her istekte yeniden göndermek için saklamak zorunda kalırdı.
- **Çalınırsa zarar büyük olurdu.** Ece aynı parolayı e-postasında da kullanıyorsa, hırsız oraya da girerdi. Ece parolasını kullandığı her yerde değiştirmek zorunda kalırdı.
- **Yavaş olurdu.** Parola kontrolü bilerek yavaş; bunu 1.2'de gördük. Yüz istekte yaklaşık beş saniye yalnızca parola kontrolüne giderdi.

**Token ile ne değişiyor?**
- Uygulama parolayı saklamıyor. Parola bir kez, girişte gidiyor. Saklanan yalnızca token.
- Token çalınırsa yalnızca bizim sunucumuzda işe yarıyor. Sunucu o tokeni tablosundan silince artık geçmiyor. Ece'nin parolası aynı kalıyor.
- Kontrol hızlı. Sunucu tokeni tabloda arıyor; yüz istekte bir saniye bile sürmüyor.

Yani token parolanın yerini tamamen almıyor. Tokeni almak için yine parola gerekiyor, ama yalnızca bir kez.

**Token, parolanın başka bir hâli mi?** Hayır. Burada üç ayrı şey var. Föydeki ikinci tablo bunları yan yana koyuyor:
- **Parola:** Ece seçiyor. Yalnızca girişte gönderiliyor.
- **Parolanın özeti, yani password_hash:** Paroladan hesaplanıyor. Sunucuda duruyor ve hiçbir zaman gönderilmiyor. Girişte gelen parolanın doğru olup olmadığını kontrol etmeye yarıyor.
- **Token:** Sunucu rastgele üretiyor. Paroladan hesaplanmıyor. Girişten sonraki her istekte gönderiliyor.

Token rastgele bir metinse, Ece'nin olduğu nereden belli? Sunucunun tablosundan. Orada bu tokenin Ece'ye verildiği yazıyor. Başka hiçbir yerde yazmıyor.

**Şimdi bunu küçük bir örnekte görelim.** Dosyanın adı token_example.py. Sunucu yok, veritabanı yok; yalnızca iki sözlük ve iki fonksiyon var:
- **6. satır:** Birinci sözlük, password_hashes. Her kullanıcının parola özeti burada.
- **7. satır:** İkinci sözlük, tokens. Hangi token kime verildi, buraya yazılacak. Başta boş.
- **11. satır:** login fonksiyonu, yani birinci adım. 12. satır parolayı kontrol ediyor. Parola yanlışsa 13. satır None döndürüyor. Doğruysa 14. satır rastgele bir token üretiyor, 15. satır da sözlüğe yazıyor: Bu token Ece'nin.
- **20. satır:** who_is fonksiyonu, yani ikinci adım. Yalnızca tokeni alıyor; parola yok. 21. satır tokeni sözlükte arıyor ve kime verildiğini döndürüyor.

**Çalıştırınca ne görüyoruz?** Kod 32 satır. Çıktı, altındaki kutuda 34. satırdan başlıyor.
- **24. satırda** Ece giriş yapıyor. Çıktıda, 34. satırda aldığı token var: rastgele bir metin.
- **26. satırda** parola yanlış. 35. satırda None var, yani token üretilmedi.
- **27. satırda** tokenin kime ait olduğunu soruyoruz. 36. satırda cevap: Ece. Parola göndermedik, token yetti.
- **28. satırda** uydurma bir token deniyoruz. 37. satırda None var, çünkü sunucu bu tokeni kimseye vermemiş.
- **30. satır** Ece'nin tokenini siliyor. 31. satır aynı tokeni yeniden soruyor ve 38. satırda None var. Biraz önce çalışan token artık geçmiyor.
- **32. satırda** Ece aynı parolayla yeniden giriş yapıyor. 39. satırda yeni bir token var. Tokeni silmek parolaya dokunmamış.

**Gerçek sunucuda ne değişecek?** İki sözlüğün yerinde iki tablo olacak: users ve token. login fonksiyonunun gerçeğini 2.2'de yazıyoruz. who_is fonksiyonunun gerçeği get_current_user; onu 2.3'te okuyoruz. 30. satırdaki silmenin gerçeğini ise ödevde, çıkış işleminde sen yazacaksın.

**Token çalınırsa ne olur?** 21. satıra bir daha bak: Yalnızca tokene bakıyor, onu kimin gönderdiğini bilemiyor. Can, Ece'nin tokenini ele geçirip gönderirse sunucu onu Ece sanır. Bu, token silinene kadar sürer. O yüzden token da parola gibi gizli tutulur. Ama Can bu tokenden Ece'nin parolasını öğrenemez.

**Bölümün sonunda:** Parola, Ece'nin kim olduğunu girişte bir kez kanıtlıyor. Sonraki isteklerde bu işi token yapıyor, çünkü çalındığında zararı daha az ve silinebiliyor.

### 2.2 Giriş işlemi

**Neredeyiz?** Deneyin iki adımı vardı: girişte parola, sonraki isteklerde token. 2.1'de bunu iki sözlükle denedik. Şimdi birinci adımı gerçek sunucuya yazıyoruz: Ece kullanıcı adını ve parolasını gönderecek, sunucu ona bir token verecek.

**Kodda ne değişiyor?** Üç yer, hepsi server.py dosyasında:
- **1. satırdan 9. satıra kadar** import satırları var. 1. satırdaki secrets tokeni üretecek. 9. satırdaki verify_password parolayı kontrol edecek.
- **10. satırda** LoginData modeli başlıyor. Bu, Ece'nin göndereceği gövde: 13. satırda kullanıcı adı, 14. satırda parola. 17. satırdaki UserPublic modelini ise 2.3'te kullanacağız.
- **21. satırda** giriş işlemi başlıyor. Adresi login. Bu bölümün asıl kısmı bu.

**Ece giriş yapınca ne oluyor?** Satır satır izleyelim. Ece'nin numarası 1:
1. **22. satır:** Ece'nin gönderdiği kullanıcı adı ve parola, login_data parametresine geliyor.
2. **24 ve 25. satır:** Sunucu, kullanıcı tablosunda adı Ece olan kaydı arıyor ve buluyor. Bu kayıtta Ece'nin numarası ve parolasının özeti var.
3. **27. satır:** Gönderilen parolayı bu özetle kontrol ediyor. Kontrolü Deney 1'deki verify_password yapıyor. Parola doğru, devam ediyoruz.
4. **30. satır:** Rastgele bir token üretiyor ve yanına Ece'nin numarasını koyuyor: 1. 31 ve 32. satır bunu token tablosuna yazıyor.
5. **33. satır:** Tokeni Ece'ye gönderiyor.

En önemlisi 30. satır. Token ile Ece arasındaki bağ burada kuruluyor. Sunucu bu tokeni bir daha gördüğünde yanındaki 1'e bakacak ve isteğin Ece'den geldiğini anlayacak.

**2.1'deki örnekle aynı iş.** Örnekte parolayı 12. satır kontrol ediyordu, tokeni 14. satır üretiyordu, 15. satır da sözlüğe yazıyordu. Burada sözlüğün yerinde tablo var. Bir de yeni kontrol var: Bu adda bir kullanıcı kayıtlı mı? Örnekte buna bakmamıştık.

**Giriş başarısız olursa?** 27. satır iki şeye bakıyor:
- Kullanıcı tabloda yoksa parolaya hiç bakmıyor. Çünkü karşılaştıracak bir özet de yok.
- Kullanıcı varsa ama parola yanlışsa, kontrol burada kalıyor.

İki durumda da 28. satır çalışıyor. İstek 401 alıyor ve token üretilmiyor.

**28. satır neyin yanlış olduğunu neden söylemiyor?** Yanıt iki durumda da aynı: Kullanıcı adı ya da parola yanlış. "Böyle bir kullanıcı yok" deseydik, dışarıdan biri tek tek ad deneyip kimlerin kayıtlı olduğunu öğrenebilirdi.

**21. satırda neden POST var?** Parola gövdede gitmeli. GET isteği kullansaydık parola adreste görünürdü. Adresler sunucunun kayıtlarına ve tarayıcının geçmişine yazılıyor.

**30. satırdaki token neden rastgele?** Tokeni gönderen kişi, o kullanıcı sayılıyor. Tokenler bir, iki, üç diye gitseydi Can, Ece'nin tokenini kolayca tahmin ederdi. 32 karakterlik rastgele bir metni ise tahmin edemez.

**33. satırdaki yanıtta ne var?** İki alan: tokenin kendisi ve türü. Türü bearer, yani "taşıyıcı": Bu tokeni taşıyan, o kullanıcı sayılır. Bu alan adlarını biz uydurmadık; token veren servisler ortak kullanıyor.

**Bölümün sonunda:** Birinci adım tamam. Sunucu parolayı kontrol edip token verebiliyor. Ama o tokenle gelen birini henüz tanımıyor. Onu 2.3'te yazacağız, ikisini birlikte 2.4'te deneyeceğiz.

### 2.3 "Ben kimim?" işlemi

**Neredeyiz?** Birinci adımı 2.2'de yazdık: Ece giriş yapıyor ve bir token alıyor. Şimdi ikinci adımı yazıyoruz: Ece bu tokenle geri geldiğinde sunucu onu tanıyacak.

**Bunu nasıl göreceğiz?** Küçük bir işlem ekliyoruz. Adresi me, yani "ben". İstemci "Ben kimim?" diye soruyor. Sunucu da tokene bakıp cevap veriyor: Sen 1 numarasın, adın Ece.

**Token isteğin neresinde gidiyor?** Gövdede değil, adreste de değil. Authorization adlı başlıkta gidiyor. Başlıkta önce Bearer kelimesi, sonra bir boşluk, sonra token yazıyor.

**Sunucu Ece'yi nasıl tanıyor?** Bu işi hazır auth.py dosyasındaki get_current_user fonksiyonu yapıyor. 2.1'deki who_is fonksiyonunun gerçeği bu. Ece'nin tokeniyle izleyelim:
1. **11. satır:** Fonksiyon, başlıktaki tokeni alıyor. Başlığı okuyan parça 7. satırdaki HTTPBearer. Bu, FastAPI'nin hazır bir parçası.
2. **13. satır:** Tokeni token tablosunda arıyor ve satırını buluyor. O satırda tokenin yanında 1 yazıyor.
3. **18. satır:** Kullanıcı tablosunda 1 numaralı kaydı alıyor. Bu kayıt Ece. Fonksiyon Ece'yi döndürüyor.

İstekte Ece'nin adı da yok, parolası da. Sunucu onu yalnızca tokenden buldu.

**Tanıyamazsa ne oluyor?** İki durum var, ikisi de 401:
- **Başlık hiç yoksa:** İsteği 7. satırdaki HTTPBearer reddediyor. Tabloya bakılmıyor bile.
- **Token uydurmaysa ya da silindiyse:** 13. satır tabloda bir şey bulamıyor. İsteği 16. satır reddediyor.

**Şimdi bunu /me işlemine bağlayalım.** İşlemin fonksiyonu 21. satırdaki read_me. Tek bir parametresi var: user. Bu parametreyi istemci göndermiyor. 21. satırdaki Depends, FastAPI'ye şunu söylüyor: Bu parametrenin değerini get_current_user bulsun.

Yani read_me fonksiyonunu biz çağırmıyoruz, FastAPI çağırıyor. Çağırmadan önce de kullanıcıyı buluyor. Föyde bu iş üç satırla özetleniyor. Bu üç satırı yalnızca okuyoruz, dosyaya eklemiyoruz:
- **23. satır:** Başlıktan tokeni oku. Başlık yoksa istek burada 401 alır.
- **24. satır:** Tokenden kullanıcıyı bul. Token tabloda yoksa istek burada 401 alır.
- **25. satır:** Bulunan kullanıcıyla read_me'yi çağır.

İlk iki satırdan biri isteği reddederse üçüncüye gelinmiyor, yani read_me hiç çalışmıyor. O yüzden read_me'nin içinde "Bu kişi giriş yaptı mı?" diye sormuyoruz. Oraya gelindiyse yapmıştır. 22. satır yalnızca kullanıcıyı döndürüyor.

**Bu kontrol neden ayrı bir fonksiyonda?** Aynı kontrol başka işlemlerde de gerekecek. Deney 3'te yorum yazarken, Deney 4'te yorum silerken yine "Bu isteği gönderen kim?" diye soracağız. Kontrolü her işlemde yeniden yazmıyoruz; o işlemin fonksiyonuna 21. satırdaki parametreyi eklemek yetiyor.

**Yanıtta ne var?** Yalnızca numara ve ad. Bunu 20. satırdaki UserPublic sağlıyor. Ece'nin kaydında parolasının özeti de var, ama bu modelde öyle bir alan yok. Bu yüzden özet yanıta girmiyor.

**Bölümün sonunda:** İki adım da tamam. Sunucu girişte token veriyor, sonraki istekte o tokenden kullanıcıyı buluyor. Şimdi 2.4'te sunucuyu başlatıp ikisini de deneyeceğiz.

### 2.4 curl ile dene

**Ne yapıyoruz?** Tokeni kendi gözümüzle görmek istiyoruz. Bu yüzden 1. satırdaki komutla gerçek sunucuyu başlatıyoruz. İstekleri ikinci bir terminalden curl ile gönderiyoruz. Komutlardaki i seçeneği, yanıtın başlıklarını da gösteriyor.

**Önce iki giriş isteği:**
- **2. satır:** Ece doğru parolayla giriş yapıyor. Yanıt 3. satırda başlıyor: 200. Token 9. satırda, access_token alanında. Senin tokenin farklı olacak, çünkü her giriş yeni bir token üretiyor.
- **10. satır:** Aynı istek, ama parola yanlış. Yanıt 11. satırda: 401. Açıklaması 17. satırda. Bu, 2.2'in 28. satırındaki açıklama.

**Sonra "Ben kimim?" için üç istek:**
- **18. satır, tokensiz:** Yanıt 19. satırda: 401. 26. satır "Not authenticated" diyor. Reddeden HTTPBearer, yani 2.3'nin 7. satırı, çünkü istekte Authorization başlığı yok. Başlık olsaydı ama Bearer ile başlamasaydı da aynı yanıt gelirdi.
- **27. satır, Ece'nin tokeniyle:** TOKEN yazan yere girişte aldığın tokeni koyuyorsun. Yanıt 28. satırda: 200. 34. satırda Ece'nin numarası ve adı var. Sunucu Ece'yi gövdeden ya da adresten değil, yalnızca tokenden buldu.
- **35. satır, uydurma bir tokenle, 1234:** Yanıt 36. satırda: 401. 43. satır "Invalid token" diyor. Başlığın biçimi doğru, ama böyle bir token hiç verilmemiş. Reddeden get_current_user, yani 2.3'nin 16. satırı.

**Dikkat:** 19. satırda 401 yerine 403 görüyorsan FastAPI'nin eski bir sürümü kurulu. 44. satırdaki komutla FastAPI'yi güncelleyip sunucuyu yeniden başlatıyorsun.

**Token tablosu:** 45. satırdaki komutla tabloya bakıyoruz. 48. satırda tek bir token var: 9. satırda gördüğümüz token, yanında da user_id 1. 10. satırdaki yanlış parolalı deneme token üretmedi. Ece bir kez daha giriş yapsaydı tabloya ikinci bir satır eklenirdi ve iki token da geçerli olurdu.

**Swagger sayfası:** docs sayfasında sağ üstte Authorize düğmesi belirdi. Tokenini oraya yapıştırırsan, sayfadan gönderdiğin isteklere Authorization başlığı ekleniyor. Denemeler bitince sunucuyu Ctrl C ile durduruyoruz.

**Deney 2'nin sonunda:** Föyün "Ana fikir" kutusu deneyi şöyle topluyor:
- İstemci kullanıcı adını ve parolayı yalnızca girişte gönderiyor ve karşılığında token alıyor.
- Sonraki isteklerde tokeni Authorization başlığıyla gönderiyor.
- Sunucu, get_current_user ile tokenden kullanıcıyı buluyor. Token yoksa ya da tanınmıyorsa işlemin fonksiyonu hiç çalışmadan 401 dönüyor.

---

## Deney 3 — Yorumu kim yazdı?

**Neredeydik?** Deney 2'de giriş yaptık ve sunucu bizi tokenden tanıdı. Ama yorum yazma işlemi hâlâ eski hâlinde; üstelik 1.3'te user_id sütununu eklediğimizden beri 500 dönüyor.

**Bu deneyde ne yapıyoruz?** Föy amacı şöyle yazıyor: Yorum yazma işlemini giriş yapmış kullanıcılara açmak ve okurun adını tokenden almak. Föy deneyi üç alt bölüme ayırıyor:
- **3.1:** reader alanını istek modelinden çıkarıyoruz.
- **3.2:** create_review fonksiyonunu, kullanıcıyı tokenden alacak şekilde değiştiriyoruz.
- **3.3:** Beş istekle deniyoruz.

**Neden?** Bölüm 0'daki sorun burada çözülüyor. Ece adına yorum yazmak için artık Ece'nin tokeni gerekiyor. O tokeni de yalnızca Ece'nin parolasını bilen alabiliyor.

### 3.1 Okur artık gövdede değil

**Ne yapıyoruz?** reader alanını istek modelinden çıkarıp yalnızca yanıt modelinde bırakıyoruz.
- **1. satırda ReviewCreate başlıyor.** İstemcinin gönderdiği gövde bu. 4 ve 5. satırda yalnızca yorum ve puan kaldı; reader artık yok.
- **8. satırda ReviewPublic başlıyor.** Sunucunun döndürdüğü yanıt bu. reader şimdi burada, 13. satırda.

**Neden?** Okurun adı gövdede kaldıkça istemci istediği adı yazabilir. 2. satırdaki extra forbid ayarı, modelde olmayan alanları kabul etmiyor. Yani reader gönderen istek artık 422 alıyor. Yanıtta ise okurun adı görünmeye devam ediyor. O adı artık sunucu yazacak, tokenden bulduğu kullanıcıdan.

**Bölüm 0'daki istekle karşılaştıralım.** O istekte gövdede üç alan vardı: okurun adı, yorum ve puan. Kimliği gösteren bir başlık yoktu. İstemci okur adına ne yazdıysa o kabul ediliyordu. Yeni istekte gövdede yalnızca yorum ve puan var. Kimlik başlıkta, token olarak gidiyor. Okurun adı da sunucunun tablosundan geliyor.

### 3.2 create_review fonksiyonu

**Ne yapıyoruz?** create_review fonksiyonunda üç yeri değiştiriyoruz:
- **3. satır, sondaki user parametresi:** Yorum yazmak artık giriş istiyor. 2.3'nin 21. satırındaki parametrenin aynısı. Token yoksa istek 401 alıyor ve fonksiyon hiç çalışmıyor.
- **8. satır, ikinci yorum kontrolü:** "Bu okur bu kitaba yorum yazmış mı?" sorusu artık ada değil, user_id'ye bakıyor. Yazmışsa 10. satır 409 dönüyor.
- **14 ve 15. satır:** Yorumun sahibini ve okurun adını yazıyor. İkisi de gövdeden değil, 3. satırdaki user'dan, yani tokenden bulunan kullanıcıdan geliyor.

**Can yorum gönderince ne oluyor?** new_review sözlüğünün nasıl dolduğunu izleyelim. Can'ın numarası 2:
- **12. satır:** Yorum ve puan ekleniyor. Bunlar isteğin gövdesinden.
- **13. satır:** Kitabın numarası ekleniyor: 73. Bu, isteğin adresinden.
- **14. satır:** user_id ekleniyor: 2. Bu, tokenin sahibinden.
- **15. satır:** Okurun adı ekleniyor: Can. Bu da tokenin sahibinden.

Can'ın gönderdiği gövde yalnızca 12. satırı etkiliyor. Başkasının adını yazabileceği bir yer kalmadı.

1.3'ten beri süren 500 hatası da burada kapanıyor, çünkü 14. satır user_id'yi dolduruyor.

### 3.3 Dene

**Ne yapıyoruz?** review_client.py dosyasıyla beş istek gönderiyoruz.

**Önce hazırlık:**
- **10. satırda** login_as adlı küçük bir fonksiyon var. 11. satırda giriş yapıyor, 12. satırda yanıttan tokeni alıyor, 13. satırda Authorization başlığını hazırlayıp döndürüyor.
- **18 ve 19. satırda** Ece ve Can için birer başlık hazırlıyoruz.
- **20. satırda** ikisinin de göndereceği yorum var. İçinde okurun adı yok.

İsteğe başlığı headers ile ekliyoruz; ilk örneği 25. satırda. Tokeni isteğin Authorization başlığına burada biz yazıyoruz.

**Şimdi beş istek ve çıktıları:**
- **22. satır, tokensiz yorum.** Çıktısı 38. satırda: 401. Gövde ve kitap doğru, ama gönderen bilinmiyor.
- **25. satır Can, 28. satır Ece.** İkisi de aynı gövdeyi gönderiyor. Çıktıları 39 ve 40. satırda: İkisi de 201 alıyor, ama okurlar farklı. Okurun adı gövdeden değil, tokenden geldi.
- **31. satır, Ece'nin aynı kitaba ikinci yorumu.** Çıktısı 41. satırda: 409. Bunu 3.2'nin 8. satırındaki kontrol yakaladı.
- **34 ve 35. satır, Can gövdeye Ece'nin adını yazıyor.** Çıktısı 42. satırda: 422, "Extra inputs are not permitted". reader artık istek modelinde yok. Bölüm 0'daki sorun kapandı.

**Bir ayrıntı:** 39. satırdaki yanıtta reader en sonda. Bölüm 0'daki yanıtta baştaydı. Nedeni 3.1'deki değişiklik: ReviewPublic önce ReviewCreate'ten gelen alanları, sonra kendi eklediği alanları yazıyor.

**Deney 3'ün sonunda:** "Ana fikir" kutusu şunu söylüyor: Kimlik bilgisi, istemcinin istediğini yazabildiği gövdeden alınmaz; sunucunun doğruladığı tokenden alınır. Bir işlemi korumak için fonksiyona Depends ile get_current_user parametresini eklemek yeter.

---

## Deney 4 — Kaydın sahibi

**Neredeydik?** Şimdiye kadar yalnızca birinci soruyu sorduk: Bu isteği gönderen kim? Artık sunucu bunu biliyor.

**Bu deneyde ne yapıyoruz?** İkinci soruya geçiyoruz: Bu kişi bu işlemi yapabilir mi? Föy amacı şöyle yazıyor: Bir yorumu yalnızca onu yazan kullanıcının silebilmesini sağlamak ve 401 ile 403 yanıtlarını ayırmak.
- **4.1:** Yorum silme işlemini yazıyoruz.
- **4.2:** Silmeyi tokensiz, başkası olarak ve sahibi olarak deniyoruz.

**Neden?** Kimliği bilmek tek başına yetmiyor. Silme işleminde yalnızca tokene baksaydık, Can giriş yapıp Ece'nin yorumunu silebilirdi. Bunun için ikinci bir kontrol gerekiyor: Yorumun sahibi, isteği gönderen kişi mi?

### 4.1 Yorum silme işlemi

**Ne yapıyoruz?** delete_review fonksiyonunu ekliyoruz. Başlangıç dosyalarında tek bir yorumu silen bir işlem yok. Önceki alıştırmalardan kalan bir delete_review fonksiyonun varsa onu föydekiyle değiştiriyorsun.

Tek bir yorumun adresi 2. satırda: önce kitabın numarası, sonra yorumun numarası.

**Fonksiyon sırayla üç şeye bakıyor:**
1. **3. satır, token var mı?** Sondaki parametre yine Depends ile get_current_user. Token yoksa ya da geçersizse 401.
2. **7. satır, yorum var mı?** Yorum yoksa ya da adresteki kitabın yorumu değilse 8. satır 404 dönüyor. Örneğin 1 numaralı yorum 42 numaralı kitabın yorumu; 57 numaralı kitabın adresinde aranırsa 404 gelir.
3. **10. satır, yorumun sahibi kim?** Yorumun user_id'si ile isteği gönderen kullanıcının numarasını karşılaştırıyor. Tutmazsa 11. satır 403 dönüyor. Bu, haftanın ilk yetkilendirme kuralı: Kullanıcı tanınıyor, ama bu işlemi yapamaz.

Üç kontrolden de geçerse 13 ve 14. satır yorumu siliyor.

**10. satırı iki kişiyle deneyelim.** Yorum Ece'nin, yani yorumdaki user_id 1:
- Can silmek istiyor. Can'ın numarası 2. 1 ile 2 farklı, yani koşul doğru. Can 403 alıyor ve yorum yerinde kalıyor.
- Ece silmek istiyor. Ece'nin numarası 1. 1 ile 1 aynı, yani koşul yanlış. 11. satır atlanıyor ve yorum siliniyor.

**Sıraya dikkat:** 7. satır 10. satırdan önce gelmek zorunda. Olmayan bir yorumun sahibi sorulamaz.

### 4.2 Dene

**Ne yapıyoruz?** delete_client.py dosyasıyla beş istek gönderiyoruz. İlk 19 satır review_client.py'dekiyle aynı: login_as fonksiyonu, Ece'nin ve Can'ın başlıkları.

**İstekler ve çıktıları.** Föydeki tablo, her yanıtı sunucunun ağzından yazıyor:
1. **21. satır, tokensiz.** Çıktısı 36. satırda: 401. "Seni tanımıyorum."
2. **24. satır, Can Ece'nin yorumunu siliyor.** Çıktısı 37. satırda: 403. "Seni tanıyorum, Can; ama bu yorum senin değil." Bunu 4.1'in 10. satırı yakaladı.
3. **27. satır, Ece olmayan bir yorumu siliyor.** Çıktısı 38. satırda: 404. "Böyle bir yorum yok." Bunu 4.1'in 7. satırı yakaladı.
4. **30. satır, Ece kendi yorumunu siliyor.** Çıktısı 39. satırda: 204. Yorum silindi.
5. **33. satır, yorum listesi.** Çıktısı 40. satırda: 200 ve boş liste. 42 numaralı kitabın yorumu kalmadı. Bu istekte başlık yok, çünkü yorumları okumak giriş istemiyor.

**36. satırdaki 401 ile 37. satırdaki 403'ün farkı:** 401'in adı Unauthorized, yani "yetkisiz". Ama anlamı "kimliğin doğrulanmadı"; adı yanıltıcı. 403 Forbidden ise "kimliğin belli, ama izin yok" demek. 401 alan istemci giriş yapıp tekrar deneyebilir. 403 alan istemcinin tekrar denemesi bir şey değiştirmez.

**Deney 4'ün sonunda:** "Ana fikir" kutusu şunu söylüyor:
- Kimlik doğrulama "kim?" sorusuna, yetkilendirme "yapabilir mi?" sorusuna cevap verir.
- Kimliği belirsiz istek 401, kimliği belli ama izni olmayan istek 403 alır.
- Bir kaydın sahibi olup olmadığını, kayıttaki user_id ile tokenden bulunan kullanıcının numarasını karşılaştırarak anlıyoruz.

---

## Deney 5 — Testleri güncelle

**Neredeydik?** Bu hafta API'nin kuralları değişti: Yorum yazmak giriş istiyor, okur tokenden geliyor, bir yorumu yalnızca sahibi silebiliyor. Elimizdeki on iki test ise eski kurallara göre yazıldı.

**Bu deneyde ne yapıyoruz?** Föy amacı şöyle yazıyor: API'deki bir değişikliğin hangi testleri bozduğunu görmek, testleri yeni kurallara göre güncellemek ve yeni kurallar için test yazmak.
- **5.1:** Hangi testin bozulduğunu görüyoruz.
- **5.2:** Testlerin giriş yapmasını sağlayıp bozulan testi düzeltiyoruz.
- **5.3:** Yeni kurallar için dört test yazıyoruz.

**Neden?** Bir test kaldığında iki olasılık var: Ya kod yanlış ya da testin beklentisi. Bu deneyde ikincisini görüyoruz.

### 5.1 Hangi test kaldı?

**Ne yapıyoruz?** Önce review_client.py ve delete_client.py dosyalarını siliyoruz; aynı istekleri bundan sonra testler gönderecek. Sonra testleri hiç değiştirmeden, 1. satırdaki komutla çalıştırıyoruz.

**Çıktıda ne görüyoruz?**
- **2. satır:** Noktalar geçen testler, F kalan test. On iki testten biri kaldı.
- **5. satır:** Kalan testin adı: test_second_review_conflict.
- **8. satır:** Kalma nedeni. Test 409 bekliyordu, 401 geldi.

**Bu bir hata mı?** Hayır. API bilerek değişti. Test eski kuralı kontrol ediyordu: Herkes yorum yazabilir. Yani kod doğru, yanlış olan testin beklentisi. Test güncellenmeli.

**8. satırda neden 422 değil de 401 var?** Testin gövdesinde hâlâ reader var; reader gönderen istek 422 almalıydı. Ama 401 geldi. Föydeki tablo, giriş gerektiren bir işlemde kontrollerin sırasını gösteriyor:
1. Token. Başarısız olursa 401.
2. Gövde ve parametreler. Başarısız olursa 422.
3. Fonksiyonun içindeki kontroller: Kayıt var mı, sahibi kim? Başarısız olursa 404, 409 ya da 403.

FastAPI önce Depends ile istenen fonksiyonu çalıştırıyor, gövdeye ondan sonra bakıyor. İstek, takıldığı ilk kontrolde yanıtını alıyor. Kimliği belirsiz bir isteğin gövdesine hiç bakılmıyor. Aynı nedenle tokensiz bir silme isteği, kitap numarası sıfır olsa bile 422 değil 401 alıyor.

**12. satırdaki süre:** Testler uzadı. Bu haftaki değişikliklerden önce iki saniyenin altındaydı, şimdi üç buçuk saniye. Her testten önce reset_database iki parolayı özetliyor ve özetleme bilerek yavaş. 1.2'nin 9. satırındaki yüz bin tekrar burada da hissediliyor.

### 5.2 login_as fonksiyonunu teste taşı

**Ne yapıyoruz?** Yorum gönderen testlerin artık giriş yapması gerekiyor. review_client.py'deki login_as fonksiyonunu test dosyasına taşıyoruz; föyde 2. satırda başlıyor. Böylece her testte giriş kodunu yeniden yazmıyoruz. Fonksiyonun adı test ile başlamadığı için pytest onu test saymıyor; testler onu çağırıyor.

**Kalan testi düzeltiyoruz.** test_second_review_conflict 7. satırda başlıyor:
- **8. satır:** Gövdeden reader alanını çıkardık.
- **10. satır:** İsteğe Ece'nin başlığını ekledik. Başlığı login_as hazırlıyor.
- **12. satır:** Beklenti değişmedi, yine 409.

**Ödev testlerin varsa:** Hafta 7 ve Hafta 8 ödevlerinden yorum gönderen başka testlerin varsa onlarda da aynı iki satırı değiştiriyorsun: reader alanını çıkar, okurun başlığını ekle. Can'ın parolası can-parola.

### 5.3 Yeni kurallar için testler

**Ne yapıyoruz?** 5.2'deki düzeltme yalnızca eski bir kuralın testini yeniden çalıştırdı. Bu haftanın yeni kurallarını ise hiçbir test korumuyor. Biri 4.1'in 10 ve 11. satırındaki sahip kontrolünü silse bile bütün testler geçer. Bu yüzden her yeni kural için bir test yazıyoruz:
- **2. satır, test_login_wrong_password:** 3. satırda yanlış parola gönderiyoruz. 5. satır 401 bekliyor.
- **9. satır, test_review_requires_login:** 12. satırdaki istekte başlık yok, yani token göndermiyoruz. 14. satır 401 bekliyor.
- **18. satır, test_reader_comes_from_token:** 21. satırda yorumu Can'ın tokeniyle gönderiyoruz. 24. satır, yanıttaki okurun Can olmasını bekliyor.
- **28. satır, test_delete_other_users_review:** 29. satırda Can, Ece'nin yorumunu silmeye çalışıyor. 30. satır 403 bekliyor.

**Son test neden iki şeye bakıyor?** 30. satır durum kodunu kontrol ediyor. 33. satır ise yorumun hâlâ yerinde olduğunu. Bir yetki kontrolünün doğru durum kodunu vermesi yetmez; işlemin gerçekten yapılmadığından da emin olmalıyız.

**Çalıştır.** 34. satırdaki komutla bütün testleri çalıştırıyoruz. Yeni dört test 49. satırdan 52. satıra kadar. 54. satır sonucu söylüyor: On altı testin hepsi geçti.

**Deney 5'in sonunda:** "Ana fikir" kutusu şunu söylüyor:
- API bilerek değiştiğinde eski kuralı kontrol eden testler kalır. Bu bir hata değil, testlerin güncellenmesi gerektiğinin işareti.
- Yetki kurallarını test ederken hem durum koduna hem de işlemin gerçekten yapılmadığına bakarız.

---

## Bölüm 6: Bu haftanın sonundaki dosyalar

**Ne yapıyoruz?** Kendi dosyalarını föyün 6. bölümüyle karşılaştırıyorsun. Hafta 10'a bu dosyalarla başlayacağız. Föydeki tablo her dosyada neyin değiştiğini söylüyor:
- **passwords.py ve auth.py:** Hazır dosyalar; değişmedi.
- **database.py:** Import satırı, User ve Token modelleri, yorumdaki user_id sütunu ve başlangıç kullanıcıları.
- **reset_db.py:** Son satır.
- **server.py:** Import satırları, dört model, giriş, "Ben kimim?", yorum yazma ve yorum silme işlemleri.
- **test_server.py:** login_as fonksiyonu, güncellenen test ve dört yeni test.

Dosyaların tamamı bir ek notta. password_check.py, review_client.py ve delete_client.py listede yok, çünkü onları deneylerde sildik.

---

## Bölüm 7: Ödev

**Neredeydik?** Kod yeni kurallarla çalışıyor ve on altı test geçiyor. Ama belge hâlâ eski kuralları anlatıyor. Tokenler de hiç geçersiz olmuyor.

**Ne yapıyoruz?** Ödevin üç parçası var:
- **7.1:** Bu haftanın değişikliklerini README belgesine yazıyorsun. Belge kodla aynı kalmalı; yoksa belgeyi okuyan kişi çalışmayan bir komut gönderir.
- **7.2:** Çıkış işlemini yazıyorsun.
- **7.3:** Giriş yapan kullanıcının yorumlarını getiren işlemi yazıyorsun.

7.2 ve 7.3'te deneylerde gördüğün yöntemleri kendin kullanıyorsun: tokeni istekten okumak ve tokenden bulunan kullanıcının kayıtlarını seçmek.

### 7.1 README belgesini güncellemek

**Neden?** Belgedeki "Bir kitaba yorum eklemek" komutunu şimdi gönderen biri 201 değil 401 alır, çünkü komutta token yok ve gövdede reader var. Belge artık yanlış.

**Hangi bölümler değişiyor?** Belgenin altı bölümü değişiyor. Yeni metinler föyde hazır:
- **İşlemler, 1, 2 ve 3. satır:** Üç yeni işlem geliyor: yorum silme, giriş ve "Ben kimim?".
- **Kimlik doğrulama, 4. satırdan 41. satıra kadar:** Yeni bir bölüm. 9. satır tokenin nasıl alındığını, 23. satır nasıl kullanıldığını gösteriyor. İşlemler ile Örnekler arasına giriyor, çünkü örneklerdeki yorum istekleri token istiyor; okuyan kişi tokeni almayı önce öğrenmeli.
- **Örnekler, 42. satırdan 67. satıra kadar:** 42. satırdaki yanıtta reader artık sonda. 48. satırdaki yorum ekleme komutu token istiyor. 64. satırdaki yorum silme örneği yeni.
- **Alan kuralları, 68 ve 69. satır:** Yorum gövdesinde reader yok.
- **Veritabanı, 70 ve 71. satır:** Sıfırlama kullanıcıları da yazıyor ve tokenleri siliyor. Sıfırlamadan sonra yeniden giriş gerekiyor.
- **Hata yanıtları, 72, 73 ve 74. satır:** 401, 403 ve kontrollerin yeni sırası.

En sonda her yeni ve değişen örneği bir kez gönderip yanıtın belgedeki gibi olduğunu kontrol ediyorsun. Tokenler her girişte farklı; komutlarda token yazan yere kendi tokenini koyuyorsun.

### 7.2 Kendin yaz: çıkış

**Neden?** Şu an bir token hiç geçersiz olmuyor. Kullanıcı ortak bir bilgisayardan çıkmak istese bile tokeni çalışmaya devam ediyor. 2.1'in 30. satırı tokeni sözlükten siliyordu; şimdi aynı işi gerçek sunucuya yazıyorsun.

**İstenenler:**
1. **POST /logout işlemi:** İsteğin tokeni veritabanından silinsin ve yanıt 204 olsun. Token yoksa ya da geçersizse yanıt 401 olsun.
2. **test_logout testi:** Ece giriş yapsın, çıkış yapsın ve 204 alsın. Sonra aynı tokenle /me istesin ve 401 alsın.

**İpucu:** Bu işlem kullanıcıya değil, tokenin kendisine ihtiyaç duyuyor. auth.py'deki get_current_user fonksiyonunun ilk yarısı işine yarar: 2.3'nin 11. satırından 16. satırına kadar. 2.3'nin 7. satırındaki bearer nesnesini server.py'ye import edebilirsin. Parametrenin türü için HTTPAuthorizationCredentials adını da fastapi.security modülünden import etmen gerekiyor; 2.3'nin 2. satırındaki gibi.

**Kontrol et:** Sonuç 17 passed olmalı. Önceki haftaların ödev testleri varsa sayı daha fazla çıkar.

### 7.3 Kendin yaz: benim yorumlarım

**Neden?** Bir kullanıcı hangi kitaplara yorum yazdığını görmek isteyebilir. Şu an bunun için bütün kitapların yorumlarını tek tek okuması gerekiyor.

**İstenenler:**
1. **GET /me/reviews işlemi:** Giriş yapan kullanıcının bütün yorumlarını, numara sırasıyla döndürsün. Yanıt modeli ReviewPublic listesi olsun.
2. **test_my_reviews testi:** Can 73 numaralı kitaba bir yorum yazsın. Sonra Ece /me/reviews istesin. Ece'nin listesinde tek yorum olmalı ve kitabı 42 olmalı.

**İpucu:** Sorgu, get_reviews fonksiyonundaki sorguya benziyor; yalnızca where koşulu farklı.

**Kontrol et:** 7.2 ile birlikte sonuç 18 passed olmalı.

Cevaplar iki ek notta. Önce kendin dene, sonra karşılaştır.

---

## Bölüm 8: Haftanın sonu

Föyün 8. bölümünde sekiz soru var. Cevapları 8.1'de; önce kendin cevapla.

Sorulara geçmeden önce haftanın sorusuna dönelim. Soru iki parçalıydı:
- **Sunucu, bir isteği kimin gönderdiğini nasıl bilir?** Sunucu önceki istekleri hatırlamaz, bu yüzden kimlik her istekte gösterilmeli. İstemci parolasını bir kez, girişte gönderir ve token alır. Sonraki her isteğe tokeni Authorization başlığıyla ekler. Sunucu tokeni token tablosunda arar ve sahibini bulur. Bunu 2.3'teki get_current_user yapıyor; korunan her işlem onu Depends ile çağırıyor. Token yoksa ya da tanınmıyorsa yanıt 401.
- **Bir kaydı yalnızca sahibinin değiştirmesini nasıl sağlar?** Kayıtta sahibinin numarası, yani user_id duruyor. Sunucu bu numarayı tokenden bulunan kullanıcının numarasıyla karşılaştırır. Tutmazsa yanıt 403.

Parolaların kendisi de tabloda değil; yalnızca tuzlu özetleri duruyor. Tablo çalınsa bile parolaları bulmak çok uzun sürüyor.

**Hafta 10'da ne var?** Sunucu artık isteği kimin gönderdiğini biliyor. Ama bu bilgiyi yalnızca yorumlarda kullanıyoruz. Kitap ekleme, değiştirme ve silme işlemleri hâlâ herkese açık: Token göndermeyen biri bile bütün kitapları silebilir. Hafta 10'un sorusu şu: Kim neyi yapabilir? Kütüphaneci rolünü ekleyeceğiz ve kitap işlemlerini yalnızca kütüphaneciye açacağız. Bu hafta yazdığımız get_current_user ve 403 kuralı orada da işimize yarayacak.

Föyün son bölümünde resmî belgelerin bağlantıları var. Merak ettiğin konuyu oradan okuyabilirsin.
