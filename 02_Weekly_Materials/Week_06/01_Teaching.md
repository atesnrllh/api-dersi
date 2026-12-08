# Hafta 06 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) büyük resimle anlatır. Her bölümde üç şeyi söyler: Neredeydik, şimdi ne yapıyoruz ve neden yapıyoruz. Kodun satır satır açıklaması föyde ve ek notlarda. Kısa cümlelerle yazıldı; sesli okumaya uygundur.

---

## Bölüm 0: Veri nerede duruyor?

**Neredeydik?** Hafta 2'den beri kitaplarımız `server.py` dosyasındaki bir listede duruyor. Bu liste bize üç kez sorun çıkardı:
- Hafta 2'de yeni bir kitap ekledik, sunucuyu yeniden başlattık ve kitap kayboldu.
- Hafta 4'teki ek notta bir kitabı sildik, ama yorumları listede kaldı.
- Hafta 5'teki ek notta bir kitabın puanını değiştirdik, ama sunucu her başladığında puan eski hâline döndü.

Üçünün nedeni aynı: Liste, çalışan sunucunun belleğinde duruyor. Sunucu kapanınca bellek boşalıyor.

**Bu hafta ne yapıyoruz?** Kitapları ve yorumları bir **veritabanına** taşıyoruz. Veritabanı, veriyi kendi dosyalarında tutan ayrı bir program. Biz **PostgreSQL** kullanacağız. Python ile veritabanı arasındaki işi de **SQLModel** kütüphanesi yapacak.

**Neden?** Şimdiye kadar sunucumuz verileri bir tahtaya yazıyordu; ders bitince tahta silindi. Veritabanı ise dolapta duran bir defter gibi. Sunucu kapansa da defter yerinde durur.

**Akılda kalsın:** API'nin dışı değişmiyor. İstemci aynı istekleri gönderecek, aynı yanıtları alacak. Değişen yalnızca verinin durduğu yer. Hafta 4'te `response_model` ile yanıtın biçimini sabitlemiştik; içeriyi değiştirebilmemizi o sağlıyor.

**Haftanın planı:** Önce sunucuya dokunmadan veritabanını tanıyacağız:
- **Deney 1:** Bir tablo kurup kitapları içine koyacağız.
- **Deney 2:** Küçük bir programla kayıt ekleyip okuyacağız.

Sonra sunucuyu adım adım taşıyacağız:
- **Deney 3:** Okuma işlemlerini taşıyacağız.
- **Deney 4:** Yazma işlemlerini taşıyacağız.
- **Deney 5:** Yorumları taşıyacağız.

**Deney 6** ise ödev: SQLModel'in veritabanına ne gönderdiğini göreceğiz.

### Başlamadan önce: Birkaç kavram

Bu hafta birçok yeni sözcük duyacağız. En önemlilerini baştan tanıyalım. Bir Excel dosyası düşün.
- **PostgreSQL**, Excel programının kendisi gibi. Çalışan programdır.
- **Veritabanı**, o programda açılan bir dosya gibi. Bizimkinin adı `catalog` olacak. Ama onu proje klasöründe bir dosya olarak görmeyeceksin; PostgreSQL onu kendi içinde saklar.
- **Tablo**, dosyanın içindeki bir sayfa gibi. Bir veritabanında birden çok tablo olabilir. Bizim `catalog` veritabanımızda iki tablo olacak: kitaplar için `book`, yorumlar için `review`.
- Tablonun her **satırı** bir **kayıt**, yani bir kitap. Her **sütunu** bir alan, örneğin kitabın adı.

İki sözcük daha:
- **SQL**, veritabanının dili. Veritabanına "şu tablodaki kitapları getir" gibi komutları bu dille veririz. Çoğunu SQLModel bizim yerimize yazacak; biz Python yazmaya devam edeceğiz.
- **Docker**, PostgreSQL'i bilgisayarımızda hazır bir kutunun içinde çalıştıran program. O kutuya **kapsayıcı** deniyor. Bizim kapsayıcımızın adı `book-db`.

Bu sözcükleri ezberlemene gerek yok. Deneylerde tekrar tekrar karşına çıkacaklar.

### 0.1 Başlangıç dosyaları

Hafta 5'in sonundaki `server.py` ile başlıyoruz. Emin değilsen föydeki başlangıç dosyasını kullan.

Bu hafta üç yeni dosya ekleyeceğiz:
- **`database.py`:** Veritabanının adresi ve tablonun tarifi.
- **`reset_db.py`:** Başa dönme düğmemiz.
- **`try_db.py`:** Yalnızca Deney 2'de kullanacağımız deneme programı.

### 0.2 Kurulum

**Ne yapıyoruz?** İki şey hazırlıyoruz. Birincisi veritabanının kendisi: Docker'da çalışan bir PostgreSQL. İkincisi Python tarafı: iki yeni paket. Adımlar [kurulum ek notunda](03_Supplement_Setup.md).

**Neden Docker?** PostgreSQL'i bilgisayara doğrudan kurmak her sistemde farklı. Docker, programı gereken her şeyle birlikte paketlenmiş hâlde çalıştırır. Böylece herkesin veritabanı aynı ayarlarla çalışır.

**Akılda kalsın:**
- `docker run` komutu yalnızca bir kez çalıştırılır. Bilgisayarı kapatıp açınca `docker start book-db` yeter. Adımlar [yeniden başlatma ek notunda](04_Supplement_Restart.md).
- Kodumuz veritabanına bir zincirle ulaşıyor: **Kodumuz → SQLModel → psycopg → PostgreSQL.** SQLModel ne yapılacağını söyler; psycopg bunu PostgreSQL'e iletir.
- Bu hafta sunucuyu yeniden başlatmak kitapları başlangıç hâline döndürmez. Başa dönmek için `python reset_db.py` çalıştıracağız. Bu programı Deney 1'de yazacağız.

**Kendine sor:** Bilgisayarını yeniden başlattıktan sonra `docker run` mı yazmalısın, `docker start` mı?

---

## Deney 1: İlk tablo

