# Hafta 09 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) büyük resimle anlatır. Her bölümde üç şeyi söyler: Neredeydik, şimdi ne yapıyoruz ve neden yapıyoruz. Kodun satır satır açıklaması föyde ve ek notlarda. Kısa cümlelerle yazıldı; sesli okumaya uygundur.

---

## Bölüm 0: Bu isteği kim gönderdi?

**Neredeydik?** Hafta 8'de kataloğa bir bütün olarak baktık ve şunu sorduk: Katalog, üstüne yeni şeyler eklemeye hazır mı? Eksikleri bulup düzelttik. O hafta şunu da söylemiştik: İlk sırada kullanıcılar ve giriş var. Bu hafta o konuya geçiyoruz.

**Bir sorun var.** Föy bir istekle başlıyor. İstek, 73 numaralı kitaba bir yorum gönderiyor. Gövdede üç alan var: okurun adı Ece, yorum "Hiç beğenmedim", puan 1. Sunucu yorumu kabul ediyor ve 201 dönüyor. Bu kodu şimdilik yalnızca okuyoruz. Benzer bir isteği Deney 3'te kendimiz göndereceğiz.

Peki bu isteği gerçekten Ece mi gönderdi? Belki gönderen Can'dı. Sunucu bunu bilemez. Okurun adı gövdede, gövdeye de herkes istediği adı yazabilir. İstekte, gönderenin kim olduğunu kanıtlayan hiçbir şey yok.

**Bu hafta ne yapıyoruz?** İki soruyu birbirinden ayıracağız. Föydeki tablo ikisini yan yana gösteriyor:
- **Birinci soru: Bu isteği gönderen kim?** Bu sorunun adı kimlik doğrulama; İngilizcesi authentication. Sunucu bu soruya cevap veremezse 401 döner. Anlamı: Sunucu seni tanımıyor.
- **İkinci soru: Bu kişi bu işlemi yapabilir mi?** Bu sorunun adı yetkilendirme; İngilizcesi authorization. Cevap "hayır" ise sunucu 403 döner. Anlamı: Sunucu seni tanıyor, ama bu işlemi yapamazsın.

Sıra önemli. Önce kim olduğunu bilmek gerekir. Kim olduğunu bilmediğin biri için "bu işlemi yapabilir mi?" diye soramazsın.

**Kimlik nasıl kanıtlanır?** Bilinen yol parola. Ama parolayı her isteğe eklemek istemeyiz. Bunun yerine istemci bir kez giriş yapar, yani kullanıcı adını ve parolasını gönderir. Sunucu parolayı doğrularsa istemciye uzun, rastgele bir metin verir. Bu metnin adı token. İstemci sonraki her isteğe bu tokeni ekler. Token, "Giriş yapmış olan bu kullanıcıyım" demenin kanıtı; bir tür geçici anahtar.

**Neden böyle?** Hafta 8'deki hastaneyi hatırla. Bir ziyaretçi danışmaya gelir ve kimliğini gösterir. Danışma kimliği kontrol eder ve ona bir ziyaretçi kartı verir. Ziyaretçi bundan sonra her kapıda kimliğini değil, kartını gösterir. Kart, kimliğin bir kez kontrol edildiğini kanıtlar. Ama kart her odaya girmeye izin vermez. Başka bir hastanın odasına girmek isteyen ziyaretçiye "Seni tanıyoruz, ama buraya giremezsin" denir.
- Parola kimliğe benziyor, token ziyaretçi kartına.
- Kartı olmadan gelen 401 alır.
- Kartı olup yanlış odaya girmek isteyen 403 alır.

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

- **Özet (hash):** Bir metinden hesaplanan bir değer. Aynı metin her seferinde aynı özeti verir, ama özetten metne geri dönülemez. Parolanın kendisini değil, özetini saklayacağız. Parmak izini düşün: Parmak izi bir kişiyi tanımaya yeter, ama ona bakarak kişinin yüzünü çizemezsin. Özeti Deney 1'de göreceğiz.
- **Tuz (salt):** Parola özetlenmeden önce ona eklenen rastgele bir metin. Tuz sayesinde iki kullanıcının parolası aynı olsa bile özetleri farklı olur. Bunu da Deney 1'de göreceğiz.
- **Authorization başlığı:** İstemci tokeni isteğe bu başlıkla ekler. Başlıkları Hafta 2'de görmüştük. Bu başlığın değeri "Bearer" kelimesiyle başlar, ardından bir boşluk ve token gelir. Bearer "taşıyıcı" demek: Bu tokeni taşıyan, o kullanıcı sayılır. Deney 2'de curl komutlarına bu başlığı kendimiz ekleyeceğiz.
- **Bağımlılık (dependency):** FastAPI'de bir parametrenin değerini başka bir fonksiyonun üretmesi. Kodda Depends olarak yazılır. FastAPI, işlemin fonksiyonunu çağırmadan önce o fonksiyonu çalıştırır. Token kontrolünü bir kez yazacağız ve korumak istediğimiz her işlemde bağımlılık olarak kullanacağız. Bu kelimeyi Hafta 1'de de duymuştuk, ama orada anlamı başkaydı: Bir paketin çalışması için gereken öteki paketler. Bu hafta kelimeyi hep FastAPI'deki anlamıyla kullanacağız.
- **Kaydın sahibi:** Bir kaydı oluşturan kullanıcı. Bir yorumun sahibi, onu yazan kullanıcıdır. Deney 4'teki kural buna dayanıyor: Bir yorumu yalnızca sahibi silebilir.

**Hatırlatma:** Hafta 8'deki bir sıra bu hafta da çok geçecek: isteğin yolu. Bir istek sunucuda sırayla dört adımdan geçer:
1. Yolu ve metodu eşleştirmek.
2. Parametreleri ve gövdeyi kontrol etmek.
3. Fonksiyonu çalıştırmak.
4. Yanıtı hazırlamak.

