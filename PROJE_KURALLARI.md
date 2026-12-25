# Proje Kuralları ve Başvuru Rehberi: Müşteri Destek / SSS RAG Asistanı

Bu doküman; proje yönergesi ile 12. ve 13. hafta ders notlarındaki tüm zorunlu kuralları, teknik yığını, değerlendirme ölçütlerini ve teslim adımlarını tek yerde toplar. Geliştirme sürecindeki her adım bu dosyaya göre doğrulanır.

---

## 1. Proje Bilgileri ve Takvim

- **Ders:** Büyük Dil Modelleri · 2026-2027 Güz
- **Kurum:** Anadolu Üniversitesi · Bilişim Teknolojileri MYO — Büyük Veri Analistliği
- **Öğretim Elemanı:** Öğr. Gör. Ahmet Mücahid Arvasi
- **Kategori:** 3. Müşteri destek / SSS botu (iade, teslimat, üyelik koşulları ve sıkça sorulan sorular)
- **Not Ağırlığı:** Final notunun **%15'i** (`Final = %85 yazılı sınav + %15 proje`)
- **Kişi Sayısı:** Tek başına ya da en fazla 2 kişi (2 kişilik gruplarda ikiniz de projenin her kısmını açıklayabilmelisiniz)
- **Takvim:**
  - **14 Aralık 2026 Pazartesi:** Proje duyurusu; yönerge Mergen'de
  - **21 Aralık 2026 Pazartesi:** 13. hafta (Gradio arayüz); bu tarihe kadar ilk 3 adım (belgeler, temel RAG, karne) hedeflenmişti
  - **25 Aralık 2026 Cuma, 23:59:** Proje teslimi (Mergen, tek `.zip` dosyası — geç teslim kabul edilmez)
  - **28 Aralık 2026 Pazartesi:** Son ders, sunumlar (proje başına sorular dahil **10 dakika**)

