# Ek Not — Sunucuyu Ne Zaman Yeniden Başlatmak Gerekir?

Föyün sonundaki soruyu, yani "Sunucuyu ne zaman yeniden başlatmak gerekir?" sorusunu cevaplıyoruz. İki tür değişikliği ayrı ayrı düşünelim: kodun değişmesi ve verinin değişmesi.

---

## 1. Kod değişince: yeniden başlatmak gerekir

Sunucu, `server.py` ve `database.py` dosyalarını yalnızca başlarken okur. Dosyayı değiştirip kaydetmek, çalışan sunucuyu değiştirmez; sunucu eski kodla çalışmaya devam eder. Yeni kodun çalışması için sunucuyu durdurup (`Ctrl+C`) yeniden başlatmak gerekir.

## 2. Veri değişince: yeniden başlatmak gerekmez

Sunucu kitapları aklında tutmuyor. Her istekte veritabanına yeniden soruyor; bunu `session.exec` ve `session.get` satırları yapıyor. Veritabanı değişince bir sonraki istek yeni hâli görür.

Bunu föyde iki kez gördük:

- **Deney 3.3:** Sunucu çalışırken psql ile 57 numaralı kitabın puanını değiştirdik. Sunucuya dokunmadık, ama istemcinin bir sonraki isteği yeni puanı getirdi.
- **Deney 4.4:** `python reset_db.py` ile veritabanını sıfırladık. Sunucu yeniden başlamadan sıfırlanmış kayıtları hemen gördü.

Hafta 5'te durum farklıydı. Kitaplar sunucunun belleğindeki listedeydi. Sunucu dışarıdan bir değişikliği göremezdi; liste yalnızca sunucuya gelen isteklerle değişirdi.

## 3. İkisi birlikte: yeni bir tablo

Deney 5'te `database.py` dosyasına `Review` sınıfını ekledik. Bu hem kod hem veri değişikliğiydi:

- **Kod:** Sunucu `Review` sınıfını görsün diye yeniden başlamalı.
- **Veri:** Sınıfı yazmak tabloyu oluşturmaz. Tabloyu `python reset_db.py` kurar.

İkisinden biri eksik kalırsa istekler `500` döndürür.

## 4. `--reload` ne değiştirir?

Sunucuyu şöyle başlatırsan:

```bash
python -m uvicorn server:app --reload
```

Sunucu klasördeki `.py` dosyalarını izler. Biri kaydedilince kendini yeniden başlatır. Yani 1. bölümdeki yeniden başlatmayı senin yerine yapar.

`--reload` veriyle ilgili hiçbir şey yapmaz. Veritabanına dokunmaz ve tablo oluşturmaz. 3. bölümdeki `reset_db.py` adımını yine elle yapman gerekir.

Föyde `--reload` kullanmıyoruz; sunucuyu her kod değişikliğinden sonra elle yeniden başlatıyoruz. İstersen kullanabilirsin, sonuç aynı olur.

## Kısaca

| Ne değişti? | Sunucuyu yeniden başlatmak gerekir mi? | `--reload` ile |
|---|---|---|
| Kod (`server.py`, `database.py`) | Evet | Kendiliğinden yeniden başlar. |
| Veri (`reset_db.py`, psql) | Hayır | Fark etmez. |
| Yeni tablo (yeni sınıf) | Evet, ayrıca `reset_db.py` de çalıştırılmalı | Sunucu kendiliğinden yeniden başlar; `reset_db.py` yine elle çalıştırılmalı. |