**Neredeydik?** Veritabanı çalışıyor, ama içi boş. Kitapları koyacak bir tablo bile yok.

Excel benzetmesiyle söylersek: Kurulumda `catalog` dosyasını açtık, ama içinde henüz hiç sayfa yok.

**Ne yapıyoruz?** Bir tablo kurup başlangıçtaki üç kitabı içine koyuyoruz. Bunu sunucuya hiç dokunmadan yapıyoruz.

**Neden?** Sunucuyu veritabanına taşımadan önce kitapların gideceği yeri hazırlamamız gerekiyor.

Üç adımda ilerliyoruz: 1.1'de tabloyu tarif edeceğiz, 1.2'de tabloyu kurup dolduracağız, 1.3'te içine bakacağız.

### 1.1 `database.py`: tabloyu tarif etmek

**Ne yapıyoruz?** Veritabanıyla ilgili her şeyi tek bir dosyada topluyoruz: veritabanının adresi ve tablonun tarifi.

**Neden?** Tablo kurulmadan önce, içinde hangi sütunların olacağını söylememiz gerekiyor. Bu tarifi bir Python sınıfıyla yazıyoruz.

**Akılda kalsın:**
- `Book` sınıfı, Pydantic modellerine çok benziyor. Farkı `table=True`: Bu sınıf bir tabloyu tarif ediyor. Sınıfın her alanı bir sütun, sınıftan oluşturulan her nesne de tabloda bir satır olacak.
- `DATABASE_URL`, veritabanının adresi. İçindeki kullanıcı adı, parola, port ve veritabanı adı, kurulumdaki `docker run` komutundan geliyor.
- Dikkat: `database.py` veritabanının kendisi değil. Veritabanımız, yani `catalog`, proje klasöründe bir dosya olarak durmuyor. Kurulumda `docker run` ile oluşturduk; `book-db` kapsayıcısının içinde, PostgreSQL'in elinde duruyor. `database.py` yalnızca ona nasıl ulaşılacağını biliyor.
- Yazar ve etiketler tek bir değer değil; biri nesne, öteki liste. Bu yüzden ikisini de tablonun bir hücresinde JSON olarak saklıyoruz.
- `Book` sınıfında kural yok. Gelen veriyi yine `server.py` dosyasındaki `BookCreate` ve `BookUpdate` kontrol ediyor.

Satır satır açıklama föyün 1.1 bölümünde.

**Kısaca:** Tablonun tarifini yazdık, ama tablo henüz kurulmadı.

### 1.2 `reset_db.py`: tabloyu kurup doldurmak

**Ne yapıyoruz?** Tarife göre tabloyu kuruyoruz ve Hafta 5'teki üç kitabı içine yazıyoruz.

**Neden?** Önceki haftalarda başa dönmek için sunucuyu yeniden başlatıyorduk. Artık bu yetmiyor, çünkü kitaplar sunucu kapanınca silinmiyor. `reset_db.py` bizim yeni "başa dön" düğmemiz. Föyde "veritabanını sıfırla" gördüğünde bu programı çalıştıracaksın.

**Akılda kalsın:**
- Program önce tabloyu siler, sonra yeniden kurar. Böylece her seferinde temiz bir tabloyla başlarız.
- Kitapları kaydetmek iki adım: `session.add` kitabı sepete koyar, `session.commit` sepeti veritabanına yazar. Ayrıntısı Deney 2'de.
- Kimlikleri, yani 42, 57 ve 73'ü, kendimiz veriyoruz. `setval` satırı, veritabanının sayacını 73'e getiriyor. Böylece yeni eklenen ilk kitap yine 74 olacak.
- Bu program bütün kayıtları siler. Yalnızca föyü izlerken çalıştır.

Çalıştır:

```bash
python reset_db.py
```

Çıktı `Database reset: 3 books` olmalı.

**Kısaca:** Tablo kuruldu ve içinde üç kitap var. En azından program öyle söylüyor.

### 1.3 Tabloya bakmak

**Ne yapıyoruz?** PostgreSQL'in kendi programı psql ile tablonun içine bakıyoruz.

**Neden?** 1.2'de "üç kitap yazdım" diyen yalnızca programın son satırındaki `print` oldu. Şimdi kendi gözümüzle görüyoruz.

```bash
docker exec book-db psql -U student -d catalog -c "SELECT id, title, available, rating FROM book;"
```

Komuttaki `student`, kullanıcı adımız. `catalog` da kurulumda `docker run` ile oluşturduğumuz veritabanının adı. Hatırla: Bu bir dosya değil; `book-db` kapsayıcısının içinde duruyor. Bu yüzden ona `docker exec book-db` ile, kapsayıcının içinden bakıyoruz.

Tırnak içindeki metin bir **SQL** komutu. SQL, veritabanının dili. Bu komut, "`book` tablosundan bu dört sütunu getir" diyor.

**Akılda kalsın:**
- Üç kitap orada, kimlikleri 42, 57 ve 73.
- 42 numaralı kitabın puanı boş. Veritabanında buna `NULL` denir; Python'daki `None` ile aynı anlamda. 57'nin puanı ise `0`; o boş değil, bir sayı.
- `\d book` komutu tablonun yapısını gösterir. Orada `Book` sınıfının tabloya nasıl çevrildiğini görürsün. Ayrıntılarına şimdilik girmiyoruz; föyün 1.3 bölümünde bir tabloyla anlatılıyor.

**Deney 1'in özeti:** Bir Python sınıfı yazdık, ondan bir tablo kurduk ve tabloya üç kitap koyduk. Kitaplar artık `server.py` dosyasında değil, veritabanında.

**Şimdi ne yapacağız?** Deney 2'de kendi elimizle bir kitap ekleyip okuyacağız. Neden? Sunucuyu taşımadan önce veritabanıyla nasıl konuşulduğunu küçük bir programda görmek için.

**Kendine sor:** Python'daki bir sınıf, bir alan ve bir nesne, veritabanında neye karşılık geliyor?

---

## Deney 2: Kayıt eklemek ve okumak

