# Hafta 07 — Ders Anlatımı

Bu dosya, [uygulama föyünü](02_Practice.md) büyük resimle anlatır. Her bölümde üç şeyi söyler: Neredeydik, şimdi ne yapıyoruz ve neden yapıyoruz. Kodun satır satır açıklaması föyde ve ek notlarda. Kısa cümlelerle yazıldı; sesli okumaya uygundur.

---

## Bölüm 0: Sunucuyu kim kontrol ediyor?

**Neredeydik?** Altı haftadır her deneyde aynı üç adımı yaptık:
1. Sunucuyu başlattık.
2. Bir istemci çalıştırdık.
3. Çıktıyı föydekiyle gözle karşılaştırdık.

Kontrolü hep biz yaptık. Örneğin "durum kodu `201` mi?", "kitabın adı doğru mu?" diye satır satır baktık.

Hafta 6'da kitapları veritabanına taşıdık. API'nin bozulmadığından emin olmak için Hafta 5'in istemcilerini tek tek yeniden çalıştırmak gerekirdi. Bu yolun iki zayıf yanı var:
- **Yavaş.** Her değişiklikten sonra bütün istemcileri yeniden çalıştırmak gerekir.
- **Gözden kaçabilir.** Uzun bir çıktıda tek bir sayının değiştiğini fark etmemek kolay.

**Bu hafta ne yapıyoruz?** Gözle yaptığımız kontrolü koda yazıyoruz. Yani "durum kodu `201` olmalı" cümlesini biz söylemek yerine kod söyleyecek. Bu kodlara **test** diyoruz.

**Neden?** Bir öğretmeni düşün. Her sınav kâğıdını gözle okuyup puanlayabilir. Ama elinde bir cevap anahtarı varsa kontrol hem hızlanır hem de hiçbir soru atlanmaz. Testler, sunucumuzun cevap anahtarı. Her değişiklikten sonra bütün sunucuyu iki saniyede kontrol ediyor.

**Haftanın sorusu:** Kodda yaptığım bir değişikliğin bir şeyi bozup bozmadığını nasıl anlarım; bozduysa hatanın yerini nasıl bulurum?

### Başlamadan önce: Birkaç kavram

Bu hafta birkaç yeni kelime göreceğiz. Hepsini burada bir kez tanıyalım:

- **Test:** Bir istek gönderen ve yanıtın beklediğimiz gibi olup olmadığını kendisi kontrol eden küçük bir Python fonksiyonu.
- **pytest:** Testleri bulan, çalıştıran ve sonucu raporlayan araç. Her test için "geçti" (*passed*) ya da "kaldı" (*failed*) der.
- **`assert`:** Python'un "bu doğru olmalı" demesi. Koşul doğruysa hiçbir şey olmaz. Yanlışsa test orada durur ve **kalır**.
- **`TestClient`:** FastAPI'nin test istemcisi. `httpx` gibi istek gönderir, ama isteği ağa değil, doğrudan uygulamaya verir.
- **Hazırlık fonksiyonu (fixture):** Her testten önce ortamı hazırlayan fonksiyon. Bizde işi, veritabanını sıfırlamak.
- **Hata izi (traceback):** Bir hata çıkınca Python'un yazdığı uzun çıktı. Hatanın nerede başlayıp nereye kadar gittiğini gösterir.
- **Gerileme (regression):** Önceden çalışan bir şeyin, bir değişiklikten sonra bozulması.
- **Hata ayıklama (debugging):** Hatanın yerini bulup düzeltme işi.

**Akılda kalsın:** Bu hafta `server.py` değişmiyor. Yeni dosyamız `test_server.py`. `client.py` dosyasını bu hafta kullanmıyoruz; istekleri testler gönderiyor.

**Haftanın planı:** Önce test yazmayı öğreneceğiz:
- **Deney 1:** İlk testi yazıp çalıştıracağız ve kalan bir testin çıktısını okuyacağız.
- **Deney 2:** Önceki haftalarda denediğimiz davranışları testlere çevireceğiz ve testlerin birbirini etkilemesini önleyeceğiz.

Sonra testleri kullanarak hata arayacağız:
- **Deney 3:** Bir değişikliğin bozduğu işlemi testle yakalayacağız ve uzun hata çıktısını okuyacağız.
- **Deney 4:** Hata vermeden yanlış sonuç üreten bir değişikliğin yerini adım adım bulacağız.

