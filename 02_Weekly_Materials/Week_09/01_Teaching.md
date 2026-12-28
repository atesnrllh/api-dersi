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

**Neredeydik?** Deney 1'de Ece'yi ve Can'ı veritabanına ekledik. Ece'nin numarası 1, Can'ın numarası 2.

**Sorun ne?** Sunucuya bir istek geliyor. Bunu Ece mi gönderdi, Can mı? Sunucu hâlâ bilmiyor.

**Nasıl çözüyoruz?** İki adımda:
1. **Ece bir kez giriş yapıyor.** Kullanıcı adını ve parolasını gönderiyor. Parola doğruysa sunucu ona bir token veriyor. Token, rastgele bir metin. Sunucu tablosuna da yazıyor: Bu token 1 numaranın.
2. **Ece sonraki isteklerde yalnızca tokeni gönderiyor.** Sunucu tablosuna bakıyor: Bu token 1 numaranın. 1 numara Ece. Demek ki isteği Ece gönderdi.

**Bu deneyde ne yapacağız?**
- **2.1:** Parola varken token neden gerekli? Küçük bir örnekle göreceğiz.
- **2.2:** Birinci adımı, yani girişi yazacağız.
- **2.3:** İkinci adım için hazır kodu okuyacağız. Sonra "Ben kimim?" işlemini yazacağız.
- **2.4:** Sunucuyu başlatıp hepsini deneyeceğiz.

**Deneyin sonunda:** Sunucu, isteği kimin gönderdiğini tokenden bilecek. Token yoksa ya da geçersizse 401 dönecek.

### 2.1 Parola varken token neden var?

**Soru ne?** Sunucu bir önceki isteği hatırlamıyor. Bu yüzden Ece her istekte kim olduğunu kanıtlamalı. Ece'nin zaten bir parolası var. Neden her istekte onu göndermiyor?

**Gönderebilirdi, ama üç sorun çıkardı:**
- **Saklamak:** Ece'nin uygulaması parolayı sürekli saklamak zorunda kalırdı. Token olunca parola yalnızca girişte gönderiliyor. Uygulama yalnızca tokeni saklıyor.
- **Çalınmak:** Parolayı çalan kişi, Ece'nin aynı parolayı kullandığı başka yerlere de girer. Çalınan token ise yalnızca bizim sunucumuzda geçiyor. Sunucu onu silince orada da geçmiyor.
- **Yavaşlık:** Parola kontrolü bilerek yavaş. Yüz istekte yaklaşık beş saniye sürüyor. Token kontrolü yüz istekte bir saniye bile sürmüyor.

**Token, parolanın başka bir hâli mi?** Hayır. Paroladan hesaplanan şey, parolanın özeti. O hep sunucuda kalıyor. Token ise rastgele bir metin. Kimin olduğu yalnızca sunucunun tablosunda yazıyor.

**Küçük bir örnek: token_example.py.** Sunucu yok, veritabanı yok. Tabloların yerinde iki sözlük var: 6. satırda parola özetleri, 7. satırda tokenler. İki de fonksiyon var:
- **11. satır, login:** Parolayı kontrol ediyor. Parola doğruysa 14. satır rastgele bir token üretiyor. 15. satır bu tokenin kimin olduğunu yazıyor.
- **20. satır, who_is:** Yalnızca tokeni alıyor ve kimin olduğuna bakıyor. Parola istemiyor.

**Çalıştırınca ne görüyoruz?**
- **34. satır:** Ece doğru parolayla giriş yaptı ve bir token aldı.
- **35. satır:** Parola yanlıştı. Sonuç None, yani token yok.
- **36. satır:** "Bu token kimin?" diye sorduk. Cevap: Ece.
- **37. satır:** Uydurma bir token denedik. Sonuç None.
- **38. satır:** Ece'nin tokenini sildik ve yeniden sorduk. Sonuç None. Token artık geçmiyor.
- **39. satır:** Ece aynı parolayla yeniden giriş yaptı ve yeni bir token aldı. Parolası hiç değişmedi.

**Dikkat:** who_is, tokeni kimin gönderdiğini bilemiyor. Can, Ece'nin tokenini ele geçirip gönderirse sunucu onu Ece sanır. Bu yüzden token da parola gibi gizli tutulur.

**Bölümün sonunda:** Parola bir kez, girişte gönderiliyor. Sonraki her istekte token gönderiliyor. login fonksiyonunun gerçeğini 2.2'de yazacağız, who_is fonksiyonunun gerçeğini 2.3'te okuyacağız.

### 2.2 Giriş işlemi

