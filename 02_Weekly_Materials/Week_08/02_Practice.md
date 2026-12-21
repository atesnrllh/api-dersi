# Hafta 08 — Uygulama Föyü

## 0. Yedi haftada ne kurduk?

Bu hafta bir tekrar haftası. Kataloğa yeni bir işlem eklemiyoruz, yeni bir araç da kurmuyoruz. Yedi haftada ayrı ayrı kurduğumuz parçalara bir bütün olarak bakıyoruz.

Kataloğun bugünkü hâli, her haftanın eklediği bir parçadan oluşuyor:

| Hafta | Projeye eklenen | Bugün nerede? |
|---|---|---|
| 1 | Kitapları okuma ve adında arama (`GET`), yol ve sorgu parametreleri | `server.py`: `get_books`, `get_book` |
| 2 | Kitap ekleme (`POST`), istek gövdesi, `201` ve `Location` başlığı | `server.py`: `create_book`, `BookCreate` |
| 3 | Kaynaklara göre adresler (`/books`, `/books/{book_id}/reviews`), yorumlar ve `README.md` | `server.py`: yorum işlemleri; `README.md` |
| 4 | Silme, tümüyle değiştirme ve kısmen değiştirme (`DELETE`, `PUT`, `PATCH`); yanıt modelleri | `server.py`: `delete_book`, `replace_book`, `update_book`, `BookPublic` |
| 5 | Alan kuralları, `422` ve `409` yanıtları | `server.py`: modellerdeki `Field`, `Path`, `ConfigDict` |
| 6 | Kalıcı veri: PostgreSQL ve SQLModel | `database.py`, `reset_db.py` |
| 7 | Otomatik testler: pytest | `test_server.py` |

**Bu hafta ne yapıyoruz?** Hafta 9'dan itibaren kataloğa yeni şeyler ekleyeceğiz; ilk sırada kullanıcılar ve giriş var. Hepsi bugünkü projenin üstüne gelecek. Bu yüzden bu hafta tek bir soruya cevap arıyoruz: **Katalog, üstüne yeni şeyler eklemeye hazır mı?** Hazır olması için üç şey gerekiyor:

1. **Sunucunun bir isteğe nasıl yanıt verdiğini bilmelisin.** Yedi haftada her yanıta tek tek baktık. Oysa her istek sunucuda aynı sırayla birkaç adımdan geçer ve yanıtı bu adımlardan biri verir. Örneğin iki `404` yanıtı çok farklı yerlerden gelebilir: Biri "böyle bir adres yok", öteki "böyle bir kitap yok" der. Deney 1'de bu adımları ve sıralarını göreceğiz. Hafta 9'da bu yola yeni bir kontrol ekleyeceğiz: "Bu isteği kim gönderdi?" Adımları bilirsen yeni kontrolün nereye girdiğini kolayca görürsün.
2. **Bir şeyi bozduğunda testlerin sana haber vermeli.** Hafta 7'de on test yazdık ve hepsi geçiyor. Ama bir test yalnızca kontrol ettiği şeyi korur. Deney 2 ve Deney 3'te, bütün testler geçtiği hâlde bozulmuş davranışlar bulacağız ve onları yakalayan testleri yazacağız.
3. **Kendi projen tam olmalı.** 4. bölümde, yedi haftanın ana becerilerini kendi projende bir kontrol listesiyle deneyecek ve eksik kalan adımları tamamlayacaksın.

**Bu hafta hangi dosyaya ne yazacaksın?**

| Dosya | Bu hafta |
|---|---|
| `journey.py` | Yeni dosya: Deney 1'de on isteği gönderen kısa bir program. |
| `test_server.py` | İki yeni test: biri Deney 2'de, biri Deney 3'te. |
| `server.py` | Yeni bir işlem yok. Deney 2'de üç satırını değiştireceksin. Sonra bu değişikliklerin bozduğu davranışları bulup satırları geri alacaksın: ikisini derste, üçüncüsünü ödevde. |

**Haftanın sonunda şunları yapabileceksin:**

- Bir yanıtın durum koduna ve açıklamasına bakıp onu sunucuda hangi adımın verdiğini söylemek.
- Kullanıcının bildirdiği bir hatayı bir teste çevirmek, testin kaldığını görmek ve hatayı düzeltmek.
- Hangi işlemlerin testi olmadığını bir tabloyla bulmak ve eksik testi yazmak.
- Kendi projendeki eksik adımları bulup tamamlamak.

Bu hafta sırasıyla şunları yapacağız:

- **Deney 1:** On isteğin yanıtını önce tahmin etmek, sonra görmek; yanıtı hangi adımın verdiğini bulmak ve isteği kodda adım adım izlemek
- **Deney 2:** Bütün testleri geçen bir değişikliğin bozduğu davranışı, bir hata bildiriminden yola çıkarak bulmak
- **Deney 3:** Hangi işlemin testi olmadığını bulmak ve eksik testin yakaladığı hatayı düzeltmek
- **4. bölüm:** Yedi haftanın sonunda projendeki eksikleri bulmak ve tamamlamak

### 0.1 Başlangıç dosyaları

Hafta 7'nin sonundaki dosyalarla başla:

| Dosya | Föydeki yeri |
|---|---|
| `server.py` | Hafta 6, 7.3 bölümü. Hafta 7'de değişmedi. |
| `database.py` | Hafta 7, 6.1 bölümü |
| `reset_db.py` | Hafta 7, 6.2 bölümü |
| `test_server.py` | Hafta 7, 6.3 bölümü: on test |

Kendi dosyalarından emin değilsen bu haftanın başlangıç dosyalarını kullan: [server.py](Starting_Code/server.py), [database.py](Starting_Code/database.py), [reset_db.py](Starting_Code/reset_db.py), [test_server.py](Starting_Code/test_server.py). Föydeki çıktılar bu dosyalarla alındı.

Hafta 6'nın Deney 6'sında `database.py` dosyasına eklediğin `echo=True` ayarını kaldırdığından emin ol. Bu ayar dururken Deney 2'de bir test kalırsa, aradığın satır yüzlerce SQL satırının arasında kaybolur. `database.py` dosyasındaki satır şöyle olmalı:

```python
engine = create_engine(DATABASE_URL)
```

> **Hafta 7'nin ödevini yaptıysan:** 7.2 ve 7.3 alıştırmalarında eklediğin testleri silme. O zaman test sayıların föydekinden fazla olur ve satır numaraları farklı görünür. 7.3'te yazdığın `test_replace_book` testi için Deney 3'te ayrıca bir not var.

### 0.2 Veritabanını başlat ve testleri çalıştır

Testler Hafta 6'daki veritabanını kullanıyor; `book-db` kapsayıcısı çalışıyor olmalı. Bilgisayarını kapatıp açtıysan Hafta 6'nın [yeniden başlatma ek notundaki](../Week_06/04_Supplement_Restart.md) dört adımı izle.

```bash
docker start book-db
```

Sanal ortam etkinken, `server.py` ile aynı klasörde testleri çalıştır:

```bash
python -m pytest
```

Hafta 7'deki gibi başlıktaki satırları göstermiyoruz:

```text
collected 10 items

test_server.py ..........                                                [100%]

============================== 10 passed in 1.85s ==============================
```

**Hatırlatma: Bir test ne yapıyordu?** Hafta 7'de gördüğümüz gibi bir test, bir istek gönderen ve yanıtı kendisi kontrol eden küçük bir fonksiyondur. Kontrolü `assert` satırları yapar: Her `assert`, yanıttan gelen değeri bizim beklediğimiz değerle karşılaştırır. `test_server.py` dosyasındaki ilk test:

```python
def test_get_book():
    response = client.get("/books/42")  # ← istek: 42 numaralı kitabı oku

    assert response.status_code == 200  # ← gelen durum kodu, beklediğimiz 200 mü?
    assert response.json()["title"] == "API Yolculuğu"  # ← gelen ad, beklediğimiz ad mı?
```

- `assert` satırlarının hepsi doğruysa test **geçer**; çıktıda bir nokta (`.`) görünür.
- Bir `assert` yanlışsa test o satırda **kalır**; çıktıda `F` görünür ve pytest, gelen değerle beklenen değeri yan yana gösterir.
- Her testten önce veritabanı başlangıç hâline getirilir (Hafta 7, 2.3). Bu yüzden beklediğimiz değerleri önceden biliyoruz.

Yukarıdaki çıktıdaki on nokta, on testin onunun da geçtiğini gösteriyor.

On test geçiyorsa başlamaya hazırsın. Geçmeyen bir test varsa önce onu Hafta 7'deki adımlarla düzelt. Deney 2, "testler geçiyor ama bir şey bozuk" durumunu inceliyor; bunu görebilmek için başta bütün testlerin geçmesi gerekiyor.

Bu haftanın deneylerinde `uvicorn` ile sunucu başlatmıyoruz: Hafta 7'deki gibi, istekleri `TestClient` doğrudan uygulamaya iletiyor. Sunucuyu yalnızca 4. bölümdeki kontrollerde başlatacaksın.

---

## Deney 1 — Yanıtı kim verdi?

**Amaç:** Bir isteğin yanıtını göndermeden önce tahmin etmek, yanıtı sunucuda hangi adımın verdiğini söylemek ve isteği kodda adım adım izlemek.

Bu deney, haftanın birinci koşulu için: Sunucunun bir isteğe nasıl yanıt verdiğini bilmelisin.

### 1.1 Önce tahmin et

Aşağıdaki on isteğin her biri için **durum kodunu** tahmin et. Föy ekranda açık olduğu için tabloya yazamazsın: İstek numaralarını defterine ya da bir not dosyasına yaz ve tahminlerini karşılarına ekle. İstekler sırayla gönderilecek; bir isteğin yaptığı değişiklik sonraki istekleri etkileyebilir. Veritabanı başlangıç hâlinde: 42, 57 ve 73 numaralı kitaplar var, 43 numaralı bir kitap yok. 42 numaralı kitabın Ece'den bir yorumu var.

Tahmin ederken şimdiye kadar gördüğümüz durum kodlarını hatırla:

- `200`: İstek başarılı, yanıtta veri var.
- `201`: Yeni bir kayıt oluşturuldu.
- `204`: İstek başarılı, ama yanıtın gövdesi yok.
- `404`: Aranan şey bulunamadı.
- `405`: Adres var, ama bu metotla yapılan bir işlem yok.
- `409`: İstek, sunucudaki veriyle çatışıyor.
- `422`: İstek, alan kurallarına uymuyor.