**Deney 5** ise ödev: Veritabanına doğrudan bakan bir test yazacağız.

### 0.1 Başlangıç dosyaları

**Ne yapıyoruz?** Hafta 6'nın sonundaki üç dosyayla başlıyoruz: `server.py`, `database.py` ve `reset_db.py`. Emin değilsen haftanın başlangıç dosyalarını kullan.

**Dikkat:** Hafta 6'nın Deney 6'sında `database.py` dosyasına `echo=True` eklemiştik. Bu ayar kaldırılmış olmalı. Ayar dururken bir test kalırsa, çıktısı yüzlerce SQL satırıyla dolar ve asıl hatayı bulmak zorlaşır.

### 0.2 Kurulum

**Ne yapıyoruz?** İki yeni paket kuruyoruz:
- **pytest:** Testleri çalıştıran araç.
- **httpx2:** `TestClient` istekleri bu paketle gönderiyor. Hafta 1'den beri kullandığımız HTTPX'in devamı.

Adımlar [kurulum ek notunda](03_Supplement_Setup.md). Docker ve PostgreSQL Hafta 6'dan hazır; yeni bir şey kurmuyoruz.

**Akılda kalsın:**
- Testler Hafta 6'daki veritabanını kullanıyor. Yani `book-db` kapsayıcısı çalışıyor olmalı. Bilgisayarı kapatıp açtıysan önce Hafta 6'nın yeniden başlatma notundaki dört adımı yap. En çok unutulan adım: `docker start book-db`.
- Bu hafta `uvicorn` ile sunucu başlatmıyoruz. Nedenini Deney 1'de göreceğiz.

---

## Deney 1: İlk test

**Neredeydik?** Veritabanını her deneyden önce `python reset_db.py` ile sıfırlıyorduk. Kontrolü de gözle yapıyorduk.

**Ne yapıyoruz?** Tek bir isteği kontrol eden ilk testi yazıyoruz. Sonra testi bilerek bozuyoruz ve kalan bir testin çıktısını okuyoruz.

**Neden?** Önce test yazmanın en küçük hâlini görmek için. Sonra bir test kaldığında ne göreceğimizi sakin bir anda öğrenmek için.

### 1.1 Sıfırlamayı bir fonksiyona taşı

**Önce sorun:** Testler de her seferinde aynı başlangıç hâlinden yola çıkmalı. Yani her testten önce veritabanı sıfırlanmalı. Ama bir test, `reset_db.py` dosyasını terminaldeki bir komut gibi çalıştıramaz.

**Çözüm:** Sıfırlama kodunu bir fonksiyona koyuyoruz. Fonksiyonu istediğimiz yerden, istediğimiz an çağırabiliriz.

**Akılda kalsın:**
- `reset_db.py` içindeki kodun tamamı, `database.py` dosyasında `reset_database` adlı bir fonksiyona taşınıyor.
- `reset_db.py` artık yalnızca bu fonksiyonu çağırıyor:

```python
from database import reset_database

reset_database()
print("Database reset: 3 books, 1 review")
```

- İş aynı, yalnızca yeri değişti. `python reset_db.py` yine aynı çıktıyı veriyor.

### 1.2 `test_server.py`

**Ne yapıyoruz?** İlk testi yazıyoruz. Test, 42 numaralı kitabı istiyor ve iki şeyi kontrol ediyor: durum kodunu ve kitabın adını.

```python
client = TestClient(app)


def test_get_book():
    reset_database()

    response = client.get("/books/42")

    assert response.status_code == 200
    assert response.json()["title"] == "API Yolculuğu"
```

**Akılda kalsın:**
- `client = TestClient(app)` satırı, `server.py` dosyasındaki `app` uygulamasına istek gönderecek istemciyi oluşturuyor. Testlerdeki `client` bu.
- Testin üç bölümü var ve aralarında boş satır var:
  1. **Hazırlık:** `reset_database()` veritabanını sıfırlıyor.
  2. **İstek:** `client.get(...)` isteği gönderiyor.
  3. **Kontrol:** `assert` satırları yanıtı kontrol ediyor.