**Neredeydik?** Deney 1'de `book` tablosunu kurduk ve içine üç kitap koyduk. Ama bunu `reset_db.py` yaptı; biz yalnızca çalıştırdık.

**Ne yapıyoruz?** Küçük bir deneme programıyla, `try_db.py` ile, tabloya kendimiz bir kitap ekleyip bütün kitapları okuyoruz.

**Neden?** Deney 3'te sunucuyu veritabanına taşıyacağız. Sunucunun yapacağı işler de aslında bu ikisi: kayıt eklemek ve kayıt okumak. Önce bunları sunucu olmadan, küçük bir programda görelim.

### 2.1 Bir kitap ekle ve oku

**Akılda kalsın:**
- Veritabanıyla her iş bir **oturumda** yapılır. 1.2'deki sepet benzetmesini hatırla: `session.add` kitabı sepete koyar, `session.commit` sepeti veritabanına yazar.
- Yeni kitaba kimlik vermiyoruz. Kimliği veritabanı veriyor. 1.2'deki `setval` satırı sayacı 73'e getirmişti; bu yüzden yeni kitap 74 oluyor.
- `session.refresh(book)`, veritabanının verdiği kimliği Python'daki nesneye geri getirir.
- Okumak için `select(Book)` yazıyoruz. Bu, 1.3'te psql ile yazdığımız `SELECT` komutunun Python'daki hâli. SQL'i bizim yerimize SQLModel yazıyor.

Satır satır açıklama föyün 2.1 bölümünde.

Programı çalıştırınca ilk iki satır şöyle:

```text
Before saving: None
After saving:  74
```

Kaydetmeden önce kimlik `None`, kaydettikten sonra `74`. 1.1'de "`id` neden `int | None`?" diye sormuştuk. Cevabı bu: Nesne Python'da oluşturulduğunda henüz kimliği yok; kimliği kaydederken veritabanı veriyor.

Programı bir kez daha çalıştırınca listede hem 74 hem 75 var. Program kapandı, ama ilk eklenen kitap yerinde duruyor. Hafta 2'de sunucuyu yeniden başlatınca kitap kaybolmuştu. İşte haftanın sorusunun ilk cevabı: Kayıt artık programın belleğinde değil, veritabanında.

**Kısaca:** Kendi elimizle bir kitap ekledik ve okuduk. Kayıt, onu yazan program kapandıktan sonra da duruyor.

### 2.2 `commit` yazılmazsa

**Ne yapıyoruz?** `try_db.py` dosyasından `commit` ve `refresh` satırlarını silip programı yeniden çalıştırıyoruz.

**Neden?** `commit` satırının gerçekten gerekli olup olmadığını görmek için. Bir şeyi çıkarıp ne bozulduğuna bakmak, onun ne işe yaradığını anlamanın en iyi yolu.

**Akılda kalsın:**
- Kitap kaydedilmedi. Kimlik `None` kaldı, listede yalnızca üç kitap var.
- Sepet benzetmesiyle: Kitabı sepete koyduk, ama kasaya gitmeden çıktık. Oturum kapanınca sepet boşaldı.
- Veritabanına yazmak istediğimiz her değişiklikten sonra `commit` gerekir. Deney 4'te sunucuya yazma işlemlerini eklerken bunu hatırlayacağız.

Denemeden sonra silinen iki satırı geri koy ve `python reset_db.py` ile veritabanını sıfırla. Hatırla: `reset_db.py` bizim "başa dön" düğmemiz; deneme kitaplarını siler ve üç kitabı geri getirir.

**Deney 2'nin özeti:** Veritabanıyla her iş bir oturumda yapılır. `add` ekler, `commit` yazar, `select` okur. Yeni kaydın kimliğini veritabanı verir. Yazılan kayıt, program kapansa da durur.

**Şimdi ne yapacağız?** Deney 3'te aynı okuma işini sunucuya taşıyacağız. Yani `server.py` dosyasındaki `books` listesinin yerini veritabanı almaya başlayacak.

**Kendine sor:** `try_db.py` programını iki kez çalıştırınca neden iki kitap eklendi? `commit` satırı olmasaydı kaç kitap eklenirdi?

---

## Deney 3: Okuma işlemlerini veritabanına taşımak

**Neredeydik?** Deney 2'de küçük bir programla veritabanına kitap ekleyip okuduk. Sunucumuz ise hâlâ eskisi gibi: Kitapları `server.py` dosyasındaki `books` listesinden okuyor.

**Ne yapıyoruz?** Sunucunun iki okuma işlemini, yani kitap listesini ve tek kitabı, veritabanından okutuyoruz. Fonksiyonların adları `get_books` ve `get_book`.

**Neden yalnızca okuma?** Sunucuyu bir seferde değil, adım adım taşıyoruz. Her adımdan sonra her şeyin hâlâ çalıştığını görmek istiyoruz. Okuma işlemleri en kolayı, çünkü veriyi değiştirmiyorlar. Yazma işlemleri Deney 4'te gelecek.

### 3.1 `get_books` ve `get_book`

**Akılda kalsın:**
- Her istek kendi oturumunu açar ve iş bitince kapatır. Oturumu Deney 2'den tanıyoruz.
- Kitap listesinde artık `for` döngüsüyle arama yok. Onun yerine veritabanına "şu koşula uyan kitapları getir" diyoruz. Koşulu `where` ile, sırayı `order_by` ile yazıyoruz. Yani aramak ve süzmek artık veritabanının işi.
- Tek kitap için `session.get(Book, book_id)` yazıyoruz. Kitabı kimliğiyle, yani 1.1'deki birincil anahtarla bulur. Kitap yoksa `None` verir; biz de önceki haftalardaki gibi `404` döndürürüz.
- Fonksiyonlar artık `Book` nesneleri döndürüyor. Ama `response_model` yine `BookPublic`. Hafta 4'teki gibi yanıtı o hazırlıyor; bu yüzden `internal_note` istemciye gitmiyor.
- Kitapların hangi satırda geldiğine dikkat et. `statement` satırı yalnızca isteği hazırlar; veritabanına henüz gidilmez. Kitaplar `session.exec` satırında gelir. Föyün 3.1 bölümündeki iki görsel, eski ve yeni kodda verinin nerede durduğunu gösteriyor.