**Neredeyiz?** 2.1'de girişi iki sözlükle denedik. Şimdi aynı işi gerçek sunucuya, server.py dosyasına yazıyoruz. Ece kullanıcı adını ve parolasını gönderecek, sunucu ona bir token verecek.

**Dosyaya üç şey ekliyoruz:**
- **1. satırdan 9. satıra kadar:** Import satırları.
- **10. satırdan 19. satıra kadar:** İki model. LoginData, Ece'nin göndereceği gövde: kullanıcı adı ve parola. UserPublic modelini 2.3'te kullanacağız.
- **20. satırdan 33. satıra kadar:** Giriş işleminin kendisi.

**Ece giriş yapınca ne oluyor?**
1. **24 ve 25. satır:** Sunucu, kullanıcı tablosunda Ece'yi arıyor ve buluyor. Ece'nin numarası 1.
2. **27. satır:** Gönderilen parolayı, tablodaki özetle kontrol ediyor. Parola doğru.
3. **30. satır:** Rastgele bir token üretiyor ve yanına 1 yazıyor. 31 ve 32. satır bunu token tablosuna kaydediyor.
4. **33. satır:** Tokeni Ece'ye gönderiyor.

En önemlisi 30. satır. Tokenin Ece'nin olduğu burada yazılıyor. Bu token geri geldiğinde sunucu yanındaki 1'e bakacak.

**Giriş başarısız olursa?** Kullanıcı yoksa ya da parola yanlışsa 28. satır çalışıyor. İstek 401 alıyor ve token üretilmiyor. Yanıt iki durumda da aynı: Kullanıcı adı ya da parola yanlış. "Böyle bir kullanıcı yok" deseydik, dışarıdan biri kimlerin kayıtlı olduğunu öğrenebilirdi.

**Akla gelen iki soru:**
- **21. satırda neden POST var?** Parola gövdede gitmeli. GET kullansaydık parola adreste görünürdü. Adresler de sunucunun kayıtlarına ve tarayıcının geçmişine yazılıyor.
- **Token neden rastgele?** Tokeni gönderen kişi, o kullanıcı sayılıyor. Tokenler bir, iki, üç diye gitseydi Can, Ece'nin tokenini kolayca tahmin ederdi.

**Bölümün sonunda:** Birinci adım tamam. Sunucu parolayı kontrol edip token verebiliyor. Ama o tokenle gelen birini henüz tanımıyor. Bu da 2.3'ün işi.

### 2.3 "Ben kimim?" işlemi

**Neredeyiz?** 2.2'de birinci adımı yazdık: Ece giriş yapıyor ve bir token alıyor. Şimdi ikinci adım: Ece bu tokenle geri geldiğinde sunucu onu tanıyacak.

**Ne yapıyoruz?** Önce hazır auth.py dosyasını okuyoruz. Tokenden kullanıcıyı bulan kod orada. Sonra server.py dosyasına küçük bir işlem ekliyoruz. Adresi me, yani "ben". İstemci "Ben kimim?" diye soruyor, sunucu tokene bakıp cevap veriyor.

**Token isteğin neresinde?** Gövdede ya da adreste değil, Authorization adlı başlıkta. Başlıkta önce Bearer kelimesi, sonra bir boşluk, sonra token yazıyor.

**Sunucu Ece'yi nasıl tanıyor?** Bu işi get_current_user fonksiyonu yapıyor. 2.1'deki who_is fonksiyonunun gerçeği bu:
1. **11. satır:** Başlıktaki tokeni alıyor. Başlığı onun için 7. satırdaki HTTPBearer okuyor.
2. **13. satır:** Tokeni token tablosunda arıyor ve buluyor. Yanında 1 yazıyor.
3. **18. satır:** Kullanıcı tablosundan 1 numarayı alıyor ve döndürüyor: Ece.

İstekte Ece'nin adı da yok, parolası da. Sunucu onu yalnızca tokenden buldu.

**Tanıyamazsa?** İki durum var, ikisi de 401:
- **Başlık yoksa:** İsteği 7. satırdaki HTTPBearer reddediyor.
- **Token tabloda yoksa:** İsteği 16. satır reddediyor.

**Şimdi kendi işlemimiz: read_me.** 21. satırda user adlı bir parametresi var. Bunu istemci göndermiyor. Depends, FastAPI'ye şunu söylüyor: Önce get_current_user fonksiyonunu çalıştır, bulduğu kullanıcıyı buraya koy. Kullanıcı bulunamazsa read_me hiç çalışmıyor. Bu yüzden içinde yeniden kontrol yok; 22. satır yalnızca kullanıcıyı döndürüyor.