- `client.get("/books/42")`, Hafta 1'deki `httpx.get(...)` gibi. Yanıtı da aynı biçimde okuyoruz: `status_code` ve `json()`.
- Adresin başını, yani `http://127.0.0.1:8000` kısmını yazmıyoruz. Çünkü `TestClient` isteği ağa göndermiyor, doğrudan `server.py` dosyasındaki `app` uygulamasına veriyor.
- Bu yüzden `uvicorn` ile sunucu başlatmaya gerek yok. Test, uygulamayı kendi içinde çalıştırıyor.
- Telefon benzetmesi: Şimdiye kadar sunucuya telefonla ulaşıyorduk. Arama ağdan geçiyordu ve karşı tarafın telefonu açması gerekiyordu. `TestClient` ise aynı odada yüz yüze konuşmak gibi: Arada ağ yok, sunucuyu ayrıca başlatmaya gerek yok.
- pytest, testleri kendisi buluyor. Kural basit: Dosyanın adı `test_` ile başlamalı, fonksiyonun adı da `test_` ile başlamalı.
- Testi `python -m pytest` komutuyla çalıştırıyoruz. Sonuç: `1 passed`.

**Dikkat:** Paketleri yeni kurduysan sonucun yanında `1 warning` görebilirsin. Uyarı bizim kodumuzdan değil, FastAPI'nin kullandığı bir paketten geliyor. Zararsız; testler yine çalışıyor. Ayrıntısı föyün 1.2 bölümünde.

Çıktının satır satır açıklaması föyün 1.2 bölümünde.

### 1.3 Testi bilerek boz

**Ne yapıyoruz?** Beklenen kitap adını bilerek yanlış yazıyoruz: "Yolculuğu" yerine "Yolculugu". Yani "ğ" yerine "g".

**Neden?** Bir test ancak kalabildiği zaman işe yarar. Hiç kalmayan bir test hiçbir şeyi kontrol etmiyor demektir. Kalan bir testin çıktısını şimdi tanırsak, gerçek bir hatada şaşırmayız.

**Akılda kalsın:** Çıktıda dört işarete bakıyoruz:
- **`F`:** Kalan bir test demek. Geçen test `.` ile gösteriliyor.
- **`>`:** Testin kaldığı satırı gösteriyor.
- **`E`:** Hatayı anlatan satırlar. pytest burada iki değeri yan yana yazıyor: solda yanıttan gelen ad, sağda bizim beklediğimiz ad.
- **`^`:** İki değer arasında farklı olan harfi gösteriyor. Burada "ğ" ile "g".

**En önemli ders:** Bu sefer kodda bir hata yoktu; testin kendisi yanlıştı. Bir test kaldığında iki olasılık var:
1. Kod beklediğimiz gibi çalışmıyor.
2. Beklentimiz, yani testin kendisi yanlış.

pytest bu ikisini ayırmaz. Hangisi olduğuna değerlere bakarak biz karar veriyoruz.

Sonunda adı düzeltiyoruz ve testin yeniden geçtiğini görüyoruz.

**Deney 1'in özeti:** Bir test, istek gönderip yanıtı `assert` ile kontrol eden bir fonksiyon. `TestClient` sunucu başlatmadan çalışıyor. pytest, `test_` ile başlayan fonksiyonları buluyor. Kalan bir testte beklenen ve gelen değeri yan yana gösteriyor.

**Şimdi ne yapacağız?** Deney 2'de tek testten dokuz teste çıkacağız. Önceki haftalarda gözle denediğimiz davranışları teste çevireceğiz.

**Kendine sor:** 1.3'te test kaldı, ama sunucuda bir hata yoktu. Bir test kaldığında hatanın kodda mı testte mi olduğunu nasıl anlarız?

---

## Deney 2: Başarılı ve hatalı istekler

**Neredeydik?** Bir testimiz var: 42 numaralı kitabı okuyor.

**Ne yapıyoruz?** Önceki haftalarda istemcilerle denediğimiz davranışları sekiz teste daha çeviriyoruz. Sonra testlerin birbirini etkilemesini önlüyoruz.

**Neden?** Şimdiye kadar sunucunun ne yapması gerektiği yalnızca föyde yazılıydı. Testlerle bu bilgi kodun içine yazılıyor. Sunucuyu her değiştirdiğimizde bu davranışların hepsini iki saniyede kontrol edebiliyoruz.

