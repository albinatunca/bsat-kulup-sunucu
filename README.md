# BSAT Kulüp Sunucusu

- **Ad:** Albina Nehir Tunca
- **Port:** 8018

## Adımlarda Yapılanlar

- **Adım 1 — Makineyi Tanıma:** Sanal makinenin bellek, disk, işlemci çekirdeği ve ağ arayüzü/IP bilgileri kontrol edildi; komut çıktıları `kanitlar/1-makine.txt` dosyasına kaydedildi.
- **Adım 2 — Kulüp Klasörü:** `kulup` grubu oluşturuldu, kullanıcı gruba eklendi ve `/srv/kulup` dizini sahiplik ve izin ayarlarıyla hazırlanıp `kanitlar/2-klasor.txt` kanıtı alındı.
- **Adım 3 — Web Sunucusu:** Nginx kuruldu, `8018` portu ve `/srv/kulup` kök dizini için ayarlar güncellendi, servis başlatılıp açılışa etkinleştirildi ve `kanitlar/3-nginx.txt` ile `kanitlar/3-nginx-ayar.txt` dosyaları oluşturuldu.
- **Adım 4 — Duyuru Betiği ve Cron:** `duyurular.txt` dosyasına duyurular yazıldı, satır sayısı ve tarih/saat bilgisiyle `/srv/kulup/index.html` üreten `duyuru.sh` betiği hazırlandı, 5 dakikada bir çalışacak şekilde `cron`'a eklendi ve `kanitlar/4-cron.txt` kanıtı alındı.
- **Adım 5 — Ağdan Kontrol:** `8018` portunun dinlendiği ve `HTTP/1.1 200 OK` yanıtı döndüğü doğrulandı; çıktılar `kanitlar/5-ag.txt` dosyasına kaydedildi.
- **Adım 6 — Günlükler:** Nginx systemd günlüğünün ve erişim günlüğünün (`access.log`) son satırları incelenip `kanitlar/6-gunluk.txt` dosyasına yazdırıldı.
- **Adım 7 — Yedek Alma:** `/srv/kulup` klasörünün tarihli `.tar.gz` yedeği `~/yedek` dizinine alındı, arşiv içeriği listelendi ve `kanitlar/7-yedek.txt` dosyası oluşturuldu.

## Yapay Zekâ Kullanımı

Adımlardaki komutların mantığını kavramak, alınan terminal ve GitHub çıktılarını yönergeye göre kontrol etmek ve takıldığım noktalarda doğrulama yapmak için yapay zekâ kullanıldı.