Föydeki 23, 24 ve 25. satır bu sırayı özetliyor: başlığı oku, kullanıcıyı bul, read_me'yi çağır. Bu üç satırı yalnızca okuyoruz, dosyaya eklemiyoruz.

**Yanıtta ne var?** Yalnızca numara ve ad. 20. satırdaki UserPublic modelinde parola özeti için bir alan yok, o yüzden özet yanıta girmiyor.

**Bölümün sonunda:** İki adım da tamam. Aynı kontrolü Deney 3'te yorum yazarken, Deney 4'te yorum silerken de kullanacağız. Yeniden yazmayacağız; 21. satırdaki parametreyi eklemek yetecek. Şimdi 2.4'te hepsini deneyeceğiz.

**Akla gelen iki soru:**
- **Bearer ne demek?** "Taşıyıcı" demek: Bu tokeni kim taşıyorsa, sunucu onu o kullanıcı sayar. Authorization başlığında önce bilginin türü yazılır. Bizim türümüz Bearer.
- **Token neden başlıkta?** Başlık, isteğe eklenen kısa bir bilgi: bir ad ve bir değer. Her istekte gövde olmaz, adres de kayıtlara yazılır. Başlık ise her isteğe eklenebilir. Authorization, HTTP'nin kimlik bilgisi için ayırdığı başlık.

### 2.4 curl ile dene

**Ne yapıyoruz?** İki adımı da yazdık, şimdi deniyoruz. 1. satırdaki komutla sunucuyu başlatıyoruz. İstekleri ikinci bir terminalden curl ile gönderiyoruz.

**Önce giriş, iki istek:**
- **2. satır, doğru parola:** Yanıt 200. Token 9. satırda. Senin tokenin farklı olacak, çünkü her giriş yeni bir token üretiyor.
- **10. satır, yanlış parola:** Yanıt 401. Token yok. 17. satırda açıklaması var: Kullanıcı adı ya da parola yanlış.

**Sonra "Ben kimim?", üç istek:**
- **18. satır, tokensiz:** Yanıt 401. 26. satır "Not authenticated" diyor. Başlık olmadığı için isteği HTTPBearer reddetti.
- **27. satır, Ece'nin tokeniyle:** Bearer kelimesinden sonraki 32 karakter, girişte 9. satırda gelen token. Sen oraya kendi tokenini yapıştırıyorsun. Yanıt 200. 34. satırda numara 1, ad Ece. Sunucu Ece'yi tokenden tanıdı.
- **35. satır, uydurma bir tokenle:** Yanıt 401. 43. satır "Invalid token" diyor. Başlık var, ama bu token tabloda yok. Bu kez isteği get_current_user reddetti.

İki 401'in farkı bu: Birinde token hiç gelmedi, ötekinde geldi ama sunucu onu tanımadı.

**Token tablosuna bakalım.** 45. satırdaki komutu çalıştırıyoruz. 48. satırda tek bir token var, yanında 1 yazıyor: Ece'nin tokeni. Yanlış parolalı deneme tabloya bir şey eklemedi.

**Bir sorun çıkarsa:** Tokensiz istekte 401 yerine 403 görüyorsan FastAPI'nin sürümü eski. 44. satırdaki komutla güncelle ve sunucuyu yeniden başlat.

**Swagger sayfasında** da deneyebilirsin. Sağ üstteki Authorize düğmesine tokenini yapıştırınca, sayfadan gönderdiğin isteklere başlık kendiliğinden ekleniyor. İşin bitince sunucuyu Ctrl C ile durdur.

**Deney 2'nin sonunda:**
- Ece parolasını yalnızca girişte gönderiyor ve bir token alıyor.
- Sonraki isteklerde tokeni Authorization başlığıyla gönderiyor.
- Sunucu tokenden Ece'yi buluyor. Token yoksa ya da tanınmıyorsa 401 dönüyor.

Artık birinci soruya cevap verebiliyoruz: Bu isteği gönderen kim? Deney 3'te bunu yorum yazarken kullanacağız.

---

## Deney 3 — Yorumu kim yazdı?

**Neredeydik?** Deney 2'de Ece giriş yaptı ve bir token aldı. Sunucu artık isteği kimin gönderdiğini tokenden buluyor.

**Sorun ne?** Yorum yazma işlemi bunu henüz kullanmıyor. Okurun adı hâlâ gövdeden geliyor, gövdeye de herkes istediği adı yazabiliyor. Yani Can, Ece'nin adıyla yorum göndermeyi deneyebilir.

**Nasıl çözüyoruz?** İki değişiklikle:
1. **Okurun adını gövdeden çıkarıyoruz.** İstemci artık yalnızca yorumu ve puanı gönderiyor.
2. **Okurun adını tokenden alıyoruz.** Can kendi tokeniyle yorum gönderince sunucu yorumu Can'ın adıyla kaydediyor.