| No | İstek | Gövde | Bu istek neyi deniyor? | Tahminin |
|---|---|---|---|---|
| 1 | `GET /books/abc` | Yok | Kitap numarası yerine metinle okumak | |
| 2 | `GET /book/42` | Yok | Tekil `/book` adresiyle okumak | |
| 3 | `DELETE /books` | Yok | Bütün kitaplar adresini silmek | |
| 4 | `PATCH /books/43` | `{"rating": 9}` | Olmayan bir kitaba kurala uymayan bir puan yazmak | |
| 5 | `PATCH /books/43` | `{"rating": 4}` | Olmayan bir kitaba kurala uyan bir puan yazmak | |
| 6 | `POST /books/42/reviews` | `{"reader": "Ece", "comment": "", "score": 4}` | Ece'nin bu kitaba ikinci yorumu, ama boş | |
| 7 | `POST /books/42/reviews` | `{"reader": "Ece", "comment": "Yine güzel.", "score": 4}` | Ece'nin bu kitaba ikinci yorumu, bu kez dolu | |
| 8 | `GET /books?available=hayır` | Yok | Ödünç durumuna göre süzerken Türkçe bir değer göndermek | |
| 9 | `DELETE /books/57` | Yok | Bir kitabı silmek | |
| 10 | `DELETE /books/57` | Yok | Aynı kitabı ikinci kez silmek | |

Bu on istek rastgele seçilmedi. Üç kurala göre seçildi:

- **Farklı adımlarda dönen istekler.** Bir istek sunucuda sırayla birkaç adımdan geçer; bu adımları 1.3'te göreceğiz. İstekleri, farklı adımlarda dönsünler diye seçtik: Bazıları ilk adımda, bazıları ikinci adımda, bazıları üçüncü adımda geri çevriliyor; biri de bütün adımlardan geçiyor.
- **Şimdiye kadar gördüğümüz her durum kodu.** `404`, `405`, `409`, `422` ve başarılı bir silmenin `204`'ü. Hepsini önceki haftalarda ayrı ayrı görmüştük; burada yan yana geliyorlar.
- **Yalnızca bir yeri farklı istek çiftleri.** 4. ve 5. istekler yalnızca puanda, 6. ve 7. istekler yalnızca yorumda farklı. 9. ve 10. istekler ise tamamen aynı. Bir çiftte yanıt değişiyorsa, nedeni o tek farktır.

2. istekteki tekil `/book` yolu bir yazım hatası değil; bilerek yazıldı.

Bazı istekler iki ayrı nedenle reddedilebilir gibi görünüyor. Örneğin 4. istekte hem kitap yok hem de puan kurala uymuyor. Böyle bir istekte hangi kontrolün önce yapıldığını düşün.

On tahminin hepsini yazmadan 1.2'ye geçme: Önce tahmin edersen, yanıldığın yerleri görürsün.

### 1.2 İstekleri gönder

`server.py` ile aynı klasörde `journey.py` adlı bir dosya oluştur. Sunucu başlatmaya gerek yok: Hafta 7'deki gibi `TestClient` istekleri doğrudan uygulamaya iletecek.

`journey.py` bir test değil: İçinde `assert` yok ve pytest onu çalıştırmaz. Hafta 1'den beri kullandığımız `client.py` gibi, istekleri gönderip yanıtları ekrana yazan bir istemci; `TestClient` sayesinde sunucu başlatmaya gerek kalmıyor. Bu deneyde yanıtları kontrol etmiyoruz, anlamaya çalışıyoruz. Üç sonucu ödevde (6.3) testlere çevireceksin.

```python
from fastapi.testclient import TestClient

from database import reset_database
from server import app

client = TestClient(app)


# Yanıtın durum kodunu yazar; hata varsa açıklamasını ya da yerini de yazar.
def show(label, response):
    if response.status_code == 204:
        print(label, 204)
    elif response.status_code == 422:
        print(label, 422, response.json()["detail"][0]["loc"])
    else:
        print(label, response.status_code, response.json())


reset_database()

show("1: ", client.get("/books/abc"))
show("2: ", client.get("/book/42"))
show("3: ", client.delete("/books"))
show("4: ", client.patch("/books/43", json={"rating": 9}))
show("5: ", client.patch("/books/43", json={"rating": 4}))
show("6: ", client.post("/books/42/reviews", json={"reader": "Ece", "comment": "", "score": 4}))
show("7: ", client.post("/books/42/reviews", json={"reader": "Ece", "comment": "Yine güzel.", "score": 4}))
show("8: ", client.get("/books", params={"available": "hayır"}))
show("9: ", client.delete("/books/57"))
show("10:", client.delete("/books/57"))
```

| Kod | Ne yapar? |
|---|---|
| `show(label, response)` | Bir yanıtı tek satırda yazar. `204 No Content`, "işlem başarılı, ama yanıtın gövdesi yok" demektir: Silinen kitap artık olmadığı için sunucunun geri gönderecek bir şeyi yoktur (Hafta 4, Deney 1). Gövde boş olduğu için `response.json()` hata verir; bu yüzden `204` yanıtında yalnızca durum kodu yazılır. `422` yanıtının `detail` listesindeki ilk hatanın yalnızca yeri (`loc`) yazılır, çünkü hatanın tamamı uzundur. Öteki yanıtlarda gövdenin tamamı yazılır. |
| `reset_database()` | İstekleri veritabanının başlangıç hâliyle göndermek için. Hafta 7'de testlerin başında yaptığımızın aynısı. |
| `show("1: ", client.get(...))` | İsteği gönderir ve yanıtı hemen `show` fonksiyonuna verir. `"1: "` etiketindeki boşluk, çıktıdaki sütunları `"10:"` etiketiyle hizalamak için. |

Çalıştır:

```bash
python journey.py
```

```text
1:  422 ['path', 'book_id']
2:  404 {'detail': 'Not Found'}
3:  405 {'detail': 'Method Not Allowed'}
4:  422 ['body', 'rating']
5:  404 {'detail': 'Book not found'}
6:  422 ['body', 'comment']
7:  409 {'detail': 'This reader has already reviewed this book'}
8:  422 ['query', 'available']
9:  204
10: 404 {'detail': 'Book not found'}
```

Tahminlerini çıktıyla karşılaştır ve yanıldığın satırları işaretle. Özellikle 4. ve 6. satırlara bak: 1.1'in sonundaki sorunun cevabı orada.

### 1.3 Kararı hangi adım verdi?

Bir istek sunucuya geldiğinde FastAPI şu sırayla ilerler. Bir adım isteği reddederse sonraki adımlara hiç geçilmez. Bu sırayı FastAPI belirliyor; 1.2'deki çıktı da bunu gösteriyor: 4. istek, kitap yokken bile `422` aldı.

1. **Yolu ve metodu eşleştirmek:** İsteğin yolunu ve metodunu karşılayan bir fonksiyon var mı? Bu soruyu dekoratörler cevaplar: `@app.get("/books/{book_id}")` gibi.
2. **Parametreleri ve gövdeyi kontrol etmek:** Yol parametresi, sorgu parametresi ve gövde, fonksiyonun parametrelerinde yazılı türlere ve kurallara uyuyor mu? Gövdenin kuralları, parametrenin türü olan modelde yazılı: `book_data: BookUpdate` gibi.
3. **Fonksiyonu çalıştırmak:** Bizim kodumuz çalışır. Kitap veritabanında var mı, bu okur bu kitaba daha önce yorum yazmış mı gibi veriye bakmayı gerektiren kurallar burada kontrol edilir.
4. **Yanıtı hazırlamak:** Fonksiyonun döndürdüğü nesne yanıt modeline göre JSON'a çevrilir ve durum koduyla gönderilir.

Bu on istekte kararı 4. adım vermiyor. Bu adımda bir sorun çıkarsa yanıt `500` olur: Hafta 5'in 3.3 bölümünde `BookPublic` modeli `internal_note` alanını reddetmiş, yanıt hazırlanamamış ve istemciye `500` gitmişti.

Aşağıdaki tabloyu okumadan önce, her yanıt için hangi adımın karar verdiğini kendin söylemeye çalış. Son sütun, o yanıtı ilk gördüğümüz haftayı gösteriyor; anlamadığın bir satır olursa o haftaya dön.

| No | Yanıt | Kararı veren adım | Neden? | İlk gördüğümüz yer |
|---|---|---|---|---|
| 1 | `422`, `['path', 'book_id']` | 2. Parametreler | `abc` bir tam sayıya çevrilemez. Hatanın yeri yol parametresi. | Hafta 1, Hafta 5 |
| 2 | `404`, `Not Found` | 1. Eşleştirme | `/book/42` yolunu karşılayan bir fonksiyon yok. Hafta 1 ve 2'de kullandığımız bu tekil adresi Hafta 3'te `/books` yaptık. Açıklama bizim yazdığımız `Book not found` değil, FastAPI'nin `Not Found` yanıtı: Fonksiyonlarımızın hiçbiri çalışmadı. | Hafta 1, Hafta 3 |
| 3 | `405`, `Method Not Allowed` | 1. Eşleştirme | `/books` yolu var, ama yalnızca `GET` ve `POST` için. Koleksiyonun tamamını silen bir fonksiyon yazmadık. | Hafta 2 |
| 4 | `422`, `['body', 'rating']` | 2. Gövde | 43 numaralı kitap yok, ama bunu söyleyecek olan fonksiyon hiç çalışmadı: Gövdedeki puan, fonksiyon çağrılmadan önce reddedildi. | Hafta 5 |
| 5 | `404`, `Book not found` | 3. Fonksiyon | Gövde bu kez kurallara uyuyor. Fonksiyon çalıştı, kitabı veritabanında bulamadı ve bizim `HTTPException` satırımız yanıt verdi. | Hafta 1, Hafta 6 |
| 6 | `422`, `['body', 'comment']` | 2. Gövde | Ece'nin bu kitaba zaten yorumu var, yani istek `409` alabilirdi. Ama boş yorum, fonksiyon çalışmadan reddedildi. | Hafta 5 |
| 7 | `409`, `This reader has ...` | 3. Fonksiyon | Gövde kurallara uyuyor. Fonksiyon, Ece'nin bu kitaba yazdığı yorumu veritabanında buldu. | Hafta 5 |
| 8 | `422`, `['query', 'available']` | 2. Parametreler | `hayır` bir mantıksal değere (`True` ya da `False`) çevrilemez. `false`, `0` ya da `no` gönderilseydi kabul edilirdi. | Hafta 1, Hafta 5 |
| 9 | `204` | 3. Fonksiyon | Kitap silindi. Yanıtın gövdesi yok. | Hafta 4 |
| 10 | `404`, `Book not found` | 3. Fonksiyon | Aynı istek ikinci kez geldi; silinecek kitap artık yok. 9. ve 10. istek aynı, yanıtları farklı: Yanıt, isteğin yanında sunucudaki veriye de bağlı. | Hafta 4 |

