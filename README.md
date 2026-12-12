# ONVO TV (OV50500) Root Rehberi

LG **ONVO OV50500** / **webOS 7.5.9** / firmware **04.56.90** / sdk **7.5.9** için root işlemi ve Homebrew Channel kurulumunda kullanılan dosyalar ve adım adım rehber.

Bu rehber bu TV/firmware üzerinde denendi ve root + Homebrew Channel kurulumu başarıyla tamamlandı. Farklı model veya firmware'de çalışmayabilir, farklı adımlar gerektirebilir.

> **Uyarı:** Root işlemi risklidir. TV bozulabilir, garanti kaybolur, OTA güncellemeleri root'u kaldırabilir. Tüm işlemi kendi sorumluluğunda yap.

## İçerik

| Dosya / klasör | Açıklama |
|---|---|
| `manifestbro.py` | Root exploit programı. Bu TV'de çalışan `dangbei-overlay` denemesi eklenmiş düzeltilmiş sürüm. |
| `hbc.ipk` | Kurulan Homebrew Channel paketi (v0.8.0). Aynısının kopyası `webroot/assets/hbc.ipk` içinde de var. |
| `manifestbro-windows.bat` | Windows için başlatıcı. Python yoksa portable Python indirir, 50000/TCP için geçici firewall kuralı açar, iş bitince kaldırır. |
| `webroot/` | Programın TV'ye gönderip çalıştırdığı payload ve yardımcı dosyalar. |

## Ön koşullar

- TV ve PC **aynı yerel ağda** olmalı (aynı Wi-Fi/router). VPN veya uzaktan erişim ağı kullanma.
- TV açık ve kendi ağına bağlı olmalı.
- PC'de **Python 3.8+** olmalı. Yoksa `manifestbro-windows.bat` portable Python indirir (internet bağlantısı gerekir).
- PC'nin ve TV'nin yerel IP adreslerini bil (PC için `ipconfig`, TV için TV ayarları).
- TV zaten root edilmiş veya Homebrew Channel kuruluysa, "sıfırdan" adımlara geçmeden önce mevcut durumu kontrol et.
- İşlem sırasında TV'nin gücü kesilmemeli, PC bağlantısı açık kalmalı.

## Kurulum adımları

1. `manifestbro-windows.bat` dosyasına çift tıkla. Windows yönetici yetkisi isteyebilir (firewall kuralı için). SmartScreen uyarısı çıkarsa **More info → Run anyway** de.

2. Bat dosyası `manifestbro.py`'yi başlatır. TV listede görünürse seç. Görünmezse elle çalıştır:
   ```
   python manifestbro.py --local-ip <PC_IP> --tv-ip <TV_IP>
   ```
   Varsayılan port `50000`'dir. Doğrudan `python` ile çalıştırırsan 50000/TCP için Windows firewall iznini kendin açman gerekir (bat dosyası bunu otomatik yapar).

3. TV'de eşleştirme (pairing) ekranı çıkarsa kabul et. Script bağlı kalır ve anahtarı klasörde `<TV_IP>_ssap.key` olarak kaydedebilir. **Bu anahtarı paylaşma.**

4. Script sırayla birkaç uygulama dener (`dangbei-overlay`, `adoverlayex`, `acroverlay`, `adoverlay`, `tinybrowser`). Bu TV'de çalışan `dangbei-overlay`'dir; "trying ..." satırları normaldir.

5. Sayfa açılınca TV ekranında ilerleme görünür (dosya indirme, installer kaydı, root bekleme). **Bu aşamada pencereyi, TV'yi veya PC'yi kapatma.**

6. Başarılı olursa ekranda/log'da şu satırlar görünür:
   ```
   ROOTED: the installer is running as root
   rooting complete - reboot the TV now to finish rooting
   autoroot rc=0
   manifestbro-root finished successfully
   ```

7. Script bitince **TV'yi yeniden başlat**. Bu adım atlanmamalı; root ve Homebrew Channel kalıcılığı için gerekli.

8. Reboot sonrası Homebrew Channel uygulamasına gir, Root status'un **ok/Elevated** olduğunu kontrol et. SSH için:
   - Homebrew Channel → Settings → SSH Server'ı aç, TV'yi yeniden başlat.
   - PC'den: `ssh root@<TV_IP>` (varsayılan şifre: `alpine`).
   - Bu, eski Dev Mode'un 9922 portundaki SSH'si **değildir**; Dev Mode uygulamaları bu TV'de kaldırıldığı için 9922 kullanılmaz.
   - Sadece LAN içinde kullan, internete açma. Varsayılan şifreyi değiştir veya SSH anahtarı ekle. Telnet'i açma.

## Loglar

```
logs\<zaman>_50000\launcher.log
logs\<zaman>_50000\manifestbro-root.log
logs\<zaman>_50000\manifestbro-install.log
```

Sorun bildirirken bu logları ve ekrandaki hatayı paylaş. Loglarda IP/SSID gibi bilgiler olabilir; herkese açık paylaşmadan temizle.

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| "Denied method call download" | Web uygulamasının download manager izni reddedilmiş. Eski `tinybrowser`/`adoverlayex` bu TV'de izin taşımıyor; bu klasördeki `manifestbro.py` `dangbei-overlay`'ı deniyor. Logda "trying dangbei-overlay" sonrasına bak. Kodu elle değiştirme, bu klasördeki sürümü kullan. |
| TV bulunamıyor | Aynı ağda mısın, VPN/uzantı noktası kapalı mı, Windows firewall engelliyor mu kontrol et. `--local-ip` ve `--tv-ip` ile zorla belirt. |
| Port 50000 kullanımda | Başka programı kapat veya `--local-port 50001` kullan; TV'nin o porta erişebildiğini ve firewall'un açık olduğunu doğrula. |
| Reboot sonrası 9922 kapalı | Normal; Dev Mode SSH'si kapanır. Homebrew SSH (port 22, `root`) kullan. |
| Root status "ok" değil | Root kalıcılığı tamamlanmamış olabilir. Körü körüne tekrar çalıştırma; önce ekranı ve logları kontrol et. |

## Paylaşırken dikkat

Depoyu paylaşmadan/yüklemeden önce şunların **içeride olmadığından** emin ol:
- `<TV_IP>_ssap.key` (SSAP eşleştirme anahtarı)
- Dev Mode anahtarları
- Loglardaki kişisel IP/SSID bilgileri

Sadece program, `.ipk` dosyası, `webroot/` içeriği ve bu rehber paylaşılması yeterlidir.

## Lisans / Sorumluluk reddi

Bu depo bilgi amaçlıdır. Root işlemi cihazı geri dönüşü zor şekilde etkileyebilir; kullanım tamamen kullanıcının kendi sorumluluğundadır.
