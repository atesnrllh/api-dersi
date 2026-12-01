# Hafta 06 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) bölüm bölüm, bir öğretmenin anlatacağı gibi anlatır. Kısa cümlelerle yazıldı; sesli okumaya uygundur. Her bölümü föydeki aynı bölümle birlikte oku.

---

## Bölüm 0: Veri nerede duruyor?

### Şimdiye kadar ne yaptık?

Hafta 2'den beri kitaplarımız `server.py` dosyasındaki `books` listesinde duruyor. Yorumlar da `reviews` listesinde.

Bu listeler bize üç kez sorun çıkardı. Kısaca hatırlayalım.

**Birinci sorun, Hafta 2'de.** Deney 6'da yeni bir kitap ekledik. Sonra sunucuyu yeniden başlattık. Kitap kayboldu.

Neden? Liste, çalışan sunucunun **belleğinde** duruyordu. Bellek, bir programın çalışırken kullandığı geçici alandır. Program kapanınca bu alan boşalır. Sunucu yeniden başlayınca liste, `server.py` dosyasında nasıl yazılıysa o hâliyle yeniden oluşur. Bizim eklediğimiz kitap dosyada yazılı değildi, bu yüzden geri gelmedi.

**İkinci sorun, Hafta 4'teki ek notta.** Bir kitabı sildik. Ama o kitabın yorumları `reviews` listesinde kaldı. Kitap yoktu, yorumları hâlâ okunabiliyordu. Kitap ile yorumları arasındaki bağı korumak tamamen bize kalmıştı. Kod yazmayı unutursak bağ bozuluyordu.

**Üçüncü sorun, Hafta 5'teki ek notta.** 57 numaralı kitabın puanını `PATCH` ile değiştirdik. Değişiklik çalıştı. Ama sunucu her yeniden başladığında puan yine 0 oldu. Yine aynı neden: Değişiklik bellekteydi, dosyada değildi.

### Bu hafta ne değişiyor?

Bu hafta kitapları ve yorumları bir **veritabanında (database)** saklayacağız.

Veritabanı, veriyi kendi dosyalarında tutan **ayrı bir programdır**. Bu cümledeki önemli kelime "ayrı". Bizim sunucumuz kapansa da veritabanı çalışmaya devam eder. Veri de onun dosyalarında durur.

Bir benzetme yapalım. Şimdiye kadar sunucumuz verileri bir tahtaya yazıyordu. Ders bitince tahta silindi. Veritabanı ise dolapta duran bir defter gibi. Sunucu her istekte deftere bakıyor. Sunucu kapansa da defter dolapta duruyor.

Biz **PostgreSQL** adlı veritabanını kullanacağız. Python kodumuz ile veritabanı arasındaki işi de **SQLModel** adlı kütüphane yapacak. Yani Python'da yazdığımızı veritabanının anlayacağı dile çevirecek.

### Dışarıdan bir şey değişmiyor

Bu hafta API'nin dışı hiç değişmeyecek. İstemci aynı istekleri gönderecek, sunucu da aynı yanıtları döndürecek. Değişen tek şey, verinin durduğu yer.

Bu önemli bir fikir. İstemci, verinin listede mi veritabanında mı durduğunu bilmez. Onun gördüğü yalnızca istek ve yanıttır. Hafta 4'te `response_model` ile yanıtın biçimini sabitlemiştik. Bu sayede içeriyi değiştirsek de dışarısı aynı kalabiliyor.

### Haftanın sorusu

Haftanın sonunda şu soruya cevap verebileceksin: **Bir kitap Python kodunda, veritabanında ve API yanıtında nasıl görünür? Sunucu kapanınca neden kaybolmaz?**

Yani aynı kitabı üç yerde göreceğiz:

- **Python kodunda** bir nesne olarak: `Book(...)`.
- **Veritabanında** bir tablonun satırı olarak.
- **API yanıtında** bir JSON olarak. Bunu zaten biliyoruz.

### Haftanın planı

Bu hafta altı deney var:

- **Deney 1:** Bir Python sınıfından veritabanı tablosu oluşturacağız ve kitapları tabloya yazacağız.
- **Deney 2:** Küçük bir Python programından kayıt ekleyip okuyacağız.
- **Deney 3:** Sunucunun okuma işlemlerini veritabanına taşıyacağız.
- **Deney 4:** Yazma işlemlerini taşıyacağız. Sunucu yeniden başlayınca kayıtların durduğunu göreceğiz.
- **Deney 5:** Yorumları ikinci bir tabloya taşıyıp iki tabloyu birbirine bağlayacağız.
- **Deney 6:** Bu bir ödev. SQLModel'in veritabanına gönderdiği komutları göreceğiz.

Sıraya dikkat et. Önce sunucuya hiç dokunmadan veritabanını tanıyoruz; Deney 1 ve 2 bunun için. Sonra sunucuyu adım adım taşıyoruz: önce okuma, sonra yazma, en son yorumlar.

### 0.1 Başlangıç dosyaları

Hafta 5'in sonundaki dosyalarla başlıyoruz.

`server.py` dosyası, Hafta 5 föyünün 7. bölümündeki son hâliyle olmalı. Yani alan kurallarının ve `Path(gt=0)` kuralının eklendiği sunucu. Kendi dosyandan emin değilsen bu haftanın [başlangıç dosyasını](Starting_Code/server.py) kullan. Föydeki çıktılar o dosyayla alındı.

`client.py` dosyasını yine her deneyde baştan yazacağız.

Bu hafta aynı klasöre üç yeni dosya ekleyeceğiz:

- **`database.py`:** Veritabanıyla ilgili kod burada duracak. Veritabanının adresi ve tablonun tanımı burada olacak.
- **`reset_db.py`:** Veritabanını başlangıç hâline getiren program. Bunu sık sık çalıştıracağız.
- **`try_db.py`:** Yalnızca Deney 2'de, veritabanını denemek için kullanacağımız küçük bir program.

`reset_db.py` dosyasının neden gerektiğini şimdiden düşün. Önceki haftalarda başlangıç hâline dönmek için sunucuyu yeniden başlatmak yetiyordu. Bu hafta yetmeyecek. Çünkü artık verimiz sunucu kapanınca silinmiyor. İstediğimiz zaman başa dönebilmek için ayrı bir programa ihtiyacımız var.

**Kendine sor:** Bu hafta sunucuyu yeniden başlatmak, kitapları neden başlangıç hâline döndürmeyecek?

### 0.2 Kurulum, birinci kısım: PostgreSQL'i başlat

Kurulumun adımları föyde değil, [kurulum ek notunda](03_Supplement_Setup.md). Föyün 0.2 bölümü yalnızca oraya yönlendiriyor. Ben de burada o adımları anlatıyorum.

#### Neden Docker?

PostgreSQL'i bilgisayarına doğrudan kurabilirdik. Ama kurulum her işletim sisteminde farklıdır. Ayarlar da kişiden kişiye değişir. Sınıfta herkesin veritabanı başka türlü çalışırsa, çıkan hataları çözmek çok zorlaşır.

Bu yüzden **Docker** kullanıyoruz. Docker, bir programı çalışması için gereken her şeyle birlikte paketlenmiş hâlde çalıştırır. Böylece herkesin veritabanı aynı sürümle, aynı ayarlarla çalışır.

Önce Docker'ın hazır olup olmadığına bakalım:

```bash
docker --version
```

Çıktı `Docker version` ile başlamalı. `command not found` gibi bir hata alırsan Docker kurulu değildir.

Windows'ta Docker'ı **Docker Desktop** uygulamasıyla kuracaksın. Komutları Hafta 1'deki gibi WSL terminaline yazıyoruz; satırın başında `/mnt/c/...$` görünmeli. Docker Desktop'ı kurmanın ve WSL'e bağlamanın adımları [kurulum ek notunun](03_Supplement_Setup.md) ilk bölümünde.

Windows'ta bir şeyi unutma: Docker komutları yalnızca Docker Desktop açıkken çalışır. Bilgisayarı yeniden başlattıktan sonra önce Docker Desktop'ı aç.

#### İmaj ve kapsayıcı

Komutu yazmadan önce iki kavramı tanıyalım.

**İmaj (image):** Bir programın paketlenmiş hâli. Değişmez; bir kalıp gibidir. Bizim imajımız `postgres:16`, yani PostgreSQL'in 16. sürümü.