Tablodan üç sonuç çıkıyor:

- **Aynı durum kodunu farklı adımlar verebilir.** 2. ve 5. isteklerin ikisi de `404` aldı. 2. istekte FastAPI "bu yol yok" dedi; 5. istekte bizim fonksiyonumuz "bu kitap yok" dedi. Açıklamaya bakmadan ikisini ayıramazsın.
- **Bir istek iki kuralı birden çiğnediğinde önce 2. adımın kuralı yanıt verir.** 4. ve 6. isteklerde fonksiyonun kontrol edeceği kural (`404`, `409`) hiç sorulmadı. Hafta 5'te kuralları iki yere yazmıştık: Değerin kendisine bakan kurallar modele ya da parametreye, veriye bakan kurallar fonksiyona. Bu ayrım, kuralların hangi sırayla kontrol edileceğini de belirliyor.
- **Aynı istek farklı yanıt alabilir.** 9. ve 10. istekler tamamen aynı, ama biri `204`, öteki `404` aldı. Yanıt, isteğin yanında sunucudaki veriye de bağlı.

### 1.4 Kodda nereye vardı?

1.3'teki tablo her yanıtı hangi adımın verdiğini söyledi. Şimdi her isteği `server.py` dosyasında baştan sona izleyelim: Hangi adımlardan geçti, hangi satırda döndü ve neden o durum kodunu aldı?

Önce dört adımın kodda nerede durduğuna bakalım:

| Adım | Kodda neresi? |
|---|---|
| 1. Yolu ve metodu eşleştirmek | Dekoratörler: `@app.get(...)` gibi satırlar |
| 2. Parametreleri ve gövdeyi kontrol etmek | Fonksiyonun `def` satırındaki parametreler ve gövdenin modeli |
| 3. Fonksiyonu çalıştırmak | Fonksiyonun içindeki satırlar |
| 4. Yanıtı hazırlamak | Dekoratördeki `status_code` ve `response_model` |

1. adımın baktığı yer, `server.py` dosyasındaki sekiz dekoratör. FastAPI, gelen her isteğin metodunu ve yolunu bu sekiz satırla karşılaştırır:

```python
@app.get("/books", response_model=list[BookPublic])
@app.get("/books/{book_id}", response_model=BookPublic)
@app.post("/books", status_code=201, response_model=BookPublic)
@app.delete("/books/{book_id}", status_code=204)
@app.put("/books/{book_id}", response_model=BookPublic)
@app.patch("/books/{book_id}", response_model=BookPublic)
@app.get("/books/{book_id}/reviews", response_model=list[ReviewPublic])
@app.post("/books/{book_id}/reviews", status_code=201, response_model=ReviewPublic)
```

Bu karşılaştırma yalnızca yolun biçimine bakar; veritabanına bakmaz. `{book_id}` bir yol parametresidir: O parçaya ne yazılırsa yazılsın yol uyar. `/books/42`, `/books/43`, hatta `/books/abc` yolu `/books/{book_id}` ile eşleşir. Yazılan değerin bir tam sayı olup olmadığına 2. adımda, o numarada bir kitap olup olmadığına 3. adımda bakılır.

Her istek için üç şey veriyoruz: isteğin izi, kodda uğradığı satırlar ve durum kodunun nedeni. Satırlar isteğin uğradığı sırayla yazılı; fonksiyonun geri kalanı yok. Yorum satırları adımı söyler: `↓` altındaki satırı, `←` kendi satırını gösterir. "Burada döndü" yazan yer, yanıtın verildiği satırdır; istek ondan sonraki satırlara ulaşmadı.

**1. istek:** `GET /books/abc`

**İz:** 1. adım geçti → 2. adımda döndü: `422`.

```python
# 1. adım ↓ yol ve metot eşleşti: get_book çalışacak
@app.get("/books/{book_id}", response_model=BookPublic)
# 2. adım ↓ book_id tam sayı olmalı; "abc" çevrilemedi. Burada döndü: 422
def get_book(book_id: int = Path(gt=0)):
```

**Neden `422`?** Yol ve metot eşleşti, ama `abc` bir tam sayıya çevrilemedi. Parametrenin türüne ya da kuralına uymayan istek `422` alır; fonksiyonun içi hiç çalışmaz.

**2. istek:** `GET /book/42`

**İz:** 1. adımda döndü: `404 Not Found`.

**Neden `404`?** Sekiz dekoratörün yollarının hepsi `/books` ile başlıyor; `/book/42` hiçbirine uymuyor. İsteğin yolu hiçbir dekoratöre uymazsa FastAPI `404 Not Found` verir. Fonksiyonlarımızın hiçbiri çalışmadı.

**3. istek:** `DELETE /books`

**İz:** 1. adımda döndü: `405`.

**Neden `405`, neden `404` değil?** Bu kez yol uyuyor: `/books` yolu iki dekoratörde var. Ama o iki satırın metotları `get` ve `post`; `delete` değil. İsteğin yolu uyar ama metodu uymazsa FastAPI `405 Method Not Allowed` verir. Fonksiyonlarımızın hiçbiri çalışmadı.

**4. istek:** `PATCH /books/43`, gövde `{"rating": 9}`

**İz:** 1. adım geçti → 2. adımda döndü: `422`.

```python
# 1. adım ↓ yol ve metot eşleşti: update_book çalışacak
@app.patch("/books/{book_id}", response_model=BookPublic)
# 2. adım ↓ book_id: 43 bir tam sayı ve 0'dan büyük. Gövde BookUpdate modeline göre kontrol edilir
def update_book(book_data: BookUpdate, book_id: int = Path(gt=0)):
```

```python
class BookUpdate(BaseModel):
    # ... (öteki alanlar)
    # 2. adım ↓ puan en fazla 5 olabilir (le=5); 9 reddedildi. Burada döndü: 422
    rating: float | None = Field(default=None, ge=0, le=5)
```

**Neden `422`, neden `404` değil?** Gövdedeki puan kurala uymadı ve istek 2. adımda döndü. Kitabın olup olmadığına 3. adımda, fonksiyonun içinde bakılır; istek oraya ulaşmadı.

**5. istek:** `PATCH /books/43`, gövde `{"rating": 4}`

**İz:** 1. adım geçti → 2. adım geçti → 3. adımda döndü: `404 Book not found`.

```python
# 1. adım ↓ yol ve metot eşleşti: update_book çalışacak
@app.patch("/books/{book_id}", response_model=BookPublic)
# 2. adım ↓ 43 geçerli bir kimlik; puan 4 kurala uyuyor. Geçti
def update_book(book_data: BookUpdate, book_id: int = Path(gt=0)):
    with Session(engine) as session:
        # 3. adım ↓ fonksiyon çalıştı; 43 numaralı kitap yok: None
        book = session.get(Book, book_id)

        if book is None:
            # ↓ burada döndü: 404 Book not found
            raise HTTPException(status_code=404, detail="Book not found")
```

**Neden `404`?** 4. istekle tek farkı puan. Puan kurala uyduğu için istek bu kez 3. adıma ulaştı; fonksiyon kitabı bulamadı ve bizim `raise` satırımız `404` verdi. 2. istekteki `404` ile durum kodu aynı, ama yeri farklı: Orada FastAPI "böyle bir yol yok" dedi; burada bizim kodumuz "böyle bir kitap yok" diyor.

**6. istek:** `POST /books/42/reviews`, boş yorum

**İz:** 1. adım geçti → 2. adımda döndü: `422`.

```python
# 1. adım ↓ yol ve metot eşleşti: create_review çalışacak
@app.post("/books/{book_id}/reviews", status_code=201, response_model=ReviewPublic)
# 2. adım ↓ book_id: 42 geçerli. Gövde ReviewCreate modeline göre kontrol edilir
def create_review(review_data: ReviewCreate, book_id: int = Path(gt=0)):
```

```python
class ReviewCreate(BaseModel):
    # ... (öteki alanlar)
    # 2. adım ↓ yorum en az bir karakter olmalı (min_length=1); boş yorum reddedildi. Burada döndü: 422
    comment: str = Field(min_length=1)
```

**Neden `422`, neden `409` değil?** Boş yorum kurala uymadı ve istek 2. adımda döndü. Ece'nin eski yorumuna 3. adımda, fonksiyonun içinde bakılır; istek oraya ulaşmadı.

**7. istek:** `POST /books/42/reviews`, dolu yorum

**İz:** 1. adım geçti → 2. adım geçti → 3. adımda döndü: `409`.

```python
# 1. adım ↓ yol ve metot eşleşti: create_review çalışacak
@app.post("/books/{book_id}/reviews", status_code=201, response_model=ReviewPublic)
# 2. adım ↓ 42 geçerli bir kimlik; gövde ReviewCreate kurallarına uyuyor. Geçti
def create_review(review_data: ReviewCreate, book_id: int = Path(gt=0)):
    with Session(engine) as session:
        # 3. adım ↓ fonksiyon çalıştı. Önce: kitap var mı? 42 var, devam
        if session.get(Book, book_id) is None:
            raise HTTPException(status_code=404, detail="Book not found")

        # ↓ sonra: bu kitapta Ece'nin yorumu var mı? Var
        statement = select(Review).where(Review.book_id == book_id).where(Review.reader == review_data.reader)
        if session.exec(statement).first() is not None:
            # ↓ burada döndü: 409
            raise HTTPException(status_code=409, detail="This reader has already reviewed this book")
```

**Neden `409`?** 6. istekle tek farkı yorum. Yorum kurala uyduğu için istek bu kez 3. adıma ulaştı. Kitap var, ama Ece'nin bu kitaba zaten bir yorumu var: İstek sunucudaki veriyle çatıştı ve bizim `raise` satırımız `409` verdi. Yorumu veritabanına yazan satırlara ulaşılmadı.

