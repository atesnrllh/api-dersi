# Ek Not — Bilgisayarı Kapatıp Açınca

Kurulumu bir kez yaptın. Bilgisayarı kapatıp açtığında veritabanının kapsayıcısı da durur. Çalışmaya devam etmek için şu dört adım yeter.

---

## Dört adım

**1. Docker Desktop'ı aç.** Görev çubuğunda balina simgesi görünmeli. Ayarlar sayfası açılırsa kapatabilirsin; Docker arka planda çalışmaya devam eder.

**2. VS Code'da projeyi aç ve sanal ortamı etkinleştir:**

```bash
source api-env/bin/activate
```

Satırın başında `(api-env)` görünmeli.

**3. Veritabanını başlat:**

```bash
docker start book-db
```

Komut yalnızca `book-db` yazar. Burada `docker run` **değil**, `docker start` yazıyoruz: `docker run` yeni bir kapsayıcı oluşturmaya çalışır, `docker start` ise var olanı, içindeki kayıtlarla birlikte başlatır.

**4. Kontrol et:**

```bash
docker ps
```

`book-db` satırında `Up` görmelisin. Artık sunucuyu her zamanki gibi başlatabilirsin. Kitapların da yerinde.

---

## `docker ps` listesi boşsa

3. adımı yapmadan `docker ps` yazarsan liste boş görünür:

```text
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

Kapsayıcın silinmedi. `docker ps` yalnızca **çalışan** kapsayıcıları gösterir. Durmuş olanları da görmek için `-a` (*all*: hepsi) ekle:

```bash
docker ps -a
```

`book-db` satırında `Exited` yazar. Parantezdeki sayı önemli değil. `docker start book-db` ile başlat.

---

## Sık görülen hatalar

**`Conflict. The container name "/book-db" is already in use`:** `docker run` komutunu tekrar çalıştırdın. Kapsayıcı zaten var; `docker start book-db` yeter.

**Sunucu `500` döndürüyor, terminalinde `Connection refused` yazıyor:** Veritabanı çalışmıyor. Sunucu yine de başlar, çünkü bağlantıyı ilk istekte kurar. `docker start book-db` komutunu çalıştır ve isteği tekrar gönder.

**`docker` komutu bulunamıyor ya da Docker'a bağlanamıyor:** Docker Desktop açık değil. 1. adımı yap ve balina simgesini bekle.

---

## İki komut daha

- `docker stop book-db`: Kapsayıcıyı durdurur. Kayıtlar kalır.
- `docker rm -f book-db`: Kapsayıcıyı **siler**. Kayıtlar da kaybolur. Yeniden oluşturmak için [kurulum notundaki](03_Supplement_Setup.md) `docker run` komutunu, ardından `python reset_db.py` komutunu çalıştır.