**Kapsayıcı (container):** O kalıptan başlatılmış, çalışan bir kopya. Kendi dosyaları vardır. Kitaplarımız da bu dosyalarda duracak. Bizim kapsayıcımızın adı `book-db` olacak.

Bir benzetme: İmaj bir kek kalıbı, kapsayıcı o kalıptan çıkan kek. Aynı kalıptan birçok kek çıkabilir. Her birinin içi ayrıdır.

#### PostgreSQL'i başlatan komut

Şimdi PostgreSQL'i başlatıyoruz. Bu komutu yalnızca **bir kez** çalıştıracaksın:

```bash
docker run --name book-db -e POSTGRES_USER=student -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=catalog -p 5432:5432 -d postgres:16
```

Uzun görünüyor. Parça parça okuyalım.

- **`docker run`:** Bir imajdan yeni bir kapsayıcı oluşturur ve başlatır.
- **`--name book-db`:** Kapsayıcıya bir ad verir. Sonraki komutlarda kapsayıcıyı bu adla çağıracağız.
- **`-e POSTGRES_USER=student`:** Veritabanına bağlanacak kullanıcının adı. `-e`, kapsayıcıya bir ayar verir.
- **`-e POSTGRES_PASSWORD=secret`:** Bu kullanıcının parolası.
- **`-e POSTGRES_DB=catalog`:** Oluşturulacak veritabanının adı.
- **`-p 5432:5432`:** Port yönlendirmesi. Bunu biraz aşağıda ayrıca anlatacağım.
- **`-d`:** Kapsayıcıyı arka planda çalıştırır. Böylece terminal serbest kalır ve başka komut yazabilirsin.
- **`postgres:16`:** Kullanılacak imaj. İlk seferde internetten indirilir. Bu yüzden ilk çalıştırma biraz sürebilir.

Üç `-e` ayarını aklında tut: kullanıcı adı `student`, parola `secret`, veritabanının adı `catalog`. Deney 1'de Python'dan veritabanına bağlanırken bu üç bilgiyi tekrar kullanacağız.

#### Port yönlendirmesi: `-p 5432:5432`

Hafta 1'de portu görmüştük. Port, bir programa bağlanmak için kullanılan numaralı bağlantı noktasıdır. Sunucumuz 8000 numaralı portu dinliyor. PostgreSQL ise 5432 numaralı portu dinler.

Ama PostgreSQL kapsayıcının içinde çalışıyor. Kapsayıcı, bilgisayarının içinde kendi küçük dünyası gibidir. Dışarıdan ona ulaşmak için bir kapı açmamız gerekir. `-p` bu kapıyı açar.

`-p 5432:5432` iki sayıdan oluşuyor. Soldaki sayı bilgisayarının portu, sağdaki sayı kapsayıcının portu. Yani: "Bilgisayarımın 5432 numaralı portuna gelen bağlantıları, kapsayıcının 5432 numaralı portuna ilet."

Bir apartman düşün. Kapsayıcı bir daire, PostgreSQL de o dairede oturan kişi. `-p`, apartmanın dış kapısındaki zile, o dairenin numarasını bağlar. Dışarıdan 5432 numaralı zile basan, doğrudan PostgreSQL'e ulaşır.

#### Kapsayıcı çalışıyor mu?

Kontrol edelim:

```bash
docker ps
```

`docker ps`, çalışan kapsayıcıları listeler. Çıktı şuna benzer:

```text
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS                                         NAMES
5192bca99158   postgres:16   "docker-entrypoint.s…"   2 minutes ago   Up 2 minutes   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   book-db
```

Her satır bir kapsayıcı. Bizim için önemli üç sütun var:

- **`NAMES`:** Kapsayıcının adı: `book-db`. `--name` ile biz verdik.
- **`STATUS`:** `Up 2 minutes`. *Up*, "çalışıyor" demek; iki dakikadır açık.
- **`PORTS`:** `0.0.0.0:5432->5432/tcp`. Bu, `-p 5432:5432` ayarının kendisi: Bilgisayarın 5432 numaralı portu, oktaki gibi kapsayıcının 5432 numaralı portuna gidiyor.

`CONTAINER ID` sütunundaki kimlik Docker'ın verdiği bir numara; sende farklı olacak.

#### Bilgisayarı kapatıp açınca