### 2.1 Sekiz test daha

**Bir örnek:** Olmayan kitabın testi:

```python
def test_get_missing_book():
    reset_database()

    response = client.get("/books/43")

    assert response.status_code == 404
    assert response.json() == {"detail": "Book not found"}
```

Aynı üç bölüm var. Bu kez beklenen durum kodu `200` değil `404`; ikinci `assert` de hatanın açıklamasını kontrol ediyor.

**Akılda kalsın:**
- Testler yalnızca başarılı istekleri değil, hatalı istekleri de kontrol ediyor. Hatalı bir isteğin doğru hata koduyla reddedilmesi de sunucunun doğru davranışı:
  - **`404`:** Olmayan kitap.
  - **`409`:** Aynı okurun aynı kitaba ikinci yorumu.
  - **`422`:** Kurala uymayan istek: 7 puan, negatif kimlik, `null` ad.
- Her testin adı, kontrol ettiği davranışı anlatıyor. Örneğin `test_rating_out_of_range`, "aralık dışındaki puan" demek. Bir test kaldığında adından neyin bozulduğunu anlıyoruz.
- Föydeki tablo, her davranışı ilk hangi hafta gördüğümüzü de gösteriyor. Yani bu testler yeni bir şey öğretmiyor; altı haftada öğrendiklerimizi koruyor.
- `test_patch_null_title` iki istek gönderiyor. Birincisi ada `null` göndermeye çalışıyor ve `422` alıyor. İkincisi kitabı yeniden okuyor ve adın bozulmadığını kontrol ediyor. Reddedilen bir isteğin hiçbir şeyi değiştirmemesi de önemli.
- `-v` seçeneği her testin adını ve sonucunu ayrı bir satırda gösteriyor. Dokuz testin dokuzu da `PASSED`.

### 2.2 Sıfırlama olmasaydı

**Ne yapıyoruz?** Bütün testlerin başındaki `reset_database()` satırını siliyoruz. Sonra testleri iki kez arka arkaya çalıştırıyoruz.

**Neden?** Bu satır her testte tekrar ediyor. Gerçekten gerekli mi? Görmek için siliyoruz.

**Ne oldu?**
- **İlk çalıştırma:** Dokuz test de geçti.
- **İkinci çalıştırma:** `test_create_book` kaldı. Beklenen adres `/books/74`, gelen adres `/books/75`.

**Neden oldu?**
- İlk çalıştırmada `test_create_book` yeni bir kitap ekledi. Kitap 74 numarasını aldı.
- Hafta 6'dan beri kayıtlar kalıcı. Testler bitince 74 numaralı kitap veritabanında kaldı.
- İkinci çalıştırmada yeni kitap 75 numarasını aldı. Test 74 bekliyordu.

**Akılda kalsın:**
- Kodda hiçbir şey değişmedi, ama aynı test bir kez geçti, bir kez kaldı. Böyle bir test güvenilmez.
- Öteki testler şans eseri geçti. Örneğin `test_patch_rating` iki çalıştırmada da puanı 3 yaptı; fark görünmedi.
- Kural şu: Bir test, önceki testlerin ya da önceki çalıştırmaların bıraktığı veriye bağlı olmamalı. Her test aynı başlangıç hâliyle başlamalı.

### 2.3 Her testten önce: hazırlık fonksiyonu

**Önce sorun:** Sıfırlama satırını her teste ayrı ayrı yazmak hem tekrar hem de risk. Yeni bir test yazarken onu unutabiliriz.

**Çözüm:** pytest'e "her testten önce bunu çalıştır" diyoruz:

```python
@pytest.fixture(autouse=True)
def fresh_database():
    reset_database()
```

**Akılda kalsın:**
- `@pytest.fixture` bir dekoratör. `@app.get(...)` satırlarımız altındaki fonksiyonu FastAPI'ye tanıtıyordu. Bu satır da altındaki fonksiyonu pytest'e tanıtıyor: "Bu bir hazırlık fonksiyonu."
- `autouse=True`, "her testten önce kendiliğinden çalıştır" demek. Testlerin onu ayrıca çağırması gerekmiyor.
- Tahta benzetmesi: Her dersten önce tahtayı silmek gibi. Her test, bir önceki testin tahtada bıraktıklarını görmeden başlıyor.
- Testlerdeki `reset_database()` satırları silinmiş olarak kalıyor. Sıfırlama artık tek yerde ve hiçbir test onu unutamaz.
- Testleri yine iki kez çalıştırıyoruz. İki seferde de `9 passed`.