**Bu deneyde ne yapacağız?**
- **3.1:** Birinci değişikliği yapacağız: Okurun adını istek modelinden çıkaracağız.
- **3.2:** İkinci değişikliği yapacağız: Yorum yazan fonksiyon, kullanıcıyı tokenden alacak.
- **3.3:** Beş istekle deneyeceğiz. Tokeni bu kez elle yapıştırmayacağız; bunu küçük bir fonksiyon yapacak.

**Deneyin sonunda:** Yorum yazmak için giriş yapmak gerekecek. Ece'nin adıyla yorum yazabilmek için Ece'nin tokeni gerekecek. Haftanın başındaki sorun burada kapanıyor.

### 3.1 Okur artık gövdede değil

**Neredeyiz?** İki değişikliğimiz vardı. Bu birincisi: Okurun adını gövdeden çıkarıyoruz.

**Ne yapıyoruz?** server.py dosyasında iki modeli değiştiriyoruz:
- **1. satır, ReviewCreate:** İstemcinin gönderdiği gövde. 4. satırda yorum, 5. satırda puan var. Okurun adı, yani reader, artık yok.
- **8. satır, ReviewPublic:** Sunucunun döndürdüğü yanıt. reader şimdi burada, 13. satırda.

Yani okurun adı yanıtta görünmeye devam ediyor. Ama onu artık istemci değil, sunucu yazacak.

**Can yine de gövdeye "Ece" yazarsa?** İstek 422 alır. Çünkü 2. satırdaki extra forbid ayarı, modelde olmayan bir alanı kabul etmiyor. reader da artık modelde yok.

**Eski istekle yeni isteği karşılaştıralım:**
- **Eskiden:** Gövdede okurun adı, yorum ve puan vardı. Sunucu, okur adına ne yazıldıysa onu kabul ediyordu.
- **Şimdi:** Gövdede yalnızca yorum ve puan var. Kimlik, Authorization başlığındaki tokenle gidiyor. Okurun adını sunucu kendi tablosundan buluyor.

**Bölümün sonunda:** İstemcinin okur adı yazabileceği bir yer kalmadı. Ama adı yazması gereken sunucu da bunu henüz yapmıyor. Bu da 3.2'nin işi.

**Akla gelen soru:**
- **ReviewPublic'te yorum ve puan neden yazmıyor?** 8. satırda parantez içinde ReviewCreate var. ReviewPublic, yorumu ve puanı ondan hazır alıyor. Biz yalnızca yeni alanları ekliyoruz: 11. satırda yorumun numarası, 12. satırda kitabın numarası, 13. satırda okurun adı.

### 3.2 create_review fonksiyonu

**Neredeyiz?** 3.1'de okurun adını gövdeden çıkardık. Şimdi ikinci değişiklik: Adı sunucu yazacak, hem de tokenden bulduğu kullanıcıya bakarak.

**Fonksiyonda üç yer değişiyor:**
- **3. satır, sondaki user parametresi:** 2.3'teki read_me fonksiyonunda gördüğümüz parametrenin aynısı. FastAPI önce tokenden kullanıcıyı buluyor. Token yoksa ya da geçersizse istek 401 alıyor ve bu fonksiyon hiç çalışmıyor.
- **8. satır:** "Bu okur bu kitaba daha önce yorum yazmış mı?" diye bakıyor. Eskiden okurun adına bakıyordu, artık numarasına bakıyor. Yazmışsa 10. satır 409 dönüyor.
- **14 ve 15. satır:** Yorumun sahibini ve okurun adını yazıyor. İkisi de 3. satırdaki user'dan geliyor.

**Can 73 numaralı kitaba yorum gönderince ne oluyor?** Can'ın numarası 2. Yorum kaydı dört satırda doluyor:
1. **12. satır:** Yorum ve puan. Can'ın gönderdiği gövdeden geliyor.
2. **13. satır:** Kitabın numarası, 73. İsteğin adresinden geliyor.
3. **14. satır:** Yorumun sahibi, 2. Tokenden geliyor.
4. **15. satır:** Okurun adı, Can. Bu da tokenden geliyor.

Can'ın gövdeye yazdıkları yalnızca 12. satıra gidiyor. Sahibi ve adı sunucu yazıyor. Bu yüzden Can bu yorumu Ece'nin adıyla kaydettiremez.

**Bir hata da kapanıyor.** 1.3'ten beri yorum eklemek 500 dönüyordu, çünkü yorumun sahibi zorunluydu ama kimse yazmıyordu. Artık 14. satır yazıyor.

