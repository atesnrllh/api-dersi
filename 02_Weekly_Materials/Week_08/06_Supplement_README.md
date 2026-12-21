# Ek Not — `README.md` Belgesini Baştan Yazmak

Bu not, föyün 4.4 bölümü için. `README.md` belgen yoksa ya da eksik kaldıysa, belgeyi burada boş bir dosyadan başlayıp bölüm bölüm yazacaksın. Belgen varsa da her bölümü buradakiyle karşılaştırabilirsin.

Örneklerdeki yanıtlar, bu haftanın başlangıç koduna gerçekten gönderilmiş isteklerden alındı. Her istekten önce veritabanı `python reset_db.py` ile başlangıç hâline getirildi. Sen de bir örneği denemeden önce veritabanını sıfırlarsan aynı yanıtı görürsün.

Aşağıdaki örneklerin başındaki ve sonundaki dört ters tırnaklı satırlar (` ```` `) yalnızca bu notta içeriği göstermek içindir; onları `README.md` dosyasına kopyalama.

---

## 0. `README.md` nedir, nerede durur?

`README.md`, API'yi kullanacak birine hangi istekleri nasıl göndereceğini ve ne cevap alacağını anlatan belgedir (Hafta 3, Deney 6). İstemciyi yazan kişi sunucunun kodunu görmeyebilir; API'yi bu belgeden öğrenir.

Dosya, `server.py` ile aynı klasörde durur. Adı tam olarak `README.md` olmalı. GitHub'da bir klasör açılınca ilk bu dosya görünür.

Belgenin yedi bölümü var. Bu notta onları belgedeki sırayla yazacağız:

| Bölüm | Ne anlatır? | İlk yazıldığı yer |
|---|---|---|
| Başlık | API'nin adı ve sunucunun adresi | Hafta 3, Deney 6 |
| `## İşlemler` | Sunucunun sekiz işlemi | Hafta 3, Deney 6; Hafta 4, 5.2 |
| `## Örnekler` | Her işlem için bir istek ve yanıtı | Hafta 3, Deney 6 ve 6.3; Hafta 4, 5.2 |
| `## Alan kuralları` | Hangi isteklerin neden reddedildiği | Hafta 5, 8.2 |
| `## Veritabanı` | Projeyi çalıştırma adımları | Hafta 6, 8.1 |
| `## Hata yanıtları` | Hata yanıtlarının anlamı | Bu haftanın ödevi, 6.1 |
| `## Testler` | Testleri çalıştırma | Hafta 7, 7.1 |

---

## 1. Başlık

**Ne işe yarar?** Okuyan kişi hangi API'nin belgesine baktığını ve isteklerini hangi adrese göndereceğini ilk iki satırda öğrenir.

Boş bir `README.md` dosyası oluştur ve şununla başla:

````markdown
# Kitap Kataloğu API'si

Sunucu adresi: `http://127.0.0.1:8000`
````

---

## 2. İşlemler

**Ne işe yarar?** Sunucunun bütün işlemlerini tek bakışta gösterir. Her satır bir HTTP metodu ve bir yol.

````markdown
## İşlemler

| HTTP metodu | Yol | Ne yapar? |
|---|---|---|
| `GET` | `/books` | Kitapları listeler. `search` ve `available` sorgu parametreleriyle filtrelenebilir. |
| `GET` | `/books/{book_id}` | Kimliği verilen kitabı döndürür. |
| `POST` | `/books` | Yeni kitap ekler. |
| `PUT` | `/books/{book_id}` | Kitabın bütün bilgilerini gönderilenlerle değiştirir. |
| `PATCH` | `/books/{book_id}` | Kitabın yalnızca gönderilen alanlarını değiştirir. |
| `DELETE` | `/books/{book_id}` | Kitabı siler. Yanıt `204 No Content` olur. |
| `GET` | `/books/{book_id}/reviews` | Kitabın yorumlarını listeler. |
| `POST` | `/books/{book_id}/reviews` | Kitaba yeni yorum ekler. |
````

---

## 3. Örnekler

**Ne işe yarar?** Okuyan kişi her işlem için hazır bir istek görür, onu kopyalayıp gönderebilir ve gelen yanıtı belgedekiyle karşılaştırabilir.

Her örneğin dört parçası var: alt başlık, curl komutu, durum kodu ile yanıt gövdesi ve hata durumları. Sekiz işlemin her biri için bir alt başlık açıyoruz; sıra, İşlemler tablosundaki sırayla aynı.

### 3.1 Kitapları okumak

````markdown
## Örnekler

### Bütün kitapları listelemek

```bash
curl http://127.0.0.1:8000/books
```