**8. istek:** `GET /books?available=hayır`

**İz:** 1. adım geçti → 2. adımda döndü: `422`.

```python
# 1. adım ↓ yol ve metot eşleşti: get_books çalışacak
@app.get("/books", response_model=list[BookPublic])
# 2. adım ↓ available mantıksal bir değer olmalı; "hayır" çevrilemedi. Burada döndü: 422
def get_books(search: str = "", available: bool | None = None):
```

**Neden `422`?** 1. istekteki nedenle: Yol ve metot eşleşti, ama `hayır` mantıksal bir değere çevrilemedi. Parametrenin türüne uymayan istek `422` alır; fonksiyonun içi hiç çalışmaz.

**9. istek:** `DELETE /books/57`

**İz:** 1. adım geçti → 2. adım geçti → 3. adım geçti → 4. adım: `204`.

```python
# 1. adım ↓ yol ve metot eşleşti: delete_book çalışacak
@app.delete("/books/{book_id}", status_code=204)
# 2. adım ↓ 57 bir tam sayı ve 0'dan büyük. Geçti
def delete_book(book_id: int = Path(gt=0)):
    with Session(engine) as session:
        # 3. adım ↓ fonksiyon çalıştı; 57 numaralı kitap bulundu
        book = session.get(Book, book_id)

        if book is None:
            raise HTTPException(status_code=404, detail="Book not found")

        # ↓ kitap silindi
        session.delete(book)
        session.commit()
```

**Neden `204`?** Hiçbir adım isteği geri çevirmedi: Fonksiyon sonuna kadar çalıştı ve kitabı sildi. Geri gönderilecek bir şey kalmadığı için yanıt 4. adımda, dekoratördeki `status_code=204` ile ve gövdesiz gönderildi. On istek içinde dört adımın hepsinden geçen tek istek bu.

**10. istek:** `DELETE /books/57`, ikinci kez

**İz:** 1. adım geçti → 2. adım geçti → 3. adımda döndü: `404 Book not found`.

İlk iki adım 9. istekle aynı. Fark, fonksiyonun içinde:

```python
        # 3. adım ↓ fonksiyon çalıştı; 57 numaralı kitap artık yok: None
        book = session.get(Book, book_id)

        if book is None:
            # ↓ burada döndü: 404 Book not found
            raise HTTPException(status_code=404, detail="Book not found")
```

**Neden `404`?** İstek 9. istekle aynı, ama kitap artık yok. Fonksiyon onu bulamadı ve bizim `raise` satırımız `404` verdi. Kitabı silen satırlara ulaşılmadı.

Fonksiyonun içinde de bir sıra var: 7. isteğin kodunda görüldüğü gibi, `create_review` önce kitabın var olup olmadığına bakıyor; kitap yoksa okurun yorumlarına hiç bakmadan `404` döner. Bu sırayı FastAPI değil, biz belirliyoruz: Kodda hangi kontrol önce yazıldıysa o önce yapılır. Kontrollerin sırasını ve bir istekte birden fazla `422` hatası olduğunda ne olduğunu [ek notta](03_Supplement_Check_Order.md) görebilirsin.

> **Ana fikir:** Bir istek sırasıyla yol ve metot eşleştirmesinden, parametre ve gövde kontrolünden ve fonksiyonumuzdan geçer; en son yanıt hazırlanır. `404 Not Found` ve `405` ilk adımdan, `422` ikinci adımdan, `404 Book not found` ve `409` bizim fonksiyonumuzdan gelir. Bir istek birden fazla kuralı çiğnediğinde, yanıtı ilk sıradaki adım verir.

---

## Deney 2 — Testler geçiyor, ama…

**Amaç:** Bütün testleri geçen bir kod değişikliğinin bozduğu davranışı, kullanıcının bildirdiği belirtiden yola çıkarak bulmak ve düzeltmek.

Bu deney ve Deney 3, haftanın ikinci koşulu için: Bir şeyi bozduğunda testlerin sana haber vermeli.

Deney 1'deki `journey.py` dosyasıyla işimiz bitti. Bu deneyde Hafta 7'deki `test_server.py` dosyasına dönüyoruz: `python -m pytest` komutu, adı `test_` ile başlayan dosyalardaki testleri çalıştırır.

### 2.1 Üç "sadeleştirme"

Bir ekip arkadaşın `server.py` dosyasını okuyor ve üç satırı "sadeleştirmeyi" öneriyor: ikisini kısaltmayı, birini de `update_book` fonksiyonundaki satıra benzetmeyi.

Kodu bilerek bozuyoruz, çünkü gerçek projelerde kod çoğu zaman böyle bozulur: İyi niyetli, mantıklı görünen küçük bir değişiklikle. Bu üç değişiklik üç kurala göre seçildi:

- Her birinin akla yatkın bir gerekçesi var.
- Üçü de on testi geçiyor.
- Her biri farklı bir yoldan bulunacak: biri kullanıcının bildirimiyle (Deney 2), biri testlerin haritasıyla (Deney 3), biri ödevde (6.2).

Önerilen değişiklikleri sırayla yap. Üçü de 3. adımda, yani fonksiyonların içinde: Dekoratörlere ve modellere dokunmuyoruz.

**1. `get_books` fonksiyonunda (`GET /books`).** Arkadaşının gerekçesi: "`is not None` yazmaya gerek yok."

Eski satır:

```python
        if available is not None:
```

Yeni satır:

```python
        if available:
```

Fark: `is not None` silindi.

**Ne değişir?**

- Eski satır şunu soruyordu: İstekte `available` var mı? Varsa yalnızca uyan kitaplar dönüyordu: `available=true` ile ödünçte olmayanlar, `available=false` ile ödünçte olanlar.
- Yeni satır şunu soruyor: `available` değeri `True` mu?
- `available=true` isteğinde bir şey değişmez.
- `available=false` isteğinde değer `False` olduğu için `if` satırının altındaki satır çalışmaz ve sorguya koşul eklenmez. Bu yüzden ödünçte olan ve olmayan bütün kitaplar gelir: üç kitabın üçü de.

**2. `replace_book` fonksiyonunda (`PUT /books/{book_id}`).** Arkadaşının gerekçesi: "`update_book` fonksiyonunda böyle yazdık; iki fonksiyon aynı olsun."

Eski satır:

```python
        book.sqlmodel_update(book_data.model_dump())
```

Yeni satır:

```python
        book.sqlmodel_update(book_data.model_dump(exclude_unset=True))
```

Fark: `model_dump()` içine `exclude_unset=True` eklendi.

**Ne değişir?**

- Eski satır gövdedeki bütün alanları kitaba yazıyordu. İstemci puanı göndermezse puan `None` olarak yazılıyordu.
- Yeni satır yalnızca istemcinin gönderdiği alanları yazıyor.
- Puan gönderilen istekte bir şey değişmez.
- Puan gönderilmeyen istekte puan yazılmaz. Kitabın eski puanı yerinde kalır.
- Yani `PUT` artık `PATCH` gibi çalışıyor. Oysa Hafta 4'te gördüğümüz gibi `PUT`, kitabın tamamını gönderilen hâliyle değiştirmeli.

**3. `create_review` fonksiyonunda (`POST /books/{book_id}/reviews`).** Arkadaşının gerekçesi: "Okurun adına bakmak yeterli."

Eski satır:

```python
        statement = select(Review).where(Review.book_id == book_id).where(Review.reader == review_data.reader)
```

Yeni satır:

```python
        statement = select(Review).where(Review.reader == review_data.reader)
```

Fark: `.where(Review.book_id == book_id)` koşulu silindi; sorgu artık kitaba bakmıyor.

**Ne değişir?**

- Eski sorgu şunu soruyordu: Bu okurun **bu kitapta** yorumu var mı? Varsa yanıt `409` oluyordu.
- Yeni sorgu şunu soruyor: Bu okurun **herhangi bir kitapta** yorumu var mı?
- Okur aynı kitaba ikinci kez yorum yazarsa bir şey değişmez: Yine `409` alır.
- Okur başka bir kitaba ilk yorumunu yazarsa da artık `409` alır. Örneğin 42 numaralı kitaba yorum yazmış olan Ece, 73 numaralı kitaba yorum yazamaz.

Hafta 7'de öğrendiğimiz gibi, değişiklikten sonra testleri çalıştır:

```bash
python -m pytest
```

```text
collected 10 items

test_server.py ..........                                                [100%]

============================== 10 passed in 1.84s ==============================
```

On testin hepsi geçti; oysa üç değişikliğin üçü de sunucunun bir davranışını değiştirdi. Ekip arkadaşın "Testler geçiyor, demek ki bir şey bozulmadı." diyor. Testlerin bu değişiklikleri neden yakalamadığını bu deneyin ve Deney 3'ün sonunda göreceğiz. Şimdilik değişiklikler kodda kalsın.

### 2.2 Bir hata bildirimi

Bir hafta sonra kataloğu kullanan bir kütüphaneci şunu bildiriyor:

> "Ödünç verilmiş kitapları görmek için `GET /books?available=false` isteğini gönderdim. Üç kitabın üçü de geldi; oysa ödünçte yalnızca 57 numaralı kitap var."

Hafta 7'de hatayı bulmanın ilk adımının onu tekrar üretmek olduğunu görmüştük. Bunun en iyi yolu, bildirilen davranışı kontrol eden bir test yazmaktır. Test, hata düzelene kadar kalacak. Düzeldikten sonra da dosyada duracak: Hata geri dönerse test yine kalacak.

`test_server.py` dosyasının sonuna şu testi ekle:

```python
# Süzme: available=false yalnızca ödünç verilmiş kitapları getirir.
def test_filter_not_available():
    response = client.get("/books", params={"available": False})

    ids = []
    for book in response.json():
        ids.append(book["id"])
    assert ids == [57]
```

Testin iki parçası da bildirimden geliyor. `client.get("/books", params={"available": False})` satırı, kütüphanecinin gönderdiği istek. `assert ids == [57]` satırı, kütüphanecinin beklediği sonuç: 57 numaralı kitap, başlangıç veritabanında ödünçte olan tek kitap.

`params={"available": False}` yazımı, Python'un `False` değerini adreste `?available=false` olarak gönderir. Kimlik listesini Hafta 7'deki `test_search_books` testindeki gibi topluyoruz.

Yalnızca bu testi çalıştır. `-k not_available`, adında bu ifade geçen testi seçer (Hafta 7, 4.2):

