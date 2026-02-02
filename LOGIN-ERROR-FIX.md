# 🔐 Login Hatası Çözümü

## ❌ Hata
```
AuthApiError: Invalid login credentials
```

## 🔍 Nedeni
Supabase'de bu email/password kombinasyonu ile kayıtlı kullanıcı yok.

---

## ✅ Çözüm Adımları

### Seçenek 1: Yeni Kullanıcı Kaydı (ÖNERİLEN)

1. **Signup sayfasına gidin:**
   ```
   http://localhost:3000/signup
   ```

2. **Yeni hesap oluşturun:**
   - Email: İstediğiniz bir email
   - Şifre: Güçlü bir şifre (min 6 karakter)
   - "Hesap Oluştur" butonuna tıklayın

3. **Email Confirmation:**
   
   **⚠️ ÖNEMLİ:** Email confirmation **AÇIK** durumda!
   
   **Çözüm A - Email Confirmation'ı Devre Dışı Bırakın (Hızlı):**
   
   a. Supabase Dashboard'a gidin:
      ```
      https://supabase.com/dashboard/project/cfyenxzgstikbwyhnlrf
      ```
   
   b. **Authentication** → **Providers** → **Email**
   
   c. **"Confirm email"** seçeneğini KAPATIN (toggle off)
   
   d. **Save** butonuna tıklayın
   
   e. Şimdi signup yapın, direkt giriş yapabilirsiniz!

   **Çözüm B - Manuel Email Onayı (Dashboard'dan):**
   
   a. Supabase Dashboard → **Authentication** → **Users**
   
   b. Az önce oluşturduğunuz kullanıcıyı bulun
   
   c. Kullanıcının yanındaki **"..."** menüsüne tıklayın
   
   d. **"Confirm email"** seçeneğini seçin
   
   e. Şimdi giriş yapabilirsiniz!

---

### Seçenek 2: Test Kullanıcısı Oluşturma (Hızlı Test İçin)

1. **Email confirmation'ı KAPATTIĞINIZDAN EMİN OLUN** (Seçenek 1 - Çözüm A)

2. **Signup yapın:**
   ```
   Email: test@proyon.dev
   Password: TestProyon123!
   ```

3. **Login yapın:**
   ```
   http://localhost:3000/login
   Email: test@proyon.dev
   Password: TestProyon123!
   ```

---

## 🎯 Hızlı Çözüm (5 Dakika)

**1. Email Confirmation'ı Kapat:**
- Supabase Dashboard → Authentication → Providers → Email
- "Confirm email" → **OFF**
- Save

**2. Yeni Kayıt Ol:**
- http://localhost:3000/signup
- Email: test@proyon.dev
- Password: TestProyon123!

**3. Giriş Yap:**
- http://localhost:3000/login
- Aynı bilgileri gir
- ✅ **Başarılı!**

---

## 🔧 Email Confirmation Durumunu Kontrol

Supabase Dashboard'da şu adımları izleyin:

```
1. https://supabase.com/dashboard/project/cfyenxzgstikbwyhnlrf
2. Authentication (sol menü)
3. Providers (üst menü)
4. Email (listede)
5. "Confirm email" durumuna bakın:
   - ✅ ON: Email doğrulama gerekli (kullanıcı email'deki linke tıklamalı)
   - ❌ OFF: Email doğrulama yok (direkt giriş yapılabilir)
```

---

## 📝 Var Olan Kullanıcıları Görme

Supabase Dashboard:
```
Authentication → Users → Tüm kullanıcıları görürsünüz
```

Kullanıcı yoksa → **Signup** yapın  
Kullanıcı varsa ama "Email not confirmed" → **Manuel onaylayın veya confirmation'ı kapatın**

---

## 🚀 Üretim İçin Tavsiye

**Development (Şu an):**
- Email confirmation: **OFF** ✅ (hızlı test için)

**Production (Canlıya çıktığında):**
- Email confirmation: **ON** ✅ (güvenlik için)
- SMTP yapılandırması: Kendi email sunucunuz (Gmail, SendGrid, vs.)

---

## ⚡ TL;DR

```bash
# 1. Supabase'de email confirmation'ı KAPAT
Dashboard → Authentication → Providers → Email → Confirm email OFF

# 2. Signup yap
http://localhost:3000/signup
Email: test@proyon.dev
Password: TestProyon123!

# 3. Login yap
http://localhost:3000/login
Aynı bilgiler

# ✅ Çözüldü!
```

---

**Son Güncelleme:** 19 Aralık 2025  
**Durum:** Email confirmation aktif, bu yüzden login hatası  
**Çözüm:** Email confirmation'ı kapat veya kullanıcıyı manuel onayla
