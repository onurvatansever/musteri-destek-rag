# Belge Kaynakları ve Toplama Süreci

Bu dosya, `belgeler/` klasöründe yer alan üç resmi Türkçe metin belgesinin nereden alındığını, nasıl toplandığını ve RAG için nasıl temizlendiğini özetler.

## Özet Tablo

| Dosya Adı | Ana Kaynak | Kapsam | Kelime | Tahmini Sayfa (~400 kelime/sayfa) |
| --- | --- | --- | ---: | ---: |
| `trendyol_uyelik_sozlesmesi.txt` | `https://www.trendyol.com/uyelik_sozlesmesi` | 9 madde | 3.968 | ~9,92 |
| `trendyol_yardim_sss.txt` | `https://www.trendyol.com/yardim` | 13 kategori, 122 SSS | 8.750 | ~21,88 |
| `trendyol_express_kargo_teslimat.txt` | `https://trendyolexpress.com` | 7 müşteri bölümü, 23 müşteri SSS | 3.492 | ~8,73 |
| **Toplam** | — | — | **16.210** | **~40,52** |

---

## Belge Bazlı Kaynaklar ve Kapsam

### 1. `trendyol_uyelik_sozlesmesi.txt`
- **Kaynak URL:** `https://www.trendyol.com/uyelik_sozlesmesi`
- **Toplama şekli:** Trendyol'un resmi sözleşme önizleme uç noktasından alınan metin.
- **Bölümler:**
  1. `1. TARAFLAR`
  2. `2. TANIMLAR`
  3. `3. TARAFLARIN HAK VE YÜKÜMLÜLÜKLERİ`
  4. `4. KİŞİSEL VERİLERİN KORUNMASI`
  5. `5. TİCARİ ELEKTRONİK İLETİLER`
  6. `6. FİKRİ MÜLKİYET HAKLARI`
  7. `7. SÖZLEŞME DEĞİŞİKLİKLERİ VE FERAGAT`
  8. `8. MÜCBİR SEBEPLER`
  9. `9. MUHTELİF HÜKÜMLER`

### 2. `trendyol_yardim_sss.txt`
- **Ana URL:** `https://www.trendyol.com/yardim`
- **Toplama şekli:** Yardım Merkezi sayfalarının içindeki yapılandırılmış JSON verisinden alınan soru-cevaplar.
- **Kategori sayfaları (13 kategori, 122 SSS):**
  - `https://www.trendyol.com/yardim/populer-sorular` (Popüler Sorular)
  - `https://www.trendyol.com/yardim/iade` (İade)
  - `https://www.trendyol.com/yardim/kargo-ve-teslimat` (Kargo ve Teslimat)
  - `https://www.trendyol.com/yardim/siparisler` (Siparişler)
  - `https://www.trendyol.com/yardim/trendyol-hakkinda` (trendyol.com Hakkında)
  - `https://www.trendyol.com/yardim/hesabim` (Hesabım)
  - `https://www.trendyol.com/yardim/urun-ve-alisveris` (Ürün & Alışveriş)
  - `https://www.trendyol.com/yardim/islem-rehberi` (İşlem Rehberi)
  - `https://www.trendyol.com/yardim/iletisim` (İletişim)
  - `https://www.trendyol.com/yardim/dolap-nedir-nasil-kullanilir` (Dolap nedir? Nasıl Kullanılır?)
  - `https://www.trendyol.com/yardim/kurumsal-fatura` (Kurumsal Fatura)
  - `https://www.trendyol.com/yardim/trendyol-sigorta` (Trendyol Sigorta)
  - `https://www.trendyol.com/yardim/urun-geri-cagirmalari-ve-urun-guvenligi-bildirimleri` (Ürün Geri Çağırmaları ve Ürün Güvenliği Bildirimleri)

### 3. `trendyol_express_kargo_teslimat.txt`
- **Ana URL:** `https://trendyolexpress.com`
- **Toplama şekli:** Trendyol Express'in kamuya açık resmi web sayfalarından alınan müşteri SSS ve politika metinleri.
- **Bölüm sayfaları (7 bölüm, 23 müşteri SSS):**
  - `https://trendyolexpress.com/sss` (Müşteri Sıkça Sorulanlar)
  - `https://trendyolexpress.com/tazmin-proseduru` (Tazmin Prosedürü)
  - `https://trendyolexpress.com/hizmet-sunumuna-iliskin-hukum-ve-kosullar` (Hizmet Sunumuna İlişkin Hüküm ve Koşullar)
  - `https://trendyolexpress.com/tasima-standartlari` (Taşıma Standartlarımız)
  - `https://trendyolexpress.com/gonderi-teslimat-taahhutlerimiz` (Gönderi Teslimat Taahhütlerimiz)
  - `https://trendyolexpress.com/kullanim-kosullari` (Kullanım Koşulları)
  - `https://trendyolexpress.com/musteri-hizmetleri-politikamiz` (Müşteri Hizmetleri Politikamız)

---

## Toplama ve Temizleme Yöntemi

1. **Birebir veri alımı:** Üç belge de kamuya açık resmi sayfalardaki yapılandırılmış içeriklerden (Üyelik Sözleşmesi için Trendyol sözleşme önizleme API yanıtı, Yardım Merkezi SSS için sayfa içi JSON verisi, Trendyol Express için resmi sayfa metinleri) birebir alınmıştır.
2. **Arayüz temizliği:** HTML etiketleri, site menüsü ve altbilgi (header/footer) gibi gereksiz arayüz metinleri ile boş kayıtlar ayıklanmıştır. Asıl metin içeriği değiştirilmemiş ve yapay zekâ ile metin üretilmemiştir.
3. **Standartlaştırma (RAG için):** Parçalama (chunking) aşamasında başlık ve soru-cevap bütünlüğünü korumak amacıyla tüm dosyalar UTF-8 kodlamalı düz `.txt` formatına getirilmiş; bölüm, kaynak ve soru-cevap sınırları `=== ... ===`, `Kaynak: ...` ve `SORU:` / `CEVAP:` işaretçileriyle düzenlenmiştir.

---

## Ödev Kuralı Doğrulaması

- **Belge sayısı:** En az 2 belge → **3 belge**
- **Tek belge boyutu:** Her biri en az 5 sayfa (~2.000 kelime) → en küçük belge **8,73 sayfa** (3.492 kelime)
- **Toplam boyut:** En az 20 sayfa (~8.000 kelime) → **~40,52 sayfa** (16.210 kelime)
- **Dil ve kaynak:** %100 Türkçe, kamuya açık gerçek kaynaklar
- **Kişisel veri:** Yok (yalnızca kurumsal sözleşme, SSS ve kargo politika metinleri)