Bilgisayarını kapatıp açtığında kapsayıcı da durur. O zaman yukarıdaki uzun `docker run` komutunu değil, şunu çalıştır:

```bash
docker start book-db
```

İkisinin farkı önemli:

- **`docker run`** her çalıştığında yeni bir kapsayıcı oluşturmaya çalışır. İkinci kez çalıştırırsan hata alırsın, çünkü `book-db` adında bir kapsayıcı zaten var.
- **`docker start`** ise var olan kapsayıcıyı, içindeki veriyle birlikte yeniden başlatır.

`docker run` komutunu ikinci kez çalıştırınca gelen hata şöyle:

```text
docker: Error response from daemon: Conflict. The container name "/book-db" is already in use by container "5192bca9...". You have to remove (or rename) that container to be able to reuse that name.
```

*Conflict*, "çakışma" demek: `book-db` adı zaten kullanılıyor. Bu hata bir şeyin bozulduğunu göstermez. Kapsayıcın yerinde duruyor; `docker ps` ile bakabilirsin.

Yani kitapların kapsayıcı durunca silinmez. Kapsayıcı yeniden başlayınca hepsi yerinde olur. Bu haftanın konusu da tam olarak bu.

Bilgisayarı kapatıp açınca yapacağın adımlar ve sık görülen hatalar [yeniden başlatma ek notunda](04_Supplement_Restart.md). 5432 numaralı port başka bir program tarafından kullanılıyorsa ne yapacağın da [kurulum ek notunda](03_Supplement_Setup.md) yazıyor.

#### Parola neden kodun içinde?

`student` ve `secret`, yalnızca kendi bilgisayarındaki bu deneme veritabanı için. Gerçek bir uygulamada parola kodun içine yazılmaz. Kodu gören herkes parolayı da görürdü. Çalışma ayarlarını koddan ayırmayı Hafta 11'de göreceğiz.

**Kendine sor:** Bilgisayarını yeniden başlattıktan sonra `docker run` komutunu tekrar çalıştırırsan ne olur? Onun yerine hangi komutu çalıştırmalısın?

### 0.2 Kurulum, ikinci kısım: Paketleri kur

PostgreSQL artık çalışıyor. Şimdi Python tarafını hazırlayacağız. Python'un PostgreSQL ile konuşabilmesi için iki yeni pakete ihtiyacımız var.

#### Hangi paket ne yapıyor?

İsteğin yolunu baştan sona düşünelim. Bizim kodumuz bir kitabı kaydetmek istiyor. Bu istek veritabanına şöyle ulaşacak:

**Bizim kodumuz → SQLModel → psycopg → PostgreSQL**

**SQLModel**, bu zincirin bize en yakın halkası. Python sınıflarımızı veritabanı tablolarına bağlar. Kayıt eklemeyi, okumayı, değiştirmeyi ve silmeyi Python koduyla yapmamızı sağlar. Yani biz Python yazarız, SQLModel onu veritabanının anlayacağı dile çevirir.

SQLModel iki kütüphanenin üzerine kurulu. Birincisi **Pydantic**. Onu Hafta 2'den beri tanıyoruz: `BaseModel` ile yazdığımız modeller Pydantic'in. İkincisi **SQLAlchemy**. O da Python'da veritabanlarıyla çalışmak için kullanılan büyük bir kütüphane. SQLModel bu ikisini birleştiriyor. Bu yüzden SQLModel'de yazacağımız sınıflar, tanıdığımız Pydantic modellerine çok benzeyecek.

**psycopg** ise zincirin veritabanına en yakın halkası. Python ile PostgreSQL arasındaki bağlantıyı kurar. Bu tür programlara **sürücü (driver)** denir.

Bir benzetme: Yazıcıyı bilgisayara bağladığında bir sürücü kurarsın. Word belgeyi yazdırmak ister, ama yazıcıyla nasıl konuşulacağını sürücü bilir. Burada da SQLModel ne yapılacağını söyler, psycopg da bunu PostgreSQL'e iletir.

#### Kurulum komutu

Hafta 1'de FastAPI, Uvicorn ve HTTPX'i projenin `api-env` ortamına kurmuştuk. İki yeni paketi de aynı biçimde kuruyoruz:

```bash
uv pip install --python api-env/bin/python sqlmodel "psycopg[binary]"
```

