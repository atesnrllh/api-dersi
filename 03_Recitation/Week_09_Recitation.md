# Hafta 9 — Recitation

Recitation, dersin yeniden gözden geçirildiği küçük oturumun adı: Yeni konu anlatılmaz, anlaşılmayan yerler soru cevapla açılır. Buradaki soruların kodları [Hafta 9'un sonundaki dosyalardan](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md). `response_model` ve `primary_key` gibi bazı konular daha önceki haftalarda başlamıştı, burada son hâlleriyle ele alınıyor.

## Hafta 9'un kodları

Sorulardaki satırların tamamını bu dosyalarda görebilirsin:

| Dosya | İçinde ne var? |
|---|---|
| [server.py](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md#3-serverpy) | API'nin işlemleri ve veri modelleri: kitaplar, yorumlar ve giriş. |
| [database.py](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md#1-databasepy) | Veritabanı tabloları: kitap, yorum, kullanıcı ve token. |
| [auth.py](../02_Weekly_Materials/Week_09/Starting_Code/auth.py) | İsteğin tokeninden kullanıcıyı bulan `get_current_user`. |
| [passwords.py](../02_Weekly_Materials/Week_09/Starting_Code/passwords.py) | Parolanın özetini üretir ve parolayı kontrol eder. |
| [reset_db.py](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md#2-reset_dbpy) | Veritabanını başlangıç verileriyle yeniden kurar. |
| [test_server.py](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md#4-test_serverpy) | Testler ve `login_as` fonksiyonu. |

Bağlantılar dosyaların Hafta 9 bittiğindeki hâlini açar.

---

## Soru 1: `delete_review` üç parametre istiyor, test neden iki şey veriyor?

### Kullandığımız iki kod

İki kod da [Hafta 9'un sonundaki dosyalardan](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md). Ece'nin numarası 1, Can'ın numarası 2.

**Sunucuda, `server.py`:** Bir yorumu silen fonksiyon.

```python
# Yorumu silme: yalnızca yorumu yazan kullanıcı silebilir; yorum yoksa 404, başkasının yorumuysa 403.
@app.delete("/books/{book_id}/reviews/{review_id}", status_code=204)
def delete_review(book_id: int = Path(gt=0), review_id: int = Path(gt=0), user: User = Depends(get_current_user)):
    with Session(engine) as session:
        review = session.get(Review, review_id)

        if review is None or review.book_id != book_id:
            raise HTTPException(status_code=404, detail="Review not found")

        if review.user_id != user.id:
            raise HTTPException(status_code=403, detail="You can only delete your own reviews")

        session.delete(review)
        session.commit()
```

**Testte, `test_server.py`:** Can, Ece'nin yorumunu silmeye çalışıyor.

```python
# Yorum silme: başkasının yorumu silinemez; yorum yerinde kalır.
def test_delete_other_users_review():
    response = client.delete("/books/42/reviews/1", headers=login_as("Can", "can-parola"))
    assert response.status_code == 403

    response = client.get("/books/42/reviews")
    assert len(response.json()) == 1
```

### Cevap

Çünkü test `delete_review` fonksiyonunu çağırmıyor, sunucuya bir istek gönderiyor. `client.delete` parantezindekiler isteğin parçaları: önce adres, sonra başlık. Fonksiyonu FastAPI çağırıyor ve üç parametreyi bu istekten kendisi dolduruyor.

### Üç değer tam olarak nereye giriyor?

Test isteği gönderiyor:

```python
client.delete("/books/42/reviews/1", headers=login_as("Can", "can-parola"))
```

Sunucudaki fonksiyon onu karşılıyor. Parametreleri alt alta yazdık, fonksiyon aynı:

```python
@app.delete("/books/{book_id}/reviews/{review_id}", status_code=204)
def delete_review(
    book_id: int = Path(gt=0),                 # 42   ← adresteki {book_id}
    review_id: int = Path(gt=0),               # 1    ← adresteki {review_id}
    user: User = Depends(get_current_user),    # Can  ← başlıktaki token
):
```

İlk ikisi adresten doğrudan okunuyor. Üçüncüsü birkaç adımda geliyor.

### Can, `user` parametresine nasıl ulaşıyor?

`login_as` fonksiyonunun çıktısı kullanılıyor, ama `user` parametresine değil, isteğin **başlığına** gidiyor. Adım adım bakalım.

**Adım 1, testte: Önce `login_as` çalışıyor.** Python, `client.delete` fonksiyonunu çağırmadan önce parantezin içini hesaplar.

```python
def login_as(username, password):
    response = client.post("/login", json={"username": username, "password": password})
    token = response.json()["access_token"]
    return {"Authorization": "Bearer " + token}
```

Bu fonksiyon sunucuya ayrı bir giriş isteği gönderiyor. Sunucu bir token üretiyor ve tablosuna yazıyor: "`7c1f…` tokeni 2 numaranın", yani Can'ın. (`7c1f…` örnek bir değer, her girişte değişir.)

**Adım 2, testte: Çıktı başlığa konuyor.** Satır artık şu hâle geldi:

```python
client.delete("/books/42/reviews/1", headers={"Authorization": "Bearer 7c1f…"})
```

İstek bu hâliyle gidiyor. İçinde "Can" yazmıyor, yalnızca token var. `login_as` fonksiyonunun işi burada bitti.

**Adım 3, sunucuda: `get_current_user` çalışıyor.** FastAPI, `Depends(get_current_user)` yazısını görünce `delete_review` fonksiyonundan önce bunu çağırıyor:

```python
def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(bearer)):
    with Session(engine) as session:
        token = session.get(Token, credentials.credentials)    # 7c1f… satırını buldu, user_id 2

        if token is None:
            raise HTTPException(status_code=401, detail="Invalid token", headers={"WWW-Authenticate": "Bearer"})

        return session.get(User, token.user_id)                # 2 numaralı kullanıcı: Can
```

**Adım 4, sunucuda: Dönen kullanıcı `user` oluyor.** `return` ile dönen kayıt `user` parametresine giriyor:

```python
user.id          # 2
user.username    # "Can"
```

**Adım 5, sunucuda: `delete_review` çalışıyor.** Ece'nin yorumunun sahibi 1, isteği gönderen 2:

```python
if review.user_id != user.id:    # 1 != 2, farklı
    raise HTTPException(status_code=403, detail="You can only delete your own reviews")
```

Test de bu 403 yanıtını bekliyordu.

### Önce token mı, adresteki sayılar mı kontrol ediliyor?

Önce token. Tokensiz bir `DELETE /books/0/reviews/1` isteğinde iki hata var: Token yok, 0 da kurala uymuyor. Yanıt `422` değil, `401` olur, çünkü istek token kontrolünde takılır ve sayılara sıra gelmez.

### Kısaca

- **`login_as` testte çalışıyor:** Can'ın adını ve parolasını tokene çeviriyor.
- **`get_current_user` sunucuda çalışıyor:** Tokeni yeniden Can'a çeviriyor.

**Neden doğrudan `user=Can` göndermiyoruz?** Çünkü istemci ile sunucu arasında yalnızca istek gidip geliyor. İstemci "ben Can'ım" diye yazabilseydi herkes istediği adı yazardı. Token ise sunucunun kendi tablosundan kontrol edilebiliyor.

---

## Soru 2: İki silme fonksiyonu var. `client.delete("/books/42")` hangisine gidiyor?

### Kullandığımız kodlar

Kodlar yine [Hafta 9'un sonundaki dosyalardan](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md).

**Testte, `test_server.py`:** İsteği bu fonksiyonun ilk satırı gönderiyor.

```python
# Kitap silme: kitabın yorumlarını veritabanı da siler.
def test_delete_book_deletes_reviews():
    response = client.delete("/books/42")    # sorumuzdaki istek
    assert response.status_code == 204

    with Session(engine) as session:
        statement = select(Review).where(Review.book_id == 42)
        reviews = session.exec(statement).all()

    assert reviews == []
```

**Sunucuda, `server.py`:** İki silme fonksiyonunun başlıkları.

```python
@app.delete("/books/{book_id}", status_code=204)
def delete_book(book_id: int = Path(gt=0)):
```

```python
@app.delete("/books/{book_id}/reviews/{review_id}", status_code=204)
def delete_review(book_id: int = Path(gt=0), review_id: int = Path(gt=0), user: User = Depends(get_current_user)):
```

### Cevap

`delete_book` fonksiyonuna gidiyor. FastAPI seçimi isteğin iki bilgisine bakarak yapıyor: **adres** (`/books/42`) ve **metot** (`DELETE`).

### FastAPI hangi fonksiyonların olduğunu nereden biliyor?

Dekoratörlerden. Sunucu başlarken her `@app...` satırı, altındaki fonksiyonu bir listeye yazıyor: metot, adres ve çalışacak fonksiyon. Listenin sırası, dosyadaki sıra. İstek gelince dekoratör yeniden çalışmıyor, FastAPI bu hazır listeye bakıyor.

### FastAPI, `server.py` dosyasındaki işlemlere hangi sırayla bakıyor?

En üstten başlayıp teker teker. Her işlemde **önce adrese** bakıyor. Adres uyarsa **sonra metoda** bakıyor. İkisi de uyunca duruyor.

| Sıra | İşlem | Adres uyuyor mu? | Metot uyuyor mu? | Sonuç |
|---|---|---|---|---|
| 1 | `GET /books` | Hayır | Bakılmadı | Sonrakine geç |
| 2 | `GET /books/{book_id}` | Evet | Hayır | Sonrakine geç |
| 3 | `POST /books` | Hayır | Bakılmadı | Sonrakine geç |
| 4 | `DELETE /books/{book_id}` | Evet | Evet | `delete_book` seçildi, arama bitti |
| 5 | `PUT /books/{book_id}` | Bakılmadı | Bakılmadı | Buraya geçilmedi |

- **1. sıra:** Bu adres yalnızca `/books`. İstekte bir de `/42` var, adres uymuyor. Metoda bakmaya gerek kalmıyor.
- **2. sıra:** `{book_id}` yerine 42 geliyor, adres uyuyor. Ama bu işlem GET, istek ise DELETE.
- **3. sıra:** Adres 1. sıradakiyle aynı, yine uymuyor.
- **4. sıra:** Adres uyuyor, metot da DELETE. Aranan fonksiyon bulundu.
- **5. sıra:** Arama bittiği için buraya geçilmedi. `delete_review` da 9. sırada, ona da hiç bakılmadı.

### Sıra `delete_review` fonksiyonuna gelseydi seçilir miydi?

Hayır, adresi uymuyor. Adresler parça parça karşılaştırılıyor:

```text
istek          /books/42                              2 parça
delete_book    /books/{book_id}                       2 parça, uyuyor
delete_review  /books/{book_id}/reviews/{review_id}   4 parça, uymuyor
```

`{book_id}` yerine herhangi bir parça gelebilir. `books` ve `reviews` ise aynen yazılmış olmalı. `/books/42/reviews/1` isteği de bu yüzden `delete_review` fonksiyonuna gider.

### Fonksiyon seçilince sırada ne var?

Parametreleri. `delete_book` fonksiyonunun tek parametresi var:

```python
book_id: int = Path(gt=0)
```

Soldan sağa okuyalım:

1. **`book_id`, parametrenin adı.** Adreste de aynı ad var: `{book_id}`. FastAPI adları eşleştiriyor ve adreste o yere yazılanı alıyor: "42". Adres bir metin olduğu için bu da henüz bir metin.
2. **`int`, parametrenin türü.** Tam sayı demek. FastAPI "42" metnini 42 sayısına çeviriyor.
3. **`Path(gt=0)`, kitap numarasının kuralı.** `gt`, "greater than", yani "büyüktür": Kitap numarası sıfırdan büyük olmalı. 42 bu kurala uyuyor.

Hepsi tamam, fonksiyon `book_id = 42` ile çalışıyor.

**`Path` neden var, adres kontrolü bitmemiş miydi?** Bitmişti, `Path` adresi yeniden kontrol etmiyor. `int` yalnızca "tam sayı olsun" diyebiliyor. "Sıfırdan büyük olsun" kuralını yazmak için ayrı bir yer gerekiyor, `Path(...)` o yer. Adı da kuralın adresin yolundan gelen bir değere ait olduğunu gösteriyor.

**Adreste kitap numarası yerine "abc" ya da 0 yazılırsa ne oluyor?** İstek başka bir fonksiyona geçmiyor. Yine `delete_book` seçiliyor, ama fonksiyon çalışmadan `422` dönüyor:

- `/books/abc`: "abc" sayıya çevrilemiyor, `int` şartına uymuyor.
- `/books/0`: 0, sıfırdan büyük değil, `gt=0` kuralına uymuyor.

### İstek, `server.py` dosyasındaki hiçbir işleme uymuyorsa ne oluyor?

FastAPI bütün `@app...` satırlarına bakıyor, hem adresi hem metodu uyan bir işlem bulamıyor. Hiçbir fonksiyon çalışmıyor, yanıtı FastAPI kendisi veriyor:

- **Adres hiçbir işlemde yoksa `404`:** Örneğin `DELETE /kitaplar/42`. Dosyada `/kitaplar` ile başlayan bir adres yok.
- **Adres var, ama o adreste bu metot yoksa `405`:** Örneğin `DELETE /books`. Dosyada `/books` adresi için yalnızca `@app.get` ve `@app.post` var, `@app.delete` yok.

### Kısaca

Önce adres, sonra metot. İkisi de uyan ilk fonksiyon seçilir. En son, seçilen fonksiyonun parametrelerine bakılır.

---

## Soru 3: `BookPublic` modelinin kodunda yalnızca `id` var. Öteki alanlar nereden geliyor?

### Kullandığımız kodlar

İkisi de [Hafta 9'un sonundaki](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md) `server.py` dosyasında, alt alta duruyor:

```python
class BookCreate(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")

    title: str = Field(min_length=1)
    author: Author
    available: bool
    tags: list[str]
    rating: float | None = Field(default=None, ge=0, le=5)


class BookPublic(BookCreate):
    model_config = ConfigDict(strict=False, extra="ignore")

    id: int
```

### Cevap

Parantezin içindeki `BookCreate` modelinden geliyor. `class BookPublic(BookCreate)` şunu söylüyor: "`BookCreate`'in alanlarını al, üstüne benim yazdıklarımı ekle." Buna **miras alma (inheritance)** denir.

### `BookPublic` modelinde toplam hangi alanlar var?

Altı alan. Beşi hazır geliyor, birini kendisi ekliyor:

| Alan | Nereden geliyor? |
|---|---|
| `title` | `BookCreate` |
| `author` | `BookCreate` |
| `available` | `BookCreate` |
| `tags` | `BookCreate` |
| `rating` | `BookCreate` |
| `id` | `BookPublic`'in kendisi |

### Neden alanları yeniden yazmıyoruz?

Yazabilirdik, sonuç aynı olurdu. Ama aynı beş satır iki yerde dururdu. Yarın kitaba `year` alanı eklersek iki yeri de değiştirmemiz gerekirdi. Miras alınca `BookCreate`'e bir kez yazmak yetiyor, `BookPublic` onu kendiliğinden alıyor.

### `id` neden `BookCreate` içinde değil?

Çünkü iki model farklı yönlerde kullanılıyor:

- **`BookCreate`:** Yeni kitap eklerken istemcinin gönderdiği gövde. Kitabın numarasını istemci seçmez, veritabanı verir.
- **`BookPublic`:** İstemciye giden yanıt. Kitap artık kaydedildi, numarası belli.

### `model_config` neden iki modelde de var?

O da miras geliyor. `BookPublic` farklı bir ayar istediği için aynı adla yeniden yazıyor, kendi yazdığı geçerli oluyor:

- **`BookCreate` sıkı:** İstemciden gelen veride türler tam tutmalı (`strict=True`), fazladan alan olmamalı (`extra="forbid"`).
- **`BookPublic` gevşek:** Sunucunun kendi verisini taşıyor, orada bu sıkılığa gerek yok.

### `BookCreate(BaseModel)` parantezindeki `BaseModel` ne?

O da miras alma. `BaseModel`, Pydantic paketinden geliyor ve sınıfa veriyi kontrol etme işini kazandırıyor. `BookPublic` bunu `BookCreate` üzerinden alıyor.

### Kısaca

Parantezdeki sınıf, alanların hazır geldiği yer. Altına yalnızca yeni olanı ya da değişeni yazıyoruz.

---

## Soru 4: `response_model=BookPublic` ve `book_data: BookUpdate` ne demek?

Kodlar [Hafta 9'un sonundaki](../02_Weekly_Materials/Week_09/04_Supplement_Final_Files.md) `server.py` dosyasından:

![update_book fonksiyonunun tamamı. Mavi ok book_data parametresinden BookUpdate modeline, yeşil ok response_model ayarından BookPublic modeline gidiyor.](Gorseller/01_update_book_modelleri.svg)

### Cevap

İkisi de bir model gösteriyor. **Mavi** olan isteğin gövdesini, **yeşil** olan istemciye giden yanıtı anlatıyor.

Örneğimiz, 42 numaralı kitabın puanını 4 yapmak:

```python
client.patch("/books/42", json={"rating": 4})
```

### Mavi: `book_data: BookUpdate` ne demek?

Soru 2'deki fonksiyonu hatırlayalım:

```python
def delete_book(book_id: int = Path(gt=0)):
```

Orada `book_id` parametresini `int` türünde bekliyorduk, yani tam sayı. Buradaki fonksiyonda ise iki parametre var:

```python
def update_book(book_data: BookUpdate, book_id: int = Path(gt=0)):
```

- **`book_id`:** Yine `int` türünde bekliyoruz. Soru 2'dekiyle aynı.
- **`book_data`:** `BookUpdate` türünde bekliyoruz. Yeni olan bu.

`int` tek bir sayı. `BookUpdate` ise bizim yazdığımız bir model, içinde birkaç alan var. Mavi oku izleyince o alanları görüyoruz.

- **Ne geliyor?** İsteğin gövdesi: `{"rating": 4}`. FastAPI, türü model olan parametreyi gövdeden alıyor.
- **Neden yalnızca `rating` yetiyor?** Modeldeki alanların hepsinin varsayılan değeri var, hiçbiri zorunlu değil.
- **Nerede kullanılıyor?** Fonksiyonun içinde: `changes = book_data.model_dump(...)`.
- **Gövde modele uymazsa?** Yani istemcinin gönderdiği veri, `BookUpdate` modelinde yazan kurallara uymuyorsa: Fonksiyon çalışmadan `422` dönüyor. Örneğin `{"rating": 9}`: puan en fazla 5. Ya da `{"colour": "red"}`: modelde böyle bir alan yok.

### Yeşil: `response_model=BookPublic` ne demek?

"Yanıtı `BookPublic` modeline göre hazırla" demek. Yeşil oku izleyince yanıtta hangi alanların olacağını görüyoruz.

- **Ne zaman kullanılıyor?** En sonda. Fonksiyon `return book` ile tablodaki kitabın tamamını döndürüyor. FastAPI yanıtı göndermeden önce bu modele bakıyor.
- **Yanıta neler giriyor?** `id` ve `BookCreate`'ten hazır gelen beş alan (Soru 3).
- **Ne girmiyor?** `internal_note`, yani yalnızca kütüphanenin görmesi gereken not. `response_model` yazmasaydık o da istemciye giderdi.

Örneğimizin yanıtı:

```text
{"title": "API Yolculuğu", "author": {"first_name": "Deniz", "last_name": "Kaya"}, "available": true, "tags": ["software", "education"], "rating": 4.0, "id": 42}
```

### Kısaca

Mavi içeri gireni kontrol eder, yeşil dışarı çıkanı süzer.

---

## Soru 5: Neden `response_model=list[ReviewPublic]` yazdık da `response_model=ReviewPublic` yazmadık?

Kitabı değiştirirken modelin adını tek başına yazmıştık:

```python
@app.patch("/books/{book_id}", response_model=BookPublic)
```

Yorumları getirirken ise modelin adını `list[...]` içine yazdık:

```python
@app.get("/books/{book_id}/reviews", response_model=list[ReviewPublic])
def get_reviews(book_id: int = Path(gt=0)):
    ...
    statement = select(Review).where(Review.book_id == book_id).order_by(Review.id)
    return session.exec(statement).all()
```

### Cevap

Çünkü `get_reviews` tek bir yorum değil, **yorum listesi** döndürüyor. Bir kitabın birden çok yorumu olabilir. `list[ReviewPublic]` şu demek: "Yanıt bir liste, içindeki her yorum `ReviewPublic` modeline uyuyor."

### Liste döndürdüğünü nereden anlıyoruz?

Son satırdaki `.all()` ifadesinden. Kitabın bütün yorumlarını bir liste olarak veriyor. Tek yorum varsa liste tek elemanlı, hiç yoksa boş olur.

### Kitabı değiştirirken neden `list` yazmadık?

Çünkü orada tek bir kitabı değiştirip o kitabı döndürüyoruz: `return book`. Tek kayıt olduğu için modelin adı yetiyor.

### Burada yalnızca `ReviewPublic` yazsaydık ne olurdu?

Yanıt `500` olurdu. FastAPI tek bir yorum beklerdi, fonksiyon ona liste verirdi.

### Kısaca

Tek kayıt dönüyorsa modelin adı, liste dönüyorsa `list[modelin adı]`.

---

## Soru 6: `delete_book` fonksiyonunda neden iki tane `status_code` var?

```python
@app.delete("/books/{book_id}", status_code=204)
def delete_book(book_id: int = Path(gt=0)):
    with Session(engine) as session:
        book = session.get(Book, book_id)

        if book is None:
            raise HTTPException(status_code=404, detail="Book not found")

        session.delete(book)
        session.commit()
```

### a) Dekoratördeki `status_code` değerinin bir ayrıcalığı mı var?

Üstünlüğü yok, görevi farklı. İkisi iki ayrı sonuç için yazılmış:

- **Dekoratördeki `204`:** Fonksiyon hatasız biterse gidiyor. Örneğin `DELETE /books/42`: Kitap var, siliniyor, yanıt `204`.
- **`raise` satırındaki `404`:** Kitap bulunamazsa gidiyor. Örneğin `DELETE /books/999`: Kitap yok, fonksiyon `raise` satırında duruyor, yanıt `404`.

Her istekte ikisinden yalnızca biri gidiyor. `raise` çalışırsa dekoratördeki kod kullanılmıyor.

### b) Dekoratöre `status_code=400` yazsaydık ve silme düzgün çalışsaydı, istemciye `400` gider miydi?

```python
@app.delete("/books/{book_id}", status_code=400)    # bilerek yanlış
```

Evet, giderdi. Kitap silinirdi, ama istemci `400` görürdü.

FastAPI yalnızca fonksiyonun hatasız bitip bitmediğine bakıyor. Hatasız bittiyse dekoratördeki sayıyı olduğu gibi gönderiyor. "Silme başarılı oldu, 400 buna uymuyor" diye düşünmüyor. Doğru kodu yazmak bizim işimiz.

### c) Dekoratöre yanlış kod yazmanın zararı ne, bu yanlışı nasıl fark ederiz?

Önce iki kodun istemciye ne söylediğine bakalım:

- **`204` (No Content):** "İşlem başarılı, sana gönderecek bir veri yok." Silme için doğru kod bu: Kitap silindi, geriye gönderecek bir şey kalmadı.
- **`400` (Bad Request):** "İsteğin hatalı, işlemi yapmadım."

**Zararı:** Kitap silindiği hâlde istemciye `400` giderse, istemci silmenin olmadığını sanır ve belki yeniden dener. Bu kez de `404` alır, çünkü kitap ilk istekte silinmişti. `204` gitseydi işin bittiğini bilir, yeniden denemezdi.

**Nasıl fark ederiz?** Testle. Soru 2'deki test kitabı siliyor ve başarı kodunu, yani `204`'ü bekliyor:

```python
response = client.delete("/books/42")
assert response.status_code == 204
```

Dekoratörde `400` yazsaydı `400 == 204` doğru olmayacağı için bu test kalırdı.

### Kısaca

Dekoratördeki kod, fonksiyon hatasız bitince gider. Hangi sayıyı yazarsak o gider, FastAPI anlamını kontrol etmez.

---

## Soru 7: `primary_key=True` ne demek, ne işe yarıyor?

```python
class Book(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    title: str
    ...
```

### Cevap

**Birincil anahtar (primary key)**, tablodaki her satırı ötekilerden ayıran sütun. `Book` tablosunda bu sütun `id`, yani kitabın numarası:

```text
 id | title
----+---------------------
 42 | API Yolculuğu
 57 | Veriyle İlk Adımlar
```

"42 numaralı kitap" deyince tek bir satırdan söz ediyoruz. Veritabanı bunun için iki kuralı kendisi uyguluyor:

- **Aynı değer iki kez olamaz.** İkinci bir 42 eklenmek istenirse reddeder.
- **Boş olamaz.** Her kitabın bir numarası olmak zorunda.

### a) Kodda nerede işimize yarıyor?

Tek bir kaydı bulurken. `session.get` her zaman birincil anahtarla arar:

```python
book = session.get(Book, book_id)
```

"`Book` tablosunda birincil anahtarı 42 olan satırı getir" demek. "`id` sütununda ara" diye yazmıyoruz, çünkü hangi sütunun birincil anahtar olduğu modelde yazıyor.

### b) Kitabın adını birincil anahtar yapsaydık olmaz mıydı?

Sorun çıkarırdı. Aynı adda iki kitap olabilir, ikincisini ekleyemezdik. Ad sonradan düzeltilebilir de. Numara ise tek ve değişmiyor. Yorumlar da bu yüzden kitaba adıyla değil, numarasıyla bağlı: `book_id`.

### c) Birincil anahtar boş olamaz dedik. Neden `int | None` ve `default=None` yazıyor?

```python
id: int | None = Field(default=None, primary_key=True)
```

- **`int | None`:** "`id` ya bir tam sayıdır ya da boştur."
- **`default=None`:** "Bir değer verilmezse boş olsun."

Boş olmasına izin veriyoruz, çünkü kitap Python'da oluşturulduğu anda numarası henüz belli değil. `create_book` fonksiyonundan üç satırı izleyelim:

```python
book = Book.model_validate(book_data.model_dump())    # book.id → None
session.add(book)                                     # book.id → None
session.commit()                                      # veritabanı 74 numarasını verdi
```

1. **`model_validate`:** İstemcinin gönderdiği bilgilerden bir kitap oluşturuyor. İstemci numara göndermedi, o yüzden `id` boş.
2. **`session.add`:** Kitabı kaydedilecekler arasına koyuyor. Henüz tabloya yazılmadı, `id` hâlâ boş.
3. **`session.commit`:** Kitap tabloya yazılıyor. Tablodaki son kitap 73 numaraydı, veritabanı buna `74` veriyor. Artık `book.id` 74.

Yani iki ayrı yer var:

- **Python'daki `book` nesnesi:** Kaydedilene kadar `id` boş olabilir. `int | None` bunun için.
- **Veritabanındaki tablo:** `id` hiçbir zaman boş olmaz. Satır, numarasıyla birlikte yazılır.

**Numarayı neden biz vermiyoruz?** İki kişi aynı anda kitap eklerse ikisi de 74 numarayı seçebilirdi. Numaraları tek yerden, veritabanı dağıtınca herkes farklı numara alıyor.

### d) Birincil anahtar hep `id` mi olur?

Hayır. `Token` tablosunda birincil anahtar, tokenin kendisi:

```python
class Token(SQLModel, table=True):
    value: str = Field(primary_key=True)
    user_id: int = Field(foreign_key="users.id", ondelete="CASCADE")
```

Her token zaten farklı, ayrıca numaraya gerek yok. `session.get(Token, ...)` bu yüzden token metniyle arıyor. Burada `default=None` da yok, çünkü değeri veritabanı değil, giriş sırasında biz üretiyoruz.

### Kısaca

Birincil anahtar, bir satırın kimliğidir: tektir, boş olamaz ve `session.get` kaydı onunla bulur.

---

## Soru 8: `foreign_key` nedir, neden kullanılıyor?

```python
class Review(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    book_id: int = Field(foreign_key="book.id", ondelete="CASCADE")
    user_id: int = Field(foreign_key="users.id")
    ...
```

### Cevap

**Yabancı anahtar (foreign key)**, bir tablodaki satırı başka bir tablodaki satıra bağlayan sütun. Değeri, öteki tablonun birincil anahtarı.

Ece'nin yorumuna bakalım:

```text
review tablosu
 id | book_id | user_id | comment
----+---------+---------+--------------------------------
  1 |      42 |       1 | Konuları örneklerle anlatıyor.

book tablosu                  users tablosu
 id | title                    id | username
----+----------------         ----+----------
 42 | API Yolculuğu             1 | Ece
```

- **`book_id` 42:** Bu yorum, `book` tablosundaki 42 numaralı kitabın.
- **`user_id` 1:** Bu yorumu, `users` tablosundaki 1 numaralı kullanıcı yazdı.

`foreign_key="book.id"` şöyle okunuyor: "Buradaki değer, `book` tablosunun `id` sütununda bulunan bir numara olmalı."

### a) `foreign_key` yazmasak, yalnızca `book_id: int` desek olmaz mıydı?

Sayı yine kaydedilirdi, ama veritabanı onun bir kitap numarası olduğunu bilmezdi. 999 numaralı kitap yokken `book_id` değeri 999 olan bir yorum yazılabilirdi. Hiçbir kitaba ait olmayan bir yorumumuz olurdu.

`foreign_key` yazınca veritabanı her kayıtta kontrol ediyor: Böyle bir kitap yoksa yorumu reddediyor.

### b) `create_review` kitabın varlığına zaten bakıyor. Bu kontrol neden iki yerde?

```python
if session.get(Book, book_id) is None:
    raise HTTPException(status_code=404, detail="Book not found")
```

Görevleri farklı:

- **Koddaki kontrol istemci için.** Ona anlaşılır bir yanıt veriyor: `404`, "Book not found".
- **Veritabanındaki kontrol veri için.** Kodda bu satırı unutsak bile yanlış kayıt tabloya giremez.

### c) Kitap silinirse yorumlarına ne oluyor?

Yorumlar silinen kitabın numarasını gösterir hâlde kalamaz. Ne olacağını `ondelete` söylüyor:

- **`ondelete="CASCADE"`, `book_id` satırında:** Kitap silinince yorumları da silinir. Soru 2'deki testin adı da bunu söylüyor: `test_delete_book_deletes_reviews`.
- **`ondelete` yok, `user_id` satırında:** Yorumu olan bir kullanıcı silinmek istenirse veritabanı izin vermez.

### d) Birincil anahtarla farkı ne?

- **Birincil anahtar**, satırın kendi numarası. Tabloda tekrar edemez.
- **Yabancı anahtar**, başka bir satırın numarası. Tekrar edebilir: 42 numaralı kitabın on yorumu varsa on satırda da `book_id` 42 olur.

### Kısaca

Birincil anahtar "ben kimim?", yabancı anahtar "ben kime bağlıyım?" sorusuna cevap verir.

---

## Soru 9: Bu uzun `select` satırı ne demek? `where` gibi başka neler kullandık?

```python
statement = select(Review).where(Review.book_id == book_id).where(Review.user_id == user.id)
```

### Cevap

Bu satır, veritabanına sorulacak soruyu hazırlıyor. Soldan sağa üç parçası var. Can'ın (numarası 2) 73 numaralı kitaba yorum göndermek istediğini düşünelim:

- **`select(Review)`:** `review` tablosundan yorumları seç.
- **`.where(Review.book_id == book_id)`:** Yalnızca 73 numaralı kitabın yorumları kalsın.
- **`.where(Review.user_id == user.id)`:** Onların içinden yalnızca Can'ın yazdıkları kalsın.

Tamamı şu soru: **"Can bu kitaba daha önce yorum yazmış mı?"** İki `where` art arda gelince ikisi de sağlanmalı, aralarında "ve" var gibi. Veritabanına giden SQL'in koşul kısmı da öyle:

```sql
FROM review WHERE review.book_id = 73 AND review.user_id = 2
```

### a) Bu satır çalışınca yorum geliyor mu?

Hayır, bu satır soruyu yalnızca hazırlıyor. Soruyu gönderen, `session.exec`:

```python
if session.exec(statement).first() is not None:
    raise HTTPException(status_code=409, detail="This reader has already reviewed this book")
```

`.first()` ilk sonucu veriyor. Sonuç varsa Can daha önce yazmış demek, yanıt `409`. Sonuç yoksa `None` geliyor ve yeni yorum kaydediliyor.

### b) `where` gibi başka neler kullandık?

**Soruyu hazırlayanlar:**

| Parça | Ne yapıyor? | Nerede kullandık? |
|---|---|---|
| `select(Book)` | Hangi tablodan seçileceğini söyler. | Bütün sorgularda |
| `.where(...)` | Koşula uyan satırları bırakır. | Kitabın yorumları, girişte kullanıcıyı bulmak |
| `.order_by(Book.id)` | Sonuçları parantezde yazan sütuna göre, küçükten büyüğe sıralar. Burada kitabın numarasına göre: 42, 57, 73. | Kitap listesinde `Book.id`, yorum listesinde `Review.id` ile |

**Soruyu gönderip sonucu alanlar:**

| Parça | Ne yapıyor? | Nerede kullandık? |
|---|---|---|
| `session.exec(statement)` | Soruyu veritabanına gönderir. | Bütün sorgularda |
| `.all()` | Bütün sonuçları liste olarak verir. | Listelerde (Soru 5) |
| `.first()` | İlk sonucu verir, sonuç yoksa `None`. | Girişte, ikinci yorum kontrolünde |

### Kısaca

`select` nereden, `where` hangileri, `order_by` hangi sırayla. `session.exec` soruyu gönderir, `.all()` ya da `.first()` sonucu alır.

---

## Soru 10: `session.get` varken neden `select` yazıyoruz?

İkisi de veritabanından kayıt getiriyor:

```python
book = session.get(Book, book_id)
```

```python
statement = select(User).where(User.username == login_data.username)
user = session.exec(statement).first()
```

### Cevap

`session.get` kaydı yalnızca **birincil anahtarıyla** bulabiliyor (Soru 7). Elimizde kaydın numarası varsa kısa yol o. Numarayı bilmiyorsak ya da birden çok kayıt istiyorsak `select` gerekiyor.

### a) Girişte `session.get` neden işe yaramıyor?

Ece giriş yaparken ne gönderiyor? Adını ve parolasını:

```text
{"username": "Ece", "password": "ece-parola"}
```

Numarasının 1 olduğunu göndermiyor. `users` tablosunun birincil anahtarı ise `id`. Elimizdeki bilgi birincil anahtar olmadığı için ada göre arıyoruz: `where(User.username == ...)`.

`session.get(User, "Ece")` yazsaydık, "numarası Ece olan kullanıcıyı getir" demiş olurduk. Böyle bir numara olamaz.

### b) Kitabın yorumlarını getirirken neden işe yaramıyor?

```python
statement = select(Review).where(Review.book_id == book_id).order_by(Review.id)
return session.exec(statement).all()
```

`session.get` en fazla **bir** kayıt verir. Burada bir kitabın bütün yorumlarını istiyoruz, kaç tane olduğunu da bilmiyoruz.

### c) Tek kitabı `select` ile de getirebilir miydik?

Evet, sonuç aynı olurdu:

```python
book = session.get(Book, book_id)                                        # kısa yol
book = session.exec(select(Book).where(Book.id == book_id)).first()      # aynı işin uzun yolu
```

İkisi de kitabı bulamazsa `None` veriyor. Numara elimizde olduğu için kısa olanı seçiyoruz.

### Kısaca

Elimde birincil anahtar var ve tek kayıt istiyorum: `session.get`. Başka bir bilgiyle arıyorum ya da liste istiyorum: `select`.

---

## Soru 11: `{"Authorization": "Bearer " + token}` ne demek, `user: User = Depends(get_current_user)` ile ilgisi ne?

**Testte, tokeni alıp isteğe hazırlayan fonksiyon:**

```python
def login_as(username, password):
    response = client.post("/login", json={"username": username, "password": password})
    token = response.json()["access_token"]
    return {"Authorization": "Bearer " + token}
```

**Sunucuda, kullanıcıyı isteyen fonksiyon:**

```python
def delete_review(book_id: int = Path(gt=0), review_id: int = Path(gt=0), user: User = Depends(get_current_user)):
```

### Cevap

İkisi aynı işin iki ucu. `login_as` tokeni isteğe eklenecek hâle getiriyor. Sunucuda `get_current_user` o tokenin sahibini buluyor, `Depends` de onu `user` parametresine veriyor.

### a) `{"Authorization": "Bearer " + token}` nedir?

Bildiğimiz bir Python sözlüğü. Token `abc123` olsaydı şu dönerdi:

```python
{"Authorization": "Bearer abc123"}
```

- **`Authorization`:** Başlığın adı. Kimlik bilgisi bu başlıkta gönderilir.
- **`Bearer`:** "Taşıyan" demek. Arkasından bir token geldiğini söyler. Tokenden bir boşlukla ayrılır.
- **`+ token`:** Tokeni bu metnin sonuna ekler.

### b) Bu sözlük nereye gidiyor?

Testte `headers=` ile isteğe ekleniyor:

```python
response = client.delete("/books/42/reviews/1", headers=login_as("Can", "can-parola"))
```

Sunucuya giden istek:

```text
DELETE /books/42/reviews/1
Authorization: Bearer abc123
```

### c) `user: User = Depends(get_current_user)` ne yapıyor?

FastAPI'ye şunu söylüyor: "Önce `get_current_user` fonksiyonunu çalıştır, döndürdüğünü `user` parametresine koy."

1. `get_current_user` başlıktaki `abc123` tokenini alıyor ve veritabanında arıyor.
2. Token yoksa yanıt `401` oluyor, `delete_review` hiç çalışmıyor.
3. Token varsa sahibini, yani Can'ı döndürüyor. `delete_review` çalışırken `user` artık Can.

`get_current_user` parantezsiz yazılıyor, çünkü fonksiyonu biz çağırmıyoruz. Adını veriyoruz, her istekte FastAPI çağırıyor.

### d) `Authorization` başlığı önceki haftalarda neden yoktu?

Çünkü Hafta 9'a kadar sunucu isteği kimin gönderdiğine bakmıyordu, herkes her işlemi yapabiliyordu. Hafta 9'da bir kural geldi: **Yorumu yalnızca yazan kişi silebilir.** `DELETE /books/42/reviews/1` hangi yorumun silineceğini söylüyor, ama kimin silmek istediğini söylemiyor. Bunu `Authorization` başlığı söylüyor.

Başlık göndermenin kendisi ise yeni değil. Hafta 1'de aynı yazımı kullanmıştık:

```python
headers={"Accept": "application/json"}
```

`Authorization` adını ve `Bearer` yazımını biz seçmedik, bunlar HTTP'nin kuralı. Sunucudaki `HTTPBearer()` da bu yazımı bekliyor. Başka türlü yazarsak yanıt `401` olur.

### Kısaca

`login_as` tokeni başlığa koyar, `get_current_user` başlıktaki tokenden kullanıcıyı bulur, `Depends` o kullanıcıyı `user` parametresine verir.
