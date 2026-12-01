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

### 0.2 PostgreSQL'i başlat

#### Neden Docker?

PostgreSQL'i bilgisayarına doğrudan kurabilirdik. Ama kurulum her işletim sisteminde farklıdır. Ayarlar da kişiden kişiye değişir. Sınıfta herkesin veritabanı başka türlü çalışırsa, çıkan hataları çözmek çok zorlaşır.

Bu yüzden **Docker** kullanıyoruz. Docker, bir programı çalışması için gereken her şeyle birlikte paketlenmiş hâlde çalıştırır. Böylece herkesin veritabanı aynı sürümle, aynı ayarlarla çalışır.

Önce Docker'ın hazır olup olmadığına bakalım:

```bash
docker --version
```

Çıktı `Docker version` ile başlamalı. `command not found` gibi bir hata alırsan Docker kurulu değildir.

Windows kullanıyorsan Docker'ı **Docker Desktop** uygulamasıyla kuracaksın. Önce hangi terminalde olduğuna bak. Satırın başında `PS C:\...>` görüyorsan PowerShell'desin; [PowerShell ek notunu](10_Supplement_Windows_PowerShell.md) izle. Satırın başında `/mnt/c/...$` görüyorsan WSL'desin; [WSL ek notunu](11_Supplement_Windows_WSL.md) izle.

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

Docker'ın öteki komutlarını ve sık görülen hataları [Docker ek notunda](03_Supplement_Docker.md) bulabilirsin. Örneğin 5432 numaralı port başka bir program tarafından kullanılıyorsa ne yapacağın orada yazıyor.

#### Parola neden kodun içinde?

`student` ve `secret`, yalnızca kendi bilgisayarındaki bu deneme veritabanı için. Gerçek bir uygulamada parola kodun içine yazılmaz. Kodu gören herkes parolayı da görürdü. Çalışma ayarlarını koddan ayırmayı Hafta 11'de göreceğiz.

**Kendine sor:** Bilgisayarını yeniden başlattıktan sonra `docker run` komutunu tekrar çalıştırırsan ne olur? Onun yerine hangi komutu çalıştırmalısın?