**Dikkat:** Testler `catalog` veritabanını sıfırlıyor. Yani testleri çalıştırınca elle eklediğin kitaplar silinir. Föyde bu sorun değil, çünkü zaten her deneyden önce sıfırlıyorduk. Gerçek projelerde testler ayrı bir veritabanı kullanır; bir yolu `04_Supplement_Test_Database.md` ek notunda.

**Deney 2'nin özeti:** Önceki haftalarda gözle kontrol ettiğimiz davranışlar artık test. Veritabanı kalıcı olduğu için bir testin bıraktığı veri ötekileri etkileyebiliyor. Hazırlık fonksiyonu her testi aynı başlangıç hâliyle başlatıyor.

**Şimdi ne yapacağız?** Deney 3'te testleri asıl işleri için kullanacağız: Bir değişikliğin bir şeyi bozup bozmadığını görmek.

**Kendine sor:** 2.2'de `test_create_book` neden bir kez geçti, bir kez kaldı? Hafta 5'in sunucusunda aynı şey olur muydu?

---

## Deney 3: Bir değişiklik bir şeyi bozdu mu?

**Neredeydik?** Dokuz testimiz var ve hepsi geçiyor.

**Ne yapıyoruz?** Bir arkadaşımız `update_book` fonksiyonunu okuyor ve bir "sadeleştirme" öneriyor: "`exclude_unset=True` gereksiz, nasılsa yalnızca gönderilen alanlar gelir." Öneriyi uyguluyoruz. Sonra sunucuyu elle denemek yerine testleri çalıştırıyoruz.

**Neden?** Testlerin asıl işini görmek için: **gerilemeyi** yakalamak. Yani önceden çalışan bir şeyin bir değişiklikten sonra bozulduğunu, kodu kullanan biri fark etmeden görmek.

### 3.1 "Kodu sadeleştirelim"

**Akılda kalsın:**
- Dokuz testten yalnızca biri kaldı: `test_patch_rating`.
- Testin adı bize hemen bir şey söylüyor: Bozulan, `PATCH` ile puan değiştirme.
- Değişikliği yalnızca `update_book` fonksiyonunda yaptık. Öteki sekiz test geçti; yani onların kontrol ettiği davranışlar hâlâ doğru.
- `--tb=short` seçeneği hata izini kısaltıyor. Yine de yüz elli satıra yakın.

### 3.2 Uzun hata çıktısını okumak

**Önce büyük resim:** Yüz elli satırın hepsini okumuyoruz. Satırların çoğu FastAPI, SQLAlchemy ve psycopg gibi kütüphanelerin kendi dosyalarından geliyor. Bizim için önemli olan üç yer var. Her biri bir soruya cevap veriyor.

**1. Ne oldu? En alttaki `E` satırlarına bak.**
- `NotNullViolation: null value in column "title"` yazıyor.
- Yani veritabanı, adı boş olan bir kaydı reddetti.
- `Failing row` satırı yazılmak istenen kaydı gösteriyor: Kimlik ve puan dışındaki her sütun boş.

**2. Nerede oldu? Kendi dosyalarımızın adını ara.**
- `test_server.py:84`: Testin 84. satırındaki istek.
- `server.py:133: in update_book`: `server.py` dosyasının 133. satırı, `update_book` fonksiyonundaki `session.commit()` satırı.
- Kütüphanelerin satırlarını atlıyoruz; yalnızca bizim yazdığımız dosyaların adına bakıyoruz.

**3. Neden oldu? `[SQL: ...]` satırına bak.**
- `UPDATE` komutu beş sütunun hepsini yazmaya çalışıyor: ad, yazar, ödünç durumu, etiketler ve puan.
- Ama istek yalnızca puanı göndermişti. Öteki dört sütunun değeri `None`.

