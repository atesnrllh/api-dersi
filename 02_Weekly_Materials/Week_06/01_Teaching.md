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