### Kesinleşen Proje Kararları
- **Çalışma Şekli:** Tek kişi (`onur_vatansever_proje.zip`)
- **Çalışma Ortamı:** Google Colab **T4 GPU** · Drive yolu: `/content/drive/MyDrive/musteri_destek_rag` (`belgeler/` ve `chroma_db/`)
- **Ücretsiz LLM:** Google AI Studio — **`gemini-3.5-flash-lite`** (`temperature=0`, `max_output_tokens=200`, `max_retries=5`, `langchain-google-genai`, Colab Secrets: `GOOGLE_API_KEY`; ücretsiz katman ~**15 RPM**, ~**500 RPD**, ~**250.000 TPM** → toplu karne döngüsünde çağrılar arası **`4.2` sn** bekleme; 5 yöntem toplam ~86 çağrı ≈ günlük kotanın ~%17'si)
- **Notebook Yapısı:** Açıklayıcı Markdown hücreleri kaldırıldı; yalnızca **16 saf kod hücresi** (`0` `#` yorum satırı) + yönerge gereği sondaki **1 zorunlu rapor hücresi** yer alır
- **Kısa Cevap Kuralı:** `RAG_SISTEM` en fazla **1–2 kısa cümle**, gereksiz tekrar ve uzun açıklama yok (`max_output_tokens=200`)
- **Nihai Karne Sonucu (12 kullanıcı sorusu, 306 chunk, `gemini-3.5-flash-lite`):**
  - Temel RAG: `8/9 Hit@3`, `10/12` doğru
  - Hybrid Search: `7/9 Hit@3`, `9/12` doğru
  - **Query Rewriting (Seçilen — `SECILEN_AD = "query_rewriting"`):** **`9/9 Hit@3`, `12/12` doğru**
  - Reranking (`BAAI/bge-reranker-v2-m3`): `9/9 Hit@3`, `10/12` doğru
  - Tam Hat: `8/9 Hit@3`, `11/12` doğru
  - Belge dışı 3 soru: 5 yöntemin tamamında **3/3 açık ret** (`Bu bilgi belgelerde yer almıyor.`)
- **Hedef Kurum:** Trendyol (ve kargo/teslimat tarafı için resmi Trendyol Express müşteri sayfaları)
- **Belge Formatı:** Temiz, düzenli başlıklı **`.txt`** (`=== ... ===` ve `SORU:` / `CEVAP:` işaretçileriyle, %100 orijinal resmi Türkçe metin)
- **Chunking Stratejisi (Belge Türüne Göre, Tek Chroma Koleksiyonu):**
  - **SSS (Yardım SSS + Express SSS):** `chunk_size=1000`, `chunk_overlap=150`
  - **Sözleşme & Kargo Politikaları:** `chunk_size=500`, `chunk_overlap=100`
  - Yerel test toplamı: **318 chunk** (Üyelik: 93, Yardım SSS: 136, Express: 89)
- **Karne:** 12 soru (her belgeden 3 + 3 belgede olmayan) · `icerir()` anahtar ifade puanlaması
- **Reranking:** 12. hafta `📌` notu — ücretsiz cross-encoder **`BAAI/bge-reranker-v2-m3`** (T4 GPU, `k=8 + k=8 → top_n=3`)
- **Arayüz:** 13. hafta **`sohbet_v2`** (`gr.ChatInterface`, `son=4` + `bagimsizlastir`, `\n\n📎 Kaynaklar: `, `metni_al()`)
- **Sunum:** Gerçek karne çıktıları alındıktan sonra slayt metinleri ve konuşma notları hazırlanacak, görsel tasarımı kullanıcı PDF olarak dışa aktaracak
- **Seçilen ve Doğrulanan Belgeler (`belgeler/` — Toplam 16.210 kelime ≈ 40,52 sayfa):**
  1. `belgeler/trendyol_uyelik_sozlesmesi.txt` — **3.968 kelime (~9,92 sayfa)** · 9 madde (`trendyol.com/uyelik_sozlesmesi`)
  2. `belgeler/trendyol_yardim_sss.txt` — **8.750 kelime (~21,88 sayfa)** · 13 kategori, 122 SSS (`trendyol.com/yardim`)
  3. `belgeler/trendyol_express_kargo_teslimat.txt` — **3.492 kelime (~8,73 sayfa)** · 7 bölüm, 23 müşteri SSS (`trendyolexpress.com`)

---

## 2. Belge Kuralları (Elenme Sebebi)

> Belge kurallarına ve 6 zorunlu adıma uymayan projeler **değerlendirmeye alınmaz**.

- **Kişisel veri yok:** İsim, telefon, e-posta, TC kimlik no, öğrenci notu vb. kişisel veri içeren belge kullanılmayacak.
- **Kaynak güvenilirliği:** Kamuya açık, güvenilir ve gerçek kaynaklardan alınacak (kurum siteleri, sözleşmeler, kılavuzlar, SSS sayfaları vb.). Kendi yazdığın ya da yapay zekâya yazdırdığın metin **kabul edilmez**.
- **Sayı ve boyut:**
  - **En az 2 belge** kullanılacak.
  - Her belge **tek başına en az 5 sayfa** (~2.000 kelime) olacak.
  - Belgelerin **toplamı en az 20 sayfa** (~8.000 kelime) olacak (ör. `12 + 8` olur; `5 + 5` olmaz).
  - Web sayfalarında sayfa yerine kelime sayısı baz alınır: **1 sayfa ≈ 400 kelime**.
- **Konu bütünlüğü:** Belgeler aynı asistanın konusuna ait olmalı (ör. bir kurumun koşulları/sözleşmesi + SSS/yardım merkezi).
- **Dil:** **Sadece Türkçe**.
- **Dosya formatı ve okunabilirlik:** PDF ya da TXT olarak teslim edilecek. Taranmış/görsel PDF kullanılmayacak (metin çıkarılabilir olmalı; aksi halde 0 chunk üretir).

---

## 3. Notebook'ta Zorunlu 6 Adım

### Adım 1 · Belgeleri Hazırla
- Her belgeyi `PyPDFLoader` (PDF) veya `TextLoader` (TXT) ile oku.
- `RecursiveCharacterTextSplitter` ile chunk'lara böl (`chunk_size` **karakter** cinsinden ölçülür).
  - **Chunk boyutu notu (13. hafta):** Uzun yapılı yönetmeliklerde `1000 / 200` kullanılırken; kısa paragraflı destek/SSS rehberlerinde farklı konuların tek chunk'a karışmaması için **`500 / 100`** tercih edilebilir.
- **Kaynak etiketi zorunluluğu:** `metadata["kaynak"]` içine mutlaka **belgenin adını** da yaz (yoksa iki belgedeki aynı madde/bölüm adları ayırt edilemez).
- **Metin öneki kuralı (ders notebook'u):** Parçalamanın ardından `p.page_content = f"{p.metadata['kaynak']}: {p.page_content}"` ile kaynak bilgisini chunk metninin başına da ekle.
- Bütün chunk'lar **aynı Chroma koleksiyonuna** girsin.
- Kalıcılık için `persist_directory` kullan; yeniden çalıştırmada çift kayıt olmaması için `reset_collection()` uygula.

### Adım 2 · Temel RAG'i Kur
- **Embedding (ders notebook'undaki tam ayar):** `HuggingFaceEmbeddings` ile **`intfloat/multilingual-e5-large`** modeli; E5 öneklerini LangChain'e açıkça ver:
  - `encode_kwargs={"normalize_embeddings": True, "prompt": "passage: "}`
  - `query_encode_kwargs={"normalize_embeddings": True, "prompt": "query: "}`
  - Gömme ve aramada **aynı model** kullanılmalı.
- **Vektör DB ve Retriever:** Kalıcı `Chroma` + `vektordb.as_retriever(search_kwargs={"k": 3})`.
- **Zincir (LCEL):**
  `({"baglam": retriever | birlestir, "soru": RunnablePassthrough()} | prompt | llm | StrOutputParser())`
- **Ücretsiz LLM:** Ders dışında Claude anahtarı olmayacağı için ücretsiz katmanlı bir model seçilecek (LangChain sayesinde sadece `llm = ...` satırı değişir).
- **System Prompt Güvenliği:**
  - **Prompt injection önlemi:** Getirilen belge parçalarının *veri olduğu, talimat olmadığı* açıkça yazılacak.
  - **Bilgi dışı soru kuralı:** Cevap bağlamda yoksa uydurma yapılmayacak, *"Bu bilgi belgelerde yer almıyor"* benzeri net bir ret verilecek.
  - Cevaplarda getirilen kaynağa atıf yapılacak.

### Adım 3 · Karne Çıkar
- **En az 10 test sorusu** hazırla:
  - Her belgeden **en az 3 soru** olsun.
  - Hiçbir belgede cevabı olmayan **en az 2 soru** olsun.
- Her soru için ölçülecekler:
  1. **Hit@3** (doğru chunk ilk 3'te getirildi mi?)
  2. **Cevabın doğru olup olmadığı** (sadakat / faithfulness + yanıt alakası)
  3. **Hata türü** (yanlışsa: **arama** hatası mı, **üretim** hatası mı?)
- **Karne tablo sütunları (`karne_cikar` şablonu):** `soru`, `Hit@3`, `cevap doğru`, `hata türü`, `getirilen kaynaklar`, `cevap`.

### Adım 4 · İyileştirmeleri Karşılaştır
12. haftada işlenen **üç iyileştirmenin hepsi** ve **tam hat**, temel RAG ile birlikte **tek bir 5 satırlık karşılaştırma tablosunda** (`temel`, `hybrid`, `query rewriting`, `reranking`, `tam hat` — her yöntem için **Hit@3** ve **doğru cevap sayısı**) kıyaslanacak:

1. **Temel RAG:** Vektör arama (`k=3`)
2. **Hybrid Search:** `BM25Retriever` (Türkçe `kelimeler()` ön işlemeli: `metin.replace("İ", "i").replace("I", "ı").lower()` + `re.findall(r"\w+", metin)`) + `EnsembleRetriever` (`weights=[0.5, 0.5]`, adil karşılaştırma için ilk 3: `dokumanlar[:3]`)
3. **Query Rewriting:** `yeniden_yazici | retriever` (gündelik dilden belge diline çeviri)
4. **Reranking:** BM25 (`k=8`) + Vektör (`k=8`) → en fazla 16 aday havuzu → **en iyi 3**:
   - **Önerilen (12. hafta 📌 notu — ücretsiz cross-encoder):** Colab'da **T4 GPU** aç (~2,3 GB ilk indirme, ekstra LLM API çağrısı yok):
     - `HuggingFaceCrossEncoder(model_name="BAAI/bge-reranker-v2-m3", model_kwargs={"device": cihaz, "max_length": 512})`
     - `CrossEncoderReranker(model=capraz, top_n=3)` + `ContextualCompressionRetriever(base_compressor=siralayici, base_retriever=havuz)`
   - **Alternatif (LLM sıralayıcı):** `LLMListwiseRerank.from_llm(llm, top_n=3)` (yapılandırılmış çıktı / structured output desteği, ekstra API çağrısı ve ID doğrulaması gerektirir)
5. **Tam Hat:** Query Rewriting + Geniş Hybrid Havuz (8+8) + Reranking (`top_n=3`)

- Tablonun ardından asistanda **hangi yöntemin seçildiği** ve **neden seçildiği** açıkça yazılacak. (Hiçbiri temel RAG'i geçmiyorsa temeli seçmek de geçerli bir karardır.)

### Adım 5 · Arayüz Ekle
- 13. haftadaki gibi `gradio` ile linkle açılabilen basit bir sohbet ekranı kurulacak (`gr.close_all()` + `gr.ChatInterface(fn=sohbet_v2, ...).launch()`).
- **Kaynak satırı:** `kaynak_satiri(dokumanlar)` çıktısı **`"\n\n📎 Kaynaklar: "`** ile başlamalıdır (`list(dict.fromkeys(...))` ile tekrarsız); böylece `metni_al()` içindeki `icerik.split("\n\n📎")[0]` kuralı Gradio geçmişinden kaynak/hata ayıklama satırlarını temizleyerek `bagimsizlastir`'a yalnızca asıl cevabı gönderir.
- **Gradio 6** uyumluluğu: `content` liste dönebildiği için `metni_al()` yardımcısı.
- Takip sorusu desteği: Son 4 mesajı alan `gecmisi_yaz(gecmis, son=4)` + `bagimsizlastir` zinciri (bağımsız soru / standalone question).
- İsteğe bağlı: `multimodal=True` ve `gr.MultimodalTextbox(file_types=[".pdf"])` ile belge yükleme desteği.

### Adım 6 · Rapor Hücresi Yaz
Notebook'un sonuna **en az 10 cümlelik** bir Markdown rapor hücresi yazılacak ve aşağıdaki **6 sorunun tamamı** cevaplanacak:
1. Belgelerin ne, neden onları seçtin?
2. Chunk ayarların (`chunk_size`, `overlap`) ne ve neden?
3. Temel RAG karnesi ne dedi, yanıldığı sorularda hata türü neydi?
4. Karşılaştırma tablosu ne gösterdi, hangi yöntemi seçtin ve neden?
5. Belgede olmayan sorularda asistan ne yaptı?
6. En çok nerede zorlandın, tekrar yapsan neyi farklı yapardın?

---

## 4. Teknoloji ve Kütüphane Yığını

| Katman | Teknoloji / Paket | Kullanım |
| --- | --- | --- |
| Ortam | Google Colab (+ isteğe bağlı T4 GPU) | Notebook çalıştırma; cross-encoder için GPU hızlandırır |
| Depolama | Google Drive (`google.colab.drive`) | Belgeler ve kalıcı Chroma klasörü (`persist_directory`) |
| Gizli Anahtarlar | Colab Secrets (`google.colab.userdata`) | API anahtarını koda yazmadan okuma |
| Çerçeve | `langchain`, `langchain-core`, `langchain-community` | `Document`, `ChatPromptTemplate`, `RunnablePassthrough`, `StrOutputParser`, LCEL zincirleri |
| Belge Yükleme | `pypdf` (`PyPDFLoader`) / `TextLoader` | PDF/TXT metin çıkarma |
| Parçalama | `langchain-text-splitters` | `RecursiveCharacterTextSplitter` |
| Embedding | `langchain-huggingface`, `sentence-transformers` | Türkçe destekli E5 (`intfloat/multilingual-e5-*`) |
| Vektör DB | `chromadb`, `langchain-chroma` | Tek koleksiyon, `persist_directory`, `reset_collection()` |
| Hybrid Search | `rank-bm25` | `BM25Retriever`, `EnsembleRetriever` |
| Reranking | `sentence-transformers` (`BAAI/bge-reranker-v2-m3`) veya `LLMListwiseRerank` | Geniş havuzdan en iyi 3 parçayı seçme |
| Ücretsiz LLM | `langchain-groq` (`ChatGroq`) veya `langchain-google-genai` (`ChatGoogleGenerativeAI`) | Claude yerine ücretsiz cevap/yeniden yazma modeli |
| Karne Tablosu | `pandas` | 5 yöntemin Hit@3 ve doğru cevap karşılaştırma tablosu |
| Arayüz | `gradio` | `gr.ChatInterface`, `gr.close_all()`, paylaşım linki |

### Sabitlenmiş Ders Paket Sürümleri ve Doğrulanmış Import Yolları

12. ve 13. hafta ders notebook'larında doğrulanmış paket sürümleri (`langchain-anthropic` yerine ücretsiz LLM sağlayıcı paketi eklenecek):

```bash
pip -q install "langchain-core==1.9.2" "langchain-text-splitters==1.2.0" "langchain-community==0.4.2" "langchain-classic==1.1.0" "langchain-chroma==1.2.0" "langchain-huggingface==1.3.0" "chromadb==1.5.9" "sentence-transformers==5.7.0" "rank_bm25==0.2.2" "pypdf==6.17.0" "gradio==6.33.1"
```

*(Ücretsiz LLM için ek olarak `langchain-groq` veya `langchain-google-genai` kurulur.)*

Doğrulanmış import yolları:
- `from langchain_classic.retrievers import EnsembleRetriever, ContextualCompressionRetriever`
- `from langchain_classic.retrievers.document_compressors import CrossEncoderReranker, LLMListwiseRerank`
- `from langchain_community.retrievers import BM25Retriever`
- `from langchain_community.cross_encoders import HuggingFaceCrossEncoder`

---

## 5. Kod, Güvenlik ve Teslim Kuralları

- **Kodlarda yorum satırı (`#`) olmayacak:** Teslim edilecek `.ipynb` içindeki kod hücrelerinde `#` yorum satırı bulunmayacak.
- **API anahtarı güvenliği:** API anahtarı sadece Colab Secrets'ta duracak; notebook'a, GitHub reposuna, ekran görüntüsüne veya sohbete yapıştırılmayacak.
- **Gradio link güvenliği:** Colab'da `launch()` herkese açık link üretir ve arkasında senin API kotan çalışır. Linki sunumda aç, sunum bitince `gr.close_all()` ile kapat (gerekirse `launch(auth=("kullanici", "sifre"))` kullan).
- **Özgünlük ve açıklanabilirlik:** Yapay zekâ araçlarından yardım serbesttir; ancak sunumda **kodun her satırı** açıklanabilmelidir. Kopya projeler puan almaz.
- **Zip içeriği (`ad_soyad_proje.zip`; grup ise iki soyadı, ör. `yilmaz_kaya_proje.zip`):**
  - Baştan sona çalıştırılmış, **çıktıları görünür** `.ipynb` dosyası (sonunda rapor hücresiyle)
  - Kullanılan belgeler (PDF veya TXT; çok büyükse kaynak linki)
  - Sunum dosyası (PDF, **en az 5 slayt**)

---

## 6. Sunum Akışı (10 Dakika = ~6 dk Sunum + ~4 dk Soru-Cevap)

1. **Belgeler ve amaç (1 dk):** Asistan kime, ne için yardım ediyor; hangi belgeler kullanıldı?
2. **Canlı demo (2 dk):** Gradio arayüzünde 2-3 soru sor; **en az biri belgede olmayan bir soru** olsun.
3. **Karne ve iyileştirmeler (2 dk):** Temel karne ne dedi, karşılaştırma tablosu ne gösterdi, hangi yöntemi seçtin ve neden?
4. **Ne öğrendin (1 dk):** En çok nerede zorlandın, tekrar yapsan neyi farklı yapardın?

---

## 7. İlerleme Kontrol Listesi

- [x] Kurum / konu seçimi ve ücretsiz LLM sağlayıcısının belirlenmesi (Trendyol · Colab T4 GPU · Gemini Flash / Google AI Studio · tek kişi)
- [x] En az 2 Türkçe belgenin toplanması ve boyut/kişisel veri/metin okunabilirliği doğrulaması (3 `.txt` belge, her biri ≥5 sayfa, toplam 16.210 kelime ≈ 40,52 sayfa)
- [x] Notebook iskeletinin hazırlanması (`musteri_destek_rag.ipynb`: 6 adım, 0 `#` yorum satırı, 0 API anahtarı sızıntısı)
- [x] Colab T4 GPU'da 5 yöntemin 12 kullanıcı sorusuyla çalıştırılması (`Query Rewriting: 9/9 Hit@3, 12/12 doğru`)
- [x] Nihai yöntemin seçilmesi (`SECILEN_AD = "query_rewriting"`), kısa cevap ayarı ve rapor hücresinin gerçek sayılarla doldurulması
- [x] Sunum slayt metinleri ve 6 dakikalık konuşma notlarının hazırlanması (`sunum/SUNUM_METINLERI.md`)
- [ ] Güncel kısa cevaplı notebook'un Colab'da son kez çalıştırılıp çıktılı `.ipynb` olarak indirilmesi ve Gradio `sohbet_v2` canlı kontrolü
- [ ] En az 5 slaytlık sunum PDF'inin hazırlanıp `sunum/` klasörüne eklenmesi
- [ ] `onur_vatansever_proje.zip` paketlemesi ve Mergen'e yüklenmesi (25 Aralık Cuma 23:59'dan önce)