Bir adım isteği reddederse sonraki adımlara geçilmez. Bu hafta bu yola yeni bir kontrol giriyor: token. Token, 2. adımın başında, gövdeden ve parametrelerden önce kontrol ediliyor. Bunu Deney 2'de ve Deney 5'te göreceğiz.

### 0.1 Başlangıç dosyaları

**Ne yapıyoruz?** Hafta 8'in sonundaki dört dosyayla başlıyoruz: server.py, database.py, reset_db.py ve test_server.py. test_server.py dosyasında on iki test var.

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
- Sunucuyu yalnızca Deney 2'de, curl ile denerken başlatacağız. Öteki deneylerde istekleri, Hafta 7'deki gibi, TestClient doğrudan uygulamaya iletiyor.

**Bölüm 0'ın sonunda:** Elimizde Hafta 8'in projesi ve iki hazır dosya var. Şimdi birinci soruya geçiyoruz: Bu isteği gönderen kim? İlk adım, kullanıcıları bir yerde tutmak.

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

**Ne yapıyoruz?** Bu alt bölümde kod yok. Önce bir soruya cevap veriyoruz: Parolayı tabloya neden olduğu gibi yazmıyoruz?

**Sorun ne?** Föy şöyle başlıyor: Veritabanı bir gün başkasının eline geçebilir. Föy bunun için iki örnek veriyor:
- Bir yedek dosyası yanlış yere konur.
- Bir sunucuya izinsiz girilir.

Parolalar tabloda olduğu gibi duruyorsa, tabloyu ele geçiren kişi bütün parolaları okur. Zarar yalnızca bizim kataloğumuzla da sınırlı kalmaz, çünkü insanlar aynı parolayı birçok yerde kullanıyor. Ece'nin katalogdaki parolası, e-postasının parolasıyla aynı olabilir.

**Çözüm: özet.** Parolanın kendisini değil, özetini saklıyoruz. Bu kelimeyi bölümün başında tanımıştık. Föy özetin iki özelliğini yazıyor ve ikisi de burada işimize yarıyor:
- **Aynı metin her seferinde aynı özeti verir.** Giriş bu özelliğe dayanıyor. Kullanıcı giriş yaparken parolasını gönderir. Sunucu gönderilen parolanın özetini hesaplar ve tablodaki özetle karşılaştırır. İkisi aynıysa parola doğrudur. Yani sunucunun parolayı doğrulamak için parolanın kendisini saklaması gerekmiyor.
- **Özetten metne geri dönülemez.** Güvenlik bu özelliğe dayanıyor. Tabloyu ele geçiren kişi yalnızca özetleri görür, parolaları göremez.

1.2'de bu yönteme bir parça daha eklenecek: tuz. O zaman birinci özellik şöyle olacak: Aynı parola, aynı tuzla, her seferinde aynı özeti verir.

**Akılda kalsın:** Sunucu parolanı bilmez, yalnızca doğru olup olmadığını kontrol edebilir.

### 1.2 passwords.py

**Ne yapıyoruz?** Hazır passwords.py dosyasını okuyoruz. İçinde iki fonksiyon var. hash_password yeni bir kullanıcının parolasını özetler. verify_password ise girişte gönderilen parolanın doğru olup olmadığını söyler.

**Tabloya ne yazılıyor?** hash_password tek bir metin döndürüyor: tuz, bir dolar işareti ve özet. Tuz, her kullanıcı için rastgele seçilen 32 karakterlik bir metin. Özet ise parola ile tuzun birlikte özetlenmesinden çıkan 64 karakter. Yani tabloda tuz da özet de saklanıyor, parola saklanmıyor. Tuz gizli değil, çünkü girişte ona ihtiyacımız var.

**Tuz neden var?** Ece ile Can aynı parolayı seçsin. Tuz olmasaydı özetleri aynı olurdu. Tabloyu ele geçiren biri bunu görürdü. Sık kullanılan parolaların önceden hesaplanmış özetlerini tablodakilerle de karşılaştırabilirdi. Tuz olunca iki özet farklı çıkıyor ve hazır liste işe yaramıyor.

**Girişte ne oluyor?** verify_password üç şey yapıyor:
1. Kayıttan tuzu alıyor: dolar işaretinden önceki kısım.
2. Gönderilen parolayı aynı tuzla özetliyor.
3. Sonucu kayıtla karşılaştırıyor. İkisi aynıysa parola doğru.

Kısacası: Aynı parola, aynı tuzla, her seferinde aynı özeti verir.

**Neden yüz bin?** Özetleme yüz bin kez tekrarlanıyor, yani bilerek yavaş. Bu yavaşlık, tablonun çalındığı gün için. O gün saldırgan bizim giriş ekranımızı kullanmıyor. Tabloyu kendi bilgisayarında açıyor ve verify_password'un yaptığını kendisi yapıyor: Bir parola seçiyor, tablodaki tuzla özetliyor ve tablodaki özetle karşılaştırıyor. Tutmazsa sıradakini deniyor. Onu durduran bir sınır yok; tek engel her denemenin süresi. Giriş yapan kullanıcı ise yalnızca bir kez bekliyor ve bunu fark etmiyor. Giriş ekranından art arda parola denemek ayrı bir konu. Onu yanlış denemeleri sınırlayarak durduruyoruz; Hafta 10'da buna döneceğiz.

**Dene.** passwords.py ile aynı klasörde password_check.py dosyasını oluşturup python password_check.py komutuyla çalıştırıyoruz. Föydeki tablo çıktıyı satır satır okuyor:
- **İlk iki satır:** Aynı parola iki kez özetlendi, ama sonuçlar farklı, çünkü tuzlar farklı. Senin değerlerin başka olacak.
- **True:** Doğru parola kabul edildi.
- **False:** Yanlış parola reddedildi.
- **Son satır:** Tek bir özetlemenin süresi, yaklaşık 0,047 saniye. Süreyi time.perf_counter ile ölçüyoruz.

