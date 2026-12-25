# KVKK Aydınlatma Metni

Bu metin, 6698 sayılı Kişisel Verilerin Korunması Kanunu'nun (KVKK) 10. maddesi gereği, Muzik botunun ve aynı ekibin aynı yazılımla çalıştırdığı diğer müzik botlarının bulunduğu sunuculardaki Micup kullanıcılarını bilgilendirmek için hazırlanmıştır. Metinde "bot", bu metni `/kvkk` komutuyla gösteren botların her biridir; hepsinin veri sorumlusu aynıdır.  
Güncelleme: 25.12.2026 • Sürüm 8

## 1. Veri sorumlusu
Kıvanç Yılmaz  
Başvuru adresi: pandalathspell@gmail.com

Micup, kendi platformunda işlediği veriler için ayrı bir veri sorumlusudur.

## 2. İşlenen veriler, amaçlar ve hukuki sebepler
**Komutu yazanın kullanıcı kimliği, adı, avatarı, sunucudaki yetkileri, Micup'ta seçtiği dil ve arama metni**  
Amaç: İstenen komutu yerine getirmek, şarkıyı bulup çalmak, yetkiyi denetlemek, kişinin dilinde yanıt vermek.  
Hukuki sebep: Bir sözleşmenin kurulması veya ifasıyla doğrudan ilgili olması (m. 5/2-c). Komutu yazarak istediğin hizmet, bu veriler olmadan verilemez.

**Şarkıyı isteyenin kimliği**  
Amaç: Kimin istediğini kanalda göstermek, isteyen kişinin kendi şarkısını oylamasız geçebilmesini sağlamak.  
Hukuki sebep: Sözleşmenin ifası (m. 5/2-c).

**Ses kanalı durumu (kimlik, ad, avatar, hangi kanalda olduğu)**  
Amaç: Müziği yalnız aynı kanaldakilerin yönetmesini sağlamak, oylamada gereken sayıyı bulmak, kanal boşalınca müziği durdurmak.  
Hukuki sebep: Temel hak ve özgürlüklerine zarar vermemek kaydıyla veri sorumlusunun meşru menfaati (m. 5/2-f). Menfaat, müziğin kanaldakilere göre doğru çalışmasıdır.

**Oylar ve art arda komutları sınırlayan geçici kayıt**  
Amaç: Her kişinin bir kez oy vermesini sağlamak, botun aşırı kullanımını önlemek.  
Hukuki sebep: Meşru menfaat (m. 5/2-f).

**Mesaj bildirimleri (yazanın kimliği, adı, avatarı ve kanalı; botu etiketlediysen mesajın içeriği)**  
Amaç: Botun etiketlendiğini anlayıp kanala tanıtımını ve ekleme bağlantısını yazmak. Botu etiketlemediysen içerik bota boş gelir.  
Hukuki sebep: Meşru menfaat (m. 5/2-f). Menfaat, etiketlenen botun yanıt verebilmesidir.

**Botun eklendiği ya da çıkarıldığı sunucunun adı (içinde bir kişinin adı geçiyorsa kişisel veri olabilir)**  
Amaç: Botun nerede kullanıldığını izlemek, arızayı ve kötüye kullanımı fark etmek.  
Hukuki sebep: Meşru menfaat (m. 5/2-f).

**E-postayla başvuranın adı, e-posta adresi, Micup kullanıcı kimliği ve yazdıkları**  
Amaç: Başvuruyu yanıtlamak, gerektiğinde yanıtlandığını gösterebilmek.  
Hukuki sebep: Veri sorumlusunun hukuki yükümlülüğü (m. 5/2-ç) ve bir hakkın korunması için zorunlu olması (m. 5/2-e).

Açık rızaya dayanan bir işlem yoktur. Özel nitelikli kişisel veri istenmez. Ses dinlenmez ve kaydedilmez. Mesaj içeriğine yalnız bot etiketlendiğinde, etiketi bulmak için otomatik olarak bakılır.

## 3. Saklama süresi
Sunucu adı ve başvuru e-postaları dışındaki veriler yalnız geçici bellekte tutulur, dosyaya yazılmaz ve bot kapanınca silinir. Her bot verileri ayrı tutar, diğer botlara vermez. Süreler:

- Ad, avatar ve ses kanalı durumu, ses kanalından çıktıktan sonra en geç 10 dakikada silinir.
- Şarkı istekleri, isteyenin kimliği, adı ve avatarıyla birlikte müzik bitince ya da durdurulunca silinir. 7/24 çalan radyoda bu süre uzayabilir; `/verilerim` ile hemen silebilirsin.
- Mesaj bildirimleri, etikete bakıldıktan hemen sonra atılır.
- Micup'ta seçtiğin dil, yanıt verilince bırakılır. Müziği başlatanın dili, kimin olduğu yazılmadan sunucu adına bellekte durur.
- Oylar, oylama bitince ya da şarkı değişince silinir.
- Sunucu adı, destek sunucusundaki kapalı log kanalında 30 gün tutulur; ardından günde bir yapılan temizlikte, bot kapalıysa ilk açılışında silinir. Son 300 ekleme ve çıkarma, yalnız ekibin botun çalıştığı bilgisayarda açabildiği yönetim ekranı için geçici bellekte de durur ve bot kapanınca silinir.
- Arama metni 10 dakika, komut sınırı kaydı en çok 10 saniye tutulur.
- Başvuru e-postaları ve yanıtları, başvuru sonuçlandıktan 3 yıl sonra silinir.

## 4. Kimlere, ne için aktarılır?
- **Micup'a:** Yanıtları ve çalan şarkıyı isteyenin kimliğini kanalda göstermek, sunucu adını yalnız ekibin gördüğü kapalı log kanalına yazmak için. Micup'ın sunucuları yurt dışında olabilir.
- **YouTube'a (Google, yurt dışı):** Şarkıyı bulmak ve çalmak için arama metni ya da video bağlantısı. Kullanıcı kimliği, ad ve IP adresi aktarılmaz.
- **Spotify'a (yurt dışı):** Yalnız Spotify desteği açıksa, bağlantıdaki şarkı ya da liste kimliği. Kullanıcı kimliği aktarılmaz.
- **Gmail'e (Google, yurt dışı):** Bize e-posta yazarsan adın, adresin ve yazdıkların, e-posta hizmetimiz Gmail olduğu için.
- **Yetkili kamu kurumlarına:** Yalnız kanunun zorunlu kıldığı durumda.

Aramaya yazdığın metin YouTube'a olduğu gibi gider; kişisel bilgi yazma. Veriler başka kimseye verilmez ve satılmaz.

## 5. Toplama yöntemi
Botun kullandığı veriler, Micup'ın bot bağlantısı üzerinden tamamen otomatik yolla alınır: komut yazdığında, butona ya da menüye bastığında, botun bulunduğu sunucuda ses kanalı durumun değiştiğinde ve botun görebildiği bir kanalda mesaj yazıldığında, düzenlendiğinde ya da silindiğinde. Sunucu adı, bot sunucuya eklenince ya da çıkarılınca gelir. Başvuru bilgileri ise senin gönderdiğin e-postadan alınır.

## 6. Hakların (KVKK m. 11)
Veri sorumlusuna başvurarak:

- Kişisel verinin işlenip işlenmediğini öğrenebilir,
- İşlenmişse bilgi isteyebilir,
- İşlenme amacını ve amacına uygun kullanılıp kullanılmadığını öğrenebilir,
- Yurt içinde ya da yurt dışında kimlere aktarıldığını bilebilir,
- Eksik ya da yanlış işlenmişse düzeltilmesini isteyebilir,
- KVKK m. 7'deki şartlarla silinmesini ya da yok edilmesini isteyebilir,
- Düzeltme ve silmenin, verinin aktarıldığı kişilere bildirilmesini isteyebilir,
- Yalnız otomatik sistemlerle yapılan analiz sonucu aleyhine çıkan bir sonuca itiraz edebilir,
- Kanuna aykırı işleme yüzünden zarara uğrarsan zararının giderilmesini isteyebilirsin.

## 7. Başvuru
**Hemen görmek ve silmek için:** `/verilerim`. Komut yalnız kullandığın botun o sunucudaki verisini gösterir ve siler; birden fazla botumuz varsa her birinde ayrı kullan.  
**Diğer talepler için:** 1. bölümdeki adrese yaz. Verinin sana ait olduğunu anlayabilmemiz için Micup kullanıcı kimliğini ve talebini belirt. Başvurun bütün botlarımız için değerlendirilir; şifre ya da kimlik belgesi gönderme.

Başvurun en kısa sürede, en geç 30 gün içinde ücretsiz sonuçlandırılır. İşlem ayrıca bir maliyet gerektirirse Kurul'un tarifesindeki ücret istenebilir.

Başvurun reddedilirse, yanıtı yetersiz bulursan ya da süresinde yanıt alamazsan, yanıtı öğrendiğin tarihten itibaren 30 gün ve her durumda başvurudan itibaren 60 gün içinde Kişisel Verileri Koruma Kurulu'na şikâyet edebilirsin: [kvkk.gov.tr](https://www.kvkk.gov.tr)