**Dikkat:** Bu deneyin sonunda sunucu yarı yarıya taşınmış durumda. `books` listesi hâlâ duruyor, çünkü ekleme, değiştirme ve silme işlemleri onu kullanıyor. Bu arada `POST /books` ile bir kitap eklersen kitap listeye gider, ama `GET /books` onu göstermez. Deney 4'te bu düzelecek.

Satır satır açıklama föyün 3.1 bölümünde.

### 3.2 İstemciyle dene

**Ne yapıyoruz?** Kitap listesini, aramayı, süzmeyi ve tek kitabı isteyen bir istemci çalıştırıyoruz.

**Neden?** Taşımadan sonra dışarıdan hiçbir şeyin değişmediğini görmek için. Bölüm 0'da "API'nin dışı değişmeyecek" demiştik; şimdi bunu sınıyoruz.

Önce veritabanını `python reset_db.py` ile sıfırla ve sunucuyu yeniden başlat. `server.py` değiştiği için sunucunun yeni kodu okuması gerekiyor.

**Akılda kalsın:**
- Çıktı, aynı istemciyi Hafta 5'in sonundaki sunucuyla çalıştırınca alınan çıktıyla tıpatıp aynı.
- 42 numaralı kitabın iç notu tabloda var, ama yanıtta yok. `BookPublic` onu yine süzdü.
- 43 numaralı kitap yok; `session.get` `None` verdi ve sunucu `404` döndürdü.

**Kısaca:** İçeride veri listeden veritabanına geçti, ama istemci hiçbir fark görmedi.

### 3.3 Veri gerçekten veritabanından mı geliyor?

**Ne yapıyoruz?** Sunucu çalışırken bir kitabın puanını sunucunun dışından, psql ile değiştiriyoruz. Sonra aynı kitabı sunucudan yeniden istiyoruz.

**Neden?** Çıktı Hafta 5'tekiyle aynı olunca bir şüphe doğabilir: Veri gerçekten veritabanından mı geliyor? Bunu kanıtlamanın yolu, veriyi sunucuya hiç dokunmadan değiştirmek.

**Akılda kalsın:**
- 57 numaralı kitabın puanı önce `0.0`. psql ile `3` yaptık. Sunucuyu yeniden başlatmadan istemciyi tekrar çalıştırınca `3.0` geldi. Demek ki sunucu her istekte veritabanına soruyor.
- psql komutunda yine `catalog` var. Hatırla: Kurulumda oluşturduğumuz veritabanının adı; `book-db` kapsayıcısının içinde duruyor.
- Bir de beklenmedik bir şey oldu: Sıralama istemeden bakınca 57 numaralı kitap listenin sonuna geçti. Veritabanı, sıra istemezsek kayıtları kendi uygun bulduğu sırayla verir. `get_books` fonksiyonundaki `order_by` satırı bu yüzden var. Listede bir `for` döngüsü kitapları hep aynı sırayla verirdi; veritabanında sıra istiyorsak bunu söylememiz gerekiyor.

Denemeden sonra `python reset_db.py` ile veritabanını sıfırla.

**Deney 3'ün özeti:** Okuma işlemleri artık her istekte veritabanına soruyor. Arama ve süzme veritabanının işi oldu. Sıra istiyorsak `order_by` yazıyoruz. Yanıtı yine `response_model` hazırladığı için istemci farkı görmüyor.

**Şimdi ne yapacağız?** Deney 4'te yazma işlemlerini taşıyacağız: ekleme, değiştirme ve silme. Böylece `books` listesine artık hiç ihtiyaç kalmayacak.

**Kendine sor:** 3.3'te sunucuyu yeniden başlatmadığımız hâlde puan neden değişti? Hafta 5'in sunucusunda aynı deneyi yapsaydık ne olurdu?

### Eski ve yeni fonksiyonlar: Ne değişti?

**Önce büyük resim.**

Eski fonksiyonlar kitapları kendileri geziyordu. Listeyi baştan sona dolaşıyor, her kitaba tek tek bakıyor ve uyanları seçiyordu.

Yeni fonksiyonlar kitaplara hiç bakmıyor. Veritabanına ne istediklerini söylüyorlar. Gezmeyi ve seçmeyi veritabanı yapıyor.

Bütün fark bu. Şimdi iki fonksiyona ayrı ayrı bakalım.

**Kitap listesi fonksiyonu, yani get books.**

Fonksiyonun ilk üç satırı değişmedi. Yorum satırı, yolu tanımlayan satır ve fonksiyonun adı aynı. Değişen yalnızca içi.

Birinci fark, hazırlıkta. Eski kod işe boş bir liste açarak başlıyordu. Uyan kitapları bu listede biriktirecekti. Yeni kod ise bir oturum açıyor. Oturum, veritabanıyla konuşma kanalı. Fonksiyon bitince kendiliğinden kapanıyor.

İkinci fark, döngüde. Eski kodda bir döngü vardı. Kitapları tek tek geziyordu. Yeni kodda döngü yok. Onun yerine bir istek cümlesi hazırlıyoruz: "Kitap tablosundan getir." Bu cümlenin adı statement.

Üçüncü fark, ad koşulunda. Eski kod her kitap için soruyordu: "Aranan metin bu kitabın adında geçiyor mu?" Cevap evet ya da hayırdı. Yeni kod bir şey sormuyor. İstek cümlesine bir koşul ekliyor: "Adında aranan metin geçsin." Cevabı veritabanı veriyor. Büyük ve küçük harfi ayırmama işini de artık veritabanı yapıyor.

Dördüncü fark, ödünç koşulunda. Mantık aynı, söyleyiş farklı. Eski kod şöyle diyordu: "Ödünç durumu gönderilmediyse her kitap uyar." Yeni kod aynı şeyi tersinden söylüyor: "Ödünç durumu gönderildiyse bir koşul daha ekle." Gönderilmediyse koşul eklenmiyor. Yani yine her kitap uyuyor.