Bu süreyle bir kullanıcı için bir milyon tahmin yaklaşık 13 saat sürer. Tekrar sayısı bir olsaydı aynı iş üç saniyede biterdi. Deneme bitince password_check.py dosyasını silebilirsin.

Kodun satır satır açıklaması föydeki tabloda.

### 1.3 Kullanıcı tablosu

**Ne yapıyoruz?** Giriş yapabilmek için sunucunun kullanıcıları ve parolalarının özetlerini bir yerde tutması gerekiyor. Her yorumun kime ait olduğu da belli olmalı. Bu yüzden database.py dosyasında üç değişiklik yapıyoruz. Föydeki tablo, her birinin nedenini yazıyor:
- **hash_password'u içe aktarıyoruz:** 1.4'te başlangıç kullanıcılarının parolalarını bu fonksiyonla özetleyeceğiz.
- **Kullanıcı ve token tablolarını ekliyoruz:** Girişte gönderilen parolayı, kullanıcının kayıtlı özetiyle karşılaştıracağız. Girişte vereceğimiz tokenler de bir yerde durmalı.
- **Yorum tablosuna user_id ekliyoruz:** Yorumun sahibi belli olmalı. Deney 4'teki "bir yorumu yalnızca sahibi silebilir" kuralı bu sütuna dayanacak.

password_hash ile token farklı şeyler. password_hash parolanın özeti. Yalnızca girişte parolayı doğrulamak için kullanılıyor ve istemciye hiç gönderilmiyor. Token ise girişte rastgele üretiliyor; parolayla bir ilgisi yok. İstemciye veriliyor ve sonraki isteklerde kimliği kanıtlıyor.

**İki yeni tablo:**
- **Kullanıcı tablosu:** Her kullanıcının numarası, kullanıcı adı ve 1.2'deki tuzlu özeti burada duruyor. Kullanıcı adları tekil, yani iki tane Ece olamaz. Tablonun adı users, çünkü user kelimesi PostgreSQL'de başka bir anlama geliyor. Yabancı anahtarlarda da bu adı yazıyoruz: users.id.
- **Token tablosu:** Verilen tokenler burada duruyor. Her token bir kullanıcıya bağlı. İlk tokeni Deney 2'de, giriş yaparken üreteceğiz.

**Neden ad değil de numara?** Yorum tablosundaki reader alanı yerinde duruyor, çünkü okurun adını yanıtlarda göstermeye devam edeceğiz. Ama yorumun sahibini numarayla tutuyoruz. Hafta 6'da yorumları kitaplara da book_id ile bağlamıştık. Ad değişebilir, numara değişmez.

**Dikkat:** Bu değişiklikten sonra yorum ekleme Deney 3'e kadar çalışmıyor ve 500 dönüyor. Çünkü Review artık user_id istiyor, create_review ise bu alanı doldurmuyor. Deney 3'te bunu düzelteceğiz.

### 1.4 Başlangıç kullanıcıları

**Ne yapıyoruz?** Veritabanına iki kullanıcı ekliyoruz: Ece ve Can. Bunu reset_database fonksiyonunda yapıyoruz, böylece her sıfırlamada ikisi de yeniden yazılıyor. Ece'nin yorumunu da ona bağlıyoruz.

**Neden iki kullanıcı?** Deney 3'te iki kişi aynı yorumu gönderecek ve okur adlarının farklı çıktığını göreceğiz. Deney 4'te de biri ötekinin yorumunu silmeye çalışacak. Bunun için en az iki kullanıcı gerekiyor.

**Kodda neye dikkat ediyoruz?**
- Parolaları hash_password ile özetleyip yazıyoruz. Tabloya parolanın kendisi değil, 1.2'deki tuzlu özet gidiyor.
- Kullanıcılara numara vermiyoruz. Veritabanı onları sırayla numaralandırıyor: Ece 1, Can 2.
- Kullanıcıları yorumdan önce ayrı bir commit ile yazıyoruz. Ece'nin yorumu user_id 1 ile ona bağlanıyor; bunun için Ece'nin önce tabloda olması gerekiyor.
- Parolalar kodda açıkça duruyor, çünkü bunlar yalnızca deneme kullanıcıları. Gerçek bir uygulamada kullanıcılar parolalarını bir kayıt işlemiyle kendileri seçer.

**Çalıştır.** reset_db.py dosyasının son satırını güncelleyip dosyayı çalıştırıyoruz. Çıktı artık "3 books, 1 review, 2 users" diyor.

### 1.5 Tabloya bak

**Ne yapıyoruz?** 1.4'te iki kullanıcıyı yazdık. Şimdi veritabanına doğrudan bakıyoruz. Komut, Hafta 6'da kitap tablosuna baktığımız komutun aynısı; yalnızca tablo adı users.

**Çıktıda ne görüyoruz?**
- İki satır var: Ece 1 numarayı, Can 2 numarayı almış.
- password_hash sütununda parola yok. Dolar işaretinden önceki 32 karakter tuz, sonraki 64 karakter özet.
- Senin tablonda bu değerler farklı olacak, çünkü tuz her sıfırlamada yeniden seçiliyor. reset_db.py'yi bir kez daha çalıştırıp yeniden bakarsan, parolalar aynı kaldığı hâlde özetlerin değiştiğini görürsün.

**Deney 1'in sonunda:** Föyün "Ana fikir" kutusu deneyi üç cümlede topluyor:
- Parolanın kendisi değil, tuzla hesaplanmış özeti saklanıyor.
- Girişte gönderilen parola aynı tuzla yeniden özetleniyor ve kayıtlı özetle karşılaştırılıyor.
- Kayıtların sahibini adıyla değil, değişmeyen numarasıyla, yani user_id ile tutuyoruz.