```bash
python -m pytest -k not_available
```

```text
collected 11 items / 10 deselected / 1 selected

test_server.py F                                                         [100%]

=================================== FAILURES ===================================
__________________________ test_filter_not_available ___________________________

    def test_filter_not_available():
        response = client.get("/books", params={"available": False})

        ids = []
        for book in response.json():
            ids.append(book["id"])
>       assert ids == [57]
E       assert [42, 57, 73] == [57]
E
E         At index 0 diff: 42 != 57
E         Left contains 2 more items, first extra item: 57
E         Use -v to get more diff

test_server.py:129: AssertionError
=========================== short test summary info ============================
FAILED test_server.py::test_filter_not_available - assert [42, 57, 73] == [57]
======================= 1 failed, 10 deselected in 1.41s =======================
```

Test kaldı ve kütüphanecinin gördüğünü gösterdi:

| Çıktıdaki satır | Anlamı |
|---|---|
| `collected 11 items / 10 deselected / 1 selected` | On bir testten onu seçilmedi (*deselected*), biri seçildi: `-k` yalnızca bu testi çalıştırdı. |
| `assert [42, 57, 73] == [57]` | Solda yanıttan gelen kimlikler, sağda beklediğimiz. Üç kitabın üçü de geldi. |
| `At index 0 diff: 42 != 57` | pytest listeleri öğe öğe karşılaştırır. İlk öğeler (sıra numarası 0) farklı: `42` ve `57`. |
| `Left contains 2 more items, first extra item: 57` | Soldaki listede iki öğe fazla. pytest listeleri sıra numarasıyla eşleştirir: Sağda tek öğe olduğu için soldaki `57` ve `73` değerlerini "fazla" sayar. Fazla olan kimlikler aslında `42` ve `73`; bunu ilk satırdaki iki listeyi karşılaştırarak görürüz. |
| `Use -v to get more diff` | `-v` ile daha ayrıntılı bir karşılaştırma gösterilir. Burada ilk satır yeterli. |

Hata artık her çalıştırmada tekrar üretilebiliyor.

### 2.3 Bak: fonksiyona ne geldi?

Hata izinde `server.py` yok: Sunucu bir hata vermedi, yalnızca yanlış bir liste döndürdü. Hafta 7'nin Deney 4'ündeki durum. Bu kez `print` satırını testin değil, sunucudaki fonksiyonun içine koyalım; çünkü merak ettiğimiz şey, `available` parametresinin fonksiyona hangi değerle geldiği.

`server.py` dosyasında `get_books` fonksiyonunun ilk satırı olarak geçici bir `print` ekle:

```python
def get_books(search: str = "", available: bool | None = None):
    print("available:", repr(available))
    with Session(engine) as session:
```

`repr`, değeri Python'da yazıldığı gibi gösterir; Hafta 5'te boş metni `''` olarak görmek için kullanmıştık. Burada `False` değeri ile `'false'` metnini ayırmamızı sağlıyor.

Testi yeniden çalıştır:

```bash
python -m pytest -k not_available
```

Test hâlâ kalıyor; bu yüzden pytest, `print` satırının çıktısını da gösteriyor (Hafta 7, 4.3). Çıktının `Captured stdout call` bölümü:

```text
----------------------------- Captured stdout call -----------------------------
available: False
```

Parametre doğru gelmiş. Testte Python'un `False` değerini yazdık; 2.2'de gördüğümüz gibi bu değer adreste `?available=false` metni olarak gitti. FastAPI bu `"false"` metnini yeniden `False` değerine çevirdi. Deney 1'deki adımlarla söylersek 2. adım doğru çalıştı; sorun 3. adımda, yani fonksiyonun içinde olmalı. İsteği 1.4'teki gibi baştan sona izleyelim. Geçici `print` satırını burada göstermiyoruz:

**İz:** 1. adım geçti → 2. adım geçti → 3. adım: süzme atlandı → 4. adım: `200`, ama liste yanlış.

```python
# 1. adım ↓ yol ve metot eşleşti: get_books çalışacak
@app.get("/books", response_model=list[BookPublic])
# 2. adım ↓ "false" metni False değerine çevrildi. Geçti
def get_books(search: str = "", available: bool | None = None):
    with Session(engine) as session:
        statement = select(Book).where(Book.title.icontains(search, autoescape=True))
        # 3. adım ↓ hata burada: available False olduğu için koşul sağlanmadı
        if available:
            # ↓ bu satır atlandı: liste ödünç durumuna göre süzülmedi
            statement = statement.where(Book.available == available)
        statement = statement.order_by(Book.id)

        # ↓ süzülmemiş liste döndü: üç kitabın üçü de
        return session.exec(statement).all()
```

Deney 1'deki on isteğin dokuzu bir adımda geri çevrilmişti. Bu istek hiçbir adımda geri çevrilmedi: Dört adımdan da geçti ve `200` aldı. Hata durum kodunda değil, yanıtın içeriğinde; bu yüzden onu yalnızca içeriği kontrol eden bir test yakalayabildi.

**Koşul neden sağlanmadı?** Python'da `if` satırı, koşul olarak yazılan değer `False` ya da `None` ise altındaki satırı çalıştırmaz. `0`, boş metin `""` ve boş liste `[]` de aynı şekilde "yanlış" sayılır. `available` üç değer alabiliyor ve bu satır üçünü şöyle ayırıyor:

| İstek | `available` | `if available:` | `if available is not None:` |
|---|---|---|---|
| `GET /books` | `None` | Süzme yok: bütün kitaplar. Doğru. | Süzme yok: bütün kitaplar. Doğru. |
| `GET /books?available=true` | `True` | Süzer: 42 ve 73. Doğru. | Süzer: 42 ve 73. Doğru. |
| `GET /books?available=false` | `False` | **Süzme yok: bütün kitaplar. Yanlış.** | Süzer: yalnızca 57. Doğru. |

Kısa yazım, `False` ile `None` değerini ayıramıyor. `is not None` ise başka bir soru soruyor: Parametre gönderildi mi? `False` gönderildiğinde de cevap "evet" olduğu için süzme yapılıyor. Hafta 1'de `available: bool | None = None` parametresini tam bu üç durumu ayırmak için yazmış, süzmeyi `available is None or ...` koşuluyla yapmıştık. Hafta 6'daki `is not None` satırı aynı ayrımı korur.

### 2.4 Düzelt ve bütün testleri çalıştır

1. `print` satırını sil.
2. `if available:` satırını `if available is not None:` olarak geri al.

Düzeltmeden sonra `get_books` fonksiyonu Hafta 7'deki hâline döner:

```python
# Kitap listesi: ada ve ödünç durumuna göre süzülebilir.
@app.get("/books", response_model=list[BookPublic])
def get_books(search: str = "", available: bool | None = None):
    with Session(engine) as session:
        statement = select(Book).where(Book.title.icontains(search, autoescape=True))
        if available is not None:
            statement = statement.where(Book.available == available)
        statement = statement.order_by(Book.id)

        return session.exec(statement).all()
```

`print` satırı yok; `if` satırı yine `is not None` ile yazılı.

Öteki iki değişiklik şimdilik kodda kalsın: Deney 3 ve 6.2 alıştırması onlarla ilgili.

Bütün testleri çalıştır:

```bash
python -m pytest
```

```text
============================== 11 passed in 2.06s ==============================
```

On bir test geçti. Yeni testi silmiyoruz: Bu satırı biri yine "sadeleştirirse" test kalacak.

**Testler bu hatayı neden yakalamadı?** Başlangıçtaki on testin hiçbiri kitap listesini `available` parametresiyle istemiyordu. Bozulan satır yalnızca `available=false` geldiğinde çalışıyor; testler o satıra hiç uğramadığı için hepsi geçti.

Testler bir hatanın olmadığını kanıtlamaz; yalnızca kontrol ettikleri durumları korur. Bütün durumların testini yazamayız, ama üç şey yapabiliriz:

- Önemli davranışların testini yazarız.
- Kodu değiştirmeden önce, değişikliğin etkilediği durumların testi var mı diye bakarız; yoksa önce testi yazarız. `if available` satırını değiştiren biri bu soruyu sorsaydı, `false` durumunun testi olmadığını görürdü.
- Gözden kaçan bir hata bulunduğunda onu bir teste çeviririz: Aynı hata ikinci kez gözden kaçmaz.

Deney 3'te testi olmayan durumları, bir kullanıcının bildirmesini beklemeden bulacağız.

Aşağıdaki tablo Deney 2'nin özeti; bir hata bildirildiğinde izleyeceğin yol bu. Hafta 7'nin 4.4 bölümündeki hata ayıklama yolunun beş adımını izledik ve başlarına yeni bir adım ekledik:

| Adım | Bölüm | Deney 2'de ne yaptık? |
|---|---|---|
| 1. Bildirimi teste çevir (yeni) | 2.2 | Kütüphanecinin isteğini ve beklediği sonucu bir teste yazdık: `test_filter_not_available`. |
| 2. Hatayı tekrar üret | 2.2 | Test kaldı: `assert [42, 57, 73] == [57]`. Kütüphanecinin gördüğünü biz de gördük. |
| 3. Daralt | 2.2 | `-k not_available` ile yalnızca bu testi çalıştırdık. |
| 4. Bak: değeri yazdır | 2.3 | `print` ile fonksiyona gelen değeri gördük: `False`. |
| 5. Tahmin et ve dene | 2.3 | Parametre doğru geldiğine göre sorun onu kullanan `if available:` satırında olmalı dedik. Satırın üç değerle ne yaptığını tabloda inceledik: `False` ile `None` değerini ayırmıyor. |
| 6. Düzelt ve bütün testleri çalıştır | 2.4 | `if available is not None:` yazımına döndük; on bir test geçti. |

Hatayı önce düzeltip sonra test yazsaydık, testin bu hatayı gerçekten yakalayıp yakalamadığını hiç görmezdik. Önce kalan, düzeltmeden sonra geçen bir test, hem hatayı hem de düzeltmeyi kanıtlar.

> **Ana fikir:** Bütün testlerin geçmesi, yalnızca testlerin kontrol ettiği davranışların bozulmadığını gösterir. Bir hata bildirildiğinde önce bildirimi bir teste çeviririz ve testin kaldığını görürüz; sonra hatayı düzeltiriz. Testi silmeyiz: Aynı hata geri dönerse test yine kalır.