Beşinci fark, toplama işinde. Eski kodda iki koşula da uyan kitabı listeye biz ekliyorduk. Yeni kodda bu satır yok. İki koşul yan yana yazılınca zaten "ikisi birden" demek. Uyan kitapları veritabanı topluyor.

Altıncı fark, yeni eklenen bir satır: sıralama. Listede kitaplar hep aynı sırada duruyordu. Veritabanı ise sıra söylenmezse kayıtları kendi uygun bulduğu sırayla verebilir. Bu yüzden "kimliğe göre sırala" diyoruz. Bunun neden gerektiğini 3.3'te göreceğiz.

Yedinci fark, dönen şeyde. Eski kod sözlüklerden oluşan bir liste döndürüyordu. Yeni kod önce hazırladığı istek cümlesini veritabanına gönderiyor. Sonra gelen bütün kayıtları alıyor. Dönen şey artık kitap nesnelerinden oluşan bir liste.

**Tek kitap fonksiyonu, yani get book.**

Burada da ilk üç satır aynı. Yalnızca içi değişti.

Birinci fark, burada da hazırlıkta. Eski kod hiç hazırlık yapmıyordu, doğrudan döngüye giriyordu. Yeni kod önce bir oturum açıyor.

İkinci fark, aramada. Eski kod listeyi geziyor ve her kitabın kimliğine bakıyordu: "Aradığım kimlik bu mu?" Yeni kodda bu iş tek satıra indi. Veritabanına "bu kimlikteki kitabı getir" diyoruz. Kimlik, tablonun birincil anahtarı olduğu için veritabanı kitabı doğrudan buluyor.

Üçüncü fark, kitap bulunamayınca ne olduğunda. Eski kodda bu durum dolaylıydı. Döngü kitabı bulamadan biterse kod aşağı iniyor ve dört yüz dört hatası veriliyordu. Yeni kodda veritabanı kitabı bulamazsa "hiçbir şey" anlamına gelen None değerini veriyor. Biz de açıkça soruyoruz: "Kitap yok mu?" Yoksa dört yüz dört hatası veriyoruz.

Dördüncü fark, sırada. Eski kodda önce iyi durum geliyordu: Kitabı bulduysan döndür. Kötü durum sona kalıyordu. Yeni kodda tersi oluyor. Önce kötü durum eleniyor. Kitap en sonda döndürülüyor.

**Değişmeyenler.**

İstemci aynı yanıtı alıyor. Yanıtı iki hâlde de yanıt modeli hazırlıyor. Bu yüzden kitabın iç notu yine istemciye gitmiyor. Eski kod sözlük, yeni kod kitap nesnesi döndürüyor; ama dışarı çıkan yanıt aynı.

Yolun kuralları da aynı. Kimliğin sıfırdan büyük olması, arama metni ve ödünç durumu değişmedi. API'nin dışarıdan görünen hâli aynı kaldı.

**Kısaca:** Eski kod kitapları kendisi geziyor ve seçiyordu. Yeni kod veritabanına ne istediğini söylüyor. Gezmeyi, seçmeyi ve sıralamayı veritabanı yapıyor.

### Veritabanı bağlantısı nerelerden geçiyor?

**Önce büyük resim.** Kitaplar proje klasöründe değil, Docker'daki veritabanında. Kodumuz yalnızca veritabanının adresini biliyor.

- Adres tek bir yerde yazılı: `database.py`.
- `reset_db.py` ve `server.py` adresi oradan alıyor. Bunu `from database import Book, engine` satırı yapıyor.
- Veritabanına gerçekten giden satırlar çok az: `create_all`, `commit`, `exec` ve `get`. Diğer satırlar yalnızca hazırlık yapıyor.

Föydeki ara notta her dosyadan bağlantıyı kuran satırlar ve bir görsel var.

### `reset_db.py` ne zaman çalıştırılır?

- `server.py` dosyası `reset_db.py` dosyasını hiç kullanmıyor. İkisini bağlayan tek şey `database.py`.
- Bir kez çalıştırmak yeter. Hiç çalıştırmazsan sunucu açılır, ama `book` tablosu olmadığı için ilk istekte `500` döner.
- Föy "sıfırla" dediğinde kitapları geri getirmek için değil, başa dönmek için çalıştırıyoruz. Denemelerin değişiklikleri de kalıcı.
- Yeniden çalıştırmak gereken üç durum var: föy "sıfırla" dediğinde, kapsayıcıyı silip yeniden kurduğunda ve Deney 5'te yeni tablo eklediğinde.

---

## Deney 4: Yazma işlemlerini taşımak

**Neredeydik?** Deney 3'te okuma işlemlerini veritabanına taşıdık. Sunucu yarı yarıya taşınmış durumda: Okuma veritabanından, ekleme, değiştirme ve silme ise hâlâ `books` listesinden.

**Ne yapıyoruz?** Kalan dört kitap işlemini, yani ekleme, silme, tümüyle değiştirme ve kısmen değiştirmeyi, veritabanına taşıyoruz. Sonra `books` listesini tamamen siliyoruz.

**Neden?** Haftanın asıl hedefi bu: Sunucu kapanıp açılsa da değişiklikler kaybolmasın. Bunu ancak yazma işlemleri de veritabanına giderse görebiliriz.

### 4.1 Dört fonksiyonu değiştir