**Bölümün sonunda:** İki değişiklik de tamam. Yorum yazmak giriş istiyor ve okurun adı tokenden geliyor. Şimdi 3.3'te deneyeceğiz.

**Akla gelen soru:**
- **Neden hem 14 hem 15. satır var?** 14. satırdaki numara, yorumun sahibini gösteriyor; kontroller ona bakıyor. 15. satırdaki ad, yanıtta göstermek için.

### 3.3 Dene

**Ne yapıyoruz?** İki değişikliği beş istekle deniyoruz. Dosyanın adı review_client.py. Sunucuyu başlatmıyoruz; TestClient istekleri doğrudan uygulamaya iletiyor.

**Token bu kez nasıl gidiyor?** 2.4'te tokeni elle kopyalayıp yapıştırmıştık. Burada bunu 10. satırdaki login_as fonksiyonu yapıyor:
- **11. satır:** Giriş yapıyor.
- **12. satır:** Yanıttan tokeni alıyor.
- **13. satır:** Authorization başlığını hazırlayıp döndürüyor.

18. satırda Ece'nin, 19. satırda Can'ın başlığı hazırlanıyor. 25. satırdaki headers, Can'ın başlığını isteğe ekliyor.

**Beş istek ve sonuçları:**
1. **22. satır, tokensiz yorum.** Sonuç 38. satırda: 401. Sunucu kimin gönderdiğini bilmiyor.
2. **25. satır, Can yorum gönderiyor.** Sonuç 39. satırda: 201. Okurun adı Can.
3. **28. satır, Ece aynı gövdeyi gönderiyor.** Sonuç 40. satırda: 201. Bu kez okurun adı Ece.
4. **31. satır, Ece aynı kitaba bir daha gönderiyor.** Sonuç 41. satırda: 409. Ece'nin bu kitaba zaten yorumu var.
5. **35. satır, Can gövdeye Ece'nin adını yazıyor.** Sonuç 42. satırda: 422. Çünkü reader artık istek modelinde yok.

En önemlisi ikinci ve üçüncü istek. Gövdeleri aynı, ama okurları farklı. Demek ki ad gövdeden değil, tokenden geldi.

Beşinci istek de haftanın başındaki sorunun kapandığını gösteriyor: Can, Ece'nin adıyla yorum yazamadı.

**Deney 3'ün sonunda:**
- Kimlik gövdeden alınmıyor, çünkü gövdeye herkes istediğini yazabilir. Sunucunun kontrol ettiği tokenden alınıyor.
- Bir işlemi korumak için fonksiyona, get_current_user ile dolan user parametresini eklemek yetiyor.

Artık her yorumun kimin olduğunu biliyoruz. Deney 4'te bunu kullanacağız: Bir yorumu yalnızca sahibi silebilecek.

**Akla gelen soru:**
- **Yanıtta okurun adı neden en sonda?** Haftanın başındaki yanıtta en baştaydı. 3.1'de reader'ı ReviewPublic modelinin sonuna yazdık; yanıttaki sıra da modeldeki sıra.

---

## Deney 4 — Kaydın sahibi

**Neredeydik?** Haftanın iki sorusu vardı. Birincisine cevap verdik: Bu isteği gönderen kim? Sunucu bunu tokenden buluyor. Her yorumun yanında sahibinin numarası da yazıyor.

**Sorun ne?** Yorum silme işlemi ekleyeceğiz. Yalnızca "Giriş yaptın mı?" diye sorarsak yetmez. Can da giriş yapmış bir kullanıcı. O zaman Can, Ece'nin yorumunu silebilir.

**Nasıl çözüyoruz?** İkinci soruyu soruyoruz: Bu kişi bu işlemi yapabilir mi? Bunun için iki numarayı karşılaştırıyoruz:
1. **Yorumun sahibi kim?** Yorumun yanında 1 yazıyor. Demek ki Ece'nin.
2. **İsteği gönderen kim?** Tokenden buluyoruz. Can ise 2, Ece ise 1.

Numaralar aynıysa yorum siliniyor. Farklıysa sunucu 403 dönüyor: Seni tanıyorum, ama bunu yapamazsın.

**Bu deneyde ne yapacağız?**
- **4.1:** Yorum silme işlemini ve bu karşılaştırmayı yazacağız.
- **4.2:** Beş istekle deneyeceğiz: tokensiz, Can olarak ve Ece olarak.

**Deneyin sonunda:** Bir yorumu yalnızca sahibi silebilecek. 401 ile 403'ün farkını da yan yana göreceğiz.

### 4.1 Yorum silme işlemi

