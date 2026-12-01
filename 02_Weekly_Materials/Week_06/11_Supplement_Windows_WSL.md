# Ek Not — Windows'ta WSL ile Bu Haftanın Kurulumu

Hafta 1'de projeyi WSL terminalinde (Bash) başlattıysan ve hâlâ orada çalışıyorsan bu not senin için. Terminalin PowerShell ise [PowerShell ek notuna](10_Supplement_Windows_PowerShell.md) bak.

**Hangi terminaldesin?** Satırın başında `kullanıcı@bilgisayar:/mnt/c/...$` görüyorsan WSL'desin. Hafta 1'de gördüğümüz gibi `/mnt/c`, WSL'den Windows'un `C:` sürücüsüne giden yoldur. Satırın başında `PS C:\...>` görüyorsan PowerShell'desin.

İyi haber: WSL'de föydeki bütün komutlar yazıldığı gibi çalışır, çünkü föy Bash için yazıldı. Yapman gereken tek şey Docker'ı kurmak ve WSL'e bağlamak.

---

## 1. Docker Desktop'ı kur ve WSL'e bağla

Docker'ı Windows'a **Docker Desktop** uygulamasıyla kuracağız. Docker Desktop, kurulduktan sonra WSL terminaline `docker` komutunu da getirir.

1. [Docker Desktop'ın Windows sayfasından](https://docs.docker.com/desktop/setup/install/windows-install/) kurucuyu indir ve çalıştır. **Use WSL 2** seçeneği işaretli kalsın.
2. Kurulum bitince bilgisayarı yeniden başlatman istenebilir.
3. Başlat menüsünden **Docker Desktop** uygulamasını aç ve lisans sözleşmesini kabul et. Docker hesabı açmak zorunlu değil.
4. Docker Desktop'ta **Settings → Resources → WSL integration** sayfasını aç. Kullandığın dağıtımın, örneğin **Ubuntu**'nun, yanındaki düğmeyi aç ve **Apply & restart** düğmesine bas.
5. WSL terminalini kapatıp yeniden aç.

[Docker'ın WSL sayfasında](https://docs.docker.com/desktop/features/wsl/) bu adımlar resimleriyle anlatılıyor.

Kontrol et:

```bash
docker --version
```

Çıktı `Docker version` ile başlamalı.

**Önemli:** Docker komutları yalnızca Docker Desktop açıkken çalışır. Bilgisayarı yeniden başlattıktan sonra önce Docker Desktop'ı aç; görev çubuğunda balina simgesi görünmeli.

### Sık karşılaşılan hatalar

**Docker Desktop hiç kurulmamış:** WSL'deki Ubuntu şunu yazar:

```text
Command 'docker' not found, but can be installed with:
sudo snap install docker         # version 29.10.0, or
...
sudo apt  install docker.io      # version 29.1.3-0ubuntu3~24.04.2
```

Ubuntu'nun önerdiği `snap` ya da `apt` komutlarını **çalıştırma**. Bu ders için Docker'ı WSL'in içine değil, Windows'a Docker Desktop ile kuruyoruz: Yukarıdaki 1–5. adımları izle.

**Docker Desktop kurulu, ama WSL bağlantısı açık değil:**

```text
The command 'docker' could not be found in this WSL 2 distro.
We recommend to activate the WSL integration in Docker Desktop settings.
```

4. adımı yapmamışsın ya da yanlış dağıtımı seçmişsin. Docker Desktop'ın WSL integration sayfasında kendi dağıtımını aç, sonra WSL terminalini kapatıp yeniden aç.

**`permission denied`:**

```text
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
```

Bu hata çoğunlukla Ubuntu'nun önerisine uyup Docker'ı WSL'in içine `apt` ile kurduğunda görünür. WSL'in içindeki Docker çalışıyor, ama senin kullanıcının ona bağlanma izni yok. Çözümü, Docker'ı Windows'a Docker Desktop ile kurup WSL bağlantısını açmak (1–5. adımlar). Ardından WSL terminalini kapatıp yeniden aç ve `docker ps` ile dene.

Docker Desktop kurulu olduğu hâlde bu hatayı hâlâ görüyorsan kullanıcını `docker` grubuna ekle:

```bash
sudo usermod -aG docker $USER
```

Sonra WSL'i baştan başlat. Bu komutu WSL'de değil, **PowerShell'de** çalıştır:

```powershell
wsl --shutdown
```

WSL terminalini yeniden aç ve `docker ps` ile tekrar dene. Komutların başına `sudo` ekleyerek hatayı geçiştirme; o zaman her Docker komutu yönetici olarak çalışır.

---

## 2. Föydeki komutlar

Docker hazır olduktan sonra föyü olduğu gibi izle:

- 0.2'deki `docker run` komutu ve öteki `docker` komutları
- 0.3'teki paket kurulumu: Hafta 1'deki gibi `uv pip install --python api-env/bin/python ...`
- `python reset_db.py`, `python -m uvicorn server:app` ve `docker exec book-db psql ...` komutları

`database.py` dosyasındaki `localhost:5432` adresi WSL'den de çalışır. Docker Desktop, kapsayıcının 5432 numaralı portunu hem Windows'a hem de WSL'e açar.

Docker Desktop'ın **Containers** sekmesinde `book-db` kapsayıcısını da görürsün. Oradaki başlatma ve durdurma düğmeleri, `docker start book-db` ve `docker stop book-db` komutlarıyla aynı işi yapar.

Bilgisayarında daha önce kurulmuş bir PostgreSQL varsa 5432 numaralı port dolu olabilir. Hata mesajı ve çözümü [Docker ek notunda](03_Supplement_Docker.md).

> **Not:** Docker Desktop'ı kurup föydeki `docker run` ve `docker ps` komutlarını WSL'de (Ubuntu 24.04) çalıştırmayı bir Windows bilgisayarında denedik; "bulunamadı" ve `permission denied` mesajları da o denemeden. Öteki adımlar Windows'ta denenmedi; föydeki çıktılar Linux'ta alındı. Farklı bir hata görürsen hata mesajının tamamıyla birlikte derste sor.