Hafta 1'deki gibi `--python api-env/bin/python`, "bu paketleri projemizin `api-env` ortamına kur" demek. Komutu proje klasöründe, yani `api-env` klasörünün bulunduğu yerde çalıştır.

`psycopg[binary]` yazımındaki köşeli parantez, paketin ek bir parçasını ister. *Binary*, "kurulmaya hazır" hâli demek. Bu parça olmadan psycopg, PostgreSQL'in bazı dosyalarını bilgisayarında ayrıca arar. Hazır hâli bu dosyaları kendisi getirir. Paketin adını tırnak içine aldık, çünkü bazı terminaller köşeli parantezi özel bir işaret sayar. Tırnak, "bunu olduğu gibi al" demek.

#### Kurulumu kontrol et

Önce sanal ortamın etkin olduğundan emin ol. Hafta 1'deki gibi:

```bash
source api-env/bin/activate
```

Satırın başında `(api-env)` görünmeli. Şimdi kontrol et:

```bash
python -c "import sqlmodel; print(sqlmodel.__version__)"
```

`python -c`, tırnak içindeki Python kodunu bir dosyaya yazmadan çalıştırır. Bu kod SQLModel'i içe aktarıyor ve sürümünü yazıyor.

Çıktı `0.0.21` ya da daha yeni bir sürüm olmalı. Örneğin `0.0.48` ya da `0.0.49`. Föydeki çıktılar SQLModel 0.0.48 ve PostgreSQL 16 ile alındı.

`ModuleNotFoundError: No module named 'sqlmodel'` hatası alırsan iki olasılık var. Ya sanal ortam etkin değil, yani `python` komutu başka bir Python'u çalıştırıyor. Ya da paket başka bir ortama kuruldu. Satırın başında `(api-env)` yazısını kontrol et.

#### Bu haftanın önemli farkı

Önceki haftalarda föydeki çıktıların aynısını görmek için sunucuyu yeniden başlatıyorduk. Sunucu, kitapları `server.py` dosyasındaki hâline döndürüyordu.

Bu hafta artık öyle olmayacak. Sunucuyu yeniden başlatmak kitapları başlangıç hâline döndürmez. Haftanın bütün konusu da zaten bu.

Bu yüzden föyde "veritabanını sıfırla" adımını göreceksin. O zaman şu komutu çalıştıracaksın:

```bash
python reset_db.py
```

Bu programı Deney 1'de birlikte yazacağız.

**Kendine sor:** Bizim kodumuz bir kitabı kaydetmek istediğinde, istek PostgreSQL'e ulaşana kadar hangi iki paketten geçiyor? Her birinin görevi ne?

---

## Deney 1: İlk tablo, Python sınıfından veritabanına

Bu deneyin amacı, kitapları saklayacak tabloyu bir Python sınıfıyla tanımlamak. Sonra tabloyu oluşturacağız ve başlangıçtaki üç kitabı tabloya yazacağız.

Bu deneyde `server.py` dosyasına hiç dokunmuyoruz. Veritabanıyla ilgili bütün kodu ayrı bir dosyada topluyoruz.

### 1.1 `database.py`: tablonun modeli

#### Tablo nedir?

Önce tablonun ne olduğunu düşünelim. Bir Excel sayfası gibi düşünebilirsin. Sütunların başında adlar var: kimlik, ad, yazar, ödünç durumu. Her satır da bir kitap.

Veritabanında da durum aynı. Her sütunun bir adı ve bir türü var. Her satıra **kayıt (record)** diyoruz. Bir kitap, tabloda bir kayıttır.

Hafta 5'e kadar kitaplarımız bir Python listesindeydi. Listenin her elemanı bir sözlüktü. Sözlüğün anahtarları, yani `id`, `title`, `author`, bu hafta tablonun sütunları olacak.

#### Dosyanın başı

`server.py` ile aynı klasörde `database.py` adlı yeni bir dosya açıyoruz. İlk üç satır içe aktarma satırları.

`Column` ve `JSONB`, `sqlalchemy` paketinden geliyor. Bu paketi biz ayrıca kurmadık. Kurulumda gördüğümüz gibi, SQLModel SQLAlchemy'nin üzerine kurulu. SQLModel'i kurunca SQLAlchemy de onunla birlikte geldi.

