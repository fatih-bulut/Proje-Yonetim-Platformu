# 🚨 Gemini API 429 Rate Limit - Kesin Çözümler

## Sorun
**429 Too Many Requests** - API key'in günlük/dakikalık kotası dolmuş.

## ✅ Yapılan Değişiklik
Model değiştirildi:
- ❌ `gemini-2.0-flash-exp` (limit dolmuş)
- ✅ `gemini-1.5-flash` (alternatif, daha stabil)

---

## 🔧 Çözüm Seçenekleri

### Seçenek 1: Bekle (Ücretsiz)
- ⏰ **1-2 saat** bekleyin
- Dakikalık limit: 15 istek/dakika
- Günlük limit: 1,500 istek/gün
- Limit sıfırlanınca tekrar deneyin

### Seçenek 2: Yeni API Key Al (Önerilen - 2 dakika)
1. **Farklı Google Hesabı** ile giriş yapın
2. https://aistudio.google.com/app/apikey
3. Yeni API key oluşturun
4. `.env.local` dosyasını güncelleyin:
   ```bash
   NEXT_PUBLIC_GEMINI_API_KEY=yeni-key-buraya
   ```
5. Sunucuyu restart edin

### Seçenek 3: Google Cloud'a Geç (Ücretli)
1. https://console.cloud.google.com
2. Billing etkinleştir
3. Çok daha yüksek limitler:
   - 360 istek/dakika
   - Sınırsız günlük

### Seçenek 4: Mock Data Kullan (Geliştirme İçin)
AI olmadan geliştirmeye devam edin - roadmap'leri manuel oluşturun.

---

## 🎯 Şu An İçin En İyi Çözüm

### YENİ GOOGLE HESABI İLE YENİ API KEY:

1. **Oturumu Kapat**: Google hesabınızdan çıkış yapın
2. **Yeni Hesap**: Farklı/yeni bir Google hesabı kullanın
3. **API Key Al**: https://aistudio.google.com/app/apikey
4. **Değiştir**:
   ```bash
   # .env.local
   NEXT_PUBLIC_GEMINI_API_KEY=yeni-fresh-api-key
   ```
5. **Restart**: `npm run dev`

---

## 📊 Limit Takibi

Her API key için günlük kullanımınızı şuradan görebilirsiniz:
https://aistudio.google.com/app/apikey → Key'inize tıklayın → Usage

---

## 🔄 Geçici Mock Çözümü (İsteğe Bağlı)

Eğer API key bulamıyorsanız, geliştirme için mock data kullanabilirsiniz:

**actions/generateRoadmap.ts** başına ekleyin:
```typescript
// TEMPORARY: Mock mode for development
const MOCK_MODE = true;

if (MOCK_MODE) {
  return {
    success: true,
    projectId: 'mock-id',
    nodeCount: 8,
    message: 'Mock roadmap oluşturuldu (AI kapalı)'
  };
}
```

---

## 🎁 Alternatif AI Servisleri

Eğer Gemini limit sorunu devam ederse:

1. **OpenAI GPT-4** (ücretli ama güvenilir)
2. **Anthropic Claude** (ücretsiz tier var)
3. **Ollama** (local, tamamen ücretsiz)

---

## ✅ Sonuç

**ŞU AN:** Model `gemini-1.5-flash` olarak değiştirildi.

**YAPMALISINIZ:**
1. Yeni Google hesabı ile yeni API key alın
2. `.env.local` güncelleyin
3. Sunucuyu restart edin
4. Test edin!

Veya **1-2 saat bekleyin** limit sıfırlansın.

---

**Not:** Development aşamasında çok fazla test yapmak yerine, roadmap'leri manuel oluşturup ilerleyin. AI'ı production'da kullanın.