**Hafta 6 ile bağlantı:**
- Hafta 6'nın Deney 6.4'ünde aynı `PATCH` isteğinin `UPDATE` komutunu görmüştük. Orada yalnızca `rating` sütunu vardı.
- `exclude_unset=True` "yalnızca gönderilen alanları ver" demek. Bu yazım silinince gönderilmeyen alanlar da `None` olarak geliyor. `sqlmodel_update` hepsini kitaba yazıyor. Veritabanı adı boş bir kitabı kabul etmiyor.
- Bir şey daha dikkat çekici: Hata `sqlmodel_update` satırında değil, `session.commit()` satırında çıktı. Hafta 6'da gördüğümüz gibi `sqlmodel_update` yalnızca Python'daki kitabı değiştirir. `UPDATE` komutu `commit` çalışınca gönderilir. Veritabanı komutu o anda reddetti.

**Dikkat:** Gerçek bir istemci bu hatayı yalnızca `500 Internal Server Error` olarak görürdü. Ayrıntılar sunucunun terminalinde kalırdı. `TestClient` ise sunucudaki hatayı teste taşıyor. Bu yüzden hatanın kendisini test çıktısında okuyabiliyoruz. Ayrıntısı `05_Supplement_Server_Exceptions.md` ek notunda.

### 3.3 Düzelt ve tekrar çalıştır

**Akılda kalsın:**
- Satırı eski hâline getiriyoruz: `exclude_unset=True` geri geliyor.
- Testleri yeniden çalıştırıyoruz: `9 passed`.
- Değişikliği geri aldığımızı da testler doğruladı. Her değişiklikten sonra bütün testleri çalıştırmak iki saniye sürüyor.

**Deney 3'ün özeti:** Testler, bir değişikliğin önceden çalışan bir işlemi bozup bozmadığını hemen gösteriyor. Uzun bir hata izinde üç yere bakıyoruz: En alttaki `E` satırları "ne oldu?", kendi dosyalarımızın satırları "nerede oldu?", SQL satırı da "neden oldu?" sorusuna cevap veriyor.

**Şimdi ne yapacağız?** Deney 4'te daha zor bir durum göreceğiz: Hata vermeyen, ama yanlış sonuç üreten bir değişiklik.

**Kendine sor:** Bu hatayı testler olmadan nasıl fark ederdik? Kaç istemci çalıştırmamız gerekirdi?

---

## Deney 4: Hata yok, sonuç yanlış

**Neredeydik?** Deney 3'te bir hata vardı ve hata izi bize yerini gösterdi.

**Ne yapıyoruz?** `get_books` fonksiyonunda tek bir harf değiştiriyoruz: `icontains` yerine `contains`. Sonra hatanın yerini adım adım arıyoruz.

**Neden?** Bazı değişiklikler hata vermez; yalnızca yanlış sonuç üretir. Bu durumda yol gösteren bir hata izi yok. İpucunu kendimiz toplamamız gerekiyor. Bu işe **hata ayıklama (debugging)** diyoruz.

### 4.1 Bir harf

**Akılda kalsın:**
- `test_search_books` kaldı.
- Bu sefer hata izinde `server.py` yok. Kalan şey testin kendi `assert` satırı.
- Arama boş liste döndürdü: `[]`. Test `[42, 73]` bekliyordu.
- Sunucu bir hata vermedi, `200` ile yanıt verdi. Yani sunucunun gözünde her şey yolunda. Ama yanıt yanlış.

### 4.2–4.4 Adım adım hatanın yerini bulmak

**Önce büyük resim:** Hata ayıklamanın genel bir yolu var. Beş adım. Bu deneyde hepsini sırayla yapıyoruz.

**1. Hatayı tekrar üret.** Testi çalıştırınca hata her seferinde görünüyor. Bu iyi bir şey: Hatayı istediğimiz an görebiliyoruz.

**2. Daralt.** Dokuz testi her seferinde çalıştırmaya gerek yok. `-k search` seçeneği yalnızca adında `search` geçen testi çalıştırıyor. Çıktıda `8 deselected`: sekiz test seçilmedi.

