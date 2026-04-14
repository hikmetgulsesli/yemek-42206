# PRD: Ne Yesem? — Rastgele Yemek Önericisi

## 1. Genel Bakış

**Proje Adı:** Ne Yesem?
**Proje Slug:** yemek-42206
**Platform:** Web (SPA)
**Tech Stack:** React 18 + Vite + Tailwind CSS
**Dil:** Türkçe (tüm UI içeriği, sadece teknik terimler İngilizce kalabilir)
**Veritabanı:** Yok (istemci tarafında localStorage ile favori kaydı)

Kullanıcıların "Ne yesem?" sorusuna rastgele cevap veren, kategoriye göre filtrelenebilir yemek öneri uygulaması. 30'dan fazla yemek içeren liste, hazırlanma süresi bilgisi ve favori kaydetme özelliği sunar.

## 2. Hedefler

- Hızlı ve eğlenceli yemek kararı verme deneyimi
- Kategori bazlı filtreleme ile seçimleri daraltma
- Yemeklerin hazırlanma sürelerini görselleştirme
- Beğenilen yemekleri favorilere kaydetme
- Mobil uyumlu, responsive tasarım

## 3. Hedef Kitle

- Öğün kararı vermekte zorlanan kullanıcılar
- Yeni yemekler keşfetmek isteyenler
- Hızlı yemek önerisi arayan meşgul kişiler

## 4. Fonksiyonel Gereksinimler

### 4.1 Ana Özellikler

#### 4.1.1 Rastgele Yemek Önerisi
- "Ne Yesem?" butonu tıklandığında filtreye uygun yemekler arasından rastgele biri seçilir
- Seçilen yemek animasyonlu kart olarak gösterilir
- Aynı yemek ardışık iki kez önerilmez

#### 4.1.2 Kategori Filtreleme
- Çorba (6+ yemek)
- Ana Yemek (15+ yemek)
- Tatlı (6+ yemek)
- Kahvaltı (5+ yemek)
- Tümü (varsayılan, tüm kategoriler)

#### 4.1.3 Yemek Bilgi Kartı
Her yemek kartı şu bilgileri içerir:
- Yemek adı (Türkçe)
- Kategori etiketi
- Hazırlanma süresi (dakika cinsinden)
- Basit açıklama/malzemeler

#### 4.1.4 Favori Kaydetme
- Her yemek kartında kalp emoji ile favori ekleme/çıkarma
- Favoriler sayfasında kaydedilen yemekler listelenir
- localStorage ile kalıcı saklama

### 4.2 Kullanıcı Etkileşimleri

| Etkileşim | Davranış |
|-----------|----------|
| "Ne Yesem?" butonuna tıklama | Rastgele yemek seçimi animasyonu ile gösterim |
| Kategori seçimi | Liste o kategorideki yemeklere filtrelenir |
| Kalp butonuna tıklama | Yemeği favorilere ekle/çıkar |
| Favoriler sekmesine tıklama | Favori yemeklerin listelendiği sayfa açılır |
| Yemek kartına tıklama | Detay modalı açılır (opsiyonel) |

### 4.3 Veri Modeli

```typescript
interface Yemek {
  id: string;
  ad: string;
  kategori: 'corba' | 'ana-yemek' | 'tatli' | 'kahvalti';
  hazirlamaSuresi: number; // dakika
  aciklama: string;
  malzemeler: string[];
}

interface Favori {
  yemekId: string;
  eklenmeTarihi: string; // ISO date
}
```

## 5. Teknik Gereksinimler

### 5.1 Teknoloji Stack

- **Framework:** React 18
- **Build Tool:** Vite
- **Styling:** Tailwind CSS
- **State Yönetimi:** React useState/useContext (basit uygulama için yeterli)
- **Veri Saklama:** localStorage (favoriler için)
- **Paket Yönetimi:** npm

### 5.2 Proje Yapısı

```
src/
├── components/
│   ├── YemekKartı.tsx
│   ├── KategoriFiltresi.tsx
│   ├── NeYesemButonu.tsx
│   ├── FavoriButonu.tsx
│   └── YemekDetay.tsx (modal)
├── data/
│   └── yemekler.ts (yemek veritabanı)
├── hooks/
│   └── useFavoriler.ts
├── pages/
│   ├── AnaSayfa.tsx
│   └── Favoriler.tsx
├── types/
│   └── index.ts
├── App.tsx
├── main.tsx
└── index.css
```

### 5.3 Yemek Veritabanı (30+ Yemek)

**Çorbalar (6+):**
1. Mercimek Çorbası (25 dk)
2. Domates Çorbası (20 dk)
3. Tarhana Çorbası (30 dk)
4. Yayla Çorbası (25 dk)
5. Ezogelin Çorbası (25 dk)
6. İşkembe Çorbası (45 dk)