---

## Deney 2 — Giriş ve token

**Neredeydik?** Deney 1'de kullanıcıları veritabanına ekledik. Ece 1 numarayı aldı, Can 2 numarayı. Parolalarının kendisini değil, tuzlu özetini sakladık. Token tablosunu da kurduk, ama içi henüz boş.

Yani sunucu artık hangi kullanıcıların olduğunu biliyor. Ama bir istek geldiğinde, onu kimin gönderdiğini hâlâ bilmiyor.

**Bu deneyde ne yapıyoruz?** Bu eksiği gideriyoruz. İş iki adımda oluyor.

Birinci adım giriş. İstemci kullanıcı adını ve parolasını gönderiyor. Parola doğruysa sunucu ona bir token veriyor.

İkinci adım tokeni kullanmak. İstemci sonraki isteklerde parolayı değil, tokeni gönderiyor. Sunucu bu tokeni kendi tablosunda arıyor ve kime ait olduğunu buluyor.

Hastane örneğini hatırla. Giriş yapmak, danışmada kimlik göstermek gibi. Token da danışmanın verdiği ziyaretçi kartı. Kartı alan kişi artık her kapıda kimliğini çıkarmıyor, kartını gösteriyor.

**Parolayı neden her istekte göndermiyoruz?** İki nedeni var. Birincisi, parola ne kadar az gönderilirse başkasının eline geçme ihtimali o kadar azalıyor. İkincisi, token kolayca iptal edilebiliyor. Sunucu tokeni tablodan sildiği anda o token çalışmaz oluyor, parola ise aynı kalıyor. Ödevde yazacağın çıkış işlemi tam olarak bunu yapacak.

**Deneyin üç bölümü var:**
- **2.1'de** giriş işlemini yazıyoruz. Parola doğruysa sunucu yeni bir token üretiyor, tabloya yazıyor ve istemciye veriyor. Parola yanlışsa 401 dönüyor.
- **2.2'de** "Ben kimim?" işlemini yazıyoruz. Sunucu, isteği gönderen kullanıcıyı tokenden buluyor.
- **2.3'te** sunucuyu başlatıp ikisini de deniyoruz. Önce doğru ve yanlış parolayla giriş yapıyoruz. Sonra "Ben kimim?" isteğini üç kez gönderiyoruz: tokensiz, doğru tokenle ve uydurma bir tokenle.

**Neden önemli?** Haftanın birinci sorusu şuydu: Bu isteği gönderen kim? Sunucu bu soruya ilk kez bu deneyde cevap verecek. Cevap veremediğinde de 401 dönecek. Deney 3'te yorumu yazan okurun adını da buradan alacağız.

### 2.1 Giriş işlemi

**Ne yapıyoruz?** Sunucuya giriş işlemini ekliyoruz. İstemci kullanıcı adını ve parolasını gönderiyor, karşılığında token alıyor. Değişikliklerin hepsi server.py dosyasında.

**Ece giriş yapınca ne oluyor?** login fonksiyonunu beş adımda okuyalım:
1. Ece'nin kullanıcı adı ve parolası isteğin gövdesinde geliyor.
2. Sunucu, kullanıcı tablosunda adı Ece olan kaydı arıyor. Böyle bir kayıt yoksa parolaya hiç bakmıyor ve 401 dönüyor.
3. Kayıt varsa parolayı kontrol ediyor. Bunu Deney 1'deki verify_password yapıyor. Parola yanlışsa yanıt yine 401.
4. Parola doğruysa rastgele bir token üretiyor ve token tablosuna yazıyor. Yanına Ece'nin numarasını, yani 1'i de yazıyor.
5. Tokeni Ece'ye gönderiyor.

Dördüncü adım önemli. Sunucu bu tokeni bir daha gördüğünde yanındaki numaraya bakacak ve isteği Ece'nin gönderdiğini anlayacak. Bu kısmı 2.2'de ekleyeceğiz.

**Neden POST?** Parola gövdede gitmeli. GET isteği kullansaydık parola adreste görünürdü. Adresler de sunucunun kayıtlarına ve tarayıcının geçmişine yazılıyor.

**Neyin yanlış olduğunu neden söylemiyoruz?** Kullanıcı adı yanlışsa da parola yanlışsa da aynı yanıtı veriyoruz: Kullanıcı adı ya da parola yanlış. "Böyle bir kullanıcı yok" deseydik, dışarıdan biri tek tek ad deneyip kimlerin kayıtlı olduğunu öğrenebilirdi.

**Token neden rastgele?** Tokeni taşıyan, o kullanıcı sayılıyor. Tokenler bir, iki, üç diye gitseydi herkes başkasının tokenini tahmin ederdi. Bu yüzden 32 karakterlik rastgele bir metin üretiyoruz. Deney 1'de tuzu da aynı fonksiyonla üretmiştik.

**İki de model ekliyoruz:**
- **LoginData**, giriş isteğinin gövdesi: kullanıcı adı ve parola.
- **UserPublic**, kullanıcıyı yanıtta gösteren model. Onu 2.2'de kullanacağız. İçinde parolanın özeti yok. Hafta 4'te internal_note alanını yanıtlardan gizlemiştik, burada da aynısını yapıyoruz.

**Yanıtta ne var?** İki alan: tokenin kendisi ve türü. Türü bearer, yani "taşıyıcı". Alan adlarını biz uydurmadık; token veren servisler bu adları ortak kullanıyor.

**Bölümün sonunda:** Giriş işlemi hazır, ama henüz denemedik. Denemeyi 2.3'te yapacağız.

### 2.2 "Ben kimim?" işlemi

**Ne yapıyoruz?** 2.1'de sunucu Ece'ye bir token verdi. Şimdi işin öbür yarısını yapıyoruz: Ece bu tokenle geldiğinde sunucu onu tanıyacak.

