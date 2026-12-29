# Hafta 09 — Uygulama Föyü

> **Satır numaraları:** Kod kutularının solundaki sayılar satır numarasıdır; açıklamalar bu numaraları kullanır. Numaralar her bölümde (1.2, 1.3, …) 1'den başlar ve o bölümün bütün kutularında devam eder; kendi dosyandaki satır numaralarından farklıdır. Numaralar kodun parçası değildir; kodu kopyaladığında onlar gelmez.

## 0. Bu isteği kim gönderdi?

Şu an kataloğumuza herkes, herkesin adıyla yorum yazabiliyor. Geçen haftadan kalan sunucuya şu isteği gönderdiğimizi düşün. Kodu şimdilik yalnızca oku, sonucu aşağıda; benzer bir isteği Deney 3'te kendin göndereceksin:

<img align="left" width="24" height="252" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
from fastapi.testclient import TestClient

from database import reset_database
from server import app

client = TestClient(app)

reset_database()

review = {"reader": "Ece", "comment": "Hiç beğenmedim.", "score": 1}
response = client.post("/books/73/reviews", json=review)
print(response.status_code, response.json())
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s13">

```text
201 {'reader': 'Ece', 'comment': 'Hiç beğenmedim.', 'score': 1, 'id': 2, 'book_id': 73}
```

Bu isteği Ece göndermemiş olabilir. Sunucu bunu bilemez: İstekte gönderenin kim olduğunu kanıtlayan hiçbir şey yok; okurun adı gövdede (10. satır), ve gövdeye herkes istediğini yazabilir.

Bu hafta iki soruyu birbirinden ayıracağız:

| Soru | Adı | Başarısız olursa |
|---|---|---|
| "Bu isteği gönderen kim?" | **Kimlik doğrulama (authentication)** | `401 Unauthorized`: Sunucu seni tanımıyor. |
| "Bu kişi bu işlemi yapabilir mi?" | **Yetkilendirme (authorization)** | `403 Forbidden`: Sunucu seni tanıyor, ama bu işlemi yapamazsın. |

`401` kodunun adı yanıltıcı olabilir: *Unauthorized* kelime olarak "yetkisiz" demek, ama `401` kimliğin doğrulanmadığını anlatır. Yetki eksikse kod `403` olur.

**Kimlik nasıl kanıtlanacak?** Sunucu bir önceki isteği hatırlamaz; her isteğe ilk kez geliyormuş gibi bakar. Ece bir dakika önce kimliğini kanıtlamış olsa bile, yeni gelen istekte bunu gösteren bir bilgi yoksa sunucu onu tanımaz. Bu yüzden kimliği gösteren bilgi **her istekte** gönderilmelidir.

Bu bilgi parola olabilirdi. Ama biz parolayı yalnızca bir kez göndereceğiz ve sonraki isteklerde onun yerine bir **token** kullanacağız. Token, sunucunun rastgele ürettiği uzun bir metindir. Sunucu onu kime verdiğini tablosuna yazar; token geri geldiğinde bu tabloya bakıp isteği kimin gönderdiğini bulur:

| Ne zaman? | İstemci ne gönderir? | Sunucu ne yapar? |
|---|---|---|
| **Giriş (login)**, bir kez | Kullanıcı adı ve parola | Parolayı doğrular, token üretir, tokeni kime verdiğini yazar ve tokeni istemciye gönderir. |
| Sonraki her istek | Token | Tokeni tablosunda arar ve kime ait olduğunu bulur. |

Parola varken neden bir de token kullandığımızı 2.1'de küçük bir örnekle göreceğiz.

Haftanın sonunda şu soruya cevap verebileceksin: **Sunucu, bir isteği kimin gönderdiğini nasıl bilir; bir kaydı yalnızca sahibinin değiştirmesini nasıl sağlar?**

Bu hafta sırasıyla şunları yapacağız:

- **Deney 1:** Kullanıcı tablosunu eklemek; parolanın kendisini değil özetini saklamak
- **Deney 2:** Giriş yapıp token almak; tokenle "ben kimim?" sorusunu sormak
- **Deney 3:** Yorum yazmayı korumak; okurun adını gövdeden değil tokenden almak
- **Deney 4:** Yorum silme işlemi: yalnızca yorumu yazan silebilsin
- **Deney 5:** Testleri yeni kurallara göre güncellemek

### 0.1 Başlangıç dosyaları

Hafta 8'in sonundaki dosyalarla başla: `server.py`, `database.py`, `reset_db.py` ve on iki testli `test_server.py`.

Bu hafta iki **hazır dosya** ekliyoruz. Bunları sıfırdan yazmayacağız; ne yaptıklarını okuyup kullanacağız:

| Dosya | Görevi |
|---|---|
| [passwords.py](Starting_Code/passwords.py) | Parolanın özetini üretir ve gönderilen parolayı kayıtlı özetle karşılaştırır. |
| [auth.py](Starting_Code/auth.py) | Bir isteğin tokeninden, isteği gönderen kullanıcıyı bulur. |

İki dosyayı [başlangıç klasöründen](Starting_Code/) alıp `server.py` ile aynı klasöre koy. Kendi dosyalarından emin değilsen öteki dosyaları da oradan al: [server.py](Starting_Code/server.py), [database.py](Starting_Code/database.py), [reset_db.py](Starting_Code/reset_db.py), [test_server.py](Starting_Code/test_server.py). Föydeki çıktılar bu dosyalarla alındı.

> **Hafta 7 ve Hafta 8'in ödevlerini yaptıysan:** Hafta 7'nin 7.2 ve 7.3, Hafta 8'in 6.2 ve 6.3 alıştırmalarında eklediğin testler dosyanda durabilir; o zaman Deney 5'teki test sayıların föydekinden farklı olur. Yorum gönderen testler bu hafta geçmeyecek, çünkü yorum yazmak artık giriş istiyor. Onları Deney 5'te ötekilerle birlikte güncelleyeceğiz.

### 0.2 Veritabanını başlat

Kullanıcılar ve tokenler de kitapların ve yorumların durduğu veritabanında saklanacak; `book-db` kapsayıcısı çalışıyor olmalı. Bilgisayarını kapatıp açtıysan Hafta 6'nın [yeniden başlatma ek notundaki](../Week_06/04_Supplement_Restart.md) dört adımı izle.

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```bash
docker start book-db
```

Yeni paket kurmuyoruz: Parola özeti ve token için Python'un kendi `hashlib` ve `secrets` modüllerini, tokeni istekten okumak için FastAPI'nin kendi parçalarını kullanacağız.

Bu haftanın deneylerinde sunucuyu yalnızca 2.4'te, curl ile denerken `uvicorn` ile başlatacaksın. Öteki deneylerde sunucuyu başlatmıyoruz: `TestClient`, istekleri doğrudan uygulamaya iletir.

---

## Deney 1 — Kullanıcılar: parolanın kendisi değil, özeti

**Amaç:** Kullanıcıları veritabanına eklemek ve parolanın neden olduğu gibi saklanmadığını görmek.

Giriş yapabilmek için sunucunun önce kullanıcıları ve parolalarını bir yerde tutması gerekiyor. Bu deneyde kullanıcı ve token tablolarını ekleyip iki başlangıç kullanıcısı yazacağız. Parolanın kendisini değil özetini saklayacağız; nedenini 1.1'de, nasıl yapıldığını 1.2'de göreceğiz.

### 1.1 Parolayı neden olduğu gibi saklamıyoruz?

Veritabanı bir gün başkasının eline geçebilir: Bir yedek dosyası yanlış yere konur, bir sunucuya izinsiz girilir. Parolalar tabloda olduğu gibi duruyorsa, o kişi bütün kullanıcıların parolalarını okur. İnsanlar aynı parolayı birçok yerde kullandığı için zarar yalnızca bizim kataloğumuzla da sınırlı kalmaz.

Bu yüzden parolanın kendisini değil, **özetini (hash)** saklarız. Özet, bir metinden hesaplanan ve şu özellikleri olan bir değerdir:

- Aynı metin her seferinde aynı özeti verir. Bu sayede girişte gönderilen parolanın özetini hesaplayıp kayıtlı özetle karşılaştırabiliriz.
- Özetten metne geri dönülemez. Tabloyu okuyan biri parolaları göremez.

İki özelliği küçük bir örnekle görelim. `hash_example.py` dosyasını oluştur:

<img align="left" width="24" height="114" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
import hashlib

print(hashlib.sha256("123456".encode()).hexdigest())
print(hashlib.sha256("123456".encode()).hexdigest())
print(hashlib.sha256("123457".encode()).hexdigest())
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s6">

```bash
python hash_example.py
```

<img align="left" width="24" height="75" alt="" src="../Gorseller/satir_numaralari.svg#s7">

```text
8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92
8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92
54b688a517f7654563a6c64d945a3670880a4c602ec67a065bbebbcd2b22edd5
```

- İlk iki özet aynı (7. ve 8. satır), çünkü iki kez aynı metni özetledik. Bu değerler senin bilgisayarında da aynı çıkar.
- Üçüncü özet bambaşka (9. satır), oysa metinde yalnızca son rakam değişti (5. satır). Yani özete bakıp "parola buna yakın bir şey" bile denemez.

`8d969eef…` değerini `123456` metnine çeviren bir işlem yok. Tabloyu ele geçiren birine tek yol kalır: tahmin etmek. Bir parola seçer, özetini hesaplar ve tablodakiyle karşılaştırır. Kısa ve yaygın parolalar böyle bulunabilir. 1.2'deki `passwords.py`, bu tahmini iki yolla zorlaştırıyor: tuz ve yavaşlık. `hash_example.py` dosyasını silebilirsin.

### 1.2 `passwords.py`

Hazır dosyayı aç. `hash_password` yeni bir kullanıcının parolasını özetler; `verify_password` girişte gönderilen parolanın doğru olup olmadığını söyler.

<img align="left" width="24" height="331" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
import hashlib
import secrets


# Parolanın özetini üretir. Tuz her parola için rastgele seçilir ve özetin başına yazılır.
def hash_password(password, salt=None):
    if salt is None:
        salt = secrets.token_hex(16)
    digest = hashlib.pbkdf2_hmac("sha256", password.encode(), salt.encode(), 100_000)
    return salt + "$" + digest.hex()


# Gönderilen parolayı, kayıtlı özetteki tuzla yeniden özetler ve iki özeti karşılaştırır.
def verify_password(password, password_hash):
    salt = password_hash.split("$")[0]
    return secrets.compare_digest(hash_password(password, salt), password_hash)
