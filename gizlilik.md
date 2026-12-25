# Gizlilik Politikası

Muzik, Micup için bir müzik botudur. Aynı ekip, aynı yazılımla başka adlı müzik botları da çalıştırabilir. Bu metin, `/gizlilik` komutuyla bunu gösteren her bot için geçerlidir ve botun hangi bilgileri neden kullandığını, ne zaman sildiğini anlatır.  
Yürürlük: 25.12.2026 • Sürüm 8

**Kısaca**

- Bot, seninle ilgili hiçbir bilgiyi dosyaya ya da veritabanına yazmaz.
- Bot, mesajının içeriğini yalnız onu etiketlediğinde alır ve saklamaz. Ses kanalında kimseyi dinlemez ve kayıt yapmaz.
- Bilgilerin satılmaz, reklam ya da profil çıkarmak için kullanılmaz.
- `/verilerim` ile bilgilerini görebilir ve silebilirsin.

## 1. Kullanılan bilgiler
Bunlar yalnız botun geçici belleğinde durur. Bot kapanınca hepsi silinir. Aynı sunucuda birden fazla botumuz varsa her biri bilgileri ayrı tutar, birbirine vermez.

- **Kullanıcı kimliğin, adın ve avatarın:** Micup bunları komutlarınla ve ses kanalı durumunla birlikte gönderir.
- **Ses kanalı durumun:** Hangi ses kanalında olduğun. Botun bulunduğu sunucularda, komut yazmasan da gelir. Bot, müziği kimin yönetebileceğini, oylama için kaç kişi olduğunu ve kanalın boşaldığını buradan anlar.
- **Micup dilin:** Micup, komut yazınca ya da butona basınca uygulamada seçtiğin dili de gönderir. Bot yanıtın dilini buna göre seçer ve dili seninle ilişkilendirip tutmaz. Müziği başlatanın dili, oynatıcının dili için sunucu adına bellekte durur; kimin dili olduğu yazılmaz.
- **İstediğin şarkılar:** Sırada ve önceki şarkılarda kimin istediği tutulur.
- **Oyların:** Şarkı geçme gibi oylamalarda verdiğin oy.
- **Arama metnin:** `/çal` ve `/ara` komutlarına yazdıkların. Kiminle ilgili olduğu yazılmadan tutulur.
- **Mesaj bildirimleri:** Micup, botun görebildiği kanallarda yazılan, düzenlenen ve silinen mesajları bota bildirir. Yeni mesaj bildiriminde yazanın kimliği, adı, avatarı ve kanal bulunur; botu etiketlemediysen mesajın içeriği boş gelir. Bot yalnız etiketlenip etiketlenmediğine bakar ve bildirimi hemen atar. Etiketlendiyse kanala kendini tanıtan bir mesaj yazar.

## 2. Dosyada saklananlar
Dosyaya yalnız sunucunun ayarları yazılır; kişi bilgisi yazılmaz.

- Sunucunun kimliği ve `/dil` ile seçilen dil
- 7/24 açıksa ses kanalının kimliği, seçilen radyo ve yazı kanalının kimliği

Her bot kendi kaydını ayrı tutar. 7/24 kapatılınca kaydı silinir. Seçilen dil, bot sunucuda kaldıkça durur. Bot sunucudan çıkarılınca iki kayıt da silinir. Dosya bozulursa alınan yedek, 30 günü geçince botun ilk açılışında silinir.

**Teknik kayıtlar (log):** Hata kodları ve hatanın kodda çıktığı yer, hatayla biten komutun adı, ses kalitesi ölçümleri, günlük toplam sayılar, kullanılan komutların adı ve zamanı yazılır. Komutu kimin ya da hangi sunucuda yazdığı, kullanıcı adı, kullanıcı kimliği, arama metni ve dinlenen şarkılar yazılmaz.

