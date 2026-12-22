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

**Neredeydik?** Deney 1'de kullanıcıları veritabanına ekledik ve parolalarının yalnızca tuzlu özetini sakladık. Token tablosunu da kurduk, ama tablo henüz boş.

**Bu deneyde ne yapıyoruz?** Föy amacı şöyle yazıyor: Kullanıcı adı ve parolayla giriş yapıp token almak, tokenle gönderilen bir istekten kullanıcıyı bulmak. Föy deneyi üç alt bölüme ayırıyor:
- **2.1:** Giriş işlemini yazıyoruz. Parola doğruysa sunucu yeni bir token üretiyor, token tablosuna yazıyor ve istemciye veriyor.
- **2.2:** "Ben kimim?" işlemini yazıyoruz. Sunucu, isteği gönderen kullanıcıyı tokenden buluyor.
- **2.3:** Sunucuyu başlatıp ikisini curl ile deniyoruz: doğru ve yanlış parolayla giriş, ardından tokensiz, doğru tokenle ve uydurma tokenle "Ben kimim?" isteği.

**Neden?** Bölüm 0'daki birinci soru şuydu: Bu isteği gönderen kim? Sunucu bu soruya ilk kez bu deneyde cevap verebilecek. Cevap veremediğinde de 401 dönecek.
