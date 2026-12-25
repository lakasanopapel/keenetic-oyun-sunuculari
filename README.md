🇹🇷 Türkçe | 🌍 [English below](#english)

# Keenetic Oyun Sunucuları

Keenetic modemde çalışır. Warzone'un hangi ülkelerin sunucularına bağlanacağını sen seçersin. Ücretsizdir.

## [⬇️ Son sürümü indir](../../releases/latest)

Titan modelinde, PlayStation 5 ve Warzone ile denendi. Diğer modeller denenmedi. Keenetic'in resmi ürünü değildir, kurulum senin sorumluluğundadır.

## 1.1'de ne değişti?

- **Seçmediğin ülkeye bağlanma hatası düzeltildi.** Eski sürüm yalnız daha önce görülen sunucuları engelliyordu, yeni açılan bir sunucu geçebiliyordu. Artık seçilmeyen ülkelerin Vultr, Google ve Microsoft'taki bilinen adresleri baştan engellenir.
- Ülkesi sonradan anlaşılan sunucuya yeni başlamış bağlantı kesilir. Süren maç kesilmez.
- Oyunun giriş sunucusu artık maç sayılmaz.

1.0 kullanıyorsan yeni zip'i indir, `KUR.bat` → **1**. Ülke seçimlerin ve maç geçmişin silinmez.

## Ekran görüntüleri

**Ülkeler ve pingler:** İstediğin ülkeleri işaretlersin, yanında tahmini ping yazar.

![Oyun Sunucuları sayfası: ülkeler ve pingler](resim/ulkeler-ve-pingler.png)

**Maç geçmişi:** Hangi maçta hangi şehre bağlandığını gösterir.

![Ülkelere göre maçlar ve son maçlar](resim/mac-gecmisi.png)

**Masaüstü penceresi:** Modeme girmeden bakmak için küçük Windows penceresi.

![Masaüstü penceresi: ülkeler ve maçlar](resim/masaustu-penceresi.png)

## Kurulum

1. Modem paneline gir (`192.168.1.1`). Yönetim → Sistem Ayarları → Bileşen seçenekleri: **Open Package desteği** ile **Netfilter için çekirdek modülleri**ni işaretle, yüklemeyi onayla.
2. `192.168.1.1/a` sayfasını aç, modeline uyan komutu yapıştır, **İstek gönder**'e bas. Modelin listede yoksa tahmin etme.

   Titan KN-1812 / KN-1811, Ultra KN-1811, Hopper KN-3811, Hopper SE KN-3812:
   ```
   opkg disk storage:/ https://bin.entware.net/aarch64-k3.10/installer/aarch64-installer.tar.gz
   ```
   Ultra KN-1810, Hopper KN-3810:
   ```
   opkg disk storage:/ https://bin.entware.net/mipselsf-k3.4/installer/mipsel-installer.tar.gz
   ```
   5 dakika sonra aynı kutuya:
   ```
   system configuration save
   ```
3. Oyunu kapat, zip'i ayıkla, `KUR.bat` dosyasını aç, **1** yaz. Adresi boş bırak, şifreye `keenetic` yaz.
4. **Atlama:** `KUR.bat` dosyasını yeniden aç, **3** yaz ve kendi şifreni belirle. Hazır şifreyi herkes biliyor.
5. Modem sayfasını yenile: Oyun Sunucuları → Sunucu Filtresi. Cihazını ve ülkelerini seç, **Kaydet**'e bas, filtreyi aç.
6. Oyunu tamamen kapatıp yeniden aç. Ülke değiştirdiğinde de aynısını yap.

Kaldırmak için `KUR.bat` → **4**. Bütün adımlar zip'in içindeki `KURULUM.html` sayfasında da yazılı.

## Güvenlik

- Kodunu yapay zeka Claude yazdı ve güvenlik için inceledi. Bu, bağımsız bir uzman incelemesi değildir ve hiçbir program yüzde yüz güvenli değildir.
- İnternete kapı açmaz, sayfası yalnız ev ağında açılır.
- Sunucuların ülkesini bulmak için yalnız sunucu adresleri ip-api.com'a sorulur.
- Modeminde curl varsa Vultr'in herkese açık adres listesi günde bir kez geofeed.constant.com'dan indirilir.

## Takılırsan yardım ederim

Kurulumda sorun çıkarsa ücretsiz yardımcı olurum.

- WhatsApp kullanıcı adı: `lakasanopapel` (Yeni sohbet → aramaya adı tam olarak yaz)
- E-posta: lakasanopapel@gmail.com
- YouTube: [@LaKaSaNoPapeL](https://www.youtube.com/@LaKaSaNoPapeL)

---

# English

Choose which countries' Warzone servers your PlayStation 5 connects to. It runs on your Keenetic router and is free. The interface is in Turkish; button names are translated below.

![Game Servers page: allowed countries and estimated pings](resim/ulkeler-ve-pingler.png)

**[⬇️ Download the latest version](../../releases/latest)**

1. Open the router page (192.168.1.1): Management → System Settings → Component options. Enable "Open Package support" and "Kernel modules for Netfilter", then confirm the installation.
2. Open 192.168.1.1/a, paste the command for your model (listed above) and send it. After 5 minutes, send: system configuration save
3. Close the game, extract the zip, open KUR.bat and type 1. Leave the address empty; the password is keenetic.
4. Open KUR.bat again, type 3 and set your own password. Do not skip this: everyone knows the default one.
5. Refresh the router page: "Oyun Sunucuları" (Game Servers) → "Sunucu Filtresi" (Server Filter). Pick your console and countries, press "Kaydet" (Save) and turn the filter on.
6. Fully close and restart the game. Do the same whenever you change countries.

**New in 1.1:** Fixed connections to countries you did not select. Known Vultr, Google and Microsoft address ranges of unselected countries are now blocked from the start. To update from 1.0, download the new zip and run KUR.bat → 1; your settings are kept.

> **Warning:** Tested only on the Titan model with PS5 and Warzone. Other models are untested; if yours is not listed, do not guess the command. This is not an official Keenetic product; you install it at your own risk.

**Security:** The code was written and security-reviewed by the AI Claude. This is not an independent expert audit, and no program is 100% secure. It does not open any port to the internet. Only server addresses are sent to ip-api.com to find their country. If curl is installed on the router, Vultr's public address list is downloaded once a day from geofeed.constant.com.

**Need help?** I help for free. WhatsApp username: `lakasanopapel`, e-mail: lakasanopapel@gmail.com
