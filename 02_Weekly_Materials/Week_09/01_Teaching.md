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

**Ne yapıyoruz?** Hazır passwords.py dosyasını açıp okuyoruz. Bu dosyayı değiştirmeyeceğiz. İçinde iki fonksiyon var:
- **hash_password:** Bir kullanıcı eklenirken parolanın özetini üretir. 1.4'te Ece ile Can bu fonksiyonla eklenecek.
- **verify_password:** Girişte gönderilen parolanın doğru olup olmadığını söyler. Deney 2'deki giriş işlemi bu fonksiyonu çağıracak.

**Tabloya ne yazılıyor?** hash_password tek bir metin döndürür ve bu metin kullanıcının password_hash sütununa yazılır. Föydeki tablo, metnin üç parçasını Ece'nin kaydı üzerinde gösteriyor:
- **Tuz:** 32 karakterlik rastgele bir metin. Her kullanıcı için ayrı seçilir.
- **Ayırıcı:** Bir dolar işareti. Tuzun bittiği, özetin başladığı yeri gösterir.
- **Özet:** Parola ile tuzun birlikte özetlenmesinden çıkan 64 karakter.

Yani tabloda hem tuz hem özet saklanır, parolanın kendisi saklanmaz. Tuz gizli değildir. Girişte parolayı aynı tuzla yeniden özetlememiz gerekiyor; tuzu bu yüzden saklıyoruz.

**Tuz ne işe yarıyor?** Tuz, parolaya özetlenmeden önce eklenen rastgele bir metin. Föy bunu bir örnekle anlatıyor: Ece ile Can'ın ikisi de parola olarak 123456 seçmiş olsun.
- **Tuz olmasaydı:** İki özet aynı olurdu. Tabloyu ele geçiren biri, iki kullanıcının aynı parolayı kullandığını hemen görürdü. Üstelik sık kullanılan parolaların özetlerini önceden hesaplayıp bir listeye yazabilirdi. Tablodaki bir özet bu listede varsa parolayı hiç uğraşmadan bulurdu.
- **Tuzla:** Her parola, kullanıcının kendi tuzuyla birlikte özetlenir. Ece'nin ve Can'ın tuzları farklı olduğu için özetleri de farklı olur. Önceden hazırlanmış liste işe yaramaz. Saldırgan her kullanıcı için hesabı baştan yapmak zorunda kalır.

**Girişte ne oluyor?** Föy, verify_password'un üç adımını sıralıyor:
1. Kayıtlı metinden tuzu alır: dolar işaretinden önceki kısım.
2. Gönderilen parolayı bu tuzla özetler. Bunun için hash_password'u tuzla birlikte çağırır. Tuz verildiği için yeni tuz seçilmez.
3. Çıkan metni kayıtlı metinle karşılaştırır. İkisi aynıysa parola doğrudur.

1.1'deki kuralı hatırla: Aynı metin her seferinde aynı özeti verir. Tuzla birlikte kural şöyle oluyor: Aynı parola, aynı tuzla, her seferinde aynı özeti verir.

**Neden yüz bin?** Kodda yüz bin sayısı var. Bu sayı, özetlemenin kaç kez tekrarlanacağını söyler. Önce parola ile tuz özetlenir. Sonra çıkan sonuç yeniden özetlenir. Bu yüz bin kez sürer. Kodda sayının içinde bir alt çizgi var. Python onu yok sayar; alt çizgi yalnızca okumayı kolaylaştırır. Böylece tek bir özetleme bilerek yavaşlatılır. Föy, bu yavaşlığın kime dokunduğuna bakıyor:
- **Giriş yapan kullanıcı:** Parolasını bir kez gönderir, sunucu da bir kez özetler. Kullanıcı bunu fark etmez.
- **Tabloyu ele geçiren saldırgan:** Özetten parolaya geri dönemez. Yapabileceği tek şey tahmin etmek. Bir aday parola seçer, kullanıcının tuzuyla özetler ve tablodaki özetle karşılaştırır. Tutmazsa bir sonrakini dener. Bunu milyonlarca kez yapması gerekir ve her denemesi yüz bin kez özetleme demek.

