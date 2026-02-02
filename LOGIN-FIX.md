# 🔧 Login Hatası Çözümü

## Sorun
```
Invalid login credentials
```

## Olası Nedenler:
1. ❌ Email confirmed değil
2. ❌ Şifre yanlış kaydedilmiş
3. ❌ Kullanıcı hiç oluşturulmamış
4. ❌ Profile eksik

## Çözüm Adımları:

### 1️⃣ Test Kullanıcısını Sıfırla

**SQL çalıştır:**
```
c:\Users\mcht\Desktop\proyon\supabase\reset-test-user.sql
```

Bu SQL:
- ✅ Test kullanıcısını kontrol eder
- ✅ Yoksa yeniden oluşturur (şifre: Test123456!)
- ✅ Email'i confirm eder
- ✅ Profile oluşturur

### 2️⃣ Alternatif: Yeni Kullanıcı Oluştur

**Signup sayfasından:**
```
http://localhost:3000/signup

Ad Soyad: Yeni Test
Email: test2@proyon.dev
Şifre: Test123456!
```

### 3️⃣ Email Confirmation'ı Kontrol Et

**Supabase Dashboard:**
```
Authentication → Providers → Email

"Enable email confirmations" → KAPALI olmalı ❌
```

Eğer AÇIK ise:
- Kapat
- Save
- Tüm kullanıcıları confirm et (reset-test-user.sql çalıştır)

---

## Test Et

### Yöntem 1: Test Kullanıcısı
```
Email: test@proyon.dev
Şifre: Test123456!
```

### Yöntem 2: Yeni Kullanıcı
```
Signup → Yeni hesap oluştur
```

---

## Başarı Kontrolü

✅ Login başarılı → Dashboard'a yönlendiriliyor  
✅ Çıkış yapınca login'e dönüyor  
✅ Signup çalışıyor  
✅ Manuel login çalışıyor

---

**SQL'i çalıştır ve sonucu bildir!** 🚀