Yanıt: `200 OK`

```json
[{"title":"API Yolculuğu","author":{"first_name":"Deniz","last_name":"Kaya"},"available":true,"tags":["software","education"],"rating":null,"id":42},{"title":"Veriyle İlk Adımlar","author":{"first_name":"Ece","last_name":"Yılmaz"},"available":false,"tags":[],"rating":0.0,"id":57},{"title":"Python ile Web API","author":{"first_name":"Can","last_name":"Demir"},"available":true,"tags":["python","api"],"rating":4.5,"id":73}]
```

Kitapları adına göre aramak ve ödünç durumuna göre ayırmak için `search` ve `available` sorgu parametreleri kullanılır:

```bash
curl "http://127.0.0.1:8000/books?search=Python&available=true"
```

```json
[{"title":"Python ile Web API","author":{"first_name":"Can","last_name":"Demir"},"available":true,"tags":["python","api"],"rating":4.5,"id":73}]
```

Aramaya uyan kitap yoksa yanıt yine `200 OK` olur; gövde boş bir liste olur: `[]`

### Tek bir kitabı okumak

```bash
curl http://127.0.0.1:8000/books/42
```

Yanıt: `200 OK`

```json
{"title":"API Yolculuğu","author":{"first_name":"Deniz","last_name":"Kaya"},"available":true,"tags":["software","education"],"rating":null,"id":42}
```

Kitap yoksa yanıt `404 Not Found` olur: `{"detail":"Book not found"}`
````

> **Hafta 3'teki belgenle farkı:** Hafta 3'te yanıtlarda `id` alanı başta, 57 numaralı kitabın puanı `0` olarak görünüyordu. Bugünkü kodda yanıtı `BookPublic` modeli hazırlıyor: `id` sonda, puan `0.0`. Belgedeki örnekler her zaman bugünkü kodun gerçek yanıtı olmalı.

### 3.2 Kitap eklemek, değiştirmek ve silmek

````markdown
### Yeni kitap eklemek

```bash
curl -i -X POST http://127.0.0.1:8000/books -H "Content-Type: application/json" -d '{"title": "HTTP ile Yeni Bir Kitap", "author": {"first_name": "Ada", "last_name": "Yıldız"}, "available": true, "tags": ["http", "python"], "rating": null}'
```

Yanıt: `201 Created`. `Location` başlığı yeni kitabın yolunu verir: `/books/74`

```json
{"title":"HTTP ile Yeni Bir Kitap","author":{"first_name":"Ada","last_name":"Yıldız"},"available":true,"tags":["http","python"],"rating":null,"id":74}
```

`title`, `author`, `available` ve `tags` alanları zorunludur. Eksik ya da yanlış türde bir alan gönderilirse yanıt `422 Unprocessable Entity` olur.

### Kitabı tümüyle değiştirmek

```bash
curl -X PUT http://127.0.0.1:8000/books/73 -H "Content-Type: application/json" -d '{"title": "Python ile Web API", "author": {"first_name": "Can", "last_name": "Demir"}, "available": true, "tags": ["python", "api", "fastapi"]}'
```

Yanıt: `200 OK`

```json
{"title":"Python ile Web API","author":{"first_name":"Can","last_name":"Demir"},"available":true,"tags":["python","api","fastapi"],"rating":null,"id":73}
```

Gönderilmeyen `rating` alanı `null` olur: `PUT` kitabın tamamını gönderilen hâliyle değiştirir. Zorunlu bir alan eksikse yanıt `422`, kitap yoksa `404` olur.

### Kitabın bir kısmını değiştirmek

```bash
curl -X PATCH http://127.0.0.1:8000/books/42 -H "Content-Type: application/json" -d '{"available": false}'
```

Yanıt: `200 OK`

```json
{"title":"API Yolculuğu","author":{"first_name":"Deniz","last_name":"Kaya"},"available":false,"tags":["software","education"],"rating":null,"id":42}
```

Yalnızca gönderilen alan değişir. Kitap yoksa yanıt `404` olur.

### Kitabı silmek

```bash
curl -i -X DELETE http://127.0.0.1:8000/books/57
```

Yanıt: `204 No Content`; gövde yok. Kitabın yorumları da silinir. Kitap yoksa yanıt `404` olur.
````

### 3.3 Yorumlar

````markdown
### Bir kitabın yorumlarını okumak

```bash
curl http://127.0.0.1:8000/books/42/reviews
```

Yanıt: `200 OK`

```json
[{"reader":"Ece","comment":"Konuları örneklerle anlatıyor.","score":5,"id":1,"book_id":42}]
```

Kitap yoksa yanıt `404 Not Found` olur: `{"detail":"Book not found"}`