Bunu görmek için küçük bir işlem ekliyoruz. Adresi /me, Türkçesi "ben". İstemci "Ben kimim?" diye soruyor, sunucu da kullanıcının numarasını ve adını söylüyor.

**Sunucu Ece'yi nasıl tanıyor?** Bu işi hazır auth.py dosyasındaki get_current_user fonksiyonu yapıyor. Üç adımı var:
1. İsteğin Authorization başlığından tokeni alıyor. Başlığı, FastAPI'nin HTTPBearer adlı parçası okuyor. Başlık yoksa istek 401 alıyor.
2. Tokeni token tablosunda arıyor. Tabloda yoksa istek yine 401 alıyor.
3. Token tablodaysa yanındaki numaraya bakıyor. Numara 1 ise bu kullanıcı Ece. Ece'nin kaydını bulup döndürüyor.

İstekte Ece'nin adı da yok, parolası da. Sunucu onu yalnızca tokeninden tanıyor.

**/me işlemi bu fonksiyonu nasıl kullanıyor?** Burada yeni bir kelime var: Depends. İşlemin fonksiyonu read_me, bir kullanıcı istiyor ve FastAPI'ye şunu söylüyor: "Bu kullanıcıyı bana get_current_user bulsun." FastAPI de önce get_current_user'ı çalıştırıyor. Hafta 8'deki sırayla bu, 2. adım: Fonksiyon daha başlamadı.
- **Token geçerliyse** read_me kullanıcıyı hazır buluyor. Tek yaptığı onu döndürmek.
- **Token yoksa ya da geçersizse** istek 401 alıyor. read_me hiç çalışmıyor.

Hastanedeki kapı görevlisini düşün. Kartı olmayanı içeri almıyor. Kartı olanın kim olduğunu da içeriye haber veriyor, içeride kimse yeniden kimlik sormuyor. get_current_user bu görevli.

**Neden ayrı bir fonksiyon?** Kontrolü bir kez yazıyoruz, her yerde kullanıyoruz. Deney 3'te yorum yazmayı, Deney 4'te yorum silmeyi aynı fonksiyonla koruyacağız. Bir işlemi korumak için ona tek bir parametre eklemek yetiyor.

**Yanıtta ne var?** Yalnızca numara ve ad. Yanıtın modeli, 2.1'de eklediğimiz UserPublic. Bu yüzden parolanın özeti yanıtta görünmüyor.

**Bölümün sonunda:** Sunucu artık hem token veriyor hem de tokenden kullanıcıyı buluyor. İkisini 2.3'te deneyeceğiz.

### 2.3 curl ile dene

**Ne yapıyoruz?** Bu kez gerçek sunucuyu başlatıyoruz, çünkü tokeni kendi gözümüzle görmek istiyoruz. İstekleri ikinci bir terminalden curl ile gönderiyoruz. curl'e i seçeneğini veriyoruz; böylece yanıtın başlıklarını da görüyoruz.

**Giriş:**
- Ece doğru parolayla giriş yapıyor ve 200 alıyor. Yanıtta 32 karakterlik bir token var. Senin tokenin farklı olacak, çünkü her giriş yeni bir token üretiyor. Sonraki komutlarda TOKEN yazan yere kendi tokenini koyuyorsun.
- Yanlış parolayla giriş 401 alıyor: "Wrong username or password".

**"Ben kimim?" için üç istek.** Föydeki tablo, üç isteği ve her birini kimin reddettiğini yan yana gösteriyor:
- **Tokensiz:** 401, "Not authenticated". Reddeden HTTPBearer, çünkü Authorization başlığı yok. Başlık olsaydı ama Bearer ile başlamasaydı da aynı yanıt gelirdi.
- **Ece'nin tokeniyle:** 200. Yanıtta Ece'nin numarası ve adı var. Sunucu kullanıcıyı gövdeden ya da adresten değil, yalnızca tokenden buldu.
- **Uydurma bir tokenle, 1234:** 401, "Invalid token". Reddeden get_current_user. Başlığın biçimi doğru, ama böyle bir token hiç verilmemiş.

**Dikkat:** Tokensiz istekte 401 yerine 403 görüyorsan FastAPI'nin eski bir sürümü kurulu. Föydeki komutla FastAPI'yi güncelleyip sunucuyu yeniden başlatıyorsun.

**Token tablosu:** Tabloya bakınca tek satır görüyoruz: Ece'nin başarılı girişindeki token ve yanında user_id 1. Yanlış parolalı deneme token üretmedi. Ece bir kez daha giriş yapsaydı tabloya ikinci bir satır eklenirdi ve iki token da geçerli olurdu.

**Swagger sayfası:** docs sayfasında sağ üstte Authorize düğmesi belirdi. Tokenini oraya yapıştırırsan, sayfadan gönderdiğin isteklere Authorization başlığı ekleniyor. Denemeler bitince sunucuyu Ctrl C ile durduruyoruz.

**Deney 2'nin sonunda:** Föyün "Ana fikir" kutusu deneyi şöyle topluyor:
- İstemci kullanıcı adını ve parolayı yalnızca girişte gönderiyor ve karşılığında token alıyor.
- Sonraki isteklerde tokeni Authorization başlığıyla gönderiyor.
- Sunucu, get_current_user ile tokenden kullanıcıyı buluyor. Token yoksa ya da tanınmıyorsa işlemin fonksiyonu hiç çalışmadan 401 dönüyor.

---

## Deney 3 — Yorumu kim yazdı?

**Neredeydik?** Deney 2'de giriş yaptık ve sunucu bizi tokenden tanıdı. Ama yorum yazma işlemi hâlâ eski hâlinde; üstelik 1.3'ten beri 500 dönüyor.

