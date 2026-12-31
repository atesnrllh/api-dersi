# Recitation

Recitation, dersin yeniden gözden geçirildiği küçük oturumun adı: Yeni konu anlatılmaz, anlaşılmayan yerler soru cevapla açılır. Buradaki sorular bütün haftalardan gelebilir; her soru, kullandığı kodla başlar.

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

### Kısaca

- **`login_as` testte çalışıyor:** Can'ın adını ve parolasını tokene çeviriyor.
- **`get_current_user` sunucuda çalışıyor:** Tokeni yeniden Can'a çeviriyor.

**Neden doğrudan `user=Can` göndermiyoruz?** Çünkü istemci ile sunucu arasında yalnızca istek gidip geliyor. İstemci "ben Can'ım" diye yazabilseydi herkes istediği adı yazardı. Token ise sunucunun kendi tablosundan kontrol edilebiliyor.