### Bir kitaba yorum eklemek

```bash
curl -X POST http://127.0.0.1:8000/books/42/reviews -H "Content-Type: application/json" -d '{"reader": "Can", "comment": "İlk API projemi bu kitapla yazdım.", "score": 4}'
```

Yanıt: `201 Created`

```json
{"reader":"Can","comment":"İlk API projemi bu kitapla yazdım.","score":4,"id":2,"book_id":42}
```

`reader`, `comment` ve `score` alanları zorunludur. Eksik ya da yanlış türde bir alan gönderilirse yanıt `422`, kitap yoksa `404`, okur bu kitaba daha önce yorum yazmışsa `409 Conflict` olur.
````

PowerShell kullanıyorsan Hafta 2 föyündeki 7.2.4 bölümüne bak: `curl.exe` kullan ve gövdeyi bir dosyadan gönder.

---

## 4. Alan kuralları

**Ne işe yarar?** Okuyan kişi, bir isteğin neden `422` aldığını belgeden öğrenir.

````markdown
## Alan kuralları

Kurala uymayan istekler `422 Unprocessable Entity` ile reddedilir. Yanıttaki `detail` listesi her hatanın yerini (`loc`) ve açıklamasını (`msg`) verir.

| Alan | Kural |
|---|---|
| Kitap: `title` | Boş olamaz. `PATCH` isteğinde gönderilmeyebilir, ama `null` olamaz. |
| Kitap: `rating` | 0 ile 5 arasında bir sayı ya da `null` |
| Yorum: `reader`, `comment` | Boş olamaz. |
| Yorum: `score` | 1 ile 5 arasında bir tam sayı |
| Bütün gövdeler | Değerler kendi türünde gönderilmeli: `"4.5"` metni sayı yerine geçmez. Tabloda olmayan alanlar kabul edilmez. |
| Yol: `book_id` | 0'dan büyük bir tam sayı olmalı. |

Aynı okur aynı kitaba ikinci kez yorum yazarsa yanıt `409 Conflict` olur.
````

---

## 5. Veritabanı

**Ne işe yarar?** Projeyi yeni bir bilgisayarda çalıştıracak kişi, sunucudan önce veritabanını hazırlaması gerektiğini ve bunu nasıl yapacağını öğrenir.

````markdown
## Veritabanı

Kitaplar ve yorumlar PostgreSQL veritabanında saklanır. İlk kez çalıştırırken:

```bash
docker run --name book-db -e POSTGRES_USER=student -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=catalog -p 5432:5432 -d postgres:16
python reset_db.py
python -m uvicorn server:app
```

Sonraki seferlerde `docker start book-db` ile veritabanını, ardından sunucuyu başlat.

`python reset_db.py` veritabanını başlangıç hâline getirir: Bütün kitapları ve yorumları siler, üç kitabı ve bir yorumu yeniden yazar.
````

---

## 6. Hata yanıtları

**Ne işe yarar?** Okuyan kişi, aldığı bir hata yanıtının ne anlama geldiğini belgeden öğrenir.

Bu bölümü bu haftanın 6.1 ödevinde ekleyeceksin. Yeri, `## Veritabanı` bölümünün altı ve `## Testler` bölümünün üstü.

---

## 7. Testler

**Ne işe yarar?** Projede çalışan biri, bir değişiklikten sonra bütün testleri nasıl çalıştıracağını öğrenir.

````markdown
## Testler

Testler `test_server.py` dosyasında. Veritabanı çalışırken bütün testleri çalıştırmak için:

```bash
python -m pytest
```

Testler her testten önce veritabanını başlangıç hâline getirir; veritabanındaki kayıtlar silinir.
````

---

## 8. Belgenin iskeleti ve son kontrol

Bölümleri bu sırayla alt alta yazdığında belgenin başlıkları şöyle görünür:

```markdown
# Kitap Kataloğu API'si
## İşlemler
## Örnekler
### Bütün kitapları listelemek
### Tek bir kitabı okumak
### Yeni kitap eklemek
### Kitabı tümüyle değiştirmek
### Kitabın bir kısmını değiştirmek
### Kitabı silmek
### Bir kitabın yorumlarını okumak
### Bir kitaba yorum eklemek
## Alan kuralları
## Veritabanı
## Hata yanıtları    ← 6.1 ödevinde eklenecek
## Testler
```

Son olarak 4.4'teki gibi belgeni dene: Veritabanını sıfırla, sunucuyu başlat ve her örnek isteği bir kez gönder. Gelen yanıt belgedekinden farklıysa, belgeyi kodun gerçek yanıtına göre düzelt.