**Ana Yemekler (15+):**
1. Kuru Fasulye (60 dk)
2. İmam Bayıldı (40 dk)
3. Mantı (45 dk)
4. Lahmacun (30 dk)
5. Adana Kebap (35 dk)
6. Tavuk Sote (25 dk)
7. Makarna (20 dk)
8. Pilav (25 dk)
9. Menemen (15 dk)
10. Omlet (10 dk)
11. Köfte (30 dk)
12. Tavuk Izgara (30 dk)
13. Balık (25 dk)
14. Nohut Yemeği (55 dk)
15. İmam Bayıldı (40 dk)

**Tatlılar (6+):**
1. Künefe (30 dk)
2. Revani (45 dk)
3. Sütlaç (40 dk)
4. Baklava (30 dk)
5. Profiterol (45 dk)
6. Puding (20 dk)

**Kahvaltı (5+):**
1. Serpme Kahvaltı (15 dk hazırlık)
2. Menemen (15 dk)
3. Omlet (10 dk)
4. Peynirli Ekmek (10 dk)
5. Zeytin Peynir (5 dk)

## 6. UI/UX Gereksinimleri

### 6.1 Sayfa Yapısı

```
┌─────────────────────────────────────┐
│           Header (Logo + Nav)       │
├─────────────────────────────────────┤
│                                     │
│      [ Kategori Filtreleme ]        │
│                                     │
│         [ NE YESEM? 🎲 ]            │
│                                     │
│      ┌─────────────────────┐        │
│      │    Yemek Kartı      │        │
│      │    (Animasyonlu)    │        │
│      └─────────────────────┘        │
│                                     │
│      [ Tüm Yemekler Listesi ]       │
│                                     │
├─────────────────────────────────────┤
│              Footer                 │
└─────────────────────────────────────┘
```

### 6.2 Görsel Tasarım

**Renk Paleti:**
- Primary: Turuncu (#F97316) — iştah açıcı, sıcak
- Secondary: Krem (#FEF3C7) — yumuşak arka plan
- Accent: Yeşil (#22C55E) — favori/positive
- Text Primary: Koyu gri (#1F2937)
- Text Secondary: Açık gri (#6B7280)
- Background: Beyaz (#FFFFFF)
- Card Background: Açık gri (#F9FAFB)

**Tipografi:**
- Font Family: Inter (Google Fonts), fallback: system-ui
- Başlıklar: Bold, 24px-32px
- Gövde metni: Regular, 14px-16px

**Spatium:**
- Container max-width: 1200px
- Card padding: 16px-24px
- Section spacing: 32px

### 6.3 Animasyonlar

- Rastgele seçim: Kart çevirme veya fade-in animasyonu (300-500ms)
- Favori ekleme: Kalp büyüme + renk değişimi animasyonu
- Liste elemanları: Staggered fade-in
- Hover: Subtle scale ve shadow değişikliği

## 7. Non-Functional Requirements

### 7.1 Performans
- İlk yükleme: < 2 saniye (Vite + React bundling)
- Animasyonlar: 60fps hedefi
- Responsive: Mobil (375px) masaüstü (1440px) arası

### 7.2 Erişilebilirlik
- Semantic HTML etiketleri
- Klavye navigasyonu
- Yeterli renk kontrastı (WCAG AA)
- aria-label kullanımı

### 7.3 Tarayıcı Desteği
- Chrome, Firefox, Safari, Edge (son 2 versiyon)

## 8. Ekranlar (Screens)

| # | Ekran Adı | Tür | Açıklama |
|---|-----------|-----|----------|
| 1 | Ana Sayfa | main | Kategori filtreleri, "Ne Yesem?" butonu, önerilen yemek kartı, tüm yemekler listesi |
| 2 | Favoriler Sayfası | list-view | Kaydedilen favori yemeklerin listesi, boş durum mesajı |
| 3 | Yemek Detay Modal | modal | Yemek detayları (ad, kategori, süre, malzemeler), favori butonu |
| 4 | Boş Durum (Favoriler) | empty | Hiç favori yokken gösterilen mesaj ve CTA |
| 5 | 404 Sayfa | error | Geçersiz route için hata sayfası |

## 9. Route Yapısı

```
/                    → Ana Sayfa
/favoriler           → Favoriler Sayfası
/*                   → 404 Sayfa
```

## 10. Kullanılacak Harici Kaynaklar

- Google Fonts: Inter
- Lucide React (ikonalar için) veya inline SVG
- Tailwind CSS CDN veya PostCSS

## 11. Opsiyonel Geliştirmeler (v2)

- Yemek resmi ekleme (Unsplash API veya lokal)
- Besin değeri bilgisi
- Öneri geçmişi
- Paylaşım özelliği