**Bu deneyde ne yapıyoruz?** Föy amacı şöyle yazıyor: Yorum yazma işlemini giriş yapmış kullanıcılara açmak ve okurun adını tokenden almak. Föy deneyi üç alt bölüme ayırıyor:
- **3.1:** reader alanını istek modelinden çıkarıyoruz.
- **3.2:** create_review fonksiyonunu, kullanıcıyı tokenden alacak şekilde değiştiriyoruz.
- **3.3:** Beş istekle deniyoruz.

**Neden?** Bölüm 0'daki sorun burada çözülüyor. Ece adına yorum yazmak için artık Ece'nin tokeni gerekiyor. O tokeni de yalnızca Ece'nin parolasını bilen alabiliyor.

### 3.1 Okur artık gövdede değil

**Ne yapıyoruz?** reader alanını ReviewCreate modelinden çıkarıyoruz ve ReviewPublic modeline taşıyoruz.

**Neden?** Okurun adı gövdede kaldıkça istemci istediği adı yazabilir. İstek modelinde extra forbid ayarı var; yani reader gönderen istek artık 422 alıyor. Yanıtta ise okurun adı görünmeye devam ediyor. Adı artık sunucu yazacak, tokenden bulduğu kullanıcıdan.

### 3.2 create_review fonksiyonu

**Ne yapıyoruz?** create_review fonksiyonunu değiştiriyoruz. Föydeki tablo üç değişikliği ve nedenlerini yazıyor:
- **Depends ile get_current_user parametresi:** Yorum yazmak artık giriş istiyor. /me işlemindeki parametrenin aynısı.
- **İkinci yorum kontrolü:** "Bu okur bu kitaba yorum yazmış mı?" sorusu artık ada değil, user_id'ye bakıyor.
- **user_id ve reader:** Yorumun sahibi ve okurun adı, tokenden bulunan kullanıcıdan geliyor.

1.3'teki 500 hatası da burada kapanıyor, çünkü user_id artık dolduruluyor.

### 3.3 Dene

**Ne yapıyoruz?** review_client.py dosyasıyla beş istek gönderiyoruz. Dosyada login_as adlı küçük bir fonksiyon var. Verilen kullanıcı adıyla giriş yapıyor ve isteğe eklenecek Authorization başlığını döndürüyor. İsteklere bu başlığı headers ile ekliyoruz. Hafta 2'den beri yanıtın başlıklarını okuyorduk; bu kez isteğe biz başlık ekliyoruz.

**Çıktıda ne görüyoruz?** Çıktıda beş satır var. Föydeki tablo 2. ve 3. satırları birlikte açıklıyor:
- **1, tokensiz yorum:** 401. Gövde ve kitap doğru, ama gönderen bilinmiyor.
- **2 ve 3, Can ve Ece aynı gövdeyi gönderiyor:** İkisi de 201 alıyor, ama okurlar farklı: Can ve Ece. Okurun adı gövdeden değil, tokenden geldi.
- **4, Ece'nin aynı kitaba ikinci yorumu:** 409. Kontrol artık Ece'nin user_id'sine bakıyor.
- **5, Can gövdeye Ece'nin adını yazıyor:** 422, "Extra inputs are not permitted". reader artık istek modelinde yok. Bölüm 0'daki sorun kapandı.

**Bir ayrıntı:** Yanıtlarda reader alanı artık en sonda. Nedeni 3.1'deki değişiklik: ReviewPublic önce ReviewCreate'ten gelen alanları, sonra kendi eklediği alanları yazıyor.

**Deney 3'ün sonunda:** "Ana fikir" kutusu şunu söylüyor: Kimlik bilgisi, istemcinin istediğini yazabildiği gövdeden alınmaz; sunucunun doğruladığı tokenden alınır. Bir işlemi korumak için fonksiyona Depends ile get_current_user parametresini eklemek yeter.

---

## Deney 4 — Kaydın sahibi

**Neredeydik?** Şimdiye kadar yalnızca birinci soruyu sorduk: Bu isteği gönderen kim? Artık sunucu bunu biliyor.

**Bu deneyde ne yapıyoruz?** İkinci soruya geçiyoruz: Bu kişi bu işlemi yapabilir mi? Föy amacı şöyle yazıyor: Bir yorumu yalnızca onu yazan kullanıcının silebilmesini sağlamak ve 401 ile 403 yanıtlarını ayırmak.
- **4.1:** Yorum silme işlemini yazıyoruz.
- **4.2:** Silmeyi tokensiz, başkası olarak ve sahibi olarak deniyoruz.

**Neden?** Bölüm 0'daki hastaneyi hatırla. Ziyaretçi kartı olan biri hastaneye girebilir, ama her odaya giremez. Deney 2 ve 3'te kartları dağıttık. Şimdi odalara kural koyuyoruz.

### 4.1 Yorum silme işlemi

**Ne yapıyoruz?** delete_review fonksiyonunu ekliyoruz. Bu fonksiyonu Hafta 4'ün 5.3 alıştırmasında yazmış, Hafta 6'nın 8.2 alıştırmasında veritabanına taşımıştık; ama ana koda eklememiştik. Alıştırmadan kalan bir delete_review fonksiyonun varsa onu föydekiyle değiştiriyorsun.

**Fonksiyon sırayla üç şeye bakıyor:**
1. **Token:** Depends ile get_current_user. Token yoksa 401.
2. **Yorum var mı?** Yorum yoksa ya da adresteki kitabın yorumu değilse 404. Örneğin 1 numaralı yorum 42 numaralı kitabın yorumu; 57 numaralı kitabın adresinde aranırsa 404 gelir.
3. **Yorumun sahibi kim?** Yorumun user_id'si, isteği gönderen kullanıcının numarası değilse 403. Bu, haftanın ilk yetkilendirme kuralı: Kullanıcı tanınıyor, ama bu işlemi yapamaz.

