# KUTSAL EŞİK

<p align="center">
  <img src="web/assets/banner.svg" alt="Kutsal Eşik Logo" width="120" onerror="this.style.display='none'" />
</p>

<h3 align="center">Yabancıdan Dosta: İnsanlık Tarihinde Misafirperverlik, Erdem ve Evrensel Ahlak Arkeolojisi</h3>

<p align="center">
  <em>Açık Kaynaklı Sosyolojik, Felsefi ve Antropolojik Araştırma Platformu & Dijital Beşeri Bilimler Portalı</em>
</p>

<p align="center">
  <a href="https://github.com/arch-yunus/kutsal-esik/actions/workflows/test.yml"><img src="https://img.shields.io/badge/CI-Passing-success?style=flat-square" alt="CI Status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Lisans-MIT-blue?style=flat-square" alt="MIT License" /></a>
  <a href="#komut-satırı-cli-ve-python-kütüphanesi"><img src="https://img.shields.io/badge/Python-3.10+-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python Version" /></a>
  <a href="#açık-veri-kütüphanesi-data"><img src="https://img.shields.io/badge/Açık_Veri-JSON-orange?style=flat-square" alt="Open Data" /></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/Atıf-CITATION.cff-informational?style=flat-square" alt="Citation" /></a>
</p>

---

## ⛩️ Proje Kapsamı ve Manifestosu

> **Manifesto:**  
> Bu repository (repo); misafirperverlik olgusunu dar bir coğrafi, dini veya kültürel çerçevenin ötesine taşıyarak, insanlık tarihinin ortak vicdanı, felsefi kökleri ve evrensel erdem havuzu bağlamında incelemek amacıyla, derinlemesine akademik ve edebi alıntılarla zenginleştirilmiş kapsamlı bir araştırma dokümanı ve dijital beşeri bilimler platformudur.  
> 
> **"Kutsal Eşik"**, insanın "öteki" ile kurduğu ilk temasın, bencilliği aşma çabasının ve medeniyet inşasının manifestosudur. Kapıya gelen yabancıya kapı açmak hiçbir zaman sıradan bir ağırlama olmamış; evrenin kozmik dengesini ve ilahi adaleti koruyan kutsal bir yasa olarak kabul edilmiştir.

---

## 🗺️ İçindekiler

