# UAV GCS Calculator

Uçuş öncesi ASL (deniz seviyesinden yükseklik) verilerinden anlık olarak AGL (yer seviyesinden yükseklik) görev parametrelerini hesaplayan, **çevrimdışı (offline)** çalışabilen mobil ve masaüstü hesaplayıcı.

## Canlı Uygulama
👉 **[Uygulamayı Aç (PWA)](https://kdrbbcn.github.io/uav-gcs/)**

---

## Telefonlara Kurulum (İnternetsiz Kullanım)

### iPhone (iOS)
1. Yukarıdaki linki **Safari** ile açın.
2. Alt menüdeki **Paylaş** butonuna dokunun.
3. **Ana Ekrana Ekle** seçeneğine basın.

### Android
1. Linki **Chrome** ile açın.
2. Sağ üstteki **üç nokta (⋮)** menüsünden **Ana ekrana ekle / Uygulamayı yükle** seçeneğine dokunun.

> **Not:** Uygulama bir kez açıldıktan sonra uçak modunda ve internet olmayan sahalarda sorunsuz çalışır. Kaydedilen profiller cihaz hafızasında (`localStorage`) saklanır.

---

## Hesaplama Formülleri

| Parametre | Formül |
| :--- | :--- |
| **Göreve Başlama (AGL Ev)** | `Göreve Başlama ASL - Ev Konumu ASL` |
| **Görev İrtifası (AGL Ev)** | `Görev İrtifası ASL - Ev Konumu ASL` |
| **Hedef Bölge Yaklaşma (AGL Üs)** | `Hedef Bölge Yaklaşma ASL - Üs Bilgisi ASL` |
| **Bırakma İrtifası** | Sabit `30 m` |

*Negatif çıkan değerler kırmızı uyarı (`⚠ NEGATİF!`) ile gösterilir.*

---

## Profil Kullanımı
* **Kaydetme:** Üs, Göreve Başlama, Görev İrtifası ve Hedef Bölge Yaklaşma ASL değerlerini girin, yeni profil adı yazıp **KAYDET** butonuna basın.
* **Kullanma:** Sahada kayıtlı profili listeden seçin; sadece güncel **Ev Konumu ASL** değerini girmeniz yeterlidir.