**3. Bak, yani değeri yazdır.** `assert` satırı yalnızca kimlikleri gösteriyor. Yanıtın tamamını görmek için teste geçici bir `print` satırı ekliyoruz. pytest, testin ekrana yazdıklarını saklıyor ve yalnızca test kalınca `Captured stdout call` bölümünde gösteriyor. Yanıt: `200 []`. Demek ki arama gerçekten hiçbir kitap bulamadı.

**4. Tahmin et ve dene.** Kitapların adlarında `api` yok, ama `API` var. Tahminimiz: Arama artık büyük ve küçük harfi ayırıyor. Denemek için testte `"api"` yerine `"API"` yazıyoruz. Test geçti; tahmin doğru. Şimdi aramayı yapan koda bakıyoruz ve `contains` yazımını buluyoruz.

**5. Düzelt ve bütün testleri çalıştır.** Üç şeyi geri alıyoruz:
- `server.py` dosyasında `contains` yerine yine `icontains`.
- Testte `"API"` yerine yine `"api"`.
- Geçici `print` satırını siliyoruz.

Sonra yalnızca o testi değil, bütün testleri çalıştırıyoruz: `9 passed`. Düzeltmenin başka bir şeyi bozmadığını da böyle görüyoruz.

**Akılda kalsın:**
- `icontains` içindeki `i`, İngilizcede *ignore case*, yani "harf büyüklüğüne bakma" demek. Değişiklik tek bir harfti.
- Deney 3'te hata izi 3. adımda nereye bakacağımızı gösteriyordu. Burada yoktu; ipucunu `print` ile kendimiz topladık.
- pytest'in bu hafta kullandığımız seçenekleri bir arada `06_Supplement_Pytest_Options.md` ek notunda.

**Deney 4'ün özeti:** Bir değişiklik hata vermeden yanlış sonuç da üretebilir. Onu yalnızca beklenen sonucu bilen bir test yakalar. Hatanın yerini bulmak için önce daraltıyoruz, sonra bakıyoruz, sonra bir tahmini deniyoruz. Düzelttikten sonra bütün testleri çalıştırıyoruz.

**Şimdi ne yapacağız?** Deney 5 ödev. Testlerimiz şimdiye kadar hep API yanıtına baktı. Deney 5'te veritabanına da bakacağız.

**Kendine sor:** 4. adımda tahminimiz yanlış çıksaydı ne yapardık?

---

## Deney 5: Veritabanına bakan test (ödev)

**Neredeydik?** Bütün testlerimiz API'ye bir istek gönderip yanıta bakıyor. Hafta 6'da 42 numaralı kitabı sildiğimizde ise API bize yalnızca `404` dedi. Yorumların da silindiğini ancak psql ile görebilmiştik.

**Ne yapıyoruz?** Kitabı API üzerinden silen, yorumlarına ise doğrudan veritabanından bakan bir test yazıyoruz:

```python
def test_delete_book_deletes_reviews():
    response = client.delete("/books/42")
    assert response.status_code == 204

    with Session(engine) as session:
        statement = select(Review).where(Review.book_id == 42)
        reviews = session.exec(statement).all()

    assert reviews == []
```

**Neden?** Bazı sonuçları API göstermiyor. Ama test, Hafta 6'da öğrendiğimiz `select` ile veritabanına kendisi bakabiliyor.

### 5.1 Testi yaz

**Akılda kalsın:**
- Testin ilk yarısı API'yi kullanıyor: Kitabı siliyor ve `204` bekliyor.
- İkinci yarısı API'yi kullanmıyor: Sunucunun kullandığı veritabanına bir oturum açıyor ve 42 numaralı kitabın yorumlarını arıyor.
- Beklenen sonuç boş liste: Kitap silinince yorumları da silinmiş olmalı.
- Testleri çalıştırınca `10 passed`.

### 5.2 `CASCADE` kuralını kaldırınca

**Ne yapıyoruz?** `database.py` dosyasında `Review` modelinden `ondelete="CASCADE"` kuralını geçici olarak kaldırıyoruz. Yabancı anahtar (`foreign_key`) yerinde kalıyor.

**Neden?** Testin gerçekten bu kuralı kontrol ettiğinden emin olmak için. Kural yokken de geçen bir test hiçbir şeyi kontrol etmiyor demektir.

