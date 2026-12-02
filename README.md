# Raspberry Pi Zero 2 W – Batocera Linux Emülasyon Konsolu

Bu proje, ARM tabanlı bir tek kart bilgisayar olan **Raspberry Pi Zero 2 W** üzerine gömülü bir Linux dağıtımı (**Batocera Linux**) kurularak harici monitör üzerinden çalışan kompakt bir emülasyon konsolu oluşturulmasını kapsar. Çalışmada önyükleme (*boot*), HDMI görüntü/ses çıkışı, kablosuz ağ dosya yönetimi, kontrolcü eşleme ve düşük RAM (512 MB) altında performans optimizasyonu adımları uygulanmıştır.

## Kullanılan Donanım
- **Raspberry Pi Zero 2 W** (Quad-core ARM Cortex-A53, 512 MB RAM)
- Yüksek hızlı microSD kart (işletim sistemi ve depolama)
- Mini HDMI – HDMI adaptör/kablo ve harici monitör
- 5V güç beslemesi (adaptör / USB powerbank)
- USB / Bluetooth oyun kumandası ve klavye

## Gerçekleştirilen Teknik İşlemler

**1. İşletim Sistemi Kurulumu ve Önyükleme (Boot)**
- Raspberry Pi Zero 2 W donanım mimarisine uygun Batocera Linux imajının microSD karta yazılması (*flashing*).
- İlk önyükleme sırasında dosya sistemi bölümlerinin (*partition*) otomatik genişletilmesinin ve kararlı açılışın doğrulanması.

**2. Görüntü, Ses ve Güç Doğrulaması**
- Mini HDMI çıkışı üzerinden harici monitöre görüntü aktarılması, çözünürlük/ölçekleme ve ses çıkışlarının yapılandırılması.
- 5V besleme altında sistem yükteyken düşük gerilim (*undervoltage*) ve ısınma kararlılığının gözlemlenmesi.

**3. Ağ ve Sistem Dosyalarına Erişim**
- Kablosuz ağ (Wi-Fi) bağlantısının yapılandırılması.
- Yerel ağ üzerinden sistem dizinlerine erişim sağlanarak gerekli yapılandırma ve dosya aktarımlarının yapılması.

**4. Kontrolcü ve Emülatör Optimizasyonu**
- Oyun kumandası ve klavye tuş eşlemelerinin (*input mapping*) yapılandırılması.
- Raspberry Pi Zero 2 W'nin 512 MB RAM ve işlemci sınırlarına uygun emülatör çekirdeklerinin (*core*) seçilerek FPS ve tepki süresi testlerinin yürütülmesi.

## Kazanımlar
- ARM tabanlı tek kart bilgisayarlarda gömülü Linux imaj kurulumu ve önyükleme yönetimi
- Yerel ağ üzerinden Linux sistem dizini erişimi ve yapılandırma
- Kısıtlı donanım kaynaklarında (512 MB RAM) performans ve güç kararlılığı analizi

## Görseller / Demo

https://github.com/user-attachments/assets/3bd7dbea-6a79-4520-ba28-096c212583da

https://github.com/user-attachments/assets/9c1cae8b-0afd-445d-8b92-37b7df95b557