```

**Tabloya ne yazılıyor?** `hash_password` tek bir metin döndürür: tuz, `$` ve özet (10. satır). **Tuz (salt)**, her kullanıcı için rastgele seçilen 32 karakterlik bir metindir (8. satır). Özet ise parola ile tuzun birlikte özetlenmesinden (9. satır) çıkan 64 karakterdir. Yani tabloda tuz da özet de saklanır, parola saklanmaz. Bundan sonra "kayıtlı özet" ya da `password_hash` dediğimizde bu metnin tamamını kastediyoruz: tuz, `$` ve özet. Tuz gizli değildir, çünkü girişte ona ihtiyacımız var.

**Tuz neden var?** 1.1'de gördük: `123456` parolasının özeti herkeste `8d969eef…` çıkar. Saldırgan sık kullanılan parolaların özetlerini bir kez hesaplayıp liste yapar ve tabloda bu değerleri arar; Ece ile Can aynı parolayı seçtiyse ikisini birden bulur. Tuz olunca parola tek başına değil, tuzla birlikte özetlenir. Her kullanıcının tuzu farklı olduğu için aynı parola farklı özetler verir ve hazır liste işe yaramaz.

**Girişte ne oluyor?** `verify_password` kayıttan tuzu alır (15. satır: `$` işaretinden önceki kısım), gönderilen parolayı aynı tuzla özetler ve sonucu kayıtla karşılaştırır (16. satır). Sonuç aynıysa parola doğrudur. Kısacası: Aynı parola, aynı tuzla, her seferinde aynı özeti verir.

**Neden `100_000` (9. satır)?** Özetleme yüz bin kez tekrarlanır, yani **bilerek yavaştır**. Bu yavaşlık 1.1'deki durum için: Tablo başkasının eline geçmiş olsun. Saldırgan artık bizim giriş işlemimizi kullanmaz. Tabloyu kendi bilgisayarında açar ve `verify_password` fonksiyonunun yaptığını kendisi yapar: Bir aday parola seçer, tablodaki tuzla özetler, tablodaki özetle karşılaştırır; tutmazsa sıradakini dener. Kendi bilgisayarında onu durduran bir sınır yoktur; tek engel her denemenin süresidir. Giriş yapan kullanıcı ise yalnızca bir kez bekler ve bunu fark etmez. `100_000` yüz bin demektir; Python sayının içindeki alt çizgiyi yok sayar.

> Giriş işleminden (`POST /login`) art arda parola denemek ayrı bir saldırıdır. Onu yanlış denemeleri sınırlayarak durdururuz. Bu föydeki giriş işlemi bunu yapmıyor; Hafta 10'da döneceğiz.

**Dene.** `passwords.py` ile aynı klasörde `password_check.py` dosyasını oluştur:

<img align="left" width="24" height="370" alt="" src="../Gorseller/satir_numaralari.svg#s17">

```python
import time

from passwords import hash_password, verify_password

# Aynı parola iki kez özetleniyor.
first = hash_password("123456")
second = hash_password("123456")
print(first)
print(second)

# Doğru ve yanlış parola.
print(verify_password("123456", first))
print(verify_password("654321", first))

# Tek bir özetleme ne kadar sürüyor?
start = time.perf_counter()
hash_password("123456")
print(round(time.perf_counter() - start, 3), "saniye")
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s35">

```bash
python password_check.py
```

<img align="left" width="24" height="114" alt="" src="../Gorseller/satir_numaralari.svg#s36">

```text
a8a7df0cfa1a6548fb519ee00f3ae8ce$da9ef004819cbe7776d5d43e93f5e926930353d4433ad6c5f0a6bbc36ae8c91b
d9b930db0947f34d7768df1d6dccbd4e$92dfe43a75677c70bbd72952b988046e259e514b3510f500bad58c7aa759d0ad
True
False
0.047 saniye
```

| Çıktı | Kod | Ne gösteriyor? |
|---|---|---|
| 36–37. satırlar: iki uzun metin | 22–25. satırlar | Aynı parola iki kez özetlendi, ama sonuçlar farklı, çünkü tuzlar farklı. Senin değerlerin başka olur. |
| 38. satır: `True` | 28. satır | Doğru parola kabul edildi. |
| 39. satır: `False` | 29. satır | Yanlış parola reddedildi. |
| 40. satır: `0.047 saniye` | 32–34. satırlar | Tek bir özetlemenin süresi. `time.perf_counter()` o anki zamanı verir; iki değerin farkı geçen süredir. Senin bilgisayarında biraz farklı olabilir. |

Bu süreyle bir kullanıcı için bir milyon tahmin yaklaşık 13 saat sürer (1 000 000 × 0,047 saniye). Tekrar sayısı (9. satır) `1` olsaydı aynı bir milyon tahmin yaklaşık üç saniyede biterdi. `password_check.py` dosyasını denemeden sonra silebilirsin.

**`passwords.py` dosyasının satırları:**

| Satır | Kod | Ne yapar? |
|---|---|---|
| 6‑7 | `salt=None`, `if salt is None:` | Tuz verilmezse yenisi seçilir. Girişte `verify_password` kayıtlı tuzu verir (16. satır). |
| 8 | `secrets.token_hex(16)` | 32 karakterlik rastgele bir metin üretir. `secrets`, tahmin edilmesi zor değerler için yazılmış bir modüldür. |
| 9 | `.encode()` | Metni **bayta (bytes)** çevirir; `hashlib` baytlarla çalışır. |
| 9 | `hashlib.pbkdf2_hmac("sha256", ..., 100_000)` | Parolayı ve tuzu, yüz bin kez tekrarlayarak özetler. `"sha256"` özetleme yönteminin adıdır. |
| 10 | `digest.hex()` | Özeti 64 karakterlik bir metne çevirir. Metinde yalnızca `0`–`9` ve `a`–`f` bulunur. |
| 15 | `password_hash.split("$")[0]` | Kayıtlı metnin `$` işaretinden önceki kısmını, yani tuzu alır. |
| 16 | `secrets.compare_digest(a, b)` | `a == b` gibi karşılaştırır, ama her zaman metnin tamamına bakar. Böylece karşılaştırmanın süresi, metinlerin nerede ayrıldığını ele vermez. |

Gerçek projelerde bu iş için hazır paketler kullanılır; [ek notta](03_Supplement_Password_Hashing.md) bu dosyanın neyi basit tuttuğunu ve hazır paketlerin neden tercih edildiğini görebilirsin.

### 1.3 Kullanıcı tablosu

Giriş yapabilmek için sunucunun kullanıcıları ve parolalarının özetlerini bir yerde tutması gerekiyor; Deney 2'de vereceği tokenleri de. Ayrıca her yorumun kime ait olduğu belli olmalı. Bu bölümde `database.py` dosyasında üç değişiklik yapacağız:

| Satır | Değişiklik | Neden? |
|---|---|---|
| 1 | `hash_password` içe aktarılır | 1.4'te başlangıç kullanıcılarının parolaları bu fonksiyonla özetlenecek. |
| 2‑14 | `User` ve `Token` tabloları eklenir | Girişte gönderilen parola, kullanıcının kayıtlı özetiyle karşılaştırılacak; girişte verilen tokenler de bir yerde durmalı. |
| 19 | `Review` tablosuna `user_id` eklenir | Yorumun sahibi belli olmalı: "Bir yorumu yalnızca sahibi silebilir" kuralı (Deney 4) bu sütuna dayanacak. |

`password_hash` ile token farklı şeylerdir. `password_hash` parolanın özetidir; yalnızca girişte parolayı doğrulamak için kullanılır ve istemciye hiç gönderilmez. Token ise girişte rastgele üretilir ve parolayla bir ilgisi yoktur. İstemciye verilir ve sonraki isteklerde kimliği kanıtlar. İkisini 2.1'de yan yana göreceğiz.

Önce import satırlarının altına şu satırı ekle:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
from passwords import hash_password
```

`Book` sınıfı ile `Review` sınıfının arasına iki tablo modeli ekle:

<img align="left" width="24" height="272" alt="" src="../Gorseller/satir_numaralari.svg#s2">

```python
# Kullanıcı tablosu: parolanın kendisi değil, özeti saklanır.
class User(SQLModel, table=True):
    __tablename__ = "users"

    id: int | None = Field(default=None, primary_key=True)
    username: str = Field(unique=True)
    password_hash: str


# Token tablosu: her token bir kullanıcıya aittir; kullanıcı silinince tokenleri de silinir.
class Token(SQLModel, table=True):
    value: str = Field(primary_key=True)
    user_id: int = Field(foreign_key="users.id", ondelete="CASCADE")