**Akılda kalsın:**
- Test kaldı. Veritabanı, yorumu olan kitabın silinmesini reddetti: `Key (id)=(42) is still referenced`. 42 numaralı kitaba hâlâ bir yorum bağlı.
- Yabancı anahtarın varsayılan davranışı bu: "Yorumu olan kitap silinemez." Hafta 4'teki ek notta tartıştığımız seçeneklerden biri. `ondelete="CASCADE"` bunu "yorumları da sil" olarak değiştiriyordu.
- Tablo modelini değiştirdik, ama `reset_db.py` çalıştırmamız gerekmedi. Hazırlık fonksiyonu her testten önce tabloları modellere göre yeniden kuruyor.
- Sonunda `ondelete="CASCADE"` ayarını geri koyuyoruz ve testler yine geçiyor.

**Deney 5'in özeti:** Bir test yalnızca API yanıtına değil, veritabanına da bakabilir. Bir kuralı kaldırıp testin kaldığını görmek, testin o kuralı gerçekten kontrol ettiğini gösterir.

**Şimdi ne yapacağız?** Ödevin geri kalanı 7. bölümde: Kendi testlerini yazacaksın.

**Kendine sor:** 5.2'de `CASCADE` kuralını kaldırınca test yine geçseydi, bu bize ne söylerdi?

---

## 6. Bu haftanın sonundaki dosyalar

Föyün 6. bölümünde son hâller var:
- `server.py` bu hafta değişmedi.
- `database.py` dosyasına `reset_database` fonksiyonu eklendi.
- `reset_db.py` kısaldı; artık yalnızca `reset_database` fonksiyonunu çağırıyor.
- Yeni `test_server.py` dosyasında on test var.

Kendi dosyalarını bunlarla karşılaştır. Hafta 8'e bu dosyalarla başlayacağız.

---

## 7. Ödev

**Neredeydik?** On testimiz var ve hepsi geçiyor.

**Ne yapıyoruz?** Üç küçük iş:
- **7.1:** `README.md` belgesine testleri çalıştırma adımını ekliyoruz. Projeye yeni gelen biri testleri nasıl çalıştıracağını bilmeli.
- **7.2:** Dört test yazıyorsun: yorumları okumak, yorum eklemek, olmayan kitaba yorum ve Türkçe harfle arama. Sonuç `14 passed` olmalı. İpucu: Bir listenin öğe sayısını `len(...)` verir.
- **7.3:** `replace_book` fonksiyonundan `session.refresh(book)` satırını siliyorsun ve testleri çalıştırıyorsun. Sonra bu hatayı yakalayan bir test yazıyorsun. İpucu: İlk adımda hiçbir test kalmıyorsa yanlış bir şey yapmış değilsin.

**Neden?** 7.3 bu haftanın son ve en önemli dersini veriyor: Bütün testlerin geçmesi, kodda hiç hata olmadığı anlamına gelmez. Yalnızca test edilen davranışların doğru olduğunu söyler. Hiç test edilmeyen bir işlem bozulursa testler sessiz kalır. Bu yüzden yeni bir işlem yazınca onun testini de yazarız.

Cevaplar `07_Supplement_Exercise_7_2_Answer.md` ve `08_Supplement_Exercise_7_3_Answer.md` ek notlarında. Önce kendin dene.

---

## 8. Haftanın sonu

Föyün 8. bölümünde yedi soru var. Cevaplamadan önce haftanın sorusuna dön: **Kodda yaptığım bir değişikliğin bir şeyi bozup bozmadığını nasıl anlarım; bozduysa hatanın yerini nasıl bulurum?**

Kısa cevap şu:
- **Bozup bozmadığını** testleri çalıştırarak anlarız. İki saniye sürüyor.
- **Hata izi varsa** üç yere bakarız: En alttaki `E` satırları, kendi dosyalarımızın satırları ve varsa SQL satırı.
- **Hata izi yoksa** adım adım ilerleriz: daralt, bak, tahmin et ve dene.
- **Düzelttikten sonra** bütün testleri yeniden çalıştırırız.
- **Unutma:** Testler yalnızca kontrol ettikleri davranışları korur.

Hafta 8'de yeni bir araç yok. Yedi haftada kurduğumuz kataloğu baştan sona birlikte düşüneceğiz: Bir istek sunucuda hangi adımlardan geçiyor ve testlerimiz bu adımların hangilerini koruyor?
