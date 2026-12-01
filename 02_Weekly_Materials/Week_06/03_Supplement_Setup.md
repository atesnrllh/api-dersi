# Ek Not — Kurulum

Bu hafta iki şey kuruyoruz: veritabanı için **Docker** ve Python tarafı için iki paket. Bu adımları yalnızca **bir kez** yapacaksın.

Komutları VS Code'un WSL terminaline yaz. Hafta 1'deki gibi satırın başında `kullanıcı@bilgisayar:/mnt/c/...$` görünmeli. Bilgisayarı kapatıp açtıktan sonra ne yapacağın ise [öteki ek notta](04_Supplement_Restart.md).

---

## 1. Docker Desktop'ı kur

Docker, bir programı gereken her şeyle birlikte paketlenmiş hâlde çalıştırır. Böylece herkesin veritabanı aynı ayarlarla çalışır.

1. [Docker Desktop'ın Windows sayfasından](https://docs.docker.com/desktop/setup/install/windows-install/) kurucuyu indir ve çalıştır. **Use WSL 2** seçeneği işaretli kalsın.
2. Docker Desktop uygulamasını aç. Docker hesabı açmak zorunlu değil.
3. **Settings → Resources → WSL integration** sayfasında **Ubuntu**'nun yanındaki düğmeyi aç ve **Apply & restart** düğmesine bas.
4. VS Code'daki terminali kapatıp yeniden aç.

Kontrol et:

```bash
docker --version
```

Çıktı `Docker version` ile başlamalı.

---

## 2. PostgreSQL'i başlat

Bu komutu yalnızca **bir kez** çalıştır:

```bash
docker run --name book-db -e POSTGRES_USER=student -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=catalog -p 5432:5432 -d postgres:16
```

- `docker run`: `postgres:16` **imajından (image)** `book-db` adlı bir **kapsayıcı (container)** oluşturup başlatır. İmaj programın paketlenmiş hâli, kapsayıcı ise ondan başlatılan, çalışan kopyasıdır.
- `-e`: Kapsayıcıya bir ayar verir. Burada kullanıcı adı `student`, parola `secret`, veritabanının adı `catalog`.
- `-p 5432:5432`: Bilgisayarın 5432 numaralı portunu kapsayıcının 5432 numaralı portuna bağlar. Hafta 1'deki gibi port, bir programa bağlanmak için kullanılan numaralı kapıdır: Sunucumuz 8000'i, PostgreSQL 5432'yi dinler.
- `-d`: Kapsayıcıyı arka planda çalıştırır; terminal serbest kalır.

İlk seferde imaj internetten indirilir; biraz sürebilir. Kontrol et:

```bash
docker ps
```

Listede `book-db` ve `STATUS` sütununda `Up` görmelisin.

---

## 3. Paketleri kur

Proje klasöründe, Hafta 1'deki gibi:

```bash
uv pip install --python api-env/bin/python sqlmodel "psycopg[binary]"
```

- **SQLModel:** Python sınıflarımızı veritabanı tablolarına bağlar.
- **psycopg:** Python ile PostgreSQL arasındaki bağlantıyı kuran **sürücü (driver)**. `[binary]`, kurulmaya hazır hâlini indirir.

Çıktıda `Failed to hardlink files` uyarısı görebilirsin. Zararsız: Paketler yine kurulur.

Sanal ortamı etkinleştir ve kontrol et:

```bash
source api-env/bin/activate
python -c "import sqlmodel; print(sqlmodel.__version__)"
```

Çıktı `0.0.21` ya da daha yeni bir sürüm olmalı. Föydeki çıktılar SQLModel 0.0.48 ve PostgreSQL 16 ile alındı.

Kurulum bitti. Föye dönebilirsin.

---

## Hata alırsan

**`Command 'docker' not found`** ya da **`could not be found in this WSL 2 distro`:** Docker Desktop kurulu değil ya da WSL bağlantısı açık değil. 1. adımı yap. Ubuntu'nun önerdiği `sudo apt install docker.io` komutunu **çalıştırma**.

**`permission denied while trying to connect to the docker API`:** Docker'ı `apt` ile WSL'in içine kurmuşsun. Docker Desktop'ı kur, WSL bağlantısını aç ve terminali kapatıp yeniden aç.

**`port is already allocated`:** Bilgisayarında 5432 numaralı portu kullanan başka bir program var; örneğin daha önce kurulmuş bir PostgreSQL. Kapsayıcıyı sil ve 5433 numaralı portla yeniden oluştur:

```bash
docker rm -f book-db
docker run --name book-db -e POSTGRES_USER=student -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=catalog -p 5433:5432 -d postgres:16
```

Deney 1'de yazacağın `database.py` dosyasındaki adreste de `5432` yerine `5433` yaz.

**`ModuleNotFoundError: No module named 'sqlmodel'`:** Sanal ortam etkin değil. Satırın başında `(api-env)` yazısını kontrol et.

> **Not:** Bu adımları bir Windows bilgisayarında WSL (Ubuntu 24.04) ile denedik; hata mesajları da o denemeden. Farklı bir hata görürsen mesajın tamamıyla birlikte derste sor.
