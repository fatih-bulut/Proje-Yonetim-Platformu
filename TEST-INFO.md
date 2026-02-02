# 🎯 Test Bilgileri - Proyon

## ✅ Kurulum Tamamlandı!

### 📊 Database Bilgileri

**Supabase Project:**
- URL: `https://cfyenxzgstikbwyhnlrf.supabase.co`
- Kurulum Tarihi: 18 Aralık 2025

**Tablolar:**
- ✅ `profiles` - Kullanıcı profilleri
- ✅ `projects` - Projeler
- ✅ `roadmap_nodes` - Yol haritası adımları
- ✅ `mentor_logs` - AI chat mesajları

---

## 👤 Test Kullanıcısı

**Email:** `test@proyon.dev`  
**Password:** `Test123456!`  
**User ID:** `12abc1b0-9dac-4fa4-8883-8561d3ca4b9b`

---

## 📁 Test Projesi

**Proje Adı:** Modern E-Ticaret Platformu  
**Proje ID:** `6e66eb0e-58ca-4497-95cf-a9cd5ce92ce1`  
**Durum:** Active (Aktif)  
**Alan:** Software  
**Tags:** Next.js, TypeScript, E-commerce, Stripe, Supabase

**Roadmap Durumu:**
- ✅ **1 TAMAMLANDI** - Proje Yapısını Oluştur
- 🔄 **1 DEVAM EDİYOR** - Supabase Backend Kurulumu
- ⏳ **4 BEKLİYOR** - Authentication, Ürün Kataloğu, Sepet, Dashboard

---

## 🔗 Dashboard URL'leri

### Ana Dashboard (Test Projesi)
```
http://localhost:3000/dashboard/projects/6e66eb0e-58ca-4497-95cf-a9cd5ce92ce1
```

### Demo Dashboard (Mock Data)
```
http://localhost:3000/demo
```

---

## 🧪 Test Senaryoları

### 1. Dashboard Açılışı
- Dashboard URL'ini aç
- ✅ Sol sidebar: Proje bilgileri görünmeli
- ✅ Orta panel: 6 roadmap adımı (timeline)
- ✅ Sağ drawer: AI chat (4 mesaj)