**Akılda kalsın:**
- Deney 2'deki üç adım burada da var: Değişikliği oturumda hazırla, `commit` ile yaz, gerekirse `refresh` ile yeniden oku.
- Ekleme: Yeni kitabın kimliğini artık biz hesaplamıyoruz. Hafta 2'den beri kullandığımız "en büyük kimlik artı bir" döngüsü gitti; kimliği veritabanının sayacı veriyor.
- Silme: `session.delete(book)` kitabı silinecek olarak işaretler; `commit` siler.
- Değiştirme: `changes`, istemcinin gönderdiği değişiklikleri tutan bir sözlük. Hafta 5'te kitap da bir sözlüktü; bu yüzden `book.update(changes)` yazıyorduk. Artık kitap bir `Book` nesnesi; bu yüzden `book.sqlmodel_update(changes)` yazıyoruz. Bu satır yalnızca Python'daki nesneyi değiştirir; veritabanına `commit` yazar. `PATCH` isteğinde yine Hafta 4'teki `exclude_unset=True` var; yalnızca gönderilen alanlar değişiyor.
- Değiştirme işlemlerinde `commit` sonrasında `session.refresh(book)` gerekiyor. Yoksa yanıt hazırlanamaz ve sunucu `500` döndürür. Neden böyle olduğu föyün 4.1 tablosunda ve `08_Supplement_Refresh.md` ek notunda.
- Yorum fonksiyonları kitabın var olup olmadığını silinen listede arıyordu. Artık bunu da `session.get(Book, book_id)` ile veritabanına soruyorlar. Yorumların kendisi şimdilik `reviews` listesinde; onları Deney 5'te taşıyacağız.

Satır satır açıklama föyün 4.1 bölümünde.

### 4.2 Yazma isteklerini gönder

**Ne yapıyoruz?** Bir kitap ekleyen, bir kitabın puanını değiştiren ve bir kitabı silen bir istemci çalıştırıyoruz.

Önce `python reset_db.py` ile veritabanını sıfırla ve sunucuyu yeniden başlat. İstemciyi **bir kez** çalıştır.

**Akılda kalsın:** Yeni kitap 74 oldu, 57'nin puanı `3.0` oldu ve 73 silindi. Yanıtlar Hafta 5'teki sunucuyla aynı. Asıl fark bir sonraki adımda.

### 4.3 Sunucuyu yeniden başlat

**Ne yapıyoruz?** Sunucuyu kapatıp açıyoruz, ama veritabanını sıfırlamıyoruz. Sonra kitap listesini istiyoruz.

**Neden?** Haftanın sorusunu sınamak için: Sunucu kapanınca değişiklikler kayboluyor mu?

**Akılda kalsın:**
- Üç değişiklik de duruyor: 74 listede, 57'nin puanı `3.0`, 73 yok.
- Hafta 2'nin Deney 6'sında aynı şeyi yaptığımızda eklenen kitap kaybolmuştu. Hafta 5'teki ek notta da 57'nin puanı her seferinde `0`'a dönüyordu. Artık dönmüyor, çünkü kitaplar sunucunun belleğinde değil, veritabanında.

### 4.4 Başlangıç hâline dönmek

**Ne yapıyoruz?** `python reset_db.py` ile veritabanını sıfırlayıp aynı istemciyi yeniden çalıştırıyoruz.

**Akılda kalsın:**
- Üç kitap başlangıçtaki hâline döndü. Bu sefer sunucuyu yeniden başlatmadık bile; sunucu her istekte veritabanına sorduğu için sıfırlanmış kayıtları hemen gördü.
- Önceki haftalarda başa dönmek kendiliğinden oluyordu. Artık bilerek yapmamız gerekiyor. Gerçek bir uygulamada istediğimiz de bu: Veri, biz silmedikçe kalsın.

**Deney 4'ün özeti:** Bütün kitap işlemleri artık veritabanında. `books` listesi yok. Değişiklikler sunucu yeniden başlayınca kaybolmuyor; başa dönmek için veritabanını bilerek sıfırlıyoruz.

**Şimdi ne yapacağız?** Deney 5'te sunucuda kalan son listeyi, yani `reviews` listesini taşıyacağız.

**Kendine sor:** 4.3'te sunucuyu yeniden başlattıktan sonra 73 numaralı kitap neden geri gelmedi? Onu geri getirmek için ne yapmalısın?

---

## Deney 5: Yorumlar, iki tablo arasındaki ilişki

**Neredeydik?** Kitaplar artık tamamen veritabanında. Yorumlar ise hâlâ `server.py` dosyasındaki `reviews` listesinde.

**Ne yapıyoruz?** Yorumlar için ikinci bir tablo kuruyoruz: `review`. Her yorumu bir kitaba bağlıyoruz.

**Neden?** İki nedeni var. Birincisi, yorumlar da sunucu kapanınca kaybolmasın. İkincisi, Hafta 4'teki ek notta gördüğümüz sorunu çözmek: Bir kitabı silince yorumları listede kalıyordu. O notun sonunda "bu kuralı veritabanının kendisine verebiliriz" demiştik. Şimdi bunu yapıyoruz.

Excel benzetmesini hatırla: `catalog` dosyasına ikinci bir sayfa ekliyoruz.

### 5.1 Yorum tablosu

**Akılda kalsın:**
- `Review` sınıfı da `table=True` ile yazılıyor; yani o da bir tablo tarifi. Deney 1'deki `Book` sınıfı gibi.
- Her yorumun `book_id` sütunu var. Bu sütun bir **yabancı anahtar (foreign key)**: İçindeki her değer, `book` tablosunda gerçekten var olan bir kitabın kimliği olmalı. Yani yorum, kitabına bağlı.
- `ondelete="CASCADE"` kuralı şunu söylüyor: Bir kitap silinince ona bağlı yorumları da sil. *Cascade*, "zincirleme" demek.
- `reset_db.py` de güncelleniyor: Artık iki tabloyu birlikte kuruyor, Ece'nin yorumunu yazıyor ve yorum sayacını da ayarlıyor.

`\d review` çıktısının en altında bu bağı görürsün. Ayrıntıları föyün 5.1 bölümünde.

### 5.2 Yorum işlemlerini taşı

