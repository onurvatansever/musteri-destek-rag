# Müşteri Destek / SSS RAG Asistanı

**Büyük Dil Modelleri · 2026-2027 Güz Dönem Projesi**  
Anadolu Üniversitesi · Bilişim Teknolojileri MYO — Büyük Veri Analistliği

Bu repo, kategori **3. Müşteri destek / SSS botu** kapsamında geliştirilen Türkçe RAG (Retrieval-Augmented Generation) asistanının belgelerini, notebook'unu, sunumunu ve proje takip dokümanlarını barındırır.

## Klasör Yapısı

```text
musteri-destek-rag/
├── PROJE_KURALLARI.md   # Tüm yönerge ve ders notu kuralları + ilerleme listesi
├── README.md            # Proje özeti
├── .gitignore           # Gizli anahtarlar, geçici dosyalar ve vektör DB hariç tutma
├── belgeler/            # Kamuya açık Türkçe PDF/TXT kaynak belgeler
└── sunum/               # Sunum dosyası (PDF, en az 5 slayt)
```

*(Geliştirilecek `.ipynb` notebook dosyası kök dizine eklenecektir.)*

## Kurallar ve Güvenlik Hatırlatması

- Tüm zorunlu koşullar ve adım adım kontrol listesi için [PROJE_KURALLARI.md](PROJE_KURALLARI.md) dosyasına bakın.
- API anahtarlarını **asla** koda, notebook'a veya bu repoya eklemeyin; yalnızca **Colab Secrets** kullanın.
- Teslim edilecek notebook kod hücrelerinde yorum satırı (`#`) bulunmamalıdır.
