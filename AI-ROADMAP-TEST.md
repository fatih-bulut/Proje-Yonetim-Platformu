# 🚀 Proyon - AI Roadmap Generator Test Talimatları

## ✅ Tamamlanan Özellikler

### 1. **AI Yol Haritası Oluşturucu** (Yeni!)
- Google Gemini AI entegrasyonu
- Otomatik roadmap oluşturma
- Adım adım detaylı planlama
- Teknik gereksinim analizi

### 2. **Proje Oluşturma**
- `/projects/new` - Yeni proje formu
- Domain seçimi (Software, Hardware, Construction, Research)
- Tag yönetimi
- Form validasyonu

### 3. **Dashboard**
- Project Manifest (sol panel)
- Timeline View (orta panel)
- Mentor Chat (sağ panel)
- Realtime updates

---

## 🧪 Test Adımları

### A) Gemini API Key Kurulumu (İsteğe Bağlı)

Eğer AI özelliklerini test etmek istiyorsanız:

1. [Google AI Studio](https://aistudio.google.com/app/apikey) adresine gidin
2. API key oluşturun
3. `.env.local` dosyasına ekleyin:
   ```
   NEXT_PUBLIC_GEMINI_API_KEY=AIzaSy...
   ```
4. Uygulamayı yeniden başlatın

**Not:** API key olmadan da formu test edebilirsiniz, sadece AI oluşturma çalışmaz.

### B) Test Senaryosu

1. **Login**
   - http://localhost:3000/login
   - Test kullanıcısı: `test@proyon.dev` / `Test123456!`
   - "Test Kullanıcısı ile Giriş" butonuna tıklayın

2. **Yeni Proje Oluştur**
   - Dashboard'da "Yeni Proje Oluştur" butonuna tıklayın
   - Proje bilgilerini girin:
     * Başlık: "AI Destekli Web Sitesi"
     * Açıklama: "Modern bir e-ticaret platformu. Next.js ve Stripe kullanılacak."
     * Domain: "Software Development"
     * Tags: "nextjs", "ecommerce", "ai"
   - "Projeyi Oluştur" butonuna tıklayın

3. **AI Roadmap Oluştur**
   - Proje detay sayfasında "Yol Haritası Oluştur" butonu görünecek
   - Butona tıklayın
   - 10-30 saniye bekleyin
   - AI, 8-12 adımlık detaylı bir roadmap oluşturacak

4. **Timeline Görüntüle**
   - Roadmap oluşturulduktan sonra otomatik yüklenecek
   - Her adımda:
     * Başlık ve açıklama
     * Teknik detaylar
     * Tahmini süre
     * Zorluk seviyesi
     * Bağımlılıklar

5. **Node Status Güncelle**
   - Bir adıma tıklayın
   - "Başla" butonuna basın (status: pending → in_progress)
   - "Tamamla" butonuna basın (status: in_progress → done)
   - Timeline'da ilerleme görsel olarak güncellenecek

6. **AI Mentor Chat**
   - Sağ alt köşede chat ikonuna tıklayın
   - "Sıkıştım" butonuna basın
   - AI Mentor size yardımcı olacak

---

## 📁 Yeni Dosyalar

```
lib/
  gemini.ts                     # AI entegrasyonu (generateRoadmap, analyzeProgress)
  supabase/
    server.ts                   # Server-side Supabase client

components/dashboard/
  generate-roadmap-cta.tsx      # "Yol Haritası Oluştur" CTA komponenti

actions/
  generateRoadmap.ts            # Server action (zaten vardı, kullanıldı)

GEMINI-SETUP.md                 # API key kurulum talimatları
```

---

## 🎯 Beklenen Sonuç

### API Key VARSA:
✅ Proje oluşturuldu  
✅ Dashboard'a yönlendirildi  
✅ "Yol Haritası Oluştur" butonu göründü  
✅ AI 8-12 adımlık roadmap oluşturdu  
✅ Timeline interaktif çalışıyor  

### API Key YOKSA:
✅ Proje oluşturuldu  
✅ Dashboard'a yönlendirildi  
✅ "Yol Haritası Oluştur" butonu göründü  
❌ "API key geçersiz" hatası (beklenen)  

---

## 🐛 Bilinen Sorunlar

- **Gemini API key yoksa:** Roadmap oluşturulamaz (beklenen davranış)
- **Email confirmation:** Test kullanıcısı için devre dışı bırakıldı
- **RLS:** Aktif ve çalışıyor

---

## 📊 Veritabanı Şeması

### Projects
- id, user_id, title, description, domain, tags, status

### Roadmap Nodes  
- id, project_id, title, description, status, order_index
- estimated_duration, actual_duration, dependencies
- started_at, completed_at

### Mentor Logs
- id, project_id, action, message, created_at

---

## 🔄 Sıradaki Adımlar

Şu anda: **Phase 1 - Project Management** ✅ Tamamlandı!

Sırada:
1. ✅ /projects/new (DONE)
2. ✅ AI Roadmap Generator (DONE)
3. ⏳ /dashboard/projects/[id]/edit (Proje düzenleme)
4. ⏳ /dashboard/projects/[id]/roadmap (Roadmap düzenleme)
5. ⏳ User Profile Pages

---

**Hazırsanız test edelim!** 🚀