**Akılda kalsın:**
- Fonksiyonları tek tek değiştiriyoruz: önce yorumları okuyan `get_reviews`, sonra yorum ekleyen `create_review`.
- `reviews` listesi siliniyor. Yorumlar artık tablodan okunuyor ve tabloya yazılıyor.
- Bir kitabın yorumlarını bulmak için `for` döngüsü yerine yine `where` kullanıyoruz: "`book_id` değeri bu kitap olan yorumları getir."
- Aynı okurun ikinci yorumunu engellemek için iki koşul yazıyoruz: bu kitap **ve** bu okur. Sonuç varsa `409` dönüyoruz, Hafta 5'teki gibi.
- Yanıt modeli `ReviewPublic`, Hafta 5'teki `ReviewCreate` modelinden türüyor. Onun üç alanını ve ayarlarını alıyor, üstüne `id` ve `book_id` ekliyor. Föy önce `ReviewCreate` modelini gösteriyor; kendi dosyandakiyle karşılaştır.
- `ReviewCreate` modelindeki sıkı ayarlar, istemciden gelen veri için. `ReviewPublic` ise sunucunun veritabanından okuyup geri gönderdiği yorumu hazırlıyor. Bu yüzden o ayarları gevşetiyoruz.
- Model sayesinde her yorumun alanları aynı sırayla geliyor: önce okur, yorum ve puan, sonra kimlik ve kitap kimliği. Hafta 5'te başlangıçtaki yorum kimlikle, sonradan eklenen yorum okurla başlıyordu.
- Fonksiyonun başındaki "kitap var mı?" kontrolü kalıyor. Veritabanı da olmayan bir kitaba yorumu reddeder, ama istemci o zaman anlamlı bir `404` yerine `500` alır.

### 5.3 İstemciyle dene

**Ne yapıyoruz?** 42 numaralı kitaba yorum ekliyoruz, aynı yorumu tekrar deniyoruz, yorumları okuyoruz ve sonra kitabı siliyoruz.

Önce `python reset_db.py` ile sıfırla ve sunucuyu yeniden başlat.

**Akılda kalsın:**
- Can'ın yorumu eklendi; kimliğini yorum sayacı verdi: `2`.
- Aynı yorum ikinci kez `409` aldı.
- Kitap silindikten sonra yorumlarını isteyince `404` geldi. Ama bu yanıt yalnızca kitabın olmadığını söylüyor. Yorumlara ne olduğunu söylemiyor.

### 5.4 Yorumlara ne oldu?

**Ne yapıyoruz?** Yorum tablosuna psql ile bakıyoruz. Sonra olmayan bir kitaba psql ile yorum eklemeyi deniyoruz.

**Neden?** API bize yalnızca `404` dedi. Yorumların gerçekten silinip silinmediğini veritabanının içinden görmek istiyoruz.

**Akılda kalsın:**
- İki yorum da silinmiş. Bizim `delete_book` fonksiyonumuz yorumlara hiç dokunmadı. Onları `ondelete="CASCADE"` kuralıyla veritabanı kendisi sildi.
- Ters yön de korunuyor: Olmayan 999 numaralı kitaba yorum eklemek istedik; veritabanı reddetti. psql gibi sunucumuzu kullanmayan bir program bile bu kuralı aşamıyor.

Denemeden sonra `python reset_db.py` ile sıfırla.

**Bir kuralı nereye yazmalıyım?** Hafta 5'te iki yer bulmuştuk. Artık üç yer var:
- **İstek modeli ve parametre:** Değerin kendisine bakan kurallar. Örneğin boş ad ya da aralık dışı puan. FastAPI fonksiyondan önce kontrol eder ve `422` döner.
- **Fonksiyonun içi:** Veriye bakmayı gerektiren kurallar. Kitap var mı, bu okur daha önce yorum yazmış mı? Fonksiyonumuz `404` ya da `409` döner.
- **Tablo modeli:** Kayıtlar arasındaki bağ: `primary_key`, `foreign_key` ve `ondelete`. Veritabanı her yazmada kontrol eder. Kurala uymayan kayıt yazılmaz; sunucu yakalamazsa istemci `500` alır.

Veritabanındaki kurallar son güvencemiz. Her yerin kodu föyün 5.4 bölümünde.

**Deney 5'in özeti:** Yorumlar ikinci bir tabloda. Yabancı anahtar her yorumu kitabına bağlıyor. Kitap silinince yorumlarını veritabanı siliyor; bunu bir kez tabloya yazdık, her silmede kodumuzun hatırlaması gerekmiyor.

**Şimdi ne yapacağız?** Sunucu artık tamamen veritabanında. Deney 6 ödev: SQLModel'in bizim yerimize yazdığı SQL komutlarını göreceğiz.

**Kendine sor:** 42 numaralı kitap silinince yorumlarını kim sildi? Hafta 4'teki sunucuda aynı durumda ne oluyordu?

---

## Deney 6: SQLModel'in yazdığı SQL komutlarını görmek (ödev)

**Neredeydik?** Sunucu bütün işlerini veritabanında yapıyor. Ama biz hiç SQL yazmadık; yalnızca `reset_db.py` içinde bir satır vardı. Peki veritabanına ne gidiyor?

**Ne yapıyoruz?** Motorun veritabanına gönderdiği her komutu terminalde görünür yapıyoruz. Sonra Deney 4.2'deki istemciyi çalıştırıyoruz: yeni kitap, puan değiştirme, silme. Her isteğin komutlarını, onu karşılayan sunucu fonksiyonunun satırlarıyla eşleştiriyoruz.

**Neden?** SQLModel'in bizim için ne yaptığını görmek için. Bir hata çıktığında da bu komutlara bakmak işimize yarayacak.

### 6.1 Komutları görünür yap

**Akılda kalsın:**
- `database.py` dosyasında motoru oluşturan satıra `echo=True` ekliyoruz.
- Bu bir kod değişikliği. Sunucu yeniden başlamadan ayar çalışmaz.

### 6.2 İstemciyi hazırla

**Akılda kalsın:**
- `client.py` 5.3'te yorum istemcisi olmuştu. Deney 4.2'deki istemciyi yeniden yapıştırıyoruz.
- `reset_db.py` de aynı motoru kullanıyor; o da terminale SQL yazar. Onlara bakmamız gerekmiyor.
- Komutlar istemcinin değil, sunucunun terminalinde çıkıyor. Her isteğin komutları, o isteğin `INFO` satırının hemen üstünde.
- İlk istekte en üstte üç komut daha var, örneğin `select pg_catalog.version()`. Motor ilk bağlanırken PostgreSQL'i tanıyor; bizim kodumuzla ilgisi yok.