---

## Deney 3 — Hangi davranışın testi yok?

**Amaç:** Testlerin hangi işlemleri kontrol ettiğini bir tabloda görmek, testi olmayan bir işlem için test yazmak ve bu testin bulduğu hatayı düzeltmek.

Deney 2'deki hata bir kullanıcı bildirince bulundu. Daha iyisi, hatayı kullanıcıdan önce bulmak. Bunun için önce hangi davranışların hiç testi olmadığını görmemiz gerekiyor. Testlerin kodun ne kadarını kontrol ettiğine **kapsam (coverage)** denir; bu adı Hafta 7'nin 7.3 alıştırmasının ek notunda görmüştük.

### 3.1 Testlerin haritası

Bu bölümde iki tablo var: Birincisi boş, onu sen dolduracaksın. İkincisi doldurulmuş hâli; kendi tablonu onunla karşılaştır. İki tablo da yeni. Satırları, sunucunun sekiz işlemi; her biri metot ve yolla yazılmış, örneğin `GET /books`. Tablonun sorduğu soru şu: Hangi işlemi hangi test kontrol ediyor?

Tablonun iki sütunu var:

- **Başarılı istek:** Test, `2` ile başlayan bir durum kodu bekliyor (`200`, `201`, `204`).
- **Hatalı istek:** Test, `4` ile başlayan bir durum kodu bekliyor (`404`, `409`, `422`).

Bir testin hangi hücreye yazılacağını testin içindeki iki satır söyler. `client` satırı metodu ve yolu, yani tablodaki satırı gösterir. `assert response.status_code == ...` satırı beklenen durum kodunu, yani sütunu gösterir. Örneğin:

```python
def test_get_book():
    response = client.get("/books/42")  # ← GET /books/{book_id}

    assert response.status_code == 200  # ← 2 ile başlıyor: başarılı istek
    assert response.json()["title"] == "API Yolculuğu"
```

`test_get_book`, `GET /books/{book_id}` satırının "Başarılı istek" sütununa yazılır. `test_get_missing_book` aynı yola istek gönderiyor, ama `404` bekliyor; o da aynı satırın "Hatalı istek" sütununa yazılır. İki durum daha var:

- Bazı testler durum kodunu hiç kontrol etmiyor; örneğin `test_search_books` yalnızca gelen kitapların kimliklerine bakıyor. Böyle testler, başarılı bir yanıtın içeriğini kontrol ettikleri için "Başarılı istek" sütununa yazılır.
- Bir test birden fazla istek gönderiyorsa, kontrol ettiği asıl işlemin satırına yaz. Örneğin `test_create_book` sonda bir de `GET` isteği gönderiyor, ama asıl kontrol ettiği işlem `POST`.

Şimdi `test_server.py` dosyasındaki on bir testin her birini oku ve adını tabloda yerine yaz. Föy ekranda açık olduğu için tabloya yazamazsın: Tabloyu defterine ya da bir not dosyasına kopyala ve orada doldur.

| İşlem | Başarılı istek | Hatalı istek |
|---|---|---|
| `GET /books` | | |
| `GET /books/{book_id}` | | |
| `POST /books` | | |
| `PUT /books/{book_id}` | | |
| `PATCH /books/{book_id}` | | |
| `DELETE /books/{book_id}` | | |
| `GET /books/{book_id}/reviews` | | |
| `POST /books/{book_id}/reviews` | | |

Doldurduktan sonra şununla karşılaştır:

| İşlem | Başarılı istek | Hatalı istek |
|---|---|---|
| `GET /books` | `test_search_books`, `test_filter_not_available` | Yok |
| `GET /books/{book_id}` | `test_get_book` | `test_get_missing_book` (`404`), `test_negative_book_id` (`422`) |
| `POST /books` | `test_create_book` | `test_rating_out_of_range` (`422`) |
| `PUT /books/{book_id}` | **Yok** | **Yok** |
| `PATCH /books/{book_id}` | `test_patch_rating` | `test_patch_null_title` (`422`) |
| `DELETE /books/{book_id}` | `test_delete_book_deletes_reviews` | Yok |
| `GET /books/{book_id}/reviews` | **Yok** | **Yok** |
| `POST /books/{book_id}/reviews` | Yok | `test_second_review_conflict` (`409`) |

İki işlemin hiç testi yok: `PUT` ve yorumları okumak. Hangisinden başlayacağız? Yakın zamanda değiştirilen koddan: Değişen kod bozulmuş olabilir. `PUT`, ekip arkadaşının Deney 2'de değiştirdiği fonksiyonlardan biri ve onu hiçbir test kontrol etmiyor. Yorumları okuma işlemine kimse dokunmadı; onun testi Hafta 7'nin 7.2 alıştırmasında.

Hafta 7'nin ödevini yaptıysan senin tablon farklı: 7.2'nin testleri yorum satırlarını, 7.3'ün `test_replace_book` testi de `PUT` satırını dolduruyor. Ama bir testin var olması yetmez; neyi kontrol ettiği de önemli. 7.3'teki test yalnızca kitabın adına bakıyor. 3.2'de bunun neden yetmediğini göreceğiz.

### 3.2 `PUT` için bir test

Hafta 4'te `PUT` isteğinin kuralını şöyle yazmıştık: `PUT` kitabın tamamını gövdede gönderilen hâliyle değiştirir. Gönderilmeyen alan eski değerini korumaz: Zorunluysa istek reddedilir (`422`), varsayılan değeri varsa o değer yazılır.

`replace_book` fonksiyonu gövdeyi `BookCreate` modeline göre alıyor. Bu modelde varsayılan değeri olan tek alan `rating`:

```python
class BookCreate(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")

    title: str = Field(min_length=1)
    author: Author
    available: bool
    tags: list[str]
    rating: float | None = Field(default=None, ge=0, le=5)  # ← varsayılan değeri olan tek alan
```

Öteki alanlar zorunlu, yani her `PUT` isteğinde gönderiliyor. Bu yüzden Deney 2'deki değişiklik yalnızca puan gönderilmediğinde fark yaratır ve aşağıdaki testimiz tam da puana bakıyor. 73 numaralı kitabın puanı `4.5`. `test_server.py` dosyasının başındaki `new_book` sözlüğünde ise puan yok. Bu sözlük veritabanındaki bir kitap değil; testlerin istek gövdesi olarak gönderdiği kitap:

```python
new_book = {
    "title": "Test Kitabı",
    "author": {
        "first_name": "Ada",
        "last_name": "Yıldız"
    },
    "available": True,
    "tags": []
}  # ← rating yok
```

`test_server.py` dosyasının sonuna şu testi ekle:

```python
# PUT: kitabın tamamı değişir; gönderilmeyen puan None olur.
def test_replace_book():
    response = client.put("/books/73", json=new_book)

    assert response.status_code == 200
    assert response.json()["title"] == "Test Kitabı"
    assert response.json()["rating"] is None
```

Son satırdaki `is None`, değerin `None` olup olmadığını kontrol eder. Yanıttaki `null`, Python'da `None` olarak okunur.

> **Hafta 7'nin 7.3 alıştırmasını yaptıysan:** Dosyanda zaten `test_replace_book` adlı bir test var. Aynı adla ikinci bir fonksiyon yazma: Python'da aynı adlı ikinci fonksiyon birincinin yerine geçer ve pytest yalnızca birini çalıştırır. Bunun yerine, var olan testine son `assert` satırını ekle. O testin Deney 2'deki değişiklikten sonra neden geçtiğini de düşün: Yalnızca adı kontrol ediyordu.

Testleri çalıştır:

```bash
python -m pytest
```

```text
collected 12 items

test_server.py ...........F                                              [100%]

=================================== FAILURES ===================================
______________________________ test_replace_book _______________________________

    def test_replace_book():
        response = client.put("/books/73", json=new_book)

        assert response.status_code == 200
        assert response.json()["title"] == "Test Kitabı"
>       assert response.json()["rating"] is None
E       assert 4.5 is None

test_server.py:138: AssertionError
=========================== short test summary info ============================
FAILED test_server.py::test_replace_book - assert 4.5 is None
========================= 1 failed, 11 passed in 2.04s =========================
```

Kitabın adı değişti, ama puanı hâlâ `4.5`. İsteği yine baştan sona izleyelim:

**İz:** 1. adım geçti → 2. adım geçti → 3. adım: puan değişmedi → 4. adım: `200`, ama puan yanlış.

```python
# 1. adım ↓ yol ve metot eşleşti: replace_book çalışacak
@app.put("/books/{book_id}", response_model=BookPublic)
# 2. adım ↓ 73 geçerli bir kimlik; gövde BookCreate kurallarına uyuyor (rating zorunlu değil). Geçti
def replace_book(book_data: BookCreate, book_id: int = Path(gt=0)):
    with Session(engine) as session:
        # 3. adım ↓ fonksiyon çalıştı; 73 numaralı kitap bulundu
        book = session.get(Book, book_id)

        if book is None:
            raise HTTPException(status_code=404, detail="Book not found")

        # ↓ hata burada: gönderilmeyen rating sözlüğe girmedi, kitaptaki 4.5 yerinde kaldı
        book.sqlmodel_update(book_data.model_dump(exclude_unset=True))
        session.commit()
        session.refresh(book)
        # ↓ kitap döndü: adı yeni, puanı eski
        return book
```

Deney 2'deki istek gibi bu istek de hiçbir adımda geri çevrilmedi ve `200` aldı. Hata yine yanıtın içeriğinde; onu puanı kontrol eden `assert` satırı yakaladı.

**Puan neden `4.5` kaldı?** Sorun, 2.1'de değiştirdiğimiz satırda. İki satırın aynı istekte ne yaptığını karşılaştıralım. İstek gövdesi `new_book`; içinde `rating` yok.

Eski satır:

```python
        book.sqlmodel_update(book_data.model_dump())
```

`model_dump()` modeldeki bütün alanları sözlüğe koyar. Gönderilmeyen `rating` de varsayılan değeri `None` ile sözlüğe girer:

```python
{"title": "Test Kitabı", "author": {...}, "available": True, "tags": [], "rating": None}
```

`sqlmodel_update` sözlükteki her alanı kitaba yazar. Kitabın puanı `None` olur. `PUT` kuralına uyan sonuç bu.

Yeni satır:

```python
        book.sqlmodel_update(book_data.model_dump(exclude_unset=True))
```