**Sıraya dikkat:** Önce yorumun var olup olmadığına, sonra sahibine bakıyoruz. Olmayan bir yorumun sahibi sorulamaz. Kontrollerin sırasını Hafta 8'de görmüştük.

### 4.2 Dene

**Ne yapıyoruz?** delete_client.py dosyasıyla beş istek gönderiyoruz. Baştaki satırlar ve login_as fonksiyonu review_client.py'dekiyle aynı.

**Çıktıda ne görüyoruz?** Föydeki tablo, her yanıtı sunucunun ağzından yazıyor:
1. **Tokensiz:** 401. "Seni tanımıyorum."
2. **Can, Ece'nin yorumunu siliyor:** 403. "Seni tanıyorum, Can; ama bu yorum senin değil."
3. **Ece, olmayan bir yorumu siliyor:** 404. "Böyle bir yorum yok."
4. **Ece, kendi yorumunu siliyor:** 204. Yorum silindi.
5. **Yorum listesi:** 200 ve boş liste. 42 numaralı kitabın yorumu kalmadı. Yorumları okumak giriş istemiyor; herkes okuyabilir.

**401 ile 403'ün farkı:** 401'in adı Unauthorized, yani "yetkisiz". Ama anlamı "kimliğin doğrulanmadı"; adı yanıltıcı. 403 Forbidden ise "kimliğin belli, ama izin yok" demek. 401 alan istemci giriş yapıp tekrar deneyebilir. 403 alan istemcinin tekrar denemesi bir şey değiştirmez.

**Deney 4'ün sonunda:** "Ana fikir" kutusu şunu söylüyor:
- Kimlik doğrulama "kim?" sorusuna, yetkilendirme "yapabilir mi?" sorusuna cevap verir.
- Kimliği belirsiz istek 401, kimliği belli ama izni olmayan istek 403 alır.
- Bir kaydın sahibi olup olmadığını, kayıttaki user_id ile tokenden bulunan kullanıcının numarasını karşılaştırarak anlıyoruz.

---

## Deney 5 — Testleri güncelle

**Neredeydik?** Bu hafta API'nin kuralları değişti: Yorum yazmak giriş istiyor, okur tokenden geliyor, bir yorumu yalnızca sahibi silebiliyor. Testlerimiz ise Hafta 7 ve Hafta 8'deki kurallara göre yazıldı.

**Bu deneyde ne yapıyoruz?** Föy amacı şöyle yazıyor: API'deki bir değişikliğin hangi testleri bozduğunu görmek, testleri yeni kurallara göre güncellemek ve yeni kurallar için test yazmak.
- **5.1:** Hangi testin bozulduğunu görüyoruz.
- **5.2:** Testlerin giriş yapmasını sağlayıp bozulan testi düzeltiyoruz.
- **5.3:** Yeni kurallar için dört test yazıyoruz.

**Neden?** Hafta 7'de bir test kaldığında iki olasılık olduğunu söylemiştik: Ya kod yanlış ya da beklenti. Bu deneyde ikincisini görüyoruz.

### 5.1 Hangi test kaldı?

**Ne yapıyoruz?** Önce review_client.py ve delete_client.py dosyalarını siliyoruz; aynı istekleri bundan sonra testler gönderecek. Sonra testleri hiç değiştirmeden, tb eşittir short seçeneğiyle çalıştırıyoruz.

**Çıktıda ne görüyoruz?** On iki testten biri kaldı: test_second_review_conflict. Beklenen 409, gelen 401.

**Bu bir hata mı?** Hayır. API bilerek değişti. Test eski kuralı kontrol ediyordu: Herkes yorum yazabilir. Hafta 7'deki iki olasılıktan ikincisi bu: Beklenti yanlış, yani test güncellenmeli.

**Neden 422 değil de 401?** Testin gövdesinde hâlâ reader var; reader gönderen istek 422 almalıydı. Ama 401 geldi. Föydeki tablo, giriş gerektiren bir işlemde kontrollerin sırasını gösteriyor:
1. Token. Başarısız olursa 401.
2. Gövde ve parametreler. Başarısız olursa 422.
3. Fonksiyonun içindeki kontroller: Kayıt var mı, sahibi kim? Başarısız olursa 404, 409 ya da 403.

Bağımlılıklar, Hafta 8'deki 2. adımın başında, gövdeden önce çalışıyor. Kimliği belirsiz bir isteğin gövdesine hiç bakılmıyor. Aynı nedenle tokensiz bir silme isteği, kitap numarası sıfır olsa bile 422 değil 401 alıyor.

**Bir şey daha:** Testler uzadı. Hafta 8'de iki saniyenin altındaydı, şimdi üç buçuk saniye sürüyor. Her testten önce reset_database iki parolayı özetliyor ve özetleme bilerek yavaş. 1.2'deki yüz bin tekrar burada da hissediliyor.

### 5.2 login_as fonksiyonunu teste taşı

**Ne yapıyoruz?** Yorum gönderen testlerin artık giriş yapması gerekiyor. review_client.py'deki login_as fonksiyonunu test dosyasına taşıyoruz; böylece her testte giriş kodunu yeniden yazmıyoruz. Fonksiyonun adı test ile başlamadığı için pytest onu test saymıyor; testler onu çağırıyor.

**Kalan testi düzeltiyoruz.** test_second_review_conflict testinin gövdesinden reader alanını çıkarıyoruz ve isteğe Ece'nin başlığını ekliyoruz. Beklenti yine 409.

**Ödev testlerin varsa:** Hafta 7 ve Hafta 8 ödevlerinden yorum gönderen başka testlerin varsa onları da aynı şekilde değiştiriyorsun: reader alanını çıkar, okurun başlığını ekle. Can'ın parolası can-parola.

### 5.3 Yeni kurallar için testler

