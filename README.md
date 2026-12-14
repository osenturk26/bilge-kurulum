# Bilge Kurulum Rehberi

Hangi modeli indireceğin ve nasıl çalıştıracağın. TÜBİTAK'ın kendi sayfasındaki
rakamlarla, üstüne o sayfanın söylemediği kısımla.

[@benoguzhansenturk](https://instagram.com/benoguzhansenturk) · Video 4'ün eki

---

## Önce tarih

**11 Aralık 2026, saat 12.00.** Modeller o an indirmeye açılıyor; şu anda hepsinin
yanında "Yakında" yazıyor. Hugging Face'teki `BILGEM-AI` hesabında bugün itibarıyla
**0 model** var, 6 veri kümesi var. Yani 11 Aralık'tan önce indirebileceğin bir ağırlık
dosyası yok — başka yerde "Bilge" diye bir şey görürsen o TÜBİTAK'ın yayını değil.

Girilecek bir sohbet sitesi de açılmıyor. TÜBİTAK bunu kendi sayfasında açıkça yazıyor:
uygulama değil, modelin kendisi yayımlanıyor.

---

## 1. Hangisini indireceksin

Beş model var. TÜBİTAK'ın kendi VRAM tablosu şöyle:

| Model | Minimum | Önerilen | Ne işe yarar |
|---|---|---|---|
| `Bilge-1B-base` | 4 GB | 8 GB | Sınıflandırma, özetleme, isim tanıma. Sohbet için ince ayar ister |
| `Bilge-9B-base` | 24 GB | 48 GB | Ailenin genel amaçlı temel modeli |
| `Bilge-gemma3-27B-it` | 80 GB | 96 GB+ | Talimat takip eden en büyük model |
| `Bilge-gemma3-27B-translate` | 80 GB | 96 GB+ | Çeviriye özel |
| `Bilge-embedding-1B` | 4 GB | 8 GB | Sohbet modeli değil — arama ve RAG için vektör üretir |

**Bu tablo seni yanıltabilir.** Rakamların hepsi **BF16** için, yani modelin tam
hassasiyetli hâli. İndireceğin dosya o olacak. Ama çalıştırmanın tek yolu o değil.

### Niceleme: aynı model, dörtte bir yer

Niceleme (quantization), modelin sayılarını daha az bit'le saklamak demek. Kalite bir
miktar düşer, bellek ihtiyacı sert düşer. Kabaca, sadece ağırlıklar için:

| | 1B | 9B | 27B |
|---|---|---|---|
| BF16 (resmî tablo) | ~2 GB | ~18 GB | ~54 GB |
| Q8 | ~1 GB | ~9 GB | ~27 GB |
| Q4_K_M | **~0,8 GB** | **~5,5 GB** | **~16 GB** |

Üstüne bağlam için biraz daha pay bırak (kısa sohbetlerde 1–2 GB, uzun bağlamda daha
fazla). Bu rakamlar parametre sayısından hesaplandı, TÜBİTAK'ın ölçümü değil — yaklaşık.

Sonuç şu: resmî tabloya göre 9B "24 GB ekran kartı" istiyor ve neredeyse kimsede yok.
Q4'e indirdiğinde **8 GB'lık sıradan bir oyuncu kartında** dönüyor. 27B ise "veri merkezi
kartı" sınıfından çıkıp **24 GB'lık bir 3090/4090'a** sığıyor.

### Kendi donanımına göre karar

**Ekran kartın yoksa, sadece işlemci.** 1B'yi niceleyip çalıştır. 9B de döner ama yavaş —
saniyede birkaç kelime. Sohbet için değil, denemek için.

**8–12 GB ekran kartı** (RTX 3060, 4060, 2080): 9B Q4. Ailenin asıl modeli bu ve
senin kartında dönüyor.

**16–24 GB** (4080, 3090, 4090): 9B'yi rahat bir nicelemeyle (Q8) ya da 27B'yi Q4 ile.

**48 GB ve üstü:** resmî tablodaki hâliyle, nicelemesiz.

**Apple Silicon Mac** (M1/M2/M3/M4): burada ayrı bir avantajın var. Birleşik bellek
sayesinde ekran kartı belleği ayrı bir havuz değil; 16 GB'lık bir Mac 9B Q4'ü,
32 GB'lık bir Mac 27B Q4'ü çalıştırır. Hız bir ekran kartı kadar olmaz ama çalışır.

**Hiçbirini bilmiyorsan:** `Bilge-1B-base` ile başla. Küçük, hızlı açılır, ve çalışıp
çalışmadığını beş dakikada görürsün. Beğenirsen yukarı çıkarsın.

> **"base" ne demek:** 1B ve 9B modellerin adında `base` geçiyor. Bunlar ham temel
> modeller — metni devam ettirirler, sana cevap vermek üzere ayarlanmamışlardır.
> "Merhaba nasılsın" yazınca sohbet beklersen hayal kırıklığı olur. Sohbet davranışı
> isteyen `-it` (instruction-tuned) ekine bakmalı; bu ailede o da 27B'de.

---

## 2. Nasıl kuracaksın

11 Aralık'ta `bilge.gov.tr` üzerinden inecek dosyalar büyük ihtimalle **safetensors**
formatında olacak (standart yayın biçimi bu). Üç yol var, kolaydan zora:

### Yol A — LM Studio (arayüz, terminal yok)

En az sürtünmeli yol. [lmstudio.ai](https://lmstudio.ai)'dan indir, kur, model dosyasını
içine ver, sohbet ekranından konuş. GGUF formatı ister; yol C'de onu anlatıyorum.

### Yol B — Ollama (terminal, tek satır)

```bash
brew install ollama    # macOS. Linux için: curl -fsSL https://ollama.com/install.sh | sh
```

Ollama kendi kütüphanesindeki modelleri tek komutla çeker. Bilge resmî olarak oraya
girerse komut `ollama run bilge` kadar basit olur. Girmezse elindeki GGUF dosyasını
bir `Modelfile` ile tanıtırsın:

```bash
printf 'FROM ./bilge-9b-q4_k_m.gguf\n' > Modelfile
ollama create bilge -f Modelfile
ollama run bilge
```

### Yol C — llama.cpp (dosyayı kendin dönüştürmen gerekirse)

11 Aralık'ta safetensors inip ortada GGUF yoksa, dönüştürmeyi kendin yaparsın:

```bash
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
pip install -r requirements.txt
python convert_hf_to_gguf.py /indirdigin/bilge-9b --outfile bilge-9b-f16.gguf
./build/bin/llama-quantize bilge-9b-f16.gguf bilge-9b-q4_k_m.gguf Q4_K_M
```

Son satır 18 GB'lık dosyayı ~5,5 GB'a indiren adım. Sonra LM Studio ya da Ollama'ya
verebilirsin.

### Yol D — Python (geliştirici isen)

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
mdl = "/indirdigin/bilge-9b"
tok = AutoTokenizer.from_pretrained(mdl)
model = AutoModelForCausalLM.from_pretrained(mdl, device_map="auto", dtype="auto")
```

`device_map="auto"` belleğe sığmayan kısmı işlemciye taşır; sığmıyorsa çökmek yerine
yavaşlar. `bitsandbytes` kurup `load_in_4bit=True` eklersen niceleme burada da olur.

---

## 3. Sık yapılan üç hata

**En büyüğünü indirmek.** "Türkiye'nin yapay zekâsı" diye 27B'ye gitmek, 80 GB VRAM'i
olmayan herkeste boşa giden bir akşam. Videodaki uyarı buydu.

**`base` modelden sohbet beklemek.** Yukarıdaki kutuyu oku.

**Atıfı atlamak.** Bilge Community License, Bilge ile geliştirdiğin şeylerde
**"Bilge ile geliştirilmiştir"** atıfını zorunlu kılıyor. Ücretsiz ve süresiz, ama
şartı bu. İki 27B modeli Google'ın Gemma 3'ünden türetildiği için ayrıca Gemma
şartlarına da tabi.

---

## 11 Aralık'ta burası güncellenecek

Modeller açıldığında dosya adları, tam indirme komutları ve varsa resmî GGUF
sürümleri bu sayfaya eklenecek. Link değişmiyor — kaydet, o gün geri gel.

---

## Doğrulama

Bu sayfadaki her resmî rakam **2026-12-08**'de kaynağından okundu:
`bilge.gov.tr` ana sayfası (11 Aralık 2026 12.00 tarihi, 1,4/3 token oranı),
`bilge.gov.tr/acik-modellerimiz/` (beş modelin adı ve BF16 VRAM tablosu, hepsi
"Yakında"), ve Hugging Face API'si (`BILGEM-AI`: 0 model, 6 veri kümesi).

Niceleme tablosundaki rakamlar parametre sayısından hesaplanmış **yaklaşık**
değerlerdir, TÜBİTAK ölçümü değildir. Kurulum yolları genel yerel model araçlarının
bilinen kullanımıdır; Bilge'ye özel komutlar 11 Aralık'ta teyit edilip eklenecek.