`exclude_unset=True` ile `model_dump()` yalnızca gönderilen alanları sözlüğe koyar (Hafta 4, Deney 3). `rating` gönderilmediği için sözlükte yok:

```python
{"title": "Test Kitabı", "author": {...}, "available": True, "tags": []}
```

`sqlmodel_update` yalnızca sözlükteki alanları kitaba yazar. Sözlükte `rating` olmadığı için kitabın puanı değişmez ve `4.5` olarak kalır.

İki sözlük arasındaki tek fark `"rating": None`. Test de tam bu farkı yakaladı.

`PATCH` için doğru olan bu davranış, `PUT` için yanlış. Ekip arkadaşının "iki fonksiyon aynı olsun" gerekçesi, iki işlemin farkını gözden kaçırıyor: `PATCH` "yalnızca gönderdiğimi değiştir", `PUT` ise "kitap artık tam olarak bu olsun" der.

### 3.3 Düzelt

`replace_book` fonksiyonundaki satırı geri al:

```python
        book.sqlmodel_update(book_data.model_dump())
```

Testleri çalıştır:

```bash
python -m pytest
```

```text
============================== 12 passed in 1.88s ==============================
```

Ekip arkadaşının üç değişikliğinden ikisini bulduk. Üçüncüsü, yorumlardaki değişiklik, hâlâ kodda. Hiçbir test onu yakalamıyor ve henüz kimse bildirmedi. Onu ödevde bulacaksın (6.2).

> **Ana fikir:** Testlerin kapsamını, yani her işlemi ve her önemli durumu kontrol edip etmediklerini görmek için işlemleri ve testleri bir tabloda eşleştiririz. Boş kalan hücreler, hiçbir testin korumadığı davranışlardır. Bir test, kontrol etmediği alandaki hatayı yakalamaz: Yalnızca adı kontrol eden bir `PUT` testi, puandaki hatayı görmez.

---

## 4. Projen tam mı?

Bu bölüm, haftanın üçüncü koşulu için: Kendi projen tam olmalı. Buradaki "proje", yedi haftada yazdığın kitap kataloğu: `server.py`, `database.py`, `test_server.py` ve `README.md`. Hafta 9'da bu kodun üstüne kullanıcı girişi ekleyeceğiz; temelde bir eksik varsa önce onu kapatmalısın.

Bu bölümde yeni bir şey öğrenmiyorsun. Dört tablo var ve her satır bir haftanın ana becerisi. Her satır için:

1. **Örnek** sütunundakini föye bakmadan yap ya da cevapla.
2. Sonucu föydeki cevapla karşılaştır.
3. Yapamadıysan ya da sonucun farklıysa, **Eksikse** sütunundaki bölüme dön ve o adımı şimdi tamamla.

Dört tablonun bütün satırlarını yapabildiğinde Hafta 9'a hazırsın.

Ekip arkadaşının üçüncü değişikliği, yorumlardaki değişiklik, hâlâ kodda; onu 6.2 alıştırmasında düzelteceksin. Bu bölümdeki kontroller yorum eklemiyor, bu yüzden sonuçlarını değiştirmiyor. Ama 4.2'deki "bir okur bir kitaba yalnızca bir yorum yazabilir" kuralının kodda şu an bozuk olduğunu unutma.

### 4.1 Proje çalışıyor mu?

| Kontrol | Nasıl? | Eksikse |
|---|---|---|
| Veritabanı çalışıyor ve sıfırlanabiliyor. | `docker start book-db`, sonra `python reset_db.py`: `Database reset: 3 books, 1 review`. Bu komut, sonradan eklenen kitapları ve yorumları siler. | Hafta 6: yeniden başlatma ek notu, 1.2 ve 5.1 |
| Sunucu başlıyor. | `python -m uvicorn server:app`, sonra tarayıcıda `http://127.0.0.1:8000/docs` | Hafta 1; `/docs` sayfası: Hafta 3, 8.2 |
| Bütün testler geçiyor. | `python -m pytest` | Hafta 7 |
| Sunucu yeniden başlayınca eklenen kitap silinmiyor. | Bir kitap ekle, sunucuyu durdurup başlat, kitabı oku. | Hafta 6, 4.3 |

### 4.2 İstek ve yanıtı açıklayabiliyor musun?

| Yapabilmen gereken | Örnek | Eksikse |
|---|---|---|
| Bir isteğin metodunu, yolunu, sorgu parametrelerini ve gövdesini ayırmak | `GET /books?search=api` ve gövdesi `{"rating": 3}` olan `PATCH /books/57`: Yol, sorgu parametresi ve gövde hangisi? Cevap: Yollar `/books` ve `/books/57`; sorgu parametresi `search=api`; gövde `{"rating": 3}`. | Hafta 1, Hafta 2, Hafta 3 |
| Bir isteği curl ile göndermek ve yanıtın başlıklarını görmek | Sunucu çalışırken `curl -i -X DELETE http://127.0.0.1:8000/books/57`. Bu istek 57 numaralı kitabı siler; sonra `python reset_db.py` çalıştır. | Hafta 4, 5.1 |
| Bir yanıtın durum kodunu ve gövdesini, onu hangi adımın verdiğiyle birlikte açıklamak | Deney 1'in on isteği | Bu hafta, Deney 1 |
| `PUT` ile `PATCH` arasındaki farkı bir örnekle göstermek | Deney 3 | Hafta 4 |
| Bir `422` yanıtında hatanın yerini (`loc`) ve nedenini (`msg`) okumak | `['body', 'rating']` | Hafta 5 |
| Bir kuralın modele mi, fonksiyona mı yazılacağına karar vermek | `score` 1 ile 5 arasında olmalı; bir okur bir kitaba yalnızca bir yorum yazabilir. Cevap: İlki modele yazılır, çünkü değere bakmak yeter. İkincisi fonksiyona yazılır, çünkü veritabanındaki yorumlara bakmak gerekir. | Hafta 5, Deney 5 |

### 4.3 Kodu değiştirip kontrol edebiliyor musun?

| Yapabilmen gereken | Örnek | Eksikse |
|---|---|---|
| Modele yeni bir alan ya da kural eklemek ve geçerli ve geçersiz değerlerle denemek | Puan en fazla 5 olabilir: `4` kabul edilmeli, `9` ise `422` almalı. | Hafta 5 |
| Tablo modeline bir alan ekledikten sonra veritabanını sıfırlamak gerektiğini bilmek | `Book` sınıfına `pages` alanını eklemek: `python reset_db.py` çalıştırılmazsa ilk istek `500` alır. | Hafta 6, 8.3 alıştırması |
| Bir davranış için test yazmak: hazırlık, istek, kontrol | Bu haftanın iki testi: `test_filter_not_available` ve `test_replace_book` | Hafta 7, Deney 1 ve 2 |
| Kalan bir testin çıktısında beklenen ve gelen değeri, hatanın satırını bulmak | Deney 3'teki çıktı: `assert 4.5 is None` satırında gelen değer `4.5`, beklenen değer `None`; satır `test_server.py:138`. | Hafta 7, Deney 1.3 ve 3.2 |
| Hata vermeden yanlış sonuç üreten bir kodun yerini daraltarak bulmak | Deney 2'deki süzme: `GET /books?available=false` hata vermiyordu, ama üç kitabın üçünü de döndürüyordu. | Hafta 7, Deney 4; bu hafta, Deney 2 |

### 4.4 Belgen tam mı?

`README.md`, API'yi kullanacak birinin ilk okuduğu belge. Bu kişi sunucunun kodunu görmüyor; API'yi yalnızca bu belgeden öğreniyor. Belgeyi tasarlarken onun soracağı soruları sırayla düşünürüz. Her bölüm bir soruyu cevaplar:

| Sıra | Bölüm | Okuyanın sorusu | İçinde ne var? |
|---|---|---|---|
| 1 | Başlık | Bu hangi API? İsteklerimi nereye göndereceğim? | API'nin adı ve sunucunun adresi |
| 2 | `## İşlemler` | Bu API ile neler yapabilirim? | Sekiz işlemin tablosu: HTTP metodu, yol, ne yaptığı |
| 3 | `## Örnekler` | Bir isteği tam olarak nasıl yazarım, ne cevap gelir? | Her işlem için curl komutu, durum kodu, yanıt gövdesi ve hata durumları |
| 4 | `## Alan kuralları` | İsteğim neden reddedildi? | Alanların kuralları ve kurala uymayan isteğin aldığı `422` |
| 5 | `## Veritabanı` | Projeyi kendi bilgisayarımda nasıl çalıştırırım? | Veritabanını başlatma, sıfırlama ve sunucuyu başlatma komutları |
| 6 | `## Hata yanıtları` | Aldığım hata ne demek? | Hata durum kodları ve anlamları |
| 7 | `## Testler` | Bir değişiklikten sonra her şeyin çalıştığını nasıl kontrol ederim? | Testleri çalıştırma komutu |

**Neden bu sıra?** Belge, okuyanın ihtiyaç sırasını izler. Önce API'nin ne yaptığı ve nasıl kullanıldığı gelir (1–3). API'yi yalnızca kullanan biri bu üç bölümle işini görür. Sonra bir isteğin neden reddedilebileceği gelir (4). En sonda da projeyi kendi bilgisayarında çalıştıracak ya da değiştirecek biri için bilgiler durur (5–7).

**Belgeyi yazarken üç kural:**

- **Her örnek gerçek olmalı.** Komutu kendin gönder ve gelen yanıtı olduğu gibi belgeye koy.
- **Hata durumlarını da yaz.** Okuyan kişi yalnızca başarılı yanıtı değil, ne zaman `404`, `409` ya da `422` alacağını da bilmeli.
- **Belge kodla aynı kalmalı.** Kodu değiştirdiğinde belgeyi de değiştir. Belge ile kod arasındaki fark da bir hatadır: Belgeyi okuyup istek gönderen biri, yazanı değil kodun yaptığını görür.

`## Hata yanıtları` dışındaki bölümler belgende şimdi olmalı; o bölümü 6.1 ödevinde ekleyeceksin. Belgen yoksa ya da bir bölümü eksikse, [ek notu](06_Supplement_README.md) izleyerek belgeyi boş bir dosyadan başlayıp baştan yaz.

Son olarak belgedeki her örnek isteği bir kez gönder ve yanıtın belgedeki gibi olduğunu kontrol et.

---