**Neredeyiz?** Girişte iki numarayı karşılaştıracağımızı söyledik. Şimdi bunu yazıyoruz. Fonksiyonun adı delete_review, server.py dosyasına ekleniyor.

**Adres:** 2. satırda iki numara var: önce kitabın, sonra yorumun numarası. Ece'nin yorumu, 42 numaralı kitabın 1 numaralı yorumu.

**Fonksiyon sırayla üç soru soruyor:**
1. **Kim gönderdi?** 3. satırdaki user parametresi cevaplıyor. Token yoksa ya da geçersizse 401.
2. **Böyle bir yorum var mı?** 5. satır yorumu arıyor, 7. satır kontrol ediyor. Yoksa 404.
3. **Yorum bu kişinin mi?** 10. satır iki numarayı karşılaştırıyor. Farklıysa 403.

Üçünden de geçerse 13 ve 14. satır yorumu siliyor.

**10. satırı iki kişiyle deneyelim.** Yorumun yanındaki numara 1:
- **Can silmek istiyor.** Can'ın numarası 2. 1 ile 2 farklı. Can 403 alıyor, yorum yerinde kalıyor.
- **Ece silmek istiyor.** Ece'nin numarası 1. İkisi aynı. Yorum siliniyor ve yanıt 204.

**Bölümün sonunda:** Bir yorumu yalnızca sahibi silebiliyor. Bu, haftanın ilk yetkilendirme kuralı. Şimdi 4.2'de deneyeceğiz.

**Akla gelen iki soru:**
- **Neden önce yorumun varlığına bakıyoruz?** Olmayan bir yorumun sahibi sorulamaz.
- **7. satır neden kitabın numarasına da bakıyor?** 1 numaralı yorum, 42 numaralı kitabın. Biri onu 57 numaralı kitabın adresinde ararsa orada böyle bir yorum yok. Yanıt yine 404.

**Dikkat:** Önceki alıştırmalardan kalan bir delete_review fonksiyonun varsa yanına yenisini ekleme, onu bununla değiştir.

### 4.2 Dene

**Ne yapıyoruz?** Silme işlemini beş istekle deniyoruz. Dosyanın adı delete_client.py. İlk 19 satır 3.3'teki dosyayla aynı: login_as fonksiyonu, Ece'nin ve Can'ın başlıkları.

**Beş istek ve sunucunun cevabı:**
1. **21. satır, tokensiz silmek.** Sonuç 36. satırda: 401. Sunucu diyor ki: Seni tanımıyorum.
2. **24. satır, Can, Ece'nin yorumunu silmek istiyor.** Sonuç 37. satırda: 403. Sunucu diyor ki: Seni tanıyorum Can, ama bu yorum senin değil.
3. **27. satır, Ece, 9 numaralı yorumu silmek istiyor.** Sonuç 38. satırda: 404. Sunucu diyor ki: Böyle bir yorum yok.
4. **30. satır, Ece kendi yorumunu siliyor.** Sonuç 39. satırda: 204. Yorum silindi.
5. **33. satır, yorum listesine bakıyoruz.** Sonuç 40. satırda: 200 ve boş liste. Yorum gerçekten gitmiş.

**En önemlisi birinci ve ikinci istek: 401 ile 403'ün farkı.**
- **401:** Kim olduğunu bilmiyorum. Giriş yapıp yeniden deneyebilirsin.
- **403:** Kim olduğunu biliyorum, ama iznin yok. Yeniden denemek bir şey değiştirmez.

**Deney 4'ün sonunda:** Haftanın iki sorusuna da cevap verdik:
- **Bu isteği gönderen kim?** Tokenden buluyoruz. Bulamazsak 401.
- **Bu kişi bu işlemi yapabilir mi?** Kaydın sahibinin numarasıyla, gönderenin numarasını karşılaştırıyoruz. Farklıysa 403.

Kurallar tamam. Ama yorum yazmak artık giriş istediği için eski testlerimizden biri kalacak. Deney 5'te testleri güncelleyeceğiz.

**Akla gelen soru:**
- **Beşinci istekte neden token yok?** Yorumları okumak giriş istemiyor, herkes okuyabilir. Yalnızca yazmayı ve silmeyi koruduk.

---

## Deney 5 — Testleri güncelle

**Neredeydik?** Bu hafta üç yeni kural koyduk:
- Yorum yazmak için giriş yapmak gerekiyor.
- Okurun adı tokenden geliyor.
- Bir yorumu yalnızca sahibi silebiliyor.