### 6.3 `create_book` hangi komutları gönderdi?

**Ne yapıyoruz?** Föyde `create_book` fonksiyonunun tamamı ve terminaldeki komutlar var. Komutları sırayla okuyup her birini, onu isteyen Python satırıyla eşleştiriyoruz.

**Akılda kalsın:**
- Bir komutu hangi satırın istediği ile ne zaman gönderildiği ayrı şeyler.
- Deney 2'deki sepet benzetmesi burada görünüyor: `session.add` kitabı sepete koyar ve hiçbir komut göndermez. `session.commit` çalışınca sepet kasadan geçer: Önce bekleyen `INSERT`, sonra `COMMIT` gider.
- `BEGIN` hiçbir satırdan gelmiyor. SQLModel ilk komuttan önce kendiliğinden bir iş başlatıyor; yanındaki `(implicit)` bunu söylüyor.
- `INSERT` komutunda `id` sütunu yok. Kimliği veritabanı veriyor; `RETURNING book.id` onu geri gönderiyor.
- Değerler komutun içine yazılmıyor, bir alt satırda ayrı gönderiliyor.
- `session.refresh` bir `SELECT` gönderiyor. Sondaki `ROLLBACK` bir hata değil: Yalnızca okuma yapılan iş kapanıyor, veritabanında bir şey değişmiyor.

### 6.4 Soru: `PATCH` ve `DELETE` hangi komutları gönderdi?

**Ne yapıyoruz?** Föyde `update_book` ve `delete_book` fonksiyonları ayrı ayrı, terminaldeki komutlar da tam hâliyle var. Her komutun yanına onu isteyen Python satırını sen yazıyorsun.

İpucu: 6.3'teki kuralı hatırla. Değişikliği isteyen satır komutu hemen göndermez.

Cevaplar föyün 9.1 bölümünün sonunda. Bitirince `echo=True` ayarını kaldır.

**Kısaca:** SQLModel, oturumdaki her işi SQL'e çeviriyor. Okuma satırları (`session.get`, `session.refresh`) hemen bir `SELECT` gönderiyor. Değişiklik satırları (`session.add`, `sqlmodel_update`, `session.delete`) bekliyor; `commit` ile `INSERT`, `UPDATE` ya da `DELETE` olarak gidiyor. Bu yüzden tek bir HTTP isteği birden çok SQL komutu gönderebiliyor.

---

## Bir soru: Sunucuyu ne zaman yeniden başlatmak gerekir?

**Neredeydik?** Bu hafta iki tür değişiklik yaptık. Kodu değiştirdik: `server.py` ve `database.py`. Veriyi de değiştirdik: `reset_db.py` ve psql.

**Soru:** Hangisinden sonra sunucuyu yeniden başlatmak gerekir? `--reload` ile başlatsaydık ne değişirdi?

**Kısa cevap:**
- Kod değişince evet, çünkü sunucu kodu yalnızca başlarken okur.
- Veri değişince hayır, çünkü sunucu her istekte veritabanına soruyor.
- `--reload`, kod değişince yeniden başlatmayı bizim yerimize yapar. Ama veriyle ilgili hiçbir şey yapmaz; tablo kurmak için yine `reset_db.py` gerekir.

Ayrıntılar `11_Supplement_Reload.md` ek notunda.

---

## 7. Bu haftanın sonundaki dosyalar

Föyün 7. bölümünde üç dosyanın son hâli var: `database.py`, `reset_db.py` ve `server.py`. Kendi dosyalarını bunlarla karşılaştır. Hafta 7'ye bu dosyalarla başlayacağız. `try_db.py` yalnızca Deney 2 içindi; silebilirsin.

---

## 8. Ödev

**Neredeydik?** Sunucu tamamen veritabanına taşındı.

**Ne yapıyoruz?** Üç küçük iş:
- **8.1:** `README.md` belgesine veritabanını çalıştırma adımlarını ekliyoruz. Projeni yeni bir bilgisayarda çalıştıracak biri artık önce veritabanını hazırlamalı.
- **8.2:** Daha önce yazdığın tek yorumu okuma ve silme işlemlerini veritabanına taşıyorsun. İpucu: `session.get` yalnızca kimliğe bakar; yorumun yoldaki kitaba ait olup olmadığını ayrıca kontrol etmelisin.
- **8.3:** Kitaplara sayfa sayısı alanı ekliyorsun. İpucu: Python sınıfını değiştirmek tabloyu kendiliğinden değiştirmez. `500` alırsan şunu düşün: Tablo hangi programla kuruluyordu?

**Neden?** Bu hafta öğrendiklerini kendi başına kullanmak için. 8.3, özellikle Python'daki tarif ile veritabanındaki tablonun ayrı şeyler olduğunu gösteriyor.

Cevaplar `09_Supplement_Exercise_8_2_Answer.md` ve `10_Supplement_Exercise_8_3_Answer.md` ek notlarında. Önce kendin dene.

---

## 9. Haftanın sonu

Föyün 9. bölümünde yedi soru var. Cevaplamadan önce haftanın sorusuna dön: **Bir kitap Python kodunda, veritabanında ve API yanıtında nasıl görünür; sunucu kapanınca neden kaybolmaz?**

Kısa cevap şu:
- **Python kodunda** bir `Book` nesnesi.
- **Veritabanında** `book` tablosunda bir satır.
- **API yanıtında** `BookPublic` modelinin hazırladığı bir JSON.

Kitap kaybolmuyor, çünkü artık sunucunun belleğinde değil, sunucudan ayrı çalışan veritabanında duruyor. Başa dönmek istersek bunu `reset_db.py` ile bilerek yapıyoruz.

Hafta 7'de bu sunucu için otomatik testler yazacağız. Her deneyde çıktıyı gözle karşılaştırmak yerine, kontrolü testler yapacak.