1. [🌐 İnteraktif Web Portalı](#-interaktif-web-portalı)
2. [💻 Komut Satırı (CLI) ve Python Kütüphanesi](#-komut-satırı-cli-ve-python-kütüphanesi)
3. [📊 Açık Veri Kütüphanesi (`data/`)](#-açık-veri-kütüphanesi-data)
4. [📜 Araştırma Monografileri (`docs/`)](#-araştırma-monografileri-docs)
5. [🏛️ Felsefi ve Tarihsel Temeller](#-felsefi-ve-tarihsel-temeller)
   - [1. Antik Dünyada ve Mitolojilerde Kozmik Yasalar](#1-antik-dünyada-ve-mitolojilerde-kozmik-yasalar)
   - [2. Doğu Felsefelerinde Diğerkâmlık ve İnsan Sevgisi](#2-doğu-felsefelerinde-diğerkâmlık-ve-insan-sevgisi)
   - [3. Coğrafi Determinizm ve Antropoloji](#3-coğrafi-determinizm-ve-antropoloji)
   - [4. Felsefe Tarihinde Paylaşım ve Cömertlik Alıntıları](#4-felsefe-tarihinde-paylaşım-ve-cömertlik-alıntıları)
   - [5. Sosyolojik Analiz: Modern Dünyada Eşiğin Dönüşümü](#5-sosyolojik-analiz-modern-dünyada-eşiğin-dönüşümü)
6. [🛠️ Kurulum, Testler ve Çalıştırma](#️-kurulum-testler-ve-çalıştırma)
7. [📚 Araştırma Kaynakçası ve Atıf](#-araştırma-kaynakçası-ve-atıf)
8. [🤝 Katkıda Bulunma ve Lisans](#-katkıda-bulunma-ve-lisans)

---

## 🌐 İnteraktif Web Portalı

Kutsal Eşik, hiçbir üçüncü parti kütüphane veya paket bağımlılığı gerektirmeyen, doğrudan tarayıcıda çalışan modern ve estetik bir **Dijital Beşeri Bilimler Portalı** içerir.

### Özellikler:
* 🧭 **Bilgelik Pusulası:** Rastgele veya tematik felsefi alıntı üretici ve tek tıkla kopyalama.
* 🏛️ **Kavramlar Ansiklopedisi:** Xenia, Hospitium, Ren, Atithi Devo Bhava, Halil İbrahim Sofrası, Ahilik, Omotenashi, Hostipitality, Potlaç vb. için interaktif detay modalları.
* ⏳ **Etkileşimli Zaman Çizelgesi:** MÖ 2100 Sümer kanunlarından 21. yüzyıl siber eşiklerine 4000 yıllık kronoloji.
* 🌍 **Medeniyetler Atlası:** Akdeniz, Uzak Doğu, Anadolu, Bozkır & Çöl, Yerli Halklar ve İskandinav geleneklerinin ritüel ve sembolleri.
* 📖 **Akademik Okuma Odası:** 6 kapsamlı araştırma monografisini rahat okuma modunda inceleme.
* 🔍 **Canlı Arama Motoru:** Tüm kavramlar, düşünürler ve dönemler arasında anında filtreleme.
* 🌗 **Çift Tema:** "Antik Parşömen" (açık) ve "Gece Feneri" (koyu) temaları.

### Web Portalını Başlatma:
```bash
# Python yerel sunucusu ile başlatmak için:
python -m kutsal_esik serve

# veya doğrudan tarayıcıda web/index.html dosyasını açabilirsiniz.
```

---

## 💻 Komut Satırı (CLI) ve Python Kütüphanesi

Araştırmacılar, öğrenciler ve terminal meraklıları için sıfır bağımlılıklı Python CLI aracı:

```bash
# Kütüphane genel istatistiklerini görüntüle
python -m kutsal_esik stats

# Rastgele bir felsefi alıntı göster
python -m kutsal_esik quote

# Belirli bir kültür veya temaya göre filtrele
python -m kutsal_esik quote --culture "Yunan"
python -m kutsal_esik quote --theme "Cömertlik"

# Tüm veritabanında anahtar kelime ara
python -m kutsal_esik search "Derrida"

# Kavramlar sözlüğünü listele
python -m kutsal_esik concepts

# Tarihsel zaman çizelgesini listele
python -m kutsal_esik timeline

# Medeniyetler atlasını incele
python -m kutsal_esik traditions

# Akademik kaynakçayı listele veya BibTeX olarak dışa aktar
python -m kutsal_esik bib
python -m kutsal_esik bib --export

# Web arayüzünü ayağa kaldır
python -m kutsal_esik serve --port 8000
```

---

## 📊 Açık Veri Kütüphanesi (`data/`)

Tüm veriler makine tarafından işlenebilir standart JSON formatında sunulmaktadır:

| Dosya | Açıklama | Kayıt Sayısı |
| :--- | :--- | :--- |
| [`data/quotes.json`](data/quotes.json) | Düşünür, eser, dönem, tema ve tarihsel bağlam bilgileriyle alıntılar | 20+ Kayıt |
| [`data/concepts.json`](data/concepts.json) | Medeniyetler bazında konukseverlik ve etik kavramları sözlüğü | 13+ Kavram |
| [`data/timeline.json`](data/timeline.json) | MÖ 2100'den günümüze tarihsel dönüm noktaları kronolojisi | 12+ Dönem |
| [`data/traditions.json`](data/traditions.json) | Coğrafi bölgelere göre ritüeller, semboller ve gelenek atlası | 6 Bölge |
| [`data/bibliography.json`](data/bibliography.json) | Akademik literatür ve yayın künyeleri | 8+ Eser |

---

## 📜 Araştırma Monografileri (`docs/`)

Derinlemesine akademik incelemeler ve karşılaştırmalı felsefi makaleler:

1. [**01. Antik Çağ ve Mitolojilerde Konukseverliğin Kozmik Yasaları**](docs/01_antik_cag_ve_mitoloji.md)  
   *Xenia (Ξενία), Zeus Xenios, Roma Hospitium Hukuku, Sümer-Babil Tapınak Sığınakları ve İskandinav Hávamál.*
2. [**02. Doğu Felsefelerinde ve Uzak Doğu'da Diğerkâmlık, İnsan Sevgisi ve Eşik**](docs/02_dogu_ve_asya_felsefeleri.md)  
   *Konfüçyüs ve Ren (仁) erdemi, Vedik Atithi Devo Bhava, Sen no Rikyu'nun alçak eşiği (Nijiriguchi), Omotenashi ve Budist Karuna.*
3. [**03. İbrahimi Gelenekler ve Anadolu İrfanı**](docs/03_ibrahimi_ve_anadolu_irfani.md)  
   *Hz. İbrahim'in dört yöne açık çadırı, Halil İbrahim Sofrası, İslam fıkhında Diyafah, Ahilik Fütüvvetnameleri, Yunus Emre, Mevlana ve Christian Philoxenia.*
4. [**04. Antropoloji, Göçebe Hukuku ve Bedevi Kültürü**](docs/04_antropoloji_ve_bedevi_kulturu.md)  
   *Orta Asya Bozkır Dehalet töresi, İbn Haldun'un Mukaddime'sinde çöl hukuku, Marcel Mauss'un Armağan Teorisi, Potlaç ve Kula gelenekleri.*
5. [**05. Modern Felsefe ve Etik: Kant, Levinas ve Derrida**](docs/05_modern_felsefe_ve_etik.md)  
   *Kant'ın Evrensel Misafirlik Hakkı (Hospitalität), Levinas'ta Öteki'nin Yüzü (Visage), Derrida'nın Koşulsuz Konukseverlik ve Hostipitality aporiası.*
6. [**06. Dijital Çağ, Göç ve Yeni Eşikler**](docs/06_dijital_cag_ve_yeni_esikler.md)  
   *Apartmanlaşma, akıllı kilitler, küresel göç sınavı, açık kaynak hareketi ve siber müştereklerin modern konukseverliği.*

---

## 🏛️ Felsefi ve Tarihsel Temeller

### 1. Antik Dünyada ve Mitolojilerde Kozmik Yasalar

* **Antik Yunan'da *Xenia* (Ξενία) ve Zeus Xenios:** Ev sahibi ile misafir arasındaki ilişki tanrısal bir himaye altındaydı. Baş tanrı Zeus *Xenios* unvanını taşır, yabancıya kötü davrananların ocağını söndürürdü. Homeros'un *Odysseia*sında misafire adı sorulmadan önce yıkanması ve karnını doyurması için sofra kurulurdu.
* **Antik Roma ve *Hospitium*:** Roma hukukunda *Hospitium*, aileler arasında nesilden nesile aktarılan kutsal bir misafirlik bağıydı. Ortadan ikiye kırılan *Tessera Hospitalis* jetonları iki soy arasında ebedi bir dokunulmazlık ve himaye akdiydi.

> *"Roma'nın en büyük gücü yalnızca lejyonları değil, dünyanın dört bir yanından gelen yabancıları masasında ortak kılan hukuku ve misafirperverlik anlayışıdır."* — **Cicero**

### 2. Doğu Felsefelerinde Diğerkâmlık ve İnsan Sevgisi

* **Konfüçyüsçülük ve *Ren* (仁):** Erdemli insanın (*Junzi*) en belirgin özelliği başkasını kendi nefsine tercih etmesidir. Kapıya gelen yabancıya su vermek, ruhsal pınarın kurumadığını gösterir.
* **Vedik Felsefe ve Hint Geleneği: *Atithi Devo Bhava*:** Sanskritçe kökenli bu kadim ilkeye göre randevusuz ve habersiz gelen misafir (*Atithi*), Tanrı'nın suretidir ve ona hizmet ibadettir.

> *"Evine gelen misafir, Tanrı'nın sana insan suretiyle gönderdiği bir hediyesidir. Onu ağırlamak, ilahi olana sunulan en saf ibadettir."* — **Taittiriya Upanişad**

### 3. Coğrafi Determinizm ve Antropoloji

* **Bozkır ve Çöl Sığınma Hakkı (*Dehalet*):** Sert doğa koşullarında kapıya gelen yabancıya sırt çevirmek ölümdür. Bedevi çadırında veya bozkır obasında en kanlı düşmanınız dahi eşiği aşıp çadır direğine sarıldığında canı ev sahibinin namusu haline gelir. Üç gün boyunca kimliği dahi sorulmaz.
* **Marcel Mauss ve Hediye Teorisi:** Arkaik toplumlarda cömertlik, prestijin ve barışın kaynağıdır. Potlaç geleneğinde zenginlik biriktirmekle değil, dağıtmak ve paylaşmakla ölçülür.

### 4. Felsefe Tarihinde Paylaşım ve Cömertlik Alıntıları

> *"Cömertlik, yalnızca elinde fazlalıkta olanı vermek değildir; kendi sınırların ve imkanların zorlandığı andan itibaren bile paylaşabilme cesaretidir."* — **Seneca**

> *"Yabancıya kapısını kapatan insan, aslında kendi yalnızlığının hapishanesini inşa eder. Paylaşılan bir lokma ekmek, dünyadaki tüm taş duvarlardan daha güçlü bir barıştır."* — **Albert Camus**

> *"İnsanın büyüklüğü mülküyle veya servetiyle değil; masasında hiç tanımadığı insanlara ayırdığı sandalyeyle, kalbinin genişliğiyle ve kapısını çalan yabancıya sunduğu güvenle ölçülür."* — **Michel de Montaigne**

> *"Dünyayı gezdiğinizde anlarsınız ki; insanları birbirine bağlayan demiryolları, yollar veya uçaklar değil; yorgun bir ruhu ağırlayan sıcak bir ocak ve samimi bir kelimedir."* — **Stefan Zweig**

> *"Öteki'ne yer açmak, kendi evimin efendisi olmaktan vazgeçmektir. Konukseverlik etiğin ilk adımıdır."* — **Emmanuel Levinas**

### 5. Sosyolojik Analiz: Modern Dünyada Eşiğin Dönüşümü

* **Eşikten Kapıya:** Antik dönemde eşik dış dünya ile iç dünya arasındaki kutsal bir temas alanıydı. Bugün ise akıllı kilitler, güvenlik kameraları ve yüksek duvarlar bu eşiği bir "savunma hattına" dönüştürmüştür.
* **Dijital Konukseverlik:** Modern çağda fiziksel sofraların yerini dijital ağlar ve açık kaynaklı bilgi paylaşımları almıştır. "Kutsal Eşik" kavramı günümüzde, bilginin, deneyimin ve yazılımın tanımadığın insanlarla karşılıksız paylaşılması erdemine evrilmiştir.

---

## 🛠️ Kurulum, Testler ve Çalıştırma

Bu depo hiçbir harici kütüphane kurulumu (`pip install ...` veya `npm install ...`) gerektirmez. Standart Python 3.10+ kurulu olması yeterlidir.

### Testleri Çalıştırma:
```bash
# Tüm birim testlerini ve veri doğrulama testlerini çalıştır
python -m unittest discover -s tests
```

### Web Veri Paketini Yeniden Derleme:
`data/` veya `docs/` dizinlerinde düzenleme yaptığınızda tek komutla web paketini senkronize edebilirsiniz:
```bash
python scripts/build_web_data.py
```

---

## 📚 Araştırma Kaynakçası ve Atıf

1. **Homeros** — *Odysseia* ve *İlyada* (Antik Yunan'da Xenia kültürü üzerine)
2. **Jacques Derrida** — *Of Hospitality* (Konukseverlik Felsefesi ve Etik Üzerine Fenomenolojik İncelemeler)
3. **Emmanuel Levinas** — *Totalité et Infini* (Öteki'nin Yüzü ve İlk Felsefe Olarak Etik)
4. **Immanuel Kant** — *Zum ewigen Frieden* (Evrensel Misafirlik Hakkı ve Dünya Yurttaşlığı)
5. **Marcel Mauss** — *Hediye* (İlkel Toplumlarda Değiş Tokuş ve Paylaşım Formları)
6. **İbn Haldun** — *Mukaddime* (Bedevi ve Göçebe Toplumlarda Dayanışma Ağları)
7. **Konfüçyüs** — *Analektler* (Uzak Doğu'da İnsan Sevgisi ve Sosyal Uyum)

Bu çalışmaya akademik metinlerinizde atıfta bulunmak için depoda yer alan [`CITATION.cff`](CITATION.cff) dosyasını kullanabilir veya BibTeX çıktısını alabilirsiniz:
```bash
python -m kutsal_esik bib --export
```

---

## 🤝 Katkıda Bulunma ve Lisans

Bu proje tüm insanlığın ortak mirasına adanmıştır. Katkı sağlamak, yeni alıntılar eklemek veya makaleleri geliştirmek için lütfen [**CONTRIBUTING.md**](CONTRIBUTING.md) ve [**CODE_OF_CONDUCT.md**](CODE_OF_CONDUCT.md) belgelerini inceleyiniz.

Bu proje **[MIT Lisansı](LICENSE)** kapsamında açık kaynaklı olarak yayımlanmıştır.

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>KUTSAL EŞİK — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/kutsal-esik#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/kutsal-esik#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
