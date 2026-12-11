# BSAT Kulüp Sunucusu

- **Ad:** Albina Nehir Tunca
- **Port:** 8018

## Adımlarda Yapılanlar

- **Adım 1 — Makineyi Tanıma:** Sanal makinenin bellek, disk, işlemci çekirdeği ve ağ arayüzü/IP bilgilerini kontrol edip komut çıktılarını `kanitlar/1-makine.txt` dosyasına kaydettim[span_2](start_span)[span_2](end_span).
- **Adım 2 — Kulüp Klasörü:** `kulup` grubunu oluşturdum, kullanıcımı gruba ekledim ve `/srv/kulup` dizinini sahiplik ve izin ayarlarıyla hazırlayarak `kanitlar/2-klasor.txt` kanıtını oluşturdum[span_3](start_span)[span_3](end_span).
- **Adım 3 — Web Sunucusu:** Nginx'i kurdum, `8018` portu ve `/srv/kulup` kök dizini için ayarları güncelledim, servisi başlatıp açılışa etkinleştirdim ve `kanitlar/3-nginx.txt` ile `kanitlar/3-nginx-ayar.txt` dosyalarını aldım[span_4](start_span)[span_4](end_span).
- **Adım 4 — Duyuru Betiği ve Cron:** `duyurular.txt` dosyasına duyuruları ekledim, satır sayısı ve tarih/saat bilgisiyle `/srv/kulup/index.html` üreten `duyuru.sh` betiğini yazıp 5 dakikada bir çalışacak şekilde `cron`'a tanımladım ve `kanitlar/4-cron.txt` kanıtını kaydettim[span_5](start_span)[span_5](end_span).
- **Adım 5 — Ağdan Kontrol:** `8018` portunun dinlendiğini ve `HTTP/1.1 200 OK` yanıtı döndüğünü kontrol edip çıktıları `kanitlar/5-ag.txt` dosyasına yazdırdım[span_6](start_span)[span_6](end_span).
- **Adım 6 — Günlükler:** Nginx systemd günlüğünün ve erişim günlüğünün (`access.log`) son satırlarını inceleyip `kanitlar/6-gunluk.txt` dosyasına kaydettim[span_7](start_span)[span_7](end_span).
- **Adım 7 — Yedek Alma:** `/srv/kulup` klasörünün tarihli `.tar.gz` yedeğini `~/yedek` dizinine aldım, arşiv içeriğini listeledim ve `kanitlar/7-yedek.txt` dosyasını oluşturdum[span_8](start_span)[span_8](end_span).

## Yapay Zekâ Kullanımı

Adımlardaki komutların işleyişini anlamak, aldığım terminal ve GitHub çıktılarını yönergeye göre doğrulamak ve takıldığım noktalarda adım adım ilerlemek için yapay zekâdan destek aldım[span_9](start_span)[span_9](end_span).
