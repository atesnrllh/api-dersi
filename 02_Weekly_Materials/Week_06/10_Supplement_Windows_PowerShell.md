# Ek Not — Windows'ta PowerShell ile Bu Haftanın Kurulumu

Föydeki komutlar Bash terminali için yazıldı. Windows'ta VS Code'un terminali genellikle **PowerShell** açar. Bu notta Docker'ı Windows'a kurmayı ve föydeki komutları PowerShell'de çalıştırmayı görüyoruz. Terminalin WSL ise [WSL ek notuna](11_Supplement_Windows_WSL.md) bak.

**Hangi terminaldesin?** Terminal satırının başına bak:

| Satırın başında | Terminal |
|---|---|
| `PS C:\Users\...>` | PowerShell: Bu not senin için. |
| `kullanıcı@bilgisayar:/mnt/c/...$` | WSL (Bash): [WSL ek notu](11_Supplement_Windows_WSL.md) |

Hafta 1'de satırın başındaki bu bölümü terminalin kendisinin yazdığını görmüştük; biz yalnızca komutun kendisini yazıyoruz.

---

## 1. Docker Desktop'ı kur

PostgreSQL'i Docker ile çalıştıracağız (föy, 0.2). Windows'ta Docker'ı **Docker Desktop** uygulaması getirir.

1. [Docker Desktop'ın Windows sayfasından](https://docs.docker.com/desktop/setup/install/windows-install/) kurucuyu indir ve çalıştır.
2. Kurulumda **Use WSL 2** seçeneği işaretli kalsın. Docker, kapsayıcıları çalıştırmak için arka planda WSL 2'yi kullanır. Bu, senin WSL terminali açacağın anlamına gelmiyor: Komutları PowerShell'den yazmaya devam edeceğiz.
3. Kurulum bitince bilgisayarı yeniden başlatman istenebilir.
4. Başlat menüsünden **Docker Desktop** uygulamasını aç ve lisans sözleşmesini kabul et. Docker hesabı açmak zorunlu değil.
5. VS Code'u kapatıp yeniden aç. Açık terminaller, kurulumdan önce açıldıkları için `docker` komutunu henüz tanımaz.

Kontrol et:

```powershell
docker --version
```

Çıktı `Docker version` ile başlamalı.

**Önemli:** Docker komutları yalnızca Docker Desktop açıkken çalışır. Bilgisayarı yeniden başlattıktan sonra önce Docker Desktop'ı aç; görev çubuğunda balina simgesi görünmeli.

### Sık karşılaşılan iki hata

**`docker` tanınmıyor:**

```text
docker : The term 'docker' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

Docker kurulu değil ya da terminal kurulumdan önce açılmış. Kurulumu kontrol et, sonra VS Code'u kapatıp yeniden aç.

**Docker Desktop çalışmıyor:** Şuna benzeyen bir hata alırsın:

```text
error during connect: ... open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified.
```

`docker` komutu kurulu, ama komutları çalıştıracak Docker Desktop açık değil. Docker Desktop'ı aç, balina simgesi hazır olduğunu gösterene kadar bekle ve komutu tekrar çalıştır.

---

## 2. PostgreSQL'i başlat

Föyün 0.2 bölümündeki komut PowerShell'de olduğu gibi çalışır; tek satır olarak yapıştır:

```powershell
docker run --name book-db -e POSTGRES_USER=student -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=catalog -p 5432:5432 -d postgres:16
```

`docker ps`, `docker start book-db` ve föydeki öteki `docker` komutları da aynı.

Docker Desktop'ın **Containers** sekmesinde `book-db` kapsayıcısını da görürsün. Oradaki başlatma ve durdurma düğmeleri, `docker start book-db` ve `docker stop book-db` komutlarıyla aynı işi yapar.

Bilgisayarında daha önce kurulmuş bir PostgreSQL varsa 5432 numaralı port dolu olabilir. Hata mesajı ve çözümü [Docker ek notunda](03_Supplement_Docker.md).

---

## 3. Paketleri kur

Hafta 1'de paketleri `api-env` adlı sanal ortama kurmuştuk. Windows'ta sanal ortamın klasör düzeni Linux'tan farklıdır:

| | Linux ve WSL | Windows (PowerShell) |
|---|---|---|
| Ortamın Python'u | `api-env/bin/python` | `api-env\Scripts\python.exe` |
| Ortamı etkinleştirmek | `source api-env/bin/activate` | `api-env\Scripts\Activate.ps1` |

Önce ortamı etkinleştir:

```powershell
api-env\Scripts\Activate.ps1
```

Satırın başında `(api-env)` görünmeli. Ardından iki paketi kur:

```powershell
python -m pip install sqlmodel "psycopg[binary]"
```

`python -m pip`, paketleri o an etkin olan ortama kurar. Bilgisayarında `uv` varsa Hafta 1'deki biçimi de kullanabilirsin:

```powershell
uv pip install --python api-env\Scripts\python.exe sqlmodel "psycopg[binary]"
```

Kurulumu föydeki gibi kontrol et:

```powershell
python -c "import sqlmodel; print(sqlmodel.__version__)"
```

### Sık karşılaşılan iki sorun

**Betik çalıştırma kapalı:** `Activate.ps1` şu hatayı verebilir:

```text
... cannot be loaded because running scripts is disabled on this system.
```

PowerShell, bilgisayardaki betiklerin çalışmasını varsayılan olarak engelleyebilir. Kendi kullanıcın için yerel betiklere izin vermek üzere şu komutu bir kez çalıştır, sonra etkinleştirmeyi tekrar dene:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Sanal ortam WSL'de oluşturulmuş:** `api-env` klasöründe `Scripts` değil de `bin` klasörü varsa, ortamı Hafta 1'de WSL'de oluşturmuşsun. Bu ortam Windows'un Python'uyla çalışmaz. Eski `api-env` klasörünü sil, Windows'ta yeni bir ortam oluştur ve Hafta 1'den bu yana kullandığımız bütün paketleri kur:

```powershell
python -m venv api-env
api-env\Scripts\Activate.ps1
python -m pip install fastapi uvicorn httpx sqlmodel "psycopg[binary]"
```

---

## 4. Föydeki öteki komutlar

Föyün geri kalanındaki komutlar PowerShell'de değişmeden çalışır:

- `python reset_db.py`, `python try_db.py`, `python client.py`
- `python -m uvicorn server:app`; sunucuyu durdurmak için yine `Ctrl+C`
- `docker exec book-db psql ... -c "..."` komutları. PowerShell, çift tırnak içindeki `'...'` tek tırnaklarını SQL'e olduğu gibi geçirir; `-c "\d book"` komutundaki ters eğik çizgi de olduğu gibi kalır.

psql çıktısında Türkçe harfler bozuk görünürse, örneğin `Yolculuğu` yerine `YolculuÄŸu`, yalnızca ekrandaki gösterim bozuktur; veritabanındaki kayıt doğrudur. Gösterimi düzeltmek için terminalde bir kez şunu çalıştır:

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
```

Bu ayar yalnızca o terminal penceresi açık kaldığı sürece geçerlidir.

> **Not:** Bu notun komutları Windows'ta denenmedi; föydeki çıktılar Linux'ta alındı. Farklı bir hata görürsen hata mesajının tamamıyla birlikte derste sor.