```

| Satır | Kod | Ne yapar? |
|---|---|---|
| 4 | `__tablename__ = "users"` | Tablonun adını belirler. SQLModel, tabloya sınıfın adını küçük harfle verir: `book`, `review`. Ama `user`, PostgreSQL'de ayrılmış bir kelime: `SELECT * FROM user` komutu tabloyu değil, veritabanına bağlı olan kullanıcıyı gösterir. Karışıklığı önlemek için tabloya `users` adını veriyoruz. |
| 7 | `username: str = Field(unique=True)` | Kullanıcı adları **tekil (unique)** olmalı: Veritabanı, aynı kullanıcı adıyla ikinci bir kaydı reddeder. |
| 8 | `password_hash: str` | 1.2'deki tuzlu özet burada durur. |
| 12‑14 | `class Token` | Verilen tokenleri saklar. Tokenin kendisi tablonun birincil anahtarı (`value`, 13. satır); her token bir kullanıcıya bağlı (`user_id`, 14. satır). `user_id` bir **yabancı anahtar (foreign key)**: Değeri, `users` tablosunda var olan bir kullanıcının numarası (`id`) olmalı. |
| 14 | `foreign_key="users.id"` | Yabancı anahtarda sınıfın değil, tablonun adı yazılır: `users` tablosunun `id` sütunu. |

`Review` modeline, yorumu yazan kullanıcıyı gösteren bir alan ekle. Açıklama satırını da güncelle:

<img align="left" width="24" height="173" alt="" src="../Gorseller/satir_numaralari.svg#s15">

```python
# Yorum tablosu: her yorum bir kitaba ve onu yazan kullanıcıya bağlı; kitap silinince yorumları da silinir.
class Review(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    book_id: int = Field(foreign_key="book.id", ondelete="CASCADE")
    user_id: int = Field(foreign_key="users.id")
    reader: str
    comment: str
    score: int
```

`reader` alanı kalıyor (20. satır): Yanıtlarda okurun adını göstermeye devam edeceğiz. Ama yorumun **sahibi** artık `user_id` (19. satır). Yorumlar kitaplara da kitabın adıyla değil `book_id` ile bağlı (18. satır). Nedeni aynı: Ad değişebilir, numara (`id`) değişmez.

**Üç tablo birbirine nasıl bağlanıyor?** Ece giriş yaptıktan sonra tablolarda şunlar duracak (uzun değerleri kısalttık):

<img align="left" width="24" height="114" alt="" src="../Gorseller/satir_numaralari.svg#s23">

```text
users                              token                      review
 id | username | password_hash      value     | user_id        id | book_id | user_id | reader
----+----------+--------------     -----------+---------      ----+---------+---------+--------
  1 | Ece      | 0cfb564b...        e50df9... |       1         1 |      42 |       1 | Ece
  2 | Can      | 2a211fd4...
```

Üçünü bağlayan, Ece'nin numarası olan `1`: `users` tablosunda `id`, öteki iki tabloda `user_id` sütununda. (`review` tablosunun ilk sütunundaki `1` ise yorumun kendi numarası; Ece ile ilgisi yok.) İstekle `e50df9…` tokeni gelince sunucu `token` tablosunda `user_id` değerinin `1` olduğunu görür; `users` tablosunda `1`, Ece'dir. 42 numaralı kitabın yorumunda da `user_id` `1`: Yorum Ece'nin (26. satır). Deney 3 ve Deney 4'teki kontroller bu numaraya bakacak.

> **Yorum ekleme Deney 3'e kadar çalışmaz:** `create_review` yorumu oluştururken `user_id` vermiyor; `Review` modeli bu alanı zorunlu tuttuğu için (19. satır) istek `500` alır. Deney 3'te `user_id` alanını tokenin sahibinden alacağız.

### 1.4 Başlangıç kullanıcıları

Girişi denemek için veritabanında kullanıcı olmalı. En az iki kullanıcı gerekiyor: Deney 3'te iki kişi aynı yorumu gönderecek, Deney 4'te biri ötekinin yorumunu silmeye çalışacak. Kullanıcıları `reset_database` fonksiyonuna ekliyoruz, böylece her sıfırlamada yeniden yazılırlar. Parolalar kodda açıkça duruyor, çünkü bunlar yalnızca deneme kullanıcıları; gerçek bir uygulamada kullanıcılar parolalarını bir kayıt işlemiyle kendileri seçer.

`database.py` dosyasındaki `reset_database` fonksiyonunda `session.add(Review(` ile başlayan bloğu, yani Ece'nin yorumunu ekleyen satırları, şunlarla değiştir. Önce iki kullanıcı ekleniyor (1–3. satırlar), sonra Ece'nin yorumu `user_id=1` ile yazılıyor (5–12. satırlar). Bloğun altındaki `session.commit()` satırı yerinde kalır:

<img align="left" width="24" height="252" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
        session.add(User(username="Ece", password_hash=hash_password("ece-parola")))
        session.add(User(username="Can", password_hash=hash_password("can-parola")))
        session.commit()

        session.add(Review(
            id=1,
            book_id=42,
            user_id=1,
            reader="Ece",
            comment="Konuları örneklerle anlatıyor.",
            score=5,
        ))
```

Kullanıcılara `id` vermedik (1. ve 2. satır): Veritabanı onları sırayla `1` ve `2` olarak numaralandırır. Ece'nin yorumu `user_id=1` ile (8. satır) ona bağlanabilsin diye kullanıcıları yorumdan önce ayrı bir `commit` ile yazıyoruz (3. satır).

`reset_database` önce bütün tabloları siler, sonra modellere bakıp yeniden kurar. `users` ve `token` tabloları ile `review` tablosundaki `user_id` sütunu da bu sırada oluşur. Tablolar sıfırdan kurulduğu için numaralar her seferinde yeniden `1`'den başlar.

`reset_db.py` dosyasının son satırını güncelle:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s13">

```python
print("Database reset: 3 books, 1 review, 2 users")
```

Çalıştır:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s14">

```bash
python reset_db.py
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s15">

```text
Database reset: 3 books, 1 review, 2 users
```

### 1.5 Tabloya bak

1.4'te iki kullanıcıyı yazdık. Şimdi veritabanına doğrudan bakıp tabloda parola değil özet durduğunu görelim. Komut, `book-db` kapsayıcısındaki `psql` programını çalıştırıp `users` tablosunun bütün satırlarını ister:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```bash
docker exec book-db psql -U student -d catalog -c "SELECT * FROM users;"
```

<img align="left" width="24" height="114" alt="" src="../Gorseller/satir_numaralari.svg#s2">

```text
 id | username |                                           password_hash
----+----------+---------------------------------------------------------------------------------------------------
  1 | Ece      | 0cfb564b094c5e7e81519b0fb4897b4a$01abfbd39e31a87b2d127526b85fb87af4951b08d3c6a3272c8f0c1675b44288
  2 | Can      | 2a211fd450971c741c3f139fdbe12b6e$52715424c84aacd5464a78cd489b9a9f415c618ba31b459a0d9823d05093ca1f
(2 rows)
```

Veritabanı Ece'ye `1` (4. satır), Can'a `2` (5. satır) numarasını verdi. Tabloda parolalar yok. `$` işaretinden önceki 32 karakter tuz, sonraki 64 karakter özet. Senin tablonda bu değerler farklı olur: Tuz her sıfırlamada yeniden, rastgele seçiliyor. `python reset_db.py` komutunu bir kez daha çalıştırıp tabloya yeniden bakarsan, parolalar değişmediği hâlde özetlerin değiştiğini görürsün.

> **Ana fikir:** Parolanın kendisi değil, tuzla birlikte hesaplanmış özeti saklanır. Özetten parolaya geri dönülemez; girişte gönderilen parola aynı tuzla yeniden özetlenir ve kayıtlı özetle karşılaştırılır. Kayıtların sahibini adıyla değil, değişmeyen numarasıyla (`user_id`) tutarız.

---

## Deney 2 — Giriş ve token

**Amaç:** Kullanıcı adı ve parolayla giriş yapıp token almak; tokenle gönderilen bir istekten kullanıcıyı bulmak.

Kullanıcılar ve parola özetleri veritabanında. Şimdi haftanın birinci sorusuna cevap vereceğiz: "Bu isteği gönderen kim?" Önce parola varken neden token kullandığımızı küçük bir örnekle göreceğiz (2.1). Sonra aynı işi gerçek sunucuda yapacağız: giriş işlemi (2.2), tokenden kullanıcıyı bulan "Ben kimim?" işlemi (2.3) ve ikisinin denemesi (2.4).

### 2.1 Parola varken token neden var?

Bölüm 0'da gördük: Sunucu bir önceki isteği hatırlamaz, bu yüzden kimliği gösteren bilgi her istekte gönderilmeli. Bu bilgi neden doğrudan parola değil?

Parolayı her istekte göndermek de çalışırdı. İki yolu karşılaştıralım:

| | Her istekte parola | Her istekte token |
|---|---|---|
| İstemci neyi saklar? | Parolayı. Her istekte yeniden göndereceği için onu hep elinin altında tutmak zorunda. | Yalnızca tokeni. Parolayı girişte bir kez gönderir, saklamaz. |
| Saklanan bilgi çalınırsa? | Hırsız Ece'nin parolasını öğrenir. Ece aynı parolayı başka yerlerde de kullanıyorsa oralara da girer. | Hırsız yalnızca bizim sunucumuzda Ece gibi davranabilir. Parolayı öğrenemez. |
| Nasıl durdurulur? | Ece parolasını değiştirmek zorunda; aynı parolayı kullandığı her yerde. | Sunucu o tokeni tablosundan siler. Parola aynı kalır. |
| 100 istekte kontrol ne kadar sürer? | Her istekte parola özetlenir ve özetleme bilerek yavaş (1.2): bizim ölçümümüzde 4,8 saniye. | Token tabloda aranır: bizim ölçümümüzde 0,14 saniye. |

Yani token parolayı gereksiz kılmıyor. Parola hâlâ gerekli, ama yalnızca bir kez: tokeni alırken.

**Token, parolanın başka bir hâli mi?** Hayır. Paroladan hesaplanan değer, `password_hash`. Token paroladan hesaplanmaz, rastgele üretilir. Tokeni "Ece'nin tokeni" yapan tek şey, sunucunun onu tabloya Ece'nin numarasıyla yazmasıdır. Üçünü yan yana koyalım:

| | Parola | `password_hash` | Token |
|---|---|---|---|
| Nereden gelir? | Kullanıcı seçer. | Paroladan hesaplanır. | Sunucu rastgele üretir. |
| Nerede durur? | Kullanıcının aklında | Sunucuda, `users` tablosunda | İstemcide ve sunucuda, `token` tablosunda |
| İstekle gönderilir mi? | Bir kez, girişte | Hiçbir zaman | Girişten sonraki her istekte |
| Ne işe yarar? | Girişte kimliği kanıtlar. | Girişte gönderilen parolanın doğru olup olmadığını gösterir. | Sonraki isteklerde kimliği kanıtlar. |

**Küçük bir örnek.** Aynı işi önce sunucu ve veritabanı olmadan, iki sözlükle yapalım. `passwords.py` ile aynı klasörde `token_example.py` dosyasını oluştur:

<img align="left" width="24" height="646" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
import secrets

from passwords import hash_password, verify_password

# Veritabanı yerine iki sözlük: biri parola özetlerini, öteki tokenleri tutuyor.
password_hashes = {"Ece": hash_password("ece-parola"), "Can": hash_password("can-parola")}
tokens = {}


# Giriş: parola doğruysa rastgele bir token üretir ve kime verdiğini yazar.
def login(username, password):
    if not verify_password(password, password_hashes[username]):
        return None
    token = secrets.token_hex(16)
    tokens[token] = username
    return token


# Sonraki istekler: tokenin kime verildiğine bakar. Parola burada yok.
def who_is(token):
    return tokens.get(token)


ece_token = login("Ece", "ece-parola")
print("1: login:         ", ece_token)
print("2: wrong password:", login("Ece", "yanlis"))
print("3: Ece's token:   ", who_is(ece_token))
print("4: fake token:    ", who_is("1234"))

del tokens[ece_token]
print("5: deleted token: ", who_is(ece_token))
print("6: login again:   ", login("Ece", "ece-parola"))
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s33">

```bash
python token_example.py
```

<img align="left" width="24" height="134" alt="" src="../Gorseller/satir_numaralari.svg#s34">

```text
1: login:          df003e69d44b64c16fce2d907de348b7
2: wrong password: None
3: Ece's token:    Ece
4: fake token:     None
5: deleted token:  None
6: login again:    76090c285610aab766e6947f72735497
```

| İstek satırı | Çıktı satırı | Ne oldu? |
|---|---|---|
| 24‑25 | 34 | Parola doğru: `login` rastgele bir token üretti (14. satır) ve `tokens` sözlüğüne "bu token Ece'nin" diye yazdı (15. satır). Senin tokenin farklı olur. |
| 26 | 35 | Parola yanlış: Token üretilmedi. |
| 27 | 36 | `who_is` yalnızca tokeni aldı, parolayı değil. Sözlüğe bakıp tokenin Ece'nin olduğunu buldu (21. satır). |
| 28 | 37 | `1234` tokeni sözlükte yok: Sunucu bu tokeni kimseye vermemiş. |
| 30‑31 | 38 | Token silindi. Biraz önce çalışan token artık çalışmıyor. |
| 32 | 39 | Ece'nin parolası ise değişmedi: Aynı parolayla yeniden giriş yapıp yeni bir token aldı. |

Bu 32 satır, deneyin tamamının küçük hâli. Gerçek sunucuda her parçanın bir karşılığı var:

| Örnekte | Gerçek sunucuda | Nerede? |
|---|---|---|
| `password_hashes` sözlüğü | `users` tablosu | 1.3 |
| `tokens` sözlüğü | `token` tablosu | 1.3 |
| `login` fonksiyonu | `POST /login` işlemi | 2.2 |
| `who_is` fonksiyonu | `get_current_user` fonksiyonu | 2.3 |
| `del tokens[ece_token]` | Çıkış işlemi | 7.2 |

**Token çalınırsa ne olur?** `who_is` fonksiyonuna bir daha bak: Yalnızca tokene bakıyor, onu kimin gönderdiğini bilemiyor. Can, Ece'nin tokenini ele geçirip gönderirse sunucu onu Ece sanır. Bu yüzden token da parola gibi gizli tutulur. Gerçek sitelerde istekler `https` ile, yani şifreli gönderilir. `token_example.py` dosyasını silebilirsin.

### 2.2 Giriş işlemi

2.1'deki `login` fonksiyonunu şimdi gerçek sunucuya yazıyoruz. Giriş işlemi kullanıcı adını ve parolayı alır. Parola doğruysa yeni bir token üretir, token tablosuna yazar ve istemciye verir; değilse `401` döner.

> **Soru: Kayıt, giriş ve tokenle istek aynı şey mi?**
>
> Hayır, üç ayrı iş:
>
> | İş | Ne zaman? | Ne gönderilir? | Sunucuda ne olur? |
> |---|---|---|---|
> | **Kayıt (sign up)** | Bir kez | Seçilen kullanıcı adı ve parola | `users` tablosuna yeni bir kullanıcı yazılır. |
> | **Giriş (login)** | Elde geçerli bir token yokken | Kullanıcı adı ve parola | `token` tablosuna yeni bir token yazılır. |
> | **Tokenle istek** | Girişten sonraki her istekte | Token | Yeni kullanıcı da yeni token da oluşmaz. |
>
> Bizim projede kayıt işlemi yok; Ece'yi ve Can'ı 1.4'te kendimiz ekledik. Ece bir kez giriş yapar, sonra bütün yorumlarını aynı tokenle yazar. Başka bir cihazdan bağlanırsa ya da tokeni silinirse yeniden giriş yapar ve yeni bir token alır; yeniden kayıt olmaz.

`server.py` dosyasında üç değişiklik yapacağız:

| Satır | Değişiklik | Neden? |
|---|---|---|
| 1‑9 | Import satırları | Token üretmek için `secrets`, parolayı doğrulamak için `verify_password`, tablolar için `User` ve `Token`. `Depends` ve `get_current_user` 2.3'te kullanılacak. |
| 10‑19 | `LoginData` ve `UserPublic` modelleri | Giriş isteğinin gövdesi ve kullanıcıyı gösteren yanıt. |
| 20‑33 | `login` fonksiyonu | Giriş işleminin kendisi. |

Önce import satırlarını şöyle değiştir:

<img align="left" width="24" height="193" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
import secrets

from fastapi import Depends, FastAPI, HTTPException, Path, Response
from pydantic import BaseModel, ConfigDict, Field
from sqlmodel import Session, select

from auth import get_current_user
from database import Book, Review, Token, User, engine
from passwords import verify_password
```

`ReviewPublic` modelinin altına iki model ekle:

<img align="left" width="24" height="213" alt="" src="../Gorseller/satir_numaralari.svg#s10">

```python
class LoginData(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")

    username: str
    password: str


class UserPublic(BaseModel):
    id: int
    username: str
```

`LoginData` giriş isteğinin gövdesi (10–14. satırlar); `UserPublic` ise bir kullanıcıyı yanıtta gösterirken kullanacağımız yanıt modeli (17–19. satırlar). `UserPublic` modelinde `password_hash` alanı yok: Yanıtta yalnızca yanıt modelindeki alanlar görünür ve parolanın özeti istemciye hiç gitmemeli.

Dosyanın sonuna giriş işlemini ekle:

<img align="left" width="24" height="291" alt="" src="../Gorseller/satir_numaralari.svg#s20">

```python
# Giriş: kullanıcı adı ve parola doğruysa yeni bir token üretir; değilse 401.
@app.post("/login")
def login(login_data: LoginData):
    with Session(engine) as session:
        statement = select(User).where(User.username == login_data.username)
        user = session.exec(statement).first()

        if user is None or not verify_password(login_data.password, user.password_hash):
            raise HTTPException(status_code=401, detail="Wrong username or password")

        token = Token(value=secrets.token_hex(16), user_id=user.id)
        session.add(token)
        session.commit()
        return {"access_token": token.value, "token_type": "bearer"}
```

| Satır | Kod | Ne yapar? |
|---|---|---|
| 21 | `@app.post("/login")` | Giriş bir `POST` isteği, çünkü parola gövdede gitmeli. `GET` isteğinde parola sorgu parametresi olarak adreste görünür; sunucunun kayıtlarına ve tarayıcının geçmişine yazılırdı. |
| 24‑25 | `select(User).where(User.username == ...)` | `users` tablosunda adı eşleşen kaydı arar. `.first()` bulduğu ilk kaydı, kayıt yoksa `None` verir. |
| 27‑28 | `if user is None or not verify_password(...)` | Kullanıcı yoksa ya da parola yanlışsa aynı yanıtı verir. İki durum için ayrı açıklamalar yazsaydık, istemci hangi kullanıcı adlarının kayıtlı olduğunu öğrenebilirdi. Sıra önemli: Kullanıcı yoksa `or` kelimesinden sonraki kısım hiç çalışmaz. Ters sırada yazsaydık, olmayan kullanıcının özeti okunamaz ve istek `500` alırdı. |
| 30‑32 | `Token(value=secrets.token_hex(16), ...)` | Rastgele bir token üretir, kullanıcıya bağlar ve tabloya yazar. `secrets.token_hex(16)` 32 karakter üretir; 1.2'de tuzu üreten fonksiyonun aynısı. Token tahmin edilemez olmalı: Tokeni tahmin eden biri o kullanıcı olur. |
| 33 | `{"access_token": ..., "token_type": "bearer"}` | Yanıt. `bearer` "taşıyıcı" demek: Bu tokeni taşıyan, kullanıcı sayılır. Alan adları, token veren servislerin ortak kullandığı adlar. |

> **Soru: Parolayı `GET` isteğinin gövdesinde gönderemez miydik?**
>
> Teknik olarak gönderilebilir, ama buna güvenemeyiz. HTTP, `GET` isteğindeki gövdenin ne anlama geldiğini tanımlamaz; bu yüzden her program farklı davranır. curl gövdeyi gönderir, tarayıcıdaki `fetch` ise hata verir. curl ile çalışan bir giriş tarayıcıda çalışmazdı.
>
> İkinci neden: `GET` yalnızca okumak içindir, sunucuda bir şey değiştirmemelidir. Giriş ise token tablosuna yeni bir satır ekler (31. ve 32. satır).
>
> `GET` isteğiyle gizli bir bilgi göndermek gerekirse bilgi adrese değil, başlığa yazılır. 2.3'te token böyle gidecek.

### 2.3 "Ben kimim?" işlemi

Giriş yapan kullanıcının kendisini görebileceği bir işlem ekleyelim: `GET /me`. Bu işlem, isteği gönderen kullanıcıyı tokenden bulup döndürecek; böylece sunucunun bizi tokenden tanıdığını göreceğiz. Token gövdede ya da adreste değil, isteğin bir **başlığında** gider. Yanıtların olduğu gibi isteklerin de başlıkları vardır: Her başlık bir ad ve bir değerdir. Her istekte gövde olmaz, adres ise sunucunun kayıtlarına yazılır; başlık her isteğe eklenebilir.

HTTP'nin kimlik bilgisi için ayırdığı başlık `Authorization`: `Authorization: Bearer <token>`. Değerin başına bilginin türü yazılır. Bizim türümüz `Bearer`, yani "taşıyıcı": Bu tokeni kim taşıyorsa, sunucu onu o kullanıcı sayar.

Tokenden kullanıcıyı bulan kısım hazır `auth.py` dosyasında; 2.1'deki `who_is` fonksiyonunun gerçek hâli. Onu bir kez yazıyoruz ve korumak istediğimiz her işlemde kullanacağız: Deney 3'te yorum yazmada, Deney 4'te yorum silmede. Önce bu dosyayı oku:

<img align="left" width="24" height="370" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
from fastapi import Depends, HTTPException
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from sqlmodel import Session

from database import Token, User, engine

bearer = HTTPBearer()


# İsteği gönderen kullanıcıyı bulur: Authorization başlığındaki tokeni veritabanında arar; yoksa 401.
def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(bearer)):
    with Session(engine) as session:
        token = session.get(Token, credentials.credentials)

        if token is None:
            raise HTTPException(status_code=401, detail="Invalid token", headers={"WWW-Authenticate": "Bearer"})

        return session.get(User, token.user_id)
```

| Satır | Kod | Ne yapar? |
|---|---|---|
| 7 | `HTTPBearer()` | İsteğin `Authorization` başlığını okuyan bir FastAPI parçası. Başlık `Bearer <token>` biçiminde olmalı. Başlık yoksa ya da biçimi yanlışsa isteği kendisi `401` ile reddeder. |
| 11 | `Depends(bearer)` | **Bağımlılık (dependency):** "Bu parametrenin değerini `bearer` üretsin." FastAPI, fonksiyonu çağırmadan önce `bearer` parçasını çalıştırır ve sonucunu `credentials` parametresine verir. `HTTPAuthorizationCredentials`, bu sonucun türüdür. Projeye kurulan paketlere de "bağımlılık" denir; burada o anlamda değil. |
| 13 | `credentials.credentials` | Başlıktaki tokenin kendisi. İlk `credentials` bizim parametremiz, ikincisi onun tokeni tutan alanı. Başlık `Authorization: Bearer e50df9…` ise bu değer `e50df9…` olur. |
| 13‑16 | `session.get(Token, ...)` | Tokeni veritabanında arar. Böyle bir token hiç verilmediyse `None` gelir ve istek `401` alır. |
| 16 | `headers={"WWW-Authenticate": "Bearer"}` | `401` yanıtına eklenen başlık: İstemciye "kimliğini `Bearer` tokeniyle kanıtla" der. |
| 18 | `return session.get(User, token.user_id)` | Tokenin sahibi olan kullanıcıyı döndürür. |

Ece'nin tokeni gelince değerler şöyle ilerler:

| Satır | Değer |
|---|---|
| 11 | `credentials.credentials` → `e50df9…` |
| 13 | `token` → `token` tablosundaki satır: `value` `e50df9…`, `user_id` `1` |
| 18 | `session.get(User, 1)` → Ece |

`server.py` dosyasının sonuna şu işlemi ekle:

<img align="left" width="24" height="94" alt="" src="../Gorseller/satir_numaralari.svg#s19">

```python
# Giriş yapan kullanıcı: tokenin sahibini döner; token yoksa ya da geçersizse 401.
@app.get("/me", response_model=UserPublic)
def read_me(user: User = Depends(get_current_user)):
    return user
```

`read_me` fonksiyonunu biz çağırmıyoruz, FastAPI çağırıyor. `Depends(get_current_user)` (21. satır) ona şunu söyler: "`user` parametresini doldurmak için önce `get_current_user` fonksiyonunu çalıştır." Yani FastAPI, `GET /me` isteği gelince sırayla şunları yapar. Bu kod işin özetidir; dosyana ekleme:

<img align="left" width="24" height="75" alt="" src="../Gorseller/satir_numaralari.svg#s23">

```python
credentials = bearer(request)         # Başlık yoksa istek burada 401 alır.
user = get_current_user(credentials)  # Token tabloda yoksa istek burada 401 alır.
response = read_me(user)
```

İlk iki satırdan biri isteği reddederse 25. satıra gelinmez; `read_me` hiç çalışmaz. `read_me` çalıştıysa `user` kesinlikle giriş yapmış bir kullanıcıdır; fonksiyonun içinde yeniden kontrol gerekmez.

`response_model=UserPublic` (20. satır) sayesinde yanıtta yalnızca `id` ve `username` görünür; `password_hash` yanıta girmez.

### 2.4 curl ile dene

Bu deneyde tokeni kendi gözümüzle görmek için gerçek sunucuyu kullanacağız. Ece olarak giriş yapıp token alacağız ve yanlış parolayı deneyeceğiz. Sonra `/me` adresini üç kez isteyeceğiz: tokensiz, doğru tokenle ve uydurma bir tokenle. Sunucuyu başlat:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```bash
python -m uvicorn server:app
```

İkinci bir terminalde Ece olarak giriş yap. `-i` seçeneği yanıtın başlıklarını da gösterir:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s2">

```bash
curl -i -X POST http://127.0.0.1:8000/login -H "Content-Type: application/json" -d '{"username": "Ece", "password": "ece-parola"}'
```

<img align="left" width="24" height="153" alt="" src="../Gorseller/satir_numaralari.svg#s3">

```text
HTTP/1.1 200 OK
date: Mon, 09 Nov 2026 15:10:10 GMT
server: uvicorn
content-length: 73
content-type: application/json

{"access_token":"e50df99d83cc2434ceff3dab9e318691","token_type":"bearer"}
```

Token yanıtın gövdesinde (9. satır). Senin tokenin farklı olacak: Her giriş yeni, rastgele bir token üretir. Onu kopyala; 27. satırda gerekecek.

Yanlış parolayla:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s10">

```bash
curl -i -X POST http://127.0.0.1:8000/login -H "Content-Type: application/json" -d '{"username": "Ece", "password": "yanlis"}'
```

<img align="left" width="24" height="153" alt="" src="../Gorseller/satir_numaralari.svg#s11">

```text
HTTP/1.1 401 Unauthorized
date: Mon, 09 Nov 2026 15:10:10 GMT
server: uvicorn
content-length: 39
content-type: application/json

{"detail":"Wrong username or password"}
```

Şimdi `/me` adresini üç kez iste: tokensiz, kendi tokeninle ve uydurma bir tokenle.

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s18">

```bash
curl -i http://127.0.0.1:8000/me
```

<img align="left" width="24" height="173" alt="" src="../Gorseller/satir_numaralari.svg#s19">

```text
HTTP/1.1 401 Unauthorized
date: Mon, 09 Nov 2026 15:10:10 GMT
server: uvicorn
www-authenticate: Bearer
content-length: 30
content-type: application/json

{"detail":"Not authenticated"}
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s27">

```bash
curl -i http://127.0.0.1:8000/me -H "Authorization: Bearer e50df99d83cc2434ceff3dab9e318691"
```

`Bearer` kelimesinden sonraki 32 karakter, girişte 9. satırda gelen token. Sen onun yerine **kendi tokenini** yapıştır. Buradaki token senin tablonda olmadığı için onunla `401` alırsın.

<img align="left" width="24" height="153" alt="" src="../Gorseller/satir_numaralari.svg#s28">

```text
HTTP/1.1 200 OK
date: Mon, 09 Nov 2026 15:10:10 GMT
server: uvicorn
content-length: 25
content-type: application/json

{"id":1,"username":"Ece"}
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s35">

```bash
curl -i http://127.0.0.1:8000/me -H "Authorization: Bearer 1234"
```

<img align="left" width="24" height="173" alt="" src="../Gorseller/satir_numaralari.svg#s36">

```text
HTTP/1.1 401 Unauthorized
date: Mon, 09 Nov 2026 15:10:10 GMT
server: uvicorn
www-authenticate: Bearer
content-length: 26
content-type: application/json

{"detail":"Invalid token"}
```

| Satır | İstek | Yanıt | Kim reddetti? |
|---|---|---|---|
| 18‑26 | Tokensiz | `401`, `Not authenticated` | `HTTPBearer`: `Authorization` başlığı yok. Başlık olsaydı ama `Bearer <token>` biçiminde olmasaydı da aynı yanıt gelirdi. |
| 27‑34 | Ece'nin tokeniyle | `200`, Ece'nin numarası ve adı | Reddedilmedi. Sunucu, kullanıcıyı gövdeden ya da adresten değil, yalnızca tokenden buldu. |
| 35‑43 | `1234` tokeniyle | `401`, `Invalid token` | `get_current_user`: Başlığın biçimi doğru, ama böyle bir token verilmemiş. |

> **Tokensiz istekte `401` yerine `403 Forbidden` görüyorsan:** FastAPI'nin eski bir sürümü kurulu. Eski sürümlerde `HTTPBearer`, başlığı olmayan isteği `403` ile reddediyordu. Föydeki çıktılar FastAPI 0.162 ile alındı. Sunucuyu durdur, FastAPI'yi güncelle ve sunucuyu yeniden başlat:
>
> <img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s44">
>
> ```bash
> uv pip install --python api-env/bin/python --upgrade fastapi
> ```

Verilen tokenler veritabanında duruyor:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s45">

```bash
docker exec book-db psql -U student -d catalog -c "SELECT * FROM token;"
```

<img align="left" width="24" height="94" alt="" src="../Gorseller/satir_numaralari.svg#s46">

```text
              value               | user_id
----------------------------------+---------
 e50df99d83cc2434ceff3dab9e318691 |       1
(1 row)
```

Tabloda tek token var (48. satır): Ece'nin başarılı girişinde üretilen token, yani 9. satırdaki. Yanlış parolalı deneme token üretmedi. Ece bir kez daha giriş yapsaydı tabloya ikinci bir satır eklenirdi; iki token da ayrı ayrı geçerli olurdu.

Tokenin tabloda olduğu gibi durduğuna dikkat et: Tabloyu ele geçiren biri onu silinene kadar kullanabilir. Bu föyde kodu kısa tutmak için böyle yaptık; gerçek projelerde çoğu zaman tokenin de özeti saklanır.

`http://127.0.0.1:8000/docs` sayfasında sağ üstte **Authorize** adlı bir düğme belirdi. Tokenini oraya yapıştırırsan, sayfadan gönderdiğin isteklere `Authorization` başlığı eklenir. Sunucuyu **Ctrl+C** ile durdur.

> **Ana fikir:** İstemci kullanıcı adı ve parolayı yalnızca girişte gönderir ve karşılığında bir token alır. Sonraki isteklerde tokeni `Authorization: Bearer <token>` başlığıyla gönderir. Sunucu, bağımlılık (`Depends`) olarak yazılan `get_current_user` ile tokenden kullanıcıyı bulur; token yoksa ya da tanınmıyorsa istek, işlemin fonksiyonu çalışmadan `401` alır.

---

## Deney 3 — Yorumu kim yazdı?

**Amaç:** Yorum yazma işlemini giriş yapmış kullanıcılara açmak ve okurun adını tokenden almak.

Bölüm 0'daki sorun bu deneyde çözülüyor. Yorum yazmak için artık giriş yapmak gerekecek ve okurun adı gövdeden değil, tokenden bulunan kullanıcıdan gelecek. Önce `reader` alanını istek modelinden çıkaracağız (3.1), sonra `create_review` fonksiyonunu tokenden kullanıcıyı alacak şekilde değiştireceğiz (3.2) ve beş istekle deneyeceğiz (3.3).

### 3.1 Okur artık gövdede değil

Okurun adı gövdede kaldıkça istemci istediği adı yazabilir. Bu yüzden `reader` alanını istemcinin gönderdiği modelden çıkarıp yalnızca yanıt modelinde bırakacağız. `ReviewCreate` ve `ReviewPublic` modellerini şöyle değiştir:

<img align="left" width="24" height="272" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
class ReviewCreate(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")

    comment: str = Field(min_length=1)
    score: int = Field(ge=1, le=5)


class ReviewPublic(ReviewCreate):
    model_config = ConfigDict(strict=False, extra="ignore")

    id: int
    book_id: int
    reader: str
```

`reader` alanı istek modelinden çıktı (4–5. satırlar) ve yalnızca yanıt modelinde kaldı (13. satır). İstemci okurun adını artık gönderemez: 2. satırda `extra="forbid"` olduğu için `reader` gönderen istek `422` alır. Okurun adını sunucu, tokenden bulduğu kullanıcıdan yazacak. Bölüm 0'daki istekle karşılaştıralım:

| | Bölüm 0 | Bu deneyden sonra |
|---|---|---|
| Gövde | `{"reader": "Ece", "comment": "...", "score": 1}` | `{"comment": "...", "score": 1}` |
| Başlık | Kimliği gösteren bir başlık yok | `Authorization: Bearer <token>` |
| Okurun adı nereden geliyor? | İstemci ne yazdıysa o | Sunucunun tablosundan: tokenin sahibi |

`ReviewPublic` modelinin ayarları gevşek (9. satır); bu hafta değişmedi. `strict=True` ve `extra="forbid"` istemciden gelen veri içindir: Tür tam tutmalı, fazladan alan olmamalı. `ReviewPublic` ise sunucunun kendi verisini taşır; orada bu sıkılığa gerek yok. Yanıtta yalnızca bu modeldeki alanlar görünür, bu yüzden tablodaki `user_id` yanıta girmez.

### 3.2 `create_review` fonksiyonu

Okurun adını artık sunucu yazacak. `create_review`, isteği gönderen kullanıcıyı 2.3'teki gibi tokenden alacak, yorumu ona bağlayacak ve "Bu okur bu kitaba yorum yazmış mı?" kontrolünü adla değil kullanıcı numarasıyla (`user_id`) yapacak. 1.3'teki `500` hatası da burada kapanıyor, çünkü `user_id` artık dolduruluyor. `create_review` fonksiyonunu şöyle değiştir:

<img align="left" width="24" height="410" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
# Yeni yorum: giriş yapan kullanıcının adıyla ekler, 201 döner; kitap yoksa 404, kullanıcının bu kitaba yorumu varsa 409.
@app.post("/books/{book_id}/reviews", status_code=201, response_model=ReviewPublic)
def create_review(review_data: ReviewCreate, book_id: int = Path(gt=0), user: User = Depends(get_current_user)):
    with Session(engine) as session:
        if session.get(Book, book_id) is None:
            raise HTTPException(status_code=404, detail="Book not found")

        statement = select(Review).where(Review.book_id == book_id).where(Review.user_id == user.id)
        if session.exec(statement).first() is not None:
            raise HTTPException(status_code=409, detail="This reader has already reviewed this book")

        new_review = review_data.model_dump()
        new_review["book_id"] = book_id
        new_review["user_id"] = user.id
        new_review["reader"] = user.username
        review = Review.model_validate(new_review)
        session.add(review)
        session.commit()
        session.refresh(review)
        return review
```

| Satır | Değişen | Neden? |
|---|---|---|
| 3 | `user: User = Depends(get_current_user)` | Yorum yazmak artık giriş gerektiriyor. `/me` işlemindeki parametrenin aynısı. |
| 8 | `.where(Review.user_id == user.id)` | "Bu okur bu kitaba yorum yazmış mı?" sorusu artık ada değil, `user_id` değerine bakıyor. |
| 14‑15 | `new_review["user_id"] = user.id` ve `new_review["reader"] = user.username` | Yorumun sahibi ve okurun adı, gövdeden değil tokenden bulunan kullanıcıdan geliyor. |

Can 73 numaralı kitaba yorum gönderdiğinde `user`, Can'ın kaydıdır: `user.id` `2`, `user.username` `"Can"`. `new_review` sözlüğü şöyle dolar:

| Satır | Sözlüğe eklenen | Nereden geldi? |
|---|---|---|
| 12 | `"comment": "...", "score": 4` | İsteğin gövdesinden |
| 13 | `"book_id": 73` | İsteğin adresinden |
| 14 | `"user_id": 2` | Tokenin sahibinden |
| 15 | `"reader": "Can"` | Tokenin sahibinden |

Can'ın gönderdiği gövde yalnızca 12. satırı etkiliyor. Başkasının adını yazabileceği bir yer kalmadı.

### 3.3 Dene

Yeni kuralları beş istekle deneyeceğiz: tokensiz bir yorum, Can'ın ve Ece'nin aynı yorumu göndermesi, Ece'nin aynı kitaba ikinci yorumu ve Can'ın gövdeye Ece'nin adını yazması. Son istek, Bölüm 0'daki sorunun kapandığını gösterecek.

`server.py` ile aynı klasörde `review_client.py` dosyasını oluştur. Giriş yapıp `Authorization` başlığını hazırlayan küçük bir fonksiyon, istekleri kısaltıyor:

<img align="left" width="24" height="725" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
from fastapi.testclient import TestClient

from database import reset_database
from server import app

client = TestClient(app)


# Kullanıcı adına giriş yapar ve isteklere eklenecek Authorization başlığını döner.
def login_as(username, password):
    response = client.post("/login", json={"username": username, "password": password})
    token = response.json()["access_token"]
    return {"Authorization": "Bearer " + token}


reset_database()

ece = login_as("Ece", "ece-parola")
can = login_as("Can", "can-parola")
review = {"comment": "Örnekleri çalıştırdım.", "score": 4}

response = client.post("/books/73/reviews", json=review)
print("1: no token:   ", response.status_code, response.json())

response = client.post("/books/73/reviews", json=review, headers=can)
print("2: Can:        ", response.status_code, response.json())

response = client.post("/books/73/reviews", json=review, headers=ece)
print("3: Ece:        ", response.status_code, response.json())

response = client.post("/books/73/reviews", json=review, headers=ece)
print("4: Ece again:  ", response.status_code, response.json())

fake = {"reader": "Ece", "comment": "Hiç beğenmedim.", "score": 1}
response = client.post("/books/57/reviews", json=fake, headers=can)
print("5: Can as Ece: ", response.status_code, response.json()["detail"][0]["msg"])
```

| Satır | Kod | Ne yapar? |
|---|---|---|
| 10‑13, 18 | `login_as("Ece", "ece-parola")` | Ece olarak giriş yapar ve `{"Authorization": "Bearer <token>"}` sözlüğünü döner. |
| 25 | `headers=can` | İsteğe Can'ın `Authorization` başlığını ekler. Tokeni isteğin `Authorization` başlığına burada biz yazıyoruz. |

Çalıştır:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s37">

```bash
python review_client.py
```

<img align="left" width="24" height="114" alt="" src="../Gorseller/satir_numaralari.svg#s38">

```text
1: no token:    401 {'detail': 'Not authenticated'}
2: Can:         201 {'comment': 'Örnekleri çalıştırdım.', 'score': 4, 'id': 2, 'book_id': 73, 'reader': 'Can'}
3: Ece:         201 {'comment': 'Örnekleri çalıştırdım.', 'score': 4, 'id': 3, 'book_id': 73, 'reader': 'Ece'}
4: Ece again:   409 {'detail': 'This reader has already reviewed this book'}
5: Can as Ece:  422 Extra inputs are not permitted
```

| No | İstek satırı | Çıktı satırı | Ne oldu? |
|---|---|---|---|
| 1 | 22 | 38 | Tokensiz yorum reddedildi. Gövde ve kitap doğru; ama gönderen bilinmiyor. |
| 2 ve 3 | 25 ve 28 | 39 ve 40 | İki istek aynı gövdeyi gönderdi, ama yorumların okurları farklı: Okurun adı gövdeden değil, tokenden geldi. |
| 4 | 31 | 41 | Ece'nin bu kitaba ikinci yorumu `409` aldı. Kontrol artık Ece'nin numarasına (`user_id`) bakıyor. |
| 5 | 34‑35 | 42 | Can, gövdeye `"reader": "Ece"` yazarak Ece'nin adıyla yorum yazmaya çalıştı. `reader` artık istek modelinde olmadığı için istek reddedildi. 0. bölümdeki sorun kapandı. |

Yanıtlarda `reader` alanı artık en sonda (39. satır); 0. bölümdeki yanıtta baştaydı. Nedeni 3.1'deki değişiklik: Yanıtı `ReviewPublic` modeli hazırlıyor ve bu modelde önce `ReviewCreate` modelinden gelen alanlar (`comment`, `score`), sonra modelin kendi eklediği alanlar (`id`, `book_id`, `reader`) yazılır.

> **Ana fikir:** Kimlik bilgisi, istemcinin istediğini yazabildiği gövdeden alınmaz; sunucunun doğruladığı tokenden alınır. Bir işlemi korumak için fonksiyona `Depends(get_current_user)` parametresi eklemek yeter: Tokensiz istek `401` alır ve fonksiyon, isteği gönderen kullanıcıyı parametrede hazır bulur.

---

## Deney 4 — Kaydın sahibi

**Amaç:** Bir yorumu yalnızca onu yazan kullanıcının silebilmesini sağlamak; `401` ile `403` yanıtlarını ayırmak.

Şimdiye kadar yalnızca "Bu isteği gönderen kim?" sorusunu sorduk. Bu deneyde ikinci soruya geçiyoruz: "Bu kişi bu işlemi yapabilir mi?" Yorum silme işlemini ekleyip bir yorumu yalnızca sahibinin silebilmesini sağlayacağız (4.1). Sonra silmeyi tokensiz, başkası olarak ve sahibi olarak deneyip `401`, `403` ve `404` yanıtlarını yan yana göreceğiz (4.2).

### 4.1 Yorum silme işlemi

Haftanın ilk yetkilendirme kuralını bir silme işlemiyle yazacağız: Bir yorumu yalnızca onu yazan kullanıcı silebilsin.

Başlangıç dosyalarında tek bir yorumu silen bir işlem yok. `server.py` dosyasında `create_review` fonksiyonunun altına şu işlemi ekle; önceki alıştırmalardan kalan bir `delete_review` fonksiyonun varsa onu bununla değiştir:

<img align="left" width="24" height="291" alt="" src="../Gorseller/satir_numaralari.svg#s1">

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

| Satır | Kod | Ne yapar? |
|---|---|---|
| 2 | `/books/{book_id}/reviews/{review_id}` | Tek bir yorumun adresi: önce kitabın numarası, sonra yorumun numarası. |
| 7‑8 | `review.book_id != book_id` | Yorum var, ama adresteki kitabın yorumu değilse de `404`: `/books/57/reviews/1` adresinde bir yorum yok, çünkü 1 numaralı yorum 42 numaralı kitabın. |
| 3 ve 10‑11 | `user: User = Depends(get_current_user)` ve `review.user_id != user.id` | Yorumun sahibi, isteği gönderen kullanıcı değilse `403`. Bu, bu haftanın ilk **yetkilendirme** kuralı: Kullanıcı tanınıyor, ama bu işlemi yapamaz. |

Kontrollerin sırasına dikkat: Önce yorumun var olup olmadığına (7. satır), sonra sahibine (10. satır) bakıyoruz. Olmayan bir yorumun sahibi sorulamaz. İki kontrolden de geçen yorum siliniyor (13–14. satırlar).

Ece'nin yorumunu (`user_id` `1`) kim silmeye çalışırsa 10. satırda ne olur?

| İsteği gönderen | `review.user_id` | `user.id` | `review.user_id != user.id` | Sonuç |
|---|---|---|---|---|
| Can | `1` | `2` | `True` | `403`, yorum yerinde kalır |
| Ece | `1` | `1` | `False` | Yorum silinir, `204` |

### 4.2 Dene

Silme işlemini beş istekle deneyeceğiz: tokensiz silmek, Can olarak Ece'nin yorumunu silmek, Ece olarak olmayan bir yorumu silmek ve Ece olarak kendi yorumunu silmek; en sonda da yorum listesine bakmak. Amaç, `401`, `403` ve `404` yanıtlarının hangi durumda geldiğini görmek.

`delete_client.py` dosyasını oluştur. Baştaki satırlar ve `login_as` fonksiyonu `review_client.py` dosyasındakiyle aynı:

<img align="left" width="24" height="685" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
from fastapi.testclient import TestClient

from database import reset_database
from server import app

client = TestClient(app)


# Kullanıcı adına giriş yapar ve isteklere eklenecek Authorization başlığını döner.
def login_as(username, password):
    response = client.post("/login", json={"username": username, "password": password})
    token = response.json()["access_token"]
    return {"Authorization": "Bearer " + token}


reset_database()

ece = login_as("Ece", "ece-parola")
can = login_as("Can", "can-parola")

response = client.delete("/books/42/reviews/1")
print("1: no token:  ", response.status_code, response.json())

response = client.delete("/books/42/reviews/1", headers=can)
print("2: Can:       ", response.status_code, response.json())

response = client.delete("/books/42/reviews/9", headers=ece)
print("3: no review: ", response.status_code, response.json())

response = client.delete("/books/42/reviews/1", headers=ece)
print("4: Ece:       ", response.status_code)

response = client.get("/books/42/reviews")
print("5: reviews:   ", response.status_code, response.json())
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s35">

```bash
python delete_client.py
```

<img align="left" width="24" height="114" alt="" src="../Gorseller/satir_numaralari.svg#s36">

```text
1: no token:   401 {'detail': 'Not authenticated'}
2: Can:        403 {'detail': 'You can only delete your own reviews'}
3: no review:  404 {'detail': 'Review not found'}
4: Ece:        204
5: reviews:    200 []
```

| No | İstek satırı | Çıktı satırı | Yanıt | Sunucunun cevabı |
|---|---|---|---|---|
| 1 | 21 | 36 | `401` | "Seni tanımıyorum." Gönderen kim, bilinmiyor. |
| 2 | 24 | 37 | `403` | "Seni tanıyorum, Can; ama bu yorum senin değil." |
| 3 | 27 | 38 | `404` | "Böyle bir yorum yok." |
| 4 | 30 | 39 | `204` | Yorum, sahibi Ece tarafından silindi. |
| 5 | 33 | 40 | `200`, `[]` | 42 numaralı kitabın yorumu kalmadı. Yorumları okumak giriş gerektirmiyor: Herkes okuyabilir. |

`401` ile `403` arasındaki fark, ilk adı yanıltıcı olsa da şöyle: `401 Unauthorized` aslında "kimliğin doğrulanmadı" demek; `403 Forbidden` ise "kimliğin belli, ama izin yok". `401` alan bir istemci giriş yapıp tekrar deneyebilir; `403` alan istemcinin tekrar denemesi bir şey değiştirmez.

> **Ana fikir:** Kimlik doğrulama "kim?" sorusuna, yetkilendirme "yapabilir mi?" sorusuna cevap verir. Kimliği belirsiz istek `401`, kimliği belli ama izni olmayan istek `403` alır. Bir kaydın sahibi olup olmadığını, kayıttaki `user_id` ile tokenden bulunan kullanıcının numarasını karşılaştırarak anlarız.

---

## Deney 5 — Testleri güncelle

**Amaç:** API'deki bir değişikliğin hangi testleri bozduğunu görmek; testleri yeni kurallara göre güncellemek ve yeni kurallar için test yazmak.

Bu hafta API'nin kuralları değişti: Yorum yazmak giriş istiyor, okur tokenden geliyor, bir yorumu yalnızca sahibi silebiliyor. Elimizdeki on iki test ise eski kurallara göre yazıldı. Önce hangi testin bozulduğunu göreceğiz (5.1). Sonra testlerin giriş yapmasını sağlayıp bozulan testi düzelteceğiz (5.2). En sonda yeni kurallar için dört test yazacağız (5.3).

### 5.1 Hangi test kaldı?

Önce testleri hiç değiştirmeden çalıştırıp yeni kuralların hangi testi bozduğunu görelim. `review_client.py` ve `delete_client.py` dosyalarını sil; bundan sonra aynı istekleri testler gönderecek. Testleri `--tb=short` ile çalıştır:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```bash
python -m pytest --tb=short
```

<img align="left" width="24" height="232" alt="" src="../Gorseller/satir_numaralari.svg#s2">

```text
test_server.py ........F...                                              [100%]

=================================== FAILURES ===================================
_________________________ test_second_review_conflict __________________________
test_server.py:107: in test_second_review_conflict
    assert response.status_code == 409
E   assert 401 == 409
E    +  where 401 = <Response [401 Unauthorized]>.status_code
=========================== short test summary info ============================
FAILED test_server.py::test_second_review_conflict - assert 401 == 409
========================= 1 failed, 11 passed in 3.51s =========================
```

On iki testten biri kaldı: `test_second_review_conflict` (5. satır). 8. satır nedenini söylüyor: Test `409` bekliyordu, `401` geldi.

Bu sefer test bir hata yakalamadı; API bilerek değişti. Test, eski kuralı ("herkes yorum yazabilir") kontrol ediyordu. Bir test kaldığında iki olasılık vardır: Ya kod yanlıştır ya da testin beklentisi. Burada yanlış olan beklenti, yani test güncellenmeli.

Testin gövdesinde hâlâ `"reader": "Ece"` var; `reader` gönderen istek `422` almalıydı (3.1). Ama `401` geldi. Nedeni kontrollerin sırası: FastAPI önce `Depends` ile istenen fonksiyonu çalıştırır, gövdeye ve parametrelere ondan sonra bakar, işlemin fonksiyonunu en son çağırır. İstek, takıldığı ilk kontrolde yanıtını alır:

| Sıra | Kontrol | Başarısız olursa |
|---|---|---|
| 1 | Token (`get_current_user`) | `401` |
| 2 | Gövde ve parametreler | `422` |
| 3 | Fonksiyonun içindeki kontroller: kayıt var mı, sahibi kim? | `404`, `409`, `403` |

Kimliği belirsiz bir isteğin gövdesine bakılmadı. Aynı nedenle tokensiz `DELETE /books/0/reviews/1` isteği de, yol parametresi kurala uymadığı hâlde `422` değil `401` alır.

Testlerin süresi de uzadı: Bu haftaki değişikliklerden önce iki saniyenin altındaydı, şimdi üç buçuk saniye. Her testten önce çalışan `reset_database()` artık iki parolayı özetliyor ve özetleme bilerek yavaş (1.2).

### 5.2 `login_as` fonksiyonunu teste taşı

Yorum gönderen testlerin artık giriş yapması gerekiyor. Her testte giriş kodunu yeniden yazmamak için `review_client.py` dosyasındaki `login_as` fonksiyonunu test dosyasına taşıyacağız; sonra 5.1'de kalan testi onunla düzelteceğiz.

`test_server.py` dosyasında `new_book` sözlüğünün altına, `fresh_database` fonksiyonunun üstüne `login_as` fonksiyonunu ekle. `review_client.py` dosyasındakinin aynısı:

<img align="left" width="24" height="114" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
# Kullanıcı adına giriş yapar ve isteklere eklenecek Authorization başlığını döner.
def login_as(username, password):
    response = client.post("/login", json={"username": username, "password": password})
    token = response.json()["access_token"]
    return {"Authorization": "Bearer " + token}
```

Adı `test_` ile başlamadığı için pytest onu bir test olarak çalıştırmaz; testler onu çağırır.

`test_second_review_conflict` testini şöyle değiştir:

<img align="left" width="24" height="153" alt="" src="../Gorseller/satir_numaralari.svg#s6">

```python
# Yorum: aynı okur aynı kitaba ikinci kez yorum yazamaz.
def test_second_review_conflict():
    review = {"comment": "Tekrar okudum.", "score": 4}

    response = client.post("/books/42/reviews", json=review, headers=login_as("Ece", "ece-parola"))

    assert response.status_code == 409
```

Testte iki şey değişti: Gövdede artık `reader` yok (8. satır) ve isteğe Ece'nin `Authorization` başlığı ekleniyor (10. satır). Beklenti aynı kaldı: `409` (12. satır).

> **Hafta 7 ve Hafta 8 ödevlerinin testleri:** Yorum gönderen başka testlerin varsa (`test_create_review`, `test_review_for_missing_book`, `test_review_other_book`), onları da aynı şekilde değiştir: Gövdeden `reader` alanını çıkar, isteğe okurun `login_as` başlığını ekle. Can için parola `can-parola`.

### 5.3 Yeni kurallar için testler

5.2'deki düzeltme yalnızca eski bir kuralın testini yeniden çalışır hâle getirdi. Bu haftanın yeni kurallarını ise henüz hiçbir test korumuyor: Biri `delete_review` fonksiyonundaki sahip kontrolünü silse bile bütün testler geçer. Her yeni kural için bir test yazacağız: yanlış parola, tokensiz yorum, okurun tokenden gelmesi ve başkasının yorumunu silmek.

Dosyanın sonuna dört test ekle:

<img align="left" width="24" height="666" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```python
# Giriş: yanlış parola 401 alır.
def test_login_wrong_password():
    response = client.post("/login", json={"username": "Ece", "password": "yanlis"})

    assert response.status_code == 401


# Yorum: token olmadan yazılamaz.
def test_review_requires_login():
    review = {"comment": "Kısa ve açık.", "score": 4}

    response = client.post("/books/73/reviews", json=review)

    assert response.status_code == 401


# Yorum: okurun adı tokenden gelir.
def test_reader_comes_from_token():
    review = {"comment": "Kısa ve açık.", "score": 4}

    response = client.post("/books/73/reviews", json=review, headers=login_as("Can", "can-parola"))

    assert response.status_code == 201
    assert response.json()["reader"] == "Can"


# Yorum silme: başkasının yorumu silinemez; yorum yerinde kalır.
def test_delete_other_users_review():
    response = client.delete("/books/42/reviews/1", headers=login_as("Can", "can-parola"))
    assert response.status_code == 403

    response = client.get("/books/42/reviews")
    assert len(response.json()) == 1
```

| Satır | Test | Ne kontrol ediyor? |
|---|---|---|
| 1‑5 | `test_login_wrong_password` | 3. satır yanlış parola gönderiyor; giriş `401` almalı. |
| 8‑14 | `test_review_requires_login` | 12. satırda `headers` yok, yani token gönderilmiyor; yorum `401` almalı. |
| 17‑24 | `test_reader_comes_from_token` | 21. satır Can'ın tokenini gönderiyor; yanıttaki okur da `Can` olmalı (24. satır). |
| 27‑33 | `test_delete_other_users_review` | 29. satırda Can, Ece'nin yorumunu silmeye çalışıyor; `403` almalı (30. satır). |

Son test iki şeyi kontrol ediyor: Yanıt `403` (30. satır) ve yorum gerçekten silinmemiş (33. satır: listede hâlâ bir yorum var). Bir yetki kontrolünün yalnızca doğru durum kodunu vermesi yetmez; işlemin yapılmadığından da emin olmalıyız.

Testleri `-v` ile çalıştır:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s34">

```bash
python -m pytest -v
```

<img align="left" width="24" height="410" alt="" src="../Gorseller/satir_numaralari.svg#s35">

```text
collecting ... collected 16 items

test_server.py::test_get_book PASSED                                     [  6%]
test_server.py::test_get_missing_book PASSED                             [ 12%]
test_server.py::test_create_book PASSED                                  [ 18%]
test_server.py::test_search_books PASSED                                 [ 25%]
test_server.py::test_rating_out_of_range PASSED                          [ 31%]
test_server.py::test_negative_book_id PASSED                             [ 37%]
test_server.py::test_patch_rating PASSED                                 [ 43%]
test_server.py::test_patch_null_title PASSED                             [ 50%]
test_server.py::test_second_review_conflict PASSED                       [ 56%]
test_server.py::test_delete_book_deletes_reviews PASSED                  [ 62%]
test_server.py::test_filter_not_available PASSED                         [ 68%]
test_server.py::test_replace_book PASSED                                 [ 75%]
test_server.py::test_login_wrong_password PASSED                         [ 81%]
test_server.py::test_review_requires_login PASSED                        [ 87%]
test_server.py::test_reader_comes_from_token PASSED                      [ 93%]
test_server.py::test_delete_other_users_review PASSED                    [100%]

============================== 16 passed in 4.55s ==============================
```

> **Ana fikir:** API bilerek değiştiğinde eski kuralı kontrol eden testler kalır; bu bir hata değil, testlerin güncellenmesi gerektiğinin işaretidir. Yetki kurallarını test ederken hem durum koduna hem de işlemin gerçekten yapılmadığına bakarız.

---

## 6. Bu haftanın sonundaki dosyalar

Hafta 10'a bu dosyalarla başlayacağız. Tablo, her dosyada bu hafta neyin değiştiğini ve bunun föyün hangi bölümünde yapıldığını gösteriyor.

| Dosya | Bu hafta |
|---|---|
| `passwords.py` | Hazır dosya, değişmedi (1.2). |
| `auth.py` | Hazır dosya, değişmedi (2.3). |
| `database.py` | Import satırı (1.3), `User` ve `Token` modelleri (1.3), `Review` modelindeki `user_id` (1.3), başlangıç kullanıcıları (1.4) |
| `reset_db.py` | Son satır (1.4) |
| `server.py` | Import satırları (2.2); `ReviewCreate`, `ReviewPublic`, `LoginData` ve `UserPublic` modelleri (2.2, 3.1); `create_review` (3.2); `delete_review` (4.1); `login` (2.2); `read_me` (2.3) |
| `test_server.py` | `login_as` (5.2), `test_second_review_conflict` (5.2), dört yeni test (5.3) |

Dosyaların tamamını [ek notta](04_Supplement_Final_Files.md) bulabilirsin.

---

## 7. Ödev: belge ve iki işlem

Ödevin üç parçası var. 7.1'de bu haftanın değişikliklerini `README.md` belgesine yazacaksın. Belge kodla aynı kalmalı; yoksa belgeyi okuyan kişi çalışmayan bir komut gönderir. 7.2 ve 7.3'te iki yeni işlem yazacaksın: çıkış ve "benim yorumlarım". İkisinde de deneylerde gördüğün yöntemleri kendin kullanacaksın: tokeni istekten okumak ve tokenden bulunan kullanıcının kayıtlarını seçmek.

### 7.1 `README.md` belgesini güncellemek

Bu haftaki değişiklikler belgenin altı bölümünü etkiliyor. Örneğin belgedeki "Bir kitaba yorum eklemek" komutunu şimdi gönderen biri `201` değil `401` alır: Komutta token yok ve gövdede `reader` var.

| Satır | Bölüm | Ne değişiyor? |
|---|---|---|
| 1‑3 | `## İşlemler` | Üç yeni işlem: yorum silme, giriş ve "ben kimim?" |
| 4‑41 | `## Kimlik doğrulama` | Yeni bölüm: Token nasıl alınır, nasıl kullanılır? |
| 42‑67 | `## Örnekler` | Yorum yanıtlarında `reader` artık sonda; yorum eklemek token istiyor; yorum silme örneği yeni. |
| 68‑69 | `## Alan kuralları` | Yorum gövdesinde `reader` yok. |
| 70‑71 | `## Veritabanı` | Sıfırlama kullanıcıları da yazıyor ve tokenleri siliyor. |
| 72‑74 | `## Hata yanıtları` | `401` ve `403` satırları; kontrollerin sırası |

**1. İşlemler.** Tablonun sonuna üç satır ekle:

<img align="left" width="24" height="75" alt="" src="../Gorseller/satir_numaralari.svg#s1">

```markdown
| `DELETE` | `/books/{book_id}/reviews/{review_id}` | Yorumu siler. Yalnızca yorumu yazan kullanıcı silebilir. Yanıt `204 No Content` olur. |
| `POST` | `/login` | Kullanıcı adı ve parolayla giriş yapar; yanıtta token verir. |
| `GET` | `/me` | Giriş yapan kullanıcının numarasını ve adını döndürür. |
```

**2. Kimlik doğrulama.** Bu bölümü `## İşlemler` bölümünün altına, `## Örnekler` bölümünün üstüne ekle. Örneklerdeki yorum istekleri token istiyor; okuyan kişi tokeni nasıl alacağını örneklerden önce öğrenmeli:

<img align="left" width="24" height="764" alt="" src="../Gorseller/satir_numaralari.svg#s4">

````markdown
## Kimlik doğrulama

Yorum yazmak ve silmek için giriş yapmak gerekir. Önce token al:

```bash
curl -X POST http://127.0.0.1:8000/login -H "Content-Type: application/json" -d '{"username": "Ece", "password": "ece-parola"}'
```

Yanıt: `200 OK`. Token her girişte farklıdır.

```json
{"access_token":"254173776b234448395c9447ca00ef62","token_type":"bearer"}
```

Kullanıcı adı ya da parola yanlışsa yanıt `401` olur: `{"detail":"Wrong username or password"}`

Yanıttaki `access_token` değerini sonraki isteklerin `Authorization` başlığına ekle. Örneğin giriş yapan kullanıcıyı görmek için:

```bash
curl http://127.0.0.1:8000/me -H "Authorization: Bearer <token>"
```

Yanıt: `200 OK`

```json
{"id":1,"username":"Ece"}
```

Token yoksa ya da geçersizse yanıt `401` olur.

| İşlem | Giriş gerekir mi? | Kimin için? |
|---|---|---|
| Kitapları ve yorumları okumak | Hayır | Herkes |
| `POST /books/{book_id}/reviews` | Evet | Giriş yapan kullanıcı; okurun adı tokenden gelir. |
| `DELETE /books/{book_id}/reviews/{review_id}` | Evet | Yalnızca yorumu yazan kullanıcı |
| `GET /me` | Evet | Giriş yapan kullanıcı |

Başlangıç kullanıcıları: `Ece` (`ece-parola`) ve `Can` (`can-parola`).
````

**3. Örnekler.** Üç yer değişiyor.

"Bir kitabın yorumlarını okumak" örneğinde yanıtı şununla değiştir. `reader` artık sonda, çünkü 3.1'de bu alanı `ReviewPublic` modeline taşıdık:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s42">

```json
[{"comment":"Konuları örneklerle anlatıyor.","score":5,"id":1,"book_id":42,"reader":"Ece"}]
```

"Bir kitaba yorum eklemek" örneğini tümüyle şununla değiştir ve altına yorum silme örneğini ekle:

<img align="left" width="24" height="508" alt="" src="../Gorseller/satir_numaralari.svg#s43">

````markdown
### Bir kitaba yorum eklemek

Can olarak giriş yap ve aldığın tokeni `Authorization` başlığına ekle:

```bash
curl -X POST http://127.0.0.1:8000/books/42/reviews -H "Content-Type: application/json" -H "Authorization: Bearer <token>" -d '{"comment": "İlk API projemi bu kitapla yazdım.", "score": 4}'
```

Yanıt: `201 Created`. Okurun adı tokenin sahibinden gelir.

```json
{"comment":"İlk API projemi bu kitapla yazdım.","score":4,"id":2,"book_id":42,"reader":"Can"}
```

`comment` ve `score` alanları zorunludur; `reader` gönderilmez. Token yoksa ya da geçersizse yanıt `401`, eksik ya da yanlış türde bir alan varsa `422`, kitap yoksa `404`, kullanıcı bu kitaba daha önce yorum yazmışsa `409 Conflict` olur.

### Bir yorumu silmek

Ece olarak giriş yap ve aldığın tokeni `Authorization` başlığına ekle:

```bash
curl -i -X DELETE http://127.0.0.1:8000/books/42/reviews/1 -H "Authorization: Bearer <token>"
```

Yanıt: `204 No Content`; gövde yok. Token yoksa ya da geçersizse yanıt `401`, yorum başka bir kullanıcınınsa `403`, yorum yoksa ya da adresteki kitabın yorumu değilse `404` olur.
````

**4. Alan kuralları.** `Yorum: reader, comment` satırını şununla değiştir:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s68">

```markdown
| Yorum: `comment` | Boş olamaz. Okurun adı (`reader`) gönderilmez; tokenin sahibinden gelir. |
```

Tablonun altındaki cümlede "Aynı okur" yerine "Aynı kullanıcı" yaz:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s69">

```markdown
Aynı kullanıcı aynı kitaba ikinci kez yorum yazarsa yanıt `409 Conflict` olur.
```

**5. Veritabanı.** Bölümün ilk ve son cümlesini şunlarla değiştir:

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s70">

```markdown
Kitaplar, yorumlar, kullanıcılar ve tokenler PostgreSQL veritabanında saklanır. İlk kez çalıştırırken:
```

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s71">

```markdown
`python reset_db.py` veritabanını başlangıç hâline getirir: Bütün kayıtları ve verilen tokenleri siler; üç kitabı, bir yorumu ve iki kullanıcıyı yeniden yazar. Sıfırlamadan sonra yeniden giriş yapmak gerekir.
```

**6. Hata yanıtları.** Tablo durum koduna göre sıralı. İki satırı tablonun başına, `404` satırlarının üstüne ekle:

<img align="left" width="24" height="55" alt="" src="../Gorseller/satir_numaralari.svg#s72">

```markdown
| `401` | `Not authenticated`, `Invalid token`, `Wrong username or password` | Kimlik doğrulanamadı: Token yok, geçersiz ya da giriş bilgileri yanlış. |
| `403` | `You can only delete your own reviews` | Kimlik belli, ama bu işlem için izin yok. |
```

Tablonun altındaki cümlenin arkasına, kontrollerin yeni sırasını ekle (5.1):

<img align="left" width="24" height="35" alt="" src="../Gorseller/satir_numaralari.svg#s74">

```markdown
Giriş gerektiren işlemlerde token bundan da önce kontrol edilir: Tokensiz ya da geçersiz tokenli bir istek, gövdesi ya da parametreleri kurallara uymasa bile `401` alır.
```

Son olarak her yeni ve değişen örneği bir kez gönder ve yanıtın belgedeki gibi olduğunu kontrol et. Tokenler her girişte farklı: Komutlarda `<token>` yazan yere kendi tokenini koy.

### 7.2 Kendin yaz: çıkış

Şu an bir token hiç geçersiz olmuyor. Kullanıcı ortak bir bilgisayardan çıkmak istese bile tokeni çalışmaya devam ediyor. 2.1'deki örnekte `del tokens[ece_token]` satırının yaptığı işi şimdi gerçek sunucuya yazacaksın.

**İstenenler:**

1. `POST /logout` işlemini yaz. İsteğin `Authorization` başlığındaki token veritabanından silinsin; yanıt `204` olsun. Token yoksa ya da geçersizse yanıt `401` olsun.
2. `test_logout` testini yaz: Ece olarak giriş yap, çıkış yap (`204`), aynı tokenle `/me` iste (`401`).

**İpucu:** Bu işlem kullanıcıya değil, tokenin kendisine ihtiyaç duyuyor. `auth.py` dosyasındaki `get_current_user` fonksiyonunun ilk yarısı işine yarar (2.3, 11–16. satırlar): `bearer` nesnesini `server.py` dosyasına import edebilirsin. Parametrenin türü için `HTTPAuthorizationCredentials` adını da, `auth.py` dosyasındaki gibi `fastapi.security` modülünden import etmen gerekir.

**Kontrol et:** Sonuç `17 passed` olmalı (önceki haftaların ödev testleri varsa daha fazla).

Kodunu yazıp denedikten sonra [ek nottaki cevapla](05_Supplement_Exercise_7_2_Answer.md) karşılaştır.

### 7.3 Kendin yaz: benim yorumlarım

Bir kullanıcı hangi kitaplara yorum yazdığını görmek isteyebilir. Şu an bunun için bütün kitapların yorumlarını tek tek okuması gerekir. Giriş yapan kullanıcının bütün yorumlarını tek bir istekle getiren işlemi yazacaksın.

**İstenenler:**

1. `GET /me/reviews` işlemini yaz: Giriş yapan kullanıcının bütün yorumlarını, yorumların `id` sırasıyla döndürsün. Yanıt modeli `list[ReviewPublic]` olsun.
2. `test_my_reviews` testini yaz: Can 73 numaralı kitaba bir yorum yazsın; sonra Ece `/me/reviews` istesin. Ece'nin listesinde tek yorum olmalı ve kitabı `42` olmalı.

**İpucu:** Sorgu, `get_reviews` fonksiyonundaki sorguya benziyor; yalnızca `where` koşulu farklı.

**Kontrol et:** 7.2 ile birlikte sonuç `18 passed` olmalı.

Kodunu yazıp denedikten sonra [ek nottaki cevapla](06_Supplement_Exercise_7_3_Answer.md) karşılaştır.

---

## 8. Kendini kontrol et: Bu haftanın sekiz sorusu

1. Kimlik doğrulama ile yetkilendirme arasındaki fark nedir? Hangisi başarısız olunca `401`, hangisi başarısız olunca `403` döner?
2. Parolaların kendisini değil özetini saklamanın nedeni nedir? Tuz ne işe yarar?
3. Parola varken token neden var? Token, parolanın ya da özetinin başka bir hâli mi?
4. Giriş yanıtında kullanıcı yoksa da, parola yanlışsa da aynı açıklama (`Wrong username or password`) dönüyor. Neden ayrı açıklamalar yazmadık?
5. `user: User = Depends(get_current_user)` parametresi bir işleme ne kazandırır? Token yoksa işlemin fonksiyonu çalışır mı?
6. Bölüm 0'daki sorun neydi? Deney 3'ten sonra Can, Ece'nin adıyla neden yorum yazamıyor?
7. Can'ın, Ece'nin yorumunu silme isteği neden `401` değil `403` aldı?
8. Deney 5'te `test_second_review_conflict` kaldı. Bu bir hatanın işareti miydi? Test neden `422` değil `401` ile kaldı?

### 8.1 Soruların cevapları

1. Kimlik doğrulama, isteği kimin gönderdiğini bulur; yetkilendirme, o kişinin bu işlemi yapıp yapamayacağına karar verir. Kimlik doğrulanamazsa `401`, kimlik belli ama izin yoksa `403` döner.
2. Veritabanı başkasının eline geçerse parolalar okunmasın diye. Özetten parolaya geri dönülemez; doğrulama, gönderilen parolanın aynı tuzla özetlenip kayıtlı özetle karşılaştırılmasıyla yapılır. Tuz, aynı parolaların farklı özetler vermesini sağlar: İki kullanıcının parolası aynıysa bile tabloda bu görünmez ve önceden hesaplanmış özet listeleriyle parola bulmak işe yaramaz.
3. Sunucu önceki isteği hatırlamaz; kimliği gösteren bilgi her istekte gönderilmelidir. Bu bilgi parola olsaydı istemci onu saklamak ve her istekte göndermek zorunda kalırdı; çalınırsa Ece'nin aynı parolayı kullandığı her yer tehlikeye girerdi. Token ise yalnızca bu sunucuda geçer ve silinerek iptal edilir; parola aynı kalır. Token parolanın başka bir hâli değildir: Rastgele üretilir. Kime ait olduğu yalnızca `token` tablosunda yazar.
4. Ayrı açıklamalar, bir kullanıcı adının kayıtlı olup olmadığını ele verirdi. Parola tahmin etmeye çalışan biri önce hangi adların var olduğunu öğrenir, sonra yalnızca onları denerdi.
5. İşlemi giriş yapmış kullanıcılara açar ve isteği gönderen kullanıcıyı fonksiyona hazır verir. FastAPI `get_current_user` fonksiyonunu işlemin fonksiyonundan önce çalıştırır; token yoksa ya da geçersizse istek `401` alır ve işlemin fonksiyonu hiç çalışmaz.
6. Okurun adı gövdeden geliyordu ve gövdeye herkes istediği adı yazabiliyordu. Deney 3'ten sonra `reader` istek modelinde yok; gönderilirse istek `422` alır. Okurun adı, sunucunun doğruladığı tokenin sahibinden geliyor; Can'ın tokeni ise Can'a ait.
7. Can tokenini gönderdi, yani kimliği doğrulandı. Ama yorumun sahibi Ece (`user_id=1`); Can'ın numarası `2`. Kimlik belli, izin yok: `403`.
8. Hayır. API bilerek değişti: Yorum yazmak artık giriş gerektiriyor ve okur gövdede gönderilmiyor. Test eski kuralı kontrol ettiği için kaldı ve güncellenmesi gerekti. `401` geldi, çünkü token kontrolü bir bağımlılık olarak gövdenin ve parametrelerin kontrolünden önce yapıldı: Kimliği belirsiz isteğin gövdesine bakılmadı.

---

## 9. Resmî belgeler

- [FastAPI — Security](https://fastapi.tiangolo.com/tutorial/security/): FastAPI'nin güvenlik bölümünün girişi. Belgeler token için JWT kullanıyor; biz tokeni veritabanında saklayarak daha basit bir yol izledik ([ek not](03_Supplement_Password_Hashing.md)).
- [FastAPI — Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/): `Depends` bu sayfada.
- [FastAPI — Security Tools](https://fastapi.tiangolo.com/reference/security/): `HTTPBearer` ve `HTTPAuthorizationCredentials` bu sayfada.
- [MDN — HTTP authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication): `Authorization` ve `WWW-Authenticate` başlıkları.
- [MDN — 401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401) ve [403 Forbidden](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/403)
- [Python — hashlib.pbkdf2_hmac](https://docs.python.org/3/library/hashlib.html#hashlib.pbkdf2_hmac)
- [Python — secrets](https://docs.python.org/3/library/secrets.html)
- [OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