`Field`, `SQLModel` ve `create_engine` ise SQLModel'den geliyor.

#### Veritabanının adresi

Sonra şu satır var:

```python
DATABASE_URL = "postgresql+psycopg://student:secret@localhost:5432/catalog"
```

Bu, veritabanının adresi. Bir web adresine benziyor, değil mi? Parça parça okuyalım. Parçaların hepsini kurulumdaki `docker run` komutundan tanıyorsun.

`postgresql+psycopg`: Veritabanının türü PostgreSQL. Ona bağlanırken psycopg sürücüsünü kullan.

`student:secret`: Kullanıcı adı `student`, parola `secret`. Bunları `docker run` komutunda `POSTGRES_USER` ve `POSTGRES_PASSWORD` ile vermiştik.

`localhost:5432`: Veritabanı bu bilgisayarda, 5432 numaralı portta. Hafta 1'den hatırla: `localhost`, "bu bilgisayar" demek. 5432 de `-p 5432:5432` ile açtığımız port.

`catalog`: Veritabanının adı. Onu da `POSTGRES_DB` ile vermiştik.

Yani bu satır, "PostgreSQL'e psycopg ile bağlan; bu bilgisayarın 5432 numaralı portuna git; `student` kullanıcısıyla gir ve `catalog` veritabanını aç" diyor.

#### Motor: `engine`

```python
engine = create_engine(DATABASE_URL)
```

Bu satır bir **motor (engine)** oluşturuyor. Motor, veritabanına giden bağlantıları yönetir. Kodumuzun geri kalanı veritabanına hep bu motor üzerinden ulaşacak.

Önemli bir ayrıntı: Bu satır bağlantıyı hemen kurmaz. Motor yalnızca adresi aklında tutar. Bağlantıyı, veritabanıyla ilk işlem yapıldığında kurar.

Bunun bir sonucu var. Docker'daki PostgreSQL kapalıysa bu satır hata vermez. Hata, veritabanına ilk kez bir şey sorduğumuzda çıkar.

#### `Book` sınıfı

Şimdi dosyanın asıl kısmı:

```python
class Book(SQLModel, table=True):
```

Bu sınıf, Hafta 2'den beri yazdığımız Pydantic modellerine çok benziyor. Farkı iki yerde.

Birincisi, `BaseModel` yerine `SQLModel` sınıfından türüyor.

İkincisi, `table=True` yazıyor. Bu, "bu sınıf bir tablo tanımlıyor" demek. Tablonun adı sınıfın adından geliyor: Küçük harfle `book`.

Sınıftaki her alan, tabloda bir sütun olacak. Her `Book` nesnesi de tabloda bir kayıt.

#### `id`: birincil anahtar

```python
id: int | None = Field(default=None, primary_key=True)
```

`primary_key=True`, `id` sütununun bu tablonun **birincil anahtarı (primary key)** olduğunu söylüyor.

Birincil anahtar, her kaydı tek başına tanıtan sütundur. Tabloda iki kaydın kimliği aynı olamaz. Bir okulda öğrenci numarası gibi düşün. İki öğrencinin adı aynı olabilir, ama numarası aynı olamaz.

Hafta 3'te `GET /books/{book_id}` yolunu yazarken kitabı kimliğiyle bulmuştuk. O kimlik, bu hafta tablonun birincil anahtarı oluyor.

Peki türü neden `int | None`, varsayılan değeri neden `None`? Kitabın kimliği boş olabilir mi? Bunun cevabını Deney 2'de, ilk kaydı eklerken göreceğiz. Şimdilik bir ipucu: Yeni bir kitabın kimliğini biz vermeyeceğiz.

#### `title` ve `available`

```python
title: str
available: bool
```

Bu ikisi bildiğin alanlar. Türlerinde `None` yok. Bu yüzden SQLModel bu sütunları zorunlu yapar: Tabloda bu hücreler boş kalamaz. Bunu 1.3'te tablonun yapısına bakınca kendi gözünle göreceksin.

#### `author` ve `tags`: bir hücrede JSON

```python
author: dict = Field(sa_column=Column(JSONB, nullable=False))
tags: list[str] = Field(sa_column=Column(JSONB, nullable=False))
```

Bu iki satır en yabancı görünenler. Kısaca söyleyeyim: Yazar ve etiketler, tablonun tek bir hücresinde JSON olarak saklanıyor.