**Ne yapıyoruz?** 5.2'deki düzeltme yalnızca eski bir kuralın testini yeniden çalıştırdı. Bu haftanın yeni kurallarını ise hiçbir test korumuyor. Biri delete_review'daki sahip kontrolünü silse bile bütün testler geçer. Bu yüzden her yeni kural için bir test yazıyoruz:
- **test_login_wrong_password:** Yanlış parola 401 alır.
- **test_review_requires_login:** Tokensiz yorum 401 alır.
- **test_reader_comes_from_token:** Can'ın yazdığı yorumun okuru Can olur.
- **test_delete_other_users_review:** Can, Ece'nin yorumunu silemez. 403 alır ve yorum yerinde kalır.

**Son test neden iki şeye bakıyor?** Hafta 7'deki test_patch_null_title gibi, hem durum kodunu hem de sonucu kontrol ediyor. Bir yetki kontrolünün doğru durum kodunu vermesi yetmez; işlemin gerçekten yapılmadığından da emin olmalıyız.

**Çıktı:** Testleri v seçeneğiyle çalıştırınca on altı testin hepsi geçiyor.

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
- **7.1:** Bu haftanın değişikliklerini README belgesine yazıyorsun. Hafta 8'deki kurala göre belge kodla aynı kalmalı.
- **7.2:** Çıkış işlemini yazıyorsun.
- **7.3:** Giriş yapan kullanıcının yorumlarını getiren işlemi yazıyorsun.

7.2 ve 7.3'te deneylerde gördüğün yöntemleri kendin kullanıyorsun: tokeni istekten okumak ve tokenden bulunan kullanıcının kayıtlarını seçmek.

### 7.1 README belgesini güncellemek

**Neden?** Belgedeki "Bir kitaba yorum eklemek" komutunu şimdi gönderen biri 201 değil 401 alır, çünkü komutta token yok ve gövdede reader var. Belge artık yanlış.

**Hangi bölümler değişiyor?** Föydeki tablo altı bölümü sıralıyor:
- **İşlemler:** Üç yeni işlem geliyor: yorum silme, giriş ve "Ben kimim?".
- **Kimlik doğrulama:** Yeni bir bölüm. Token nasıl alınır, nasıl kullanılır? İşlemler ile Örnekler arasına giriyor, çünkü örneklerdeki yorum istekleri token istiyor; okuyan kişi tokeni almayı önce öğrenmeli.
- **Örnekler:** Yorum yanıtlarında reader artık sonda. Yorum eklemek token istiyor. Yorum silme örneği yeni.
- **Alan kuralları:** Yorum gövdesinde reader yok.
- **Veritabanı:** Sıfırlama kullanıcıları da yazıyor ve tokenleri siliyor. Sıfırlamadan sonra yeniden giriş gerekiyor.
- **Hata yanıtları:** 401 ve 403 satırları ve kontrollerin yeni sırası.

Her bölümün metni föyde hazır. En sonda her yeni ve değişen örneği bir kez gönderip yanıtın belgedeki gibi olduğunu kontrol ediyorsun. Tokenler her girişte farklı; komutlarda token yazan yere kendi tokenini koyuyorsun.

### 7.2 Kendin yaz: çıkış

**Neden?** Şu an bir token hiç geçersiz olmuyor. Kullanıcı ortak bir bilgisayardan çıkmak istese bile tokeni çalışmaya devam ediyor.

**İstenenler:**
1. **POST /logout işlemi:** İsteğin tokeni veritabanından silinsin ve yanıt 204 olsun. Token yoksa ya da geçersizse yanıt 401 olsun.
2. **test_logout testi:** Ece giriş yapsın, çıkış yapsın ve 204 alsın. Sonra aynı tokenle /me istesin ve 401 alsın.

**İpucu:** Bu işlem kullanıcıya değil, tokenin kendisine ihtiyaç duyuyor. auth.py'deki get_current_user fonksiyonunun ilk yarısı işine yarar: bearer nesnesini server.py'ye import edebilirsin. Parametrenin türü için HTTPAuthorizationCredentials adını da fastapi.security modülünden import etmen gerekiyor.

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

Föyün 8. bölümünde yedi soru var. Cevapları 8.1'de; önce kendin cevapla.

Sorulara geçmeden önce haftanın sorusuna dönelim. Soru iki parçalıydı:
- **Sunucu, bir isteği kimin gönderdiğini nasıl bilir?** İstemci bir kez giriş yapar ve token alır. Sonraki her isteğe tokeni Authorization başlığıyla ekler. Sunucu tokeni token tablosunda arar ve sahibini bulur. Bunu get_current_user yapıyor; korunan her işlem onu Depends ile çağırıyor. Token yoksa ya da tanınmıyorsa yanıt 401.
- **Bir kaydı yalnızca sahibinin değiştirmesini nasıl sağlar?** Kayıtta sahibinin numarası, yani user_id duruyor. Sunucu bu numarayı tokenden bulunan kullanıcının numarasıyla karşılaştırır. Tutmazsa yanıt 403.

Parolaların kendisi de tabloda değil; yalnızca tuzlu özetleri duruyor. Tablo çalınsa bile parolaları bulmak çok uzun sürüyor.

**Hafta 10'da ne var?** Sunucu artık isteği kimin gönderdiğini biliyor. Ama bu bilgiyi yalnızca yorumlarda kullanıyoruz. Kitap ekleme, değiştirme ve silme işlemleri hâlâ herkese açık: Token göndermeyen biri bile bütün kitapları silebilir. Hafta 10'un sorusu şu: Kim neyi yapabilir? Kütüphaneci rolünü ekleyeceğiz ve kitap işlemlerini yalnızca kütüphaneciye açacağız. Bu hafta yazdığımız get_current_user ve 403 kuralı orada da işimize yarayacak.

Föyün son bölümünde resmî belgelerin bağlantıları var. Merak ettiğin konuyu oradan okuyabilirsin.