**Sorun ne?** Elimizde on iki test var, ama hepsi bu kurallardan önce yazıldı. Yani iki eksiğimiz var:
1. **Eski kurala göre yazılmış bir test var.** O test tokensiz yorum gönderiyor. Artık geçmeyecek.
2. **Yeni kuralları kontrol eden bir test yok.** Biri bu kuralları yanlışlıkla bozarsa hiçbir test bunu fark etmez.

**Bu deneyde ne yapacağız?**
- **5.1:** Testleri hiç değiştirmeden çalıştıracağız ve hangisinin kaldığını göreceğiz.
- **5.2:** Kalan testi düzelteceğiz: Test artık giriş yapıp tokenle yorum gönderecek.
- **5.3:** Yeni kurallar için dört test yazacağız.

**Bir test kalınca ne düşünmeliyiz?** İki olasılık var: Ya kod yanlış ya da testin beklediği şey eskimiş. Bu kez ikincisi. Kuralı biz bilerek değiştirdik, o yüzden testi güncelleyeceğiz.

**Deneyin sonunda:** On altı testimiz olacak ve hepsi geçecek. Yeni kurallar da artık testlerle korunacak.

### 5.1 Hangi test kaldı?

**Ne yapıyoruz?** Önce review_client.py ve delete_client.py dosyalarını siliyoruz. O istekleri artık testler gönderecek. Sonra testlere hiç dokunmadan 1. satırdaki komutu çalıştırıyoruz.

**Çıktıda üç satıra bakalım:**
- **2. satır:** Her nokta geçen bir test, F ise kalan test. On iki testten biri kaldı.
- **5. satır:** Kalan testin adı test_second_review_conflict. Bu test, aynı okurun aynı kitaba ikinci kez yorum yazamadığını kontrol ediyor.
- **8. satır:** Kalma nedeni. Test 409 bekliyordu, 401 geldi.

**Neden 401 geldi?** Test yorumu tokensiz gönderiyor. Sunucu gönderenin kim olduğunu bilmiyor. İkinci yorum mu diye bakmaya sıra gelmiyor.

**Kod mu yanlış, test mi?** Kod doğru. Yorum yazmak artık giriş istiyor, bunu biz istedik. Testin beklediği şey eskimiş. 5.2'de testi güncelleyeceğiz.

**Bölümün sonunda:** Hangi testin neden kaldığını biliyoruz: Giriş yapmadan yorum göndermeye çalışıyor.

**Akla gelen iki soru:**
- **Gövdede hâlâ reader var, neden 422 gelmedi?** Çünkü sunucu sırayla kontrol ediyor: önce token, sonra gövde, en son fonksiyonun içindeki kontroller. İstek ilk kontrolde takıldı, gövdesine hiç bakılmadı.
- **Testler neden yavaşladı?** 12. satırda üç buçuk saniye yazıyor, eskiden iki saniyenin altındaydı. Her testten önce veritabanı sıfırlanıyor ve iki parola yeniden özetleniyor. Özetleme de bilerek yavaş.

### 5.2 login_as fonksiyonunu teste taşı

**Neredeyiz?** 5.1'de bir test kaldı, çünkü tokensiz yorum gönderiyordu. Şimdi o testin giriş yapmasını sağlıyoruz.

**Önce login_as fonksiyonunu test dosyasına ekliyoruz.** 2. satırda başlıyor. Adı "şu kişi olarak giriş yap" demek. Yorum göndermek için token gerekiyor, token için de önce giriş yapmak gerekiyor. login_as bunu bizim yerimize yapıyor: Ece'nin adını ve parolasını veriyoruz, o da isteğe ekleyeceğimiz Authorization başlığını geri veriyor. Can'ın adını ve parolasını verirsek başlık Can'ın olur. 3.3'teki fonksiyonun aynısı. Bir kez yazıyoruz, giriş gereken her test onu çağırıyor.

**Sonra kalan testi düzeltiyoruz.** Test 7. satırda başlıyor. İki şey değişiyor:
- **8. satır:** Gövdede artık okurun adı yok. Yalnızca yorum ve puan var.
- **10. satır:** İsteğe Ece'nin başlığını ekliyoruz. Başlığı login_as hazırlıyor.

**Değişmeyen şey:** 12. satır hâlâ 409 bekliyor. Çünkü kural aynı: Bir okur aynı kitaba ikinci kez yorum yazamaz. Ece'nin 42 numaralı kitapta zaten bir yorumu var, bu yüzden yenisi reddediliyor.

**Bölümün sonunda:** Test artık giriş yapıyor ve asıl kuralı yeniden kontrol edebiliyor. Ama bu haftanın yeni kurallarını kontrol eden bir test hâlâ yok. Bu da 5.3'ün işi.

