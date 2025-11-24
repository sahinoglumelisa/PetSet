# PetSet - Veritabanı ve Java GUI Projesi

**Kısa Açıklama**
- **Proje:** PetSet — hayvan sahiplendirme sürecini yöneten örnek bir veritabanı uygulaması ve Java Swing tabanlı GUI.
- **Amaç:** Veritabanı tasarımı (tablolar, sequence, trigger, fonksiyon, view) ve bu veritabanını kullanan bir masaüstü uygulaması gösterimi.

**Teknolojiler**
- **Veritabanı:** PostgreSQL (PL/pgSQL kullanılarak fonksiyonlar ve trigger'lar oluşturulmuştur)
- **Sunucu/Kütüphane:** JDBC (PostgreSQL JDBC driver)
- **Arayüz:** Java Swing
- **Dil:** Java

**İçerik (dosyalar)**
- `create table.txt` : Tablolar, sequence ve `kullanici_log` tablosu oluşturma SQL komutları.
- `create function,view,trigger.txt` : PL/pgSQL fonksiyonlar, trigger'lar ve bir view (`tablo`) içerir.
- `values.txt` : Örnek veri ekleme (INSERT) komutları.
- `Main.java` : Uygulamayı başlatan sınıf; `jdbc:postgresql://localhost:5432/PetSet` adresine bağlanır (varsayılan örnek kullanıcı `postgres`, şifre `123`).
- `projectGUI.java` : Java Swing ile yazılmış GUI; kayıt, giriş, ilan listeleme, başvuru ve profil düzenleme fonksiyonlarını içerir.

**Veritabanı Şeması (özet)**
- **Sequences:** `animal_id_seq`, `adoption_id_seq`, `application_id_seq` (otomatik id üretimi için)
- **Tablolar:**
  - `kullanici(username PK, pword, city, age)`
  - `animal(animal_id PK, animal_type)`
  - `adoption(adoption_id PK, animal_id FK -> animal, username FK -> kullanici, fiyat)`
  - `application(application_id PK, adoption_id FK -> adoption, username FK -> kullanici)`
  - `kullanici_log(log_id PK, username, changed_column, new_value, change_date)`
- **View:** `tablo` (kullanici tablosundan `username, pword` seçimi — GUI giriş doğrulaması için kullanılıyor)
- **Fonksiyonlar / Triggerlar:**
  - `after_password_change()` ve `tr_after_password_change` — `pword` güncellemesinde `kullanici_log` kaydı ekler.
  - `after_city_change()` ve `tr_after_city_change` — `city` değişikliklerinde `kullanici_log` kaydı ekler.
  - `fonk(ID INT)` — verilen `animal_id` için ilgili `adoption_id` değerini döndürür (GUI içinden `application` eklerken kullanılıyor).
  - `basvuru_sil(isim VARCHAR, ID INT)` — kullanıcının belirli hayvan için yaptığı başvuruları siler.
  - `InsertUser1(...)` — yeni kullanıcı eklemek için yardımcı fonksiyon (GUI kayıt işlemi için).

**Kurulum - Veritabanı (PostgreSQL)**
1. PostgreSQL kurun ve servis çalışıyor olduğundan emin olun.
2. PostgreSQL içinde `PetSet` adında bir veritabanı oluşturun:

```powershell
psql -U postgres -c "CREATE DATABASE \"PetSet\";"
```

3. Proje dizinindeki SQL dosyalarını (sırayla) çalıştırın:

```powershell
psql -U postgres -d PetSet -f "create table.txt"
psql -U postgres -d PetSet -f "create function,view,trigger.txt"
psql -U postgres -d PetSet -f "values.txt"
```

Not: Eğer dosya uzantılarını `.sql` yapmak isterseniz yeniden adlandırabilirsiniz; komutlar aynı kalır.

**Kurulum - Java**
- JDK 11+ kurulu olmalı.
- PostgreSQL JDBC sürücüsünü (ör. `postgresql-<version>.jar`) projenizin classpath'ine ekleyin (IDE kullanıyorsanız proje kütüphanelerine ekleyin).

Derleme ve çalıştırma (komut satırı örneği):

```powershell
# derleme
javac -cp ".;path\to\postgresql-<version>.jar" Main.java projectGUI.java

# çalıştırma
java -cp ".;path\to\postgresql-<version>.jar" dbproje.Main
```

Windows PowerShell kullanıyorsanız `;` classpath ayırıcıdır; dosya yollarını kendi ortamınıza göre düzenleyin.

**Çalıştırma ve Konfigürasyon Notları**
- `Main.java` içinde DB bağlantı bilgileri (örn. `user`, `pass`, `jdbc:postgresql://...`) örnek değerler içerir. Gerçek ortamda bu bilgileri değiştirmeyi unutmayın.
- GUI: Uygulamayı açtıktan sonra kullanıcı kaydı, giriş, ilan filtreleme ve başvuru akışını kullanabilirsiniz.

**Kullanım Akışı (kısa)**
- Kayıt Ol: `Kayıt Ol` ekranından yeni kullanıcı oluşturun (yaş 18-100 olmalı).
- Giriş: `Giriş Yap` ile `tablo` view'ından çekilen `username`/`pword` ile giriş yapılır.
- İlan Listele: Hayvan türü seçip fiyat sınırı girerek uygun ilanları listeleyin, ID girerek başvurun.
- Profil Düzenle: Şifre veya şehir değişikliği yaptığınızda trigger'lar `kullanici_log` tablosuna kayıt ekler.
- Başvurularım: Yapılan başvuruları görüntüler ve seçilen hayvan ID için `basvuru_sil` fonksiyonuyla başvuru silme mümkündür.