## 5. Bu haftanın sonundaki dosyalar

`database.py` ve `reset_db.py` bu hafta değişmedi. `server.py` da haftanın sonunda Hafta 7'nin sonundaki hâline döner: Ekip arkadaşının iki değişikliğini Deney 2 ve Deney 3'te geri aldın, üçüncüsünü 6.2 alıştırmasında geri alacaksın. `journey.py` dosyasını Hafta 9'da kullanmayacağız.

`test_server.py` dosyasının sonunda, Hafta 7'nin on testinin altında bu haftanın iki testi var:

```python
# Süzme: available=false yalnızca ödünç verilmiş kitapları getirir.
def test_filter_not_available():
    response = client.get("/books", params={"available": False})

    ids = []
    for book in response.json():
        ids.append(book["id"])
    assert ids == [57]


# PUT: kitabın tamamı değişir; gönderilmeyen puan None olur.
def test_replace_book():
    response = client.put("/books/73", json=new_book)

    assert response.status_code == 200
    assert response.json()["title"] == "Test Kitabı"
    assert response.json()["rating"] is None
```

Hafta 9'a bu dosyalarla ve 6.2 alıştırmasında düzelttiğin `server.py` ile başlayacağız. 6.2'yi atlama: Üçüncü değişiklik kodda kalırsa Hafta 9'un ilk isteği, yani Ece'nin 73 numaralı kitaba yorumu, föydeki `201` yerine `409` alır.

---

## 6. Ödev: belge, bildirilen hata ve Deney 1'in testleri

### 6.1 `README.md` belgesine hata yanıtlarını eklemek

Deney 1'de aynı durum kodunun farklı nedenlerle gelebildiğini gördük. API'yi kullanan biri, aldığı hatanın ne anlama geldiğini belgeden öğrenebilmeli. `## Testler` bölümünün üstüne şu bölümü ekle:

```markdown
## Hata yanıtları

| Durum kodu | `detail` | Anlamı |
|---|---|---|
| `404` | `Not Found` | Böyle bir yol yok. Adresi kontrol et: Koleksiyonun adı `/books`. |
| `404` | `Book not found` | Yol doğru, ama bu kimlikle bir kitap yok. |
| `405` | `Method Not Allowed` | Yol var, ama bu HTTP metoduyla bir işlem yok. |
| `409` | `This reader has already reviewed this book` | Bu okur bu kitaba daha önce yorum yazmış. |
| `422` | Hata listesi | İstek alan kurallarına uymuyor. Bkz. "Alan kuralları". |

Yol ve metot doğru, ama istek birden fazla kurala uymuyorsa önce `422` döner: Gövde ve parametreler, kitabın var olup olmadığına bakılmadan kontrol edilir.
```

### 6.2 Kendin yaz: bildirilen ikinci hata

Ekip arkadaşının üçüncü değişikliği hâlâ kodda. Bir okur şunu bildiriyor:

> "Ben Ece. 42 numaralı kitaba yorum yazmıştım. Şimdi 73 numaralı kitaba ilk yorumumu yazmak istedim, ama `409 Conflict` aldım: 'Bu okur bu kitaba zaten yorum yazmış' diyor. Ben bu kitaba hiç yorum yazmadım."

Deney 2'deki altı adımı bu kez kendin izleyeceksin.

**İstenenler:**

1. Bildirimi bir teste çevir: `test_review_other_book`. Test, Ece'nin 73 numaralı kitaba yorumunu göndersin; yanıtın `201` olduğunu ve yorumun kitabının `73` olduğunu kontrol etsin.
2. Testin kaldığını gör. Çıktıdaki `assert` satırında hangi durum kodu görünüyor? Ece'nin bildirdiği kodla aynı mı?
3. Hatanın yerini bul ve düzelt. Bütün testleri çalıştır.
4. Hafta 7'nin 7.2 alıştırmasındaki `test_create_review` testi (Can'ın 42 numaralı kitaba yorumu) bu hatayı neden yakalamadı? Bir cümleyle açıkla. 7.2'yi yapmadıysan test, Hafta 7'nin [7.2 ek notunda](../Week_07/07_Supplement_Exercise_7_2_Answer.md).

**İpucu:** Yorumun kitabı, yanıttaki `book_id` alanında. `409` yanıtını yalnızca bir satır veriyor. O satıra hangi koşulda gelindiğini oku: Sorgu, Ece'nin yorumlarından hangilerini buluyor?

**Kontrol et:** Düzeltmeden sonra sonuç `13 passed` olmalı (7.2 ve 7.3 testlerin varsa daha fazla).

Kodunu yazıp denedikten sonra [ek nottaki cevapla](04_Supplement_Exercise_6_2_Answer.md) karşılaştır.

### 6.3 Kendin yaz: Deney 1'in testleri

Deney 1'in isteklerinden birçoğunun testi yok. Bu ödevde, Deney 1'in iki ana sonucunu koruyan üçünü seçiyoruz: İlk adımın verdiği iki yanıt (2. istek, `404 Not Found`; 3. istek, `405`) ve kontrollerin sırası (4. istek, önce `422`).

**İstenenler:** Bu üç davranış için birer test yaz:

1. `test_wrong_path`: `GET /book/42` isteği `404` alır ve gövde tam olarak `{"detail": "Not Found"}` olur.
2. `test_method_not_allowed`: `DELETE /books` isteği `405` alır.
3. `test_invalid_body_before_missing_book`: 43 numaralı kitaba `{"rating": 9}` gönderen `PATCH` isteği `404` değil `422` alır; hatanın yeri `['body', 'rating']` olur.

**İpucu:** Testlerin her biri Hafta 7'deki `test_get_missing_book` ve `test_negative_book_id` testlerine benziyor. 1. testteki gövde kontrolü, `Book not found` ile `Not Found` yanıtlarını birbirinden ayırıyor; neden önemli olduğunu Deney 1'deki 2. ve 5. isteklerde gördük.

**Kontrol et:** Sonuç `16 passed` olmalı (7.2 ve 7.3 testlerin varsa daha fazla).

Kodunu yazıp denedikten sonra [ek nottaki cevapla](05_Supplement_Exercise_6_3_Answer.md) karşılaştır.

---

## 7. Kendini kontrol et: Bu haftanın yedi sorusu

1. Bir istek sunucuya geldiğinde FastAPI hangi adımlardan geçer? `405` yanıtı hangi adımdan gelir?
2. Deney 1'deki 2. ve 5. isteklerin ikisi de `404` aldı. İkisini ne ayırıyor?
3. 43 numaralı kitaba `{"rating": 9}` gönderen `PATCH` isteği neden `404` değil `422` alıyor?
4. Deney 1'in 9. ve 10. istekleri aynı. Yanıtları neden farklı?
5. `if available:` ile `if available is not None:` hangi istekte farklı sonuç verir? Neden?
6. Bir hata bildirildiğinde neden önce test yazıp testin kaldığını görüyoruz? Önce düzeltseydik ne eksik kalırdı?
7. Ekip arkadaşının üç değişikliğinden sonra on testin hepsi geçti. Bu, değişikliklerin doğru olduğunu gösterir mi? Deney 3'teki tablo bunun nedenini nasıl gösterdi?

### 7.1 Soruların cevapları

1. Önce isteğin yolu ve metodu bir fonksiyonla eşleştirilir. Sonra yol parametreleri, sorgu parametreleri ve gövde, fonksiyonun parametrelerindeki türlere ve kurallara göre kontrol edilir. Bunlar geçerse fonksiyonumuz çalışır ve döndürdüğü nesne yanıt modeline göre JSON'a çevrilir. `405` ilk adımdan gelir: Yol var, ama o metodu karşılayan bir fonksiyon yok.
2. Açıklamaları. 2. istekteki `Not Found` FastAPI'nin yanıtıdır: `/book/42` yolu hiçbir fonksiyonla eşleşmedi ve kodumuz hiç çalışmadı. 5. istekteki `Book not found` bizim `HTTPException` satırımızdan gelir: Yol doğru, fonksiyon çalıştı, ama kitap veritabanında yoktu.
3. Gövde, fonksiyon çağrılmadan önce kontrol edilir. Puan 5'ten büyük olduğu için istek bu adımda `422` ile reddedilir. Kitabın var olup olmadığına bakan kod fonksiyonun içinde olduğu için hiç çalışmaz.
4. Yanıt, isteğin yanında sunucudaki veriye de bağlıdır. 9. istek 57 numaralı kitabı sildi ve `204` aldı. 10. istek geldiğinde kitap artık yoktu; fonksiyon onu bulamadı ve `404` döndü.
5. `GET /books?available=false` isteğinde. `available` değeri `False` olur. `if available:` satırı `False` ile `None` değerini ayırmaz; ikisinde de süzme satırını atlar ve bütün kitaplar gelir. `is not None` ise yalnızca parametrenin hiç gönderilmediği durumda süzmeyi atlar.
6. Kalan bir test, bildirilen hatayı tekrar ürettiğimizi gösterir. Düzeltmeden sonra aynı testin geçmesi, düzeltmenin o hatayı gerçekten giderdiğini kanıtlar. Önce düzeltseydik testin bu hatayı yakalayıp yakalamadığını hiç görmezdik. Testi silmediğimiz için hata geri dönerse test yine kalır.
7. Göstermez. Testler yalnızca kontrol ettikleri davranışları korur. Değişiklikler yapıldığında üç davranışın hiç testi yoktu: `PUT`, `available=false` süzmesi ve başka bir kitaba yorum yazmak. Değişikliklerin üçü de tam bu davranışları bozdu. Deney 3'teki tabloda `PUT` satırı boştu; süzmenin testini Deney 2'de ekledik, yorumunkini 6.2'de ekleyeceksin.

---

## 8. Resmî belgeler

- [FastAPI — Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/): `HTTPException` ve FastAPI'nin kendi hata yanıtları bu sayfada.
- [FastAPI — Query Parameters](https://fastapi.tiangolo.com/tutorial/query-params/): Mantıksal değer olarak kabul edilen yazımlar (`true`, `1`, `yes`, `on` ve karşılıkları) bu sayfada.
- [MDN — 405 Method Not Allowed](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/405)
- [MDN — HTTP PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PUT)
- [pytest — How to write and report assertions in tests](https://docs.pytest.org/en/stable/how-to/assert.html)
- [Python — Truth Value Testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing): `if` satırının hangi değerleri yanlış saydığı bu sayfada.