### 2. Timeline Etkileşimi
- **"Başla" Butonuna Tıkla** (pending node'da)
  - ✅ Durum `in_progress` olmalı
  - ✅ Mor pulse animasyon başlamalı
  - ✅ `started_at` timestamp kaydedilmeli

- **"Tamamla" Butonuna Tıkla** (in_progress node'da)
  - ✅ Durum `done` olmalı
  - ✅ Yeşil/cyan renk olmalı
  - ✅ `completed_at` timestamp kaydedilmeli
  - ✅ Checkmark ikonu görünmeli

### 3. Mentor Chat
- **"Takıldım" Butonuna Tıkla** (herhangi bir node'da)
  - ✅ Sağ drawer açılmalı
  - ✅ Chat mesajları görünmeli
  - ✅ Input box aktif olmalı

- **Mesaj Gönder**
  - Örnek: "Stripe entegrasyonu nasıl yapılır?"
  - ✅ Mesaj Supabase'e kaydedilmeli
  - ✅ AI cevabı gelmeli (mock veya gerçek)
  - ✅ Real-time update çalışmalı

### 4. Real-time Updates
- **İki tarayıcı penceresi aç**
  - Birinde durum değiştir
  - ✅ Diğerinde otomatik güncellenmeli
  - ✅ Supabase Realtime subscriptions çalışmalı

---

## 🐛 Sorun Giderme

### "Can't connect to Supabase"
```bash
# .env.local'i kontrol et
cat .env.local

# Doğru değerler:
NEXT_PUBLIC_SUPABASE_URL=https://cfyenxzgstikbwyhnlrf.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...
```

### "RLS policy violation"
- Supabase Dashboard → Authentication → Users
- Test kullanıcısı (`test@proyon.dev`) var mı kontrol et
- Yoksa `seed-data.sql`'i tekrar çalıştır

### "Table doesn't exist"
- Supabase Dashboard → Table Editor
- 4 tablo (`profiles`, `projects`, `roadmap_nodes`, `mentor_logs`) olmalı
- Yoksa `20251218000001_initial_schema.sql` migration'ı tekrar çalıştır

### Dev server çalışmıyor
```bash
# Port kontrolü
netstat -ano | findstr :3000

# Eğer başka process varsa:
taskkill /F /PID <PID>

# Yeniden başlat
npm run dev
```

---

## 📚 Sıradaki Adımlar

### 1. Authentication Sayfaları (Öncelik: YÜKSEK)
- [ ] `/login` - Giriş sayfası
- [ ] `/signup` - Kayıt sayfası
- [ ] `/auth/callback` - OAuth callback
- [ ] Middleware protection (protected routes)

**Dosyalar:**
```
app/
├── login/
│   └── page.tsx
├── signup/
│   └── page.tsx
└── auth/
    └── callback/
        └── route.ts

middleware.ts (yeni)
lib/
└── auth.ts (Supabase auth helper)
```

### 2. Project Listesi (Öncelik: YÜKSEK)
- [ ] `/dashboard` - Ana dashboard (proje listesi)
- [ ] Tüm projeleri listele (grid/list view)
- [ ] Proje kartları (status, progress, tags)
- [ ] "Yeni Proje" butonu

**Dosyalar:**
```
app/
└── dashboard/
    └── page.tsx (ana sayfa - proje listesi)

components/
└── dashboard/
    ├── project-card.tsx
    └── project-list.tsx
```

### 3. Yeni Proje Oluşturma (Öncelik: ORTA)
- [ ] `/projects/new` - Yeni proje formu
- [ ] Proje detayları (title, description, domain)
- [ ] AI roadmap generation (Gemini API)
- [ ] Form validation (Zod)

**Dosyalar:**
```
app/
└── projects/
    └── new/
        └── page.tsx

components/
└── projects/
    ├── create-project-form.tsx
    └── ai-roadmap-generator.tsx

actions/
└── createProject.ts
```

### 4. AI Roadmap Generator (Öncelik: ORTA)
- [ ] Gemini API entegrasyonu
- [ ] Proje açıklamasından roadmap oluştur
- [ ] Node dependency graph (DAG)
- [ ] Süre tahminleri

**Dosyalar:**
```
lib/
└── ai/
    ├── gemini.ts (client)
    └── prompts.ts (system prompts)

actions/
└── generateRoadmap.ts (zaten var - güncellenecek)
```

### 5. Visual Troubleshooting (Öncelik: DÜŞÜK)
- [ ] Chat'e fotoğraf upload
- [ ] Gemini Vision API entegrasyonu
- [ ] Donanım hatası analizi
- [ ] Supabase Storage (image upload)

**Dosyalar:**
```
components/
└── dashboard/
    └── image-upload.tsx

actions/
└── analyzeIssue.ts (zaten var - güncellenecek)
```

### 6. Gemini API Key (Opsiyonel)
- [ ] Google AI Studio'dan API key al
- [ ] `.env.local`'e ekle
- [ ] AI özelliklerini aktifleştir

```env
GEMINI_API_KEY=AIzaSy...
```

---

## 🎨 UI/UX İyileştirmeleri (Gelecek)

- [ ] Dark mode toggle
- [ ] Responsive design optimizasyonu
- [ ] Loading states (skeleton screens)
- [ ] Error boundaries
- [ ] Toast notifications (sonner)
- [ ] Keyboard shortcuts
- [ ] Accessibility (ARIA labels)

---

## 📊 Analytics & Monitoring (Gelecek)

- [ ] Vercel Analytics
- [ ] Error tracking (Sentry)
- [ ] Performance monitoring
- [ ] User behavior tracking

---

## 🚀 Deployment (Gelecek)

- [ ] Vercel deployment
- [ ] Environment variables production
- [ ] Domain configuration
- [ ] SSL certificate
- [ ] CI/CD pipeline

---

**Son Güncelleme:** 18 Aralık 2025  
**Durum:** ✅ MVP Hazır - Test Edilebilir  
**Sıradaki:** Authentication Sayfaları
