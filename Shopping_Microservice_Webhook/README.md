# 🛍️ Shopping Microservice Webhook

Bu proje, **monolithic** bir Node.js uygulamasının **microservice mimarisine** dönüştürülmüş halidir.  
Amaç, servisleri birbirinden ayırarak yönetilebilir ve ölçeklenebilir bir yapı oluşturmaktır.

---

## 🚀 Servisler

- **Gateway:** Servisler arası geçişi yönetir (Proxy).
- **Customer:** Kullanıcı kayıt, login ve profil işlemleri.
- **Products:** Ürün ekleme, güncelleme ve listeleme.
- **Shopping:** Sepet ve sipariş işlemleri (Webhook desteğiyle).

---

## 🧩 Kullanılan Kütüphaneler

**Customer:**
bcrypt, cors, dotenv, express, jsonwebtoken, mongoose, uuid, winston

**Gateway:**
cors, dotenv, express, express-http-proxy

**Products & Shopping:**
axios, bcrypt, cors, dotenv, express, jsonwebtoken, mongoose, uuid, winston