Şifreli bir kilit düşün. Kilit her denemeden sonra bir saniye bekletiyor. Şifreyi bilen sahibi bir kez dener ve bir saniye bekler. Şifreyi bilmeyen hırsız ise binlerce şifre denemek zorunda ve her denemede bekliyor.

**Dene: password_check.py.** Şimdi bunu sayılarla görüyoruz. passwords.py ile aynı klasörde password_check.py dosyasını oluşturuyoruz. Dosya üç şey yapıyor:
- Aynı parolayı iki kez özetleyip yazdırıyor.
- verify_password'u bir kez doğru, bir kez yanlış parolayla çağırıyor.
- Tek bir özetlemenin ne kadar sürdüğünü ölçüyor.

Sonra dosyayı python password_check.py komutuyla çalıştırıyoruz.

**Çıktıda neye bakıyoruz?** Föydeki tablo çıktıyı satır satır okuyor:
- **İlk iki satır:** Aynı parola iki kez özetlendi, ama iki satır tamamen farklı. Dolar işaretinden önceki tuzlar farklı olduğu için özetler de farklı. Senin çıktında bu değerler başka olacak, çünkü tuz her seferinde yeniden seçiliyor.
- **True:** Parola doğru. verify_password ilk satırdaki tuzu aldı, parolayı onunla özetledi ve aynı özeti buldu.
- **False:** Parola yanlış. Aynı tuzla özetlenen başka bir parola, başka bir özet verdi.
- **Son satır, 0,047 saniye:** Tek bir özetlemenin süresi. time.perf_counter o anki zamanı saniye olarak veriyor; iki değerin farkı, aradaki işin süresi. Senin bilgisayarında bu süre biraz farklı olabilir.

**Saldırganın gözüyle hesap:** Föy son satırı bir hesaba çeviriyor. Bir milyon aday parola denemek, bir milyon çarpı 0,047 saniye eder. Bu 47 bin saniye, yani yaklaşık 13 saat. Üstelik bu yalnızca bir kullanıcı için. Her kullanıcının tuzu farklı olduğu için hesap her kullanıcıda baştan yapılıyor. Tekrar sayısı bir olsaydı aynı bir milyon deneme yaklaşık üç saniye sürerdi. Saldırganın bilgisayarı daha hızlı olabilir, ama oran değişmez.

password_check.py yalnızca bu deneme için. İşin bitince silebilirsin.

**Kodun satırları:** Föydeki son tablo kodu satır satır açıklıyor. Büyük resmi yukarıda gördük; burada ayrıntılar var:
- **salt eşittir None:** Tuz verilmezse yeni bir tuz seçilir. Kullanıcı eklenirken tuz verilmez. Girişte verify_password kayıtlı tuzu verir.
- **secrets.token_hex(16):** 16 baytlık rastgele bir değer üretir. Her baytı iki karakterle yazdığı için 32 karakterlik bir metin çıkar. secrets modülü, tahmin edilmesi zor olması gereken değerler için yazılmış.
- **encode:** Metni bayta çevirir. hashlib metinlerle değil, baytlarla çalışıyor.
- **hashlib.pbkdf2_hmac:** Parolayı ve tuzu birlikte, yüz bin kez tekrarlayarak özetler. İlk değer olan sha256, her adımda kullanılan özetleme yönteminin adı.
- **digest.hex:** Özetin baytlarını 64 karakterlik bir metne çevirir. Metinde yalnızca rakamlar ve a'dan f'ye harfler var.
- **salt artı dolar işareti artı digest.hex:** Tabloya yazılacak metin: tuz, dolar işareti, özet.
- **split:** Kayıtlı metni dolar işaretinden ikiye böler ve ilk parçayı, yani tuzu alır.
- **secrets.compare_digest:** İki metni karşılaştırır. Sonuç, iki eşittir işaretiyle karşılaştırmakla aynı. Farkı şu: İki eşittir işareti ilk farklı karakterde durabilir. O zaman karşılaştırmanın süresi, metinlerin baştan kaç karakterinin tuttuğunu ele verebilir. compare_digest ise her zaman metnin tamamına bakar.

**Ek not:** Föy, gerçek projelerde bu iş için hazır paketler kullanıldığını söylüyor. Bu dosyanın neyi basit tuttuğunu haftanın ek notu anlatıyor.
