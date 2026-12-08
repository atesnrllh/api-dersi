# Ek Not — Kurulum

Bu hafta iki Python paketi kuruyoruz: **pytest** ve **httpx2**. Bu adımları yalnızca **bir kez** yapacaksın.

Komutları VS Code'un WSL terminaline, proje klasöründe yaz. Docker ve PostgreSQL Hafta 6'da kuruldu; bu hafta yeni bir şey kurmuyoruz.

---

## 1. Paketleri kur

Hafta 6'daki gibi:

```bash
uv pip install --python api-env/bin/python pytest httpx2
```

- **pytest:** Test fonksiyonlarını bulur, çalıştırır ve sonuçları raporlar.
- **httpx2:** FastAPI'nin test aracı `TestClient`, istekleri göndermek için bu paketi kullanır. `httpx2`, Hafta 1'den beri kullandığımız HTTPX'in devamıdır: Pydantic ekibi HTTPX'in bakımını bu adla sürdürüyor ve kullanımı aynı.

Çıktıda `Failed to hardlink files` uyarısı görebilirsin. Zararsız: Paketler yine kurulur.

---

## 2. Kontrol et

Sanal ortamı etkinleştir ve pytest'in sürümüne bak:

```bash
source api-env/bin/activate
python -m pytest --version
```

Çıktı `pytest 9.2.0` gibi bir sürüm göstermeli. Föydeki çıktılar pytest 9.2.0 ile alındı.

Kurulum bitti. Föye dönebilirsin.

---

## Hata alırsan

**`No module named pytest`:** Sanal ortam etkin değil. Satırın başında `(api-env)` yazısını kontrol et.

**Test çıktısında `install httpx2 instead` diyen bir uyarı:** `httpx2` kurulmamış. Testler eski `httpx` ile yine çalışır, ama bu uyarı her seferinde görünür. 1. adımdaki komutu tekrar çalıştır.

> **Not:** Farklı bir hata görürsen mesajın tamamıyla birlikte derste sor.
