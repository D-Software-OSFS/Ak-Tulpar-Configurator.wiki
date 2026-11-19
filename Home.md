# 🦅 AK-TULPAR Configurator Wiki'ye Hoş Geldiniz!

**AK-TULPAR Configurator**, açık kaynaklı **INAV Configurator** altyapısı üzerine inşa edilen, yerli İHA ve RC havacılık topluluğu için özelleştirilmiş, **Türkçe dil destekli** ve modern arayüzlü bir yer kontrol istasyonu (GCS) ve konfigürasyon yazılımıdır.

---

## 🎯 Projenin Amacı

Türkiye'deki hobi havacıları, üniversite İHA takımları ve **Teknofest** yarışmacıları için karmaşık uçuş kontrolcüsü ayarlarını daha anlaşılır, erişilebilir ve görsel açıdan modern bir platformda sunmaktır. 

---

## 🚀 Mevcut Özellikler (v10.0.0 Faz 1 - Temel Sürüm)

* **🇹🇷 Tam Türkçe Dil Desteği:** INAV menüleri, sensör kalibrasyon adımları, uçuş modları ve hata mesajlarının Türkçe arayüz uyarlaması.
* **🎨 Özel AK-TULPAR Teması:** Uzun süreli saha ve masaüstü çalışmalarında göz yormayan, modern ve kontrastlı yeni arayüz tasarımı.
* **⚙️ Tam INAV Uyumluluğu:** MSP (MultiWii Serial Protocol) üzerinden tüm INAV destekli uçuş kontrolcüleri ile sorunsuz haberleşme, PID ayarı, GPS ve Görev Planlayıcı (Mission Planner) desteği.

---

## 🗺️ Geliştirme Yol Haritası (Yakında Eklenecekler)

AK-TULPAR Configurator'ı standart bir konfigüratörden öteye taşıyacak olan yeni modüllerimiz aktif olarak geliştirilmektedir:

1. **📐 Parametrik Uçak Tasarım Sihirbazı (Aircraft Design Studio):**
   * Uçuş amacına göre (Normal Uçuş, Akrobasi, FPV/Gözlem, Yük Taşıma) akıllı model filtreleme.
   * Kullanıcının girdiği temel ölçülere göre (Kanat açıklığı, gövde boyu/kalınlığı) kanat kirişi, kuyruk alanları ve tahmini kalkış ağırlığının otomatik hesaplanması.
   * **Three.js** tabanlı canlı 3D önizleme ve tek tıkla **PDF Teknik Ölçü Raporu** çıktısı.
2. **🛩️ Entegre 3D Uçuş Simülasyonu (HITL / SITL):**
   * Harici bir simülatöre ihtiyaç duymadan tarayıcı/uygulama içi 3D uçuş testi.
   * USB üzerinden gerçek kumanda veya uçuş kontrolcüsü ile kontrol imkanı.
   * Haritada çizilen *Waypoint* görevlerinin 3D sahnede otonom önizlemesi.

---

## 📚 Rehberler ve Kaynaklar

Temel INAV kurulumu, kart bağlantıları ve CLI komutları hakkında detaylı bilgi almak için ana proje dökümantasyonundan yararlanabilirsiniz:

* 🔗 **[INAV Resmi Wiki Sayfası](https://github.com/iNavFlight/inav/wiki)** - Uçuş kontrolcüsü kurulumu ve teknik detaylar.
* 🔗 **[Hata Bildirimi (Issues)](https://github.com/D-Software-OSFS/Ak-Tulpar-Configurator/issues)** - Karşılaştığınız hataları veya geliştirme önerilerinizi buradan paylaşabilirsiniz.

---

> *Açık kaynak topluluklarının gücüyle, yerli havacılık geliştiricileri için tasarlandı.*
