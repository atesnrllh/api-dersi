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

### Sık karşılaşılan iki hata

**WSL bağlantısı açık değil:**

```text
The command 'docker' could not be found in this WSL 2 distro.
We recommend to activate the WSL integration in Docker Desktop settings.
```

4. adımı yapmamışsın ya da yanlış dağıtımı seçmişsin. Docker Desktop'ın WSL integration sayfasında kendi dağıtımını aç, sonra WSL terminalini kapatıp yeniden aç.

**`permission denied` ve `docker.sock`:** Şuna benzeyen bir hata alırsan:

```text
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock
```

Docker'ı büyük olasılıkla Docker Desktop ile değil, WSL'in içine `apt` ile ayrıca kurmuşsun. Bu ders için Docker Desktop yeterli. Komutun başına `sudo` ekleme; derste birlikte bakalım.

---

## 2. Föydeki komutlar

Docker hazır olduktan sonra föyü olduğu gibi izle:

- 0.2'deki `docker run` komutu ve öteki `docker` komutları
- 0.3'teki paket kurulumu: Hafta 1'deki gibi `uv pip install --python api-env/bin/python ...`
- `python reset_db.py`, `python -m uvicorn server:app` ve `docker exec book-db psql ...` komutları

`database.py` dosyasındaki `localhost:5432` adresi WSL'den de çalışır. Docker Desktop, kapsayıcının 5432 numaralı portunu hem Windows'a hem de WSL'e açar.

Docker Desktop'ın **Containers** sekmesinde `book-db` kapsayıcısını da görürsün. Oradaki başlatma ve durdurma düğmeleri, `docker start book-db` ve `docker stop book-db` komutlarıyla aynı işi yapar.

Bilgisayarında daha önce kurulmuş bir PostgreSQL varsa 5432 numaralı port dolu olabilir. Hata mesajı ve çözümü [Docker ek notunda](03_Supplement_Docker.md).

> **Not:** Bu notun adımları Windows'ta denenmedi; föydeki çıktılar Linux'ta alındı. Farklı bir hata görürsen hata mesajının tamamıyla birlikte derste sor.