Neden böyle bir şeye ihtiyaç var? Tablonun her hücresine normalde tek bir değer yazılır. Bir sayı, bir metin ya da doğru-yanlış. Ama yazar tek bir değer değil. Hafta 2'den hatırla: Yazar, `first_name` ve `last_name` alanları olan bir nesne. Etiketler de bir liste.

PostgreSQL'in bunun için bir türü var: **JSONB**. JSONB türündeki bir hücreye bir JSON değeri, yani bir nesne ya da bir liste, olduğu gibi yazılabilir.

SQLModel'in kendisi JSONB türünü bilmiyor. Bu yüzden sütunu doğrudan SQLAlchemy ile tanımlıyoruz. `sa_column` bunu sağlıyor. Adındaki `sa`, SQLAlchemy'nin kısaltması. `Column(JSONB, nullable=False)` da "JSONB türünde bir sütun; boş bırakılamaz" demek. `nullable`, "boş olabilir mi?" sorusunun cevabı. `False` diyerek "hayır" diyoruz.

Bir şeye daha dikkat et: `author` alanının türü `Author` değil, `dict`. Tablo, yazarın içinde hangi alanların olduğunu bilmiyor. Yalnızca bir JSON nesnesi saklıyor. Yazarın doğru biçimde gelip gelmediğini yine `server.py` dosyasındaki `Author` ve `BookCreate` modelleri kontrol edecek.

Bu iki alanı başka yollarla da saklayabilirdik. Örneğin yazarlar için ayrı bir tablo açabilirdik. Seçenekleri `05_Supplement_JSONB_Columns.md` ek notunda bulabilirsin. Bu hafta en basit yolu seçtik.

#### `rating` ve `internal_note`: boş olabilir

```python
rating: float | None = None
internal_note: str | None = None
```

Bu iki alanın türünde `None` var ve varsayılan değerleri `None`. Bu yüzden tablodaki bu hücreler boş kalabilir.

Hafta 5'teki üç kitabı hatırla. İlk kitabın puanı `None` idi. İç not da yalnızca ilk kitapta vardı. Öteki iki kitapta bu hücre boş kalacak.

`internal_note` sütunu tabloda duruyor, ama istemciye gitmeyecek. Hafta 4'te gördüğümüz gibi bunu yanıt modeli sağlıyor. `BookPublic` modelinde `internal_note` alanı yok; bu yüzden yanıta da girmiyor.

#### İki farklı `Field`

Bu dosyada `Field` yazıyoruz. `server.py` dosyasında da `Field` var. İkisi aynı şey mi? Hayır.

`server.py` dosyasındaki `Field`, Pydantic'in. Gelen değere kural koyar. Örneğin `min_length=1` ile boş adı reddeder.

`database.py` dosyasındaki `Field` ise SQLModel'in. Tablonun sütununu tanımlar. Örneğin `primary_key=True` ile birincil anahtarı belirler.

Adları aynı, görevleri farklı. Veritabanı kodunu ayrı bir dosyaya koymamızın bir nedeni de bu karışıklığı önlemek.

#### Kurallar nerede?

`Book` modelinde `min_length` ya da `ge` gibi kurallar yok. Peki boş adlı bir kitap tabloya yazılabilir mi?

İstemciden gelen her değer yine önce `BookCreate` ve `BookUpdate` modellerinden geçecek. Kuralları onlar kontrol ediyor. `Book` modeli yalnızca verinin tabloda nasıl saklanacağını anlatıyor.

Yani görevler bölündü. Pydantic modelleri kapıdaki görevli gibi gelen veriyi kontrol ediyor. `Book` modeli de rafın düzenini anlatıyor.

#### Özet

`database.py` dosyasında üç şey var. Veritabanının adresi, bağlantıları yönetecek motor ve tablonun modeli. Dosyayı yazdık, ama henüz hiçbir şey çalıştırmadık. Tablo da daha oluşmadı. Tabloyu 1.2'de, `reset_db.py` ile oluşturacağız.

**Kendine sor:** `author` sütununu neden `str` ya da `int` gibi sıradan bir türle değil de JSONB ile tanımladık? `rating` sütunu boş kalabilirken `title` sütunu neden boş kalamaz?