Bot bir sunucuya eklenince ya da çıkarılınca **sunucunun adı** da yazılır. Bu kayıtlar, Muzik'in Micup'taki destek sunucusunda yalnız ekibin gördüğü kapalı kanallarda durur. Son kayıtlar botun geçici belleğinde de tutulur ve yalnız botun çalıştığı bilgisayarda açılan yönetim ekranında ekibe gösterilir.

## 3. Ne zaman silinir?
- **Ad, avatar ve ses kanalı durumu:** Ses kanalından çıktıktan sonra en geç 10 dakikada. Şarkı istediysen adın ve avatarın o şarkının kaydıyla birlikte silinir.
- **Şarkı istekleri:** Müzik bitince ya da durdurulunca. Önceki şarkılardan en çok 25'i tutulur.
- **Mesaj bildirimleri:** Etikete bakıldıktan hemen sonra
- **Oylar:** Oylama bitince ya da şarkı değişince
- **Arama metni:** 10 dakika sonra
- **Sunucu adı ve log kanallarındaki kayıtlar:** 30 gün sonra, günde bir yapılan temizlikte. Bot o sırada kapalıysa ilk açılışında silinir.
- **Yönetim ekranındaki kayıtlar:** Bot kapanınca. Her türden en çok son 300 kayıt tutulur.
- **Art arda komut yazmayı sınırlayan kayıt:** En çok 10 saniye sonra
- **Bize yazdığın e-postalar:** Talebin sonuçlandıktan 3 yıl sonra

## 4. Kanalda görünenler
Çalan şarkının mesajında şarkıyı isteyen kişi görünür. Şarkı değişince bu mesaj silinir, müzik bitince isteyenin adı kaldırılır. Bot beklenmedik biçimde kapanırsa son mesaj kanalda kalabilir.

"Sıraya eklendi" gibi yanıtlar kanalda kalır ve Micup komutu kimin yazdığını gösterir. Botu etiketleyince yazdığı tanıtım da kanalda kalır; içinde senin adın yazmaz. Bu mesajları sunucunun yöneticileri silebilir.

## 5. Bilgi giden hizmetler
- **Micup:** Bütün komutlar, yanıtlar ve ses Micup üzerinden geçer. Micup kendi gizlilik politikasını uygular: [micup.gg/yasal/gizlilik](https://micup.gg/yasal/gizlilik)
- **YouTube (Google):** Arama metni ya da video bağlantısı gider. Kim olduğun ve IP adresin gitmez. [Google Gizlilik Politikası](https://policies.google.com/privacy)
- **Spotify:** Yalnız Spotify desteği açıksa, yazdığın Spotify bağlantısındaki şarkı ya da liste kimliği gider. Kim olduğun gitmez.
- **Radyo yayınları:** Yalnız botun kendi bağlantısını görür.
- **Gmail (Google):** Bize e-posta yazarsan adın, adresin ve yazdıkların Gmail'de durur. Bu bilgiler yalnız talebini yanıtlamak ve yanıtladığımızı gösterebilmek için kullanılır.

Şarkı görselleri ve bağlantılarının nasıl açıldığı Micup'a ve gittiğin siteye bağlıdır. Arama kutusuna kişisel bilgi yazma; yazdığın metin YouTube'a olduğu gibi gider.

## 6. Seçimlerin ve hakların
`/verilerim` komutu, komutu kullandığın botun bu sunucuda senin hakkında tuttuklarını gösterir. "Verilerimi sil" dersen kimliğin o bottaki şarkılardan ve oylardan kaldırılır. Sunucuda birden fazla botumuz varsa komutu her birinde ayrı kullan.  
Kişisel Verilerin Korunması Kanunu'ndaki hakların ve başvuru yolu `/kvkk` metnindedir.  
Micup'ı kullanabileceğin en küçük yaşı Micup'ın kuralları belirler; bot yaşını sormaz ve bilmez.

## 7. Değişiklikler ve iletişim
Bot yeni bir bilgi kullanmaya başlamadan önce bu metin güncellenir, tarihi ve sürümü değişir.  
Sorumlu: Kıvanç Yılmaz  
İletişim: pandalathspell@gmail.com