**Akla gelen iki soru:**
- **pytest neden login_as fonksiyonunu test saymıyor?** Çünkü adı test ile başlamıyor. pytest yalnızca adı test ile başlayan fonksiyonları çalıştırır.
- **Önceki ödevlerden kalan yorum testlerim varsa?** Onlarda da aynı iki değişikliği yap: Gövdeden reader alanını çıkar, isteğe okurun başlığını ekle. Can'ın parolası can-parola.

### 5.3 Yeni kurallar için testler

**Neredeyiz?** 5.2'de eski testi düzelttik. Ama bu haftanın kurallarını kontrol eden bir test hâlâ yok. Örneğin biri 4.1'deki sahip kontrolünü yanlışlıkla silse bütün testler yine geçer. Can da Ece'nin yorumunu silebilir ve bunu kimse fark etmez.

**Ne yapıyoruz?** Dört test yazıyoruz. Bir test, sunucunun cevabı bizim beklediğimiz cevapsa geçer. Buradaki üç test "hayır" cevabı bekliyor. Sunucu doğru yerde "hayır" dediği için geçiyorlar.
- **2. satır, yanlış parolayla giriş:** Ece'nin parolasını yanlış gönderiyoruz. Sunucu parolayı kontrol ediyor, tutmuyor ve 401 dönüyor. 5. satır da 401 bekliyordu, test geçiyor.
- **9. satır, tokensiz yorum:** 12. satırda yorumu başlıksız gönderiyoruz. Token olmadığı için sunucu 401 dönüyor. 14. satır da 401 bekliyordu, test geçiyor.
- **18. satır, okurun adı tokenden geliyor:** 21. satırda yorumu Can'ın tokeniyle gönderiyoruz. Sunucu tokenden Can'ı buluyor ve okur olarak onu yazıyor. 24. satır da Can bekliyordu, test geçiyor.
- **28. satır, başkasının yorumunu silmek:** 29. satırda Can, Ece'nin yorumunu silmek istiyor. Yorumun sahibi 1, Can'ın numarası 2. Numaralar farklı olduğu için sunucu 403 dönüyor. 30. satır da 403 bekliyordu, test geçiyor.

**Son test neden bir kez daha bakıyor?** 33. satır, yorumun hâlâ yerinde olduğunu kontrol ediyor. Sunucu 403 deyip yine de yorumu silmiş olabilirdi. Yalnızca yanıta bakmak yetmez; yorumun silinmediğini de görmeliyiz.

**Çalıştırınca:** 34. satırdaki komutla bütün testleri çalıştırıyoruz. Yeni dört test 49. satırdan 52. satıra kadar. 54. satırda sonuç var: On altı test de geçti.

**Öteki on iki testin doğru cevapları, kısaca:**
- **37. satır:** 42 numaralı kitap okunuyor. 200, adı API Yolculuğu.
- **38. satır:** 43 numaralı kitap yok. 404.
- **39. satır:** Yeni kitap ekleniyor. 201, numarası 74.
- **40. satır:** "api" aranıyor. 42 ve 73 numaralı kitaplar geliyor.
- **41. satır:** Puan 7 gönderiliyor, sınırın dışında. 422.
- **42. satır:** Kitap numarası eksi 5. 422.
- **43. satır:** Yalnızca puan değişiyor. 200, puan 3, kitabın adı aynı.
- **44. satır:** Kitabın adı null gönderiliyor. 422, ad değişmiyor.
- **45. satır:** Ece aynı kitaba ikinci kez yorum yazıyor. 409.
- **46. satır:** 42 numaralı kitap siliniyor. 204, yorumları da siliniyor.
- **47. satır:** Ödünç verilmiş kitaplar isteniyor. Yalnızca 57 numaralı kitap geliyor.
- **48. satır:** 73 numaralı kitabın tamamı değişiyor. 200, gönderilmeyen puan boş kalıyor.

**Deney 5'in sonunda:**
- Kuralı bilerek değiştirince eski kuralı kontrol eden test kalır. Bu bir hata değil; testi güncellemek gerekir.
- Her yeni kural için yeni bir test yazılır.
- Bir şeyin yasak olduğunu test ederken iki şeye bakılır: Sunucu "hayır" dedi mi ve işlem gerçekten yapılmadı mı?

**Akla gelen soru:**
- **Son testte yorum eklemedik. Can hangi yorumu silmeye çalışıyor?** Ece'nin hazır yorumunu. Her testten önce veritabanı başa dönüyor ve içine Ece'nin bir yorumu yazılıyor. Bunu 1.4'te eklemiştik. Yani test başladığında 42 numaralı kitapta tek bir yorum var. Can onu silemediği için sonda da bir yorum kalıyor. 33. satır da bunu kontrol ediyor.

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
