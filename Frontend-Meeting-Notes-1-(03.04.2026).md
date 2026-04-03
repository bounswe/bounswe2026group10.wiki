# 📋 Toplantı Notları — 3 Nisan 2026
 
---
 
## 🎨 FRONTEND
 
### Discovery Page (Keşfet Sayfası)
- Arama kısmında **genre + variety** birlikte görünecek (direkt recipe listesi çıkmayacak)
- Bir variety'ye tıklandığında:
  - Önce o yemeğe ait **cultural recipe** gösterilecek
  - Altında diğer cultural recipe'ler listelenecek
 
### Home Page (Ana Sayfa)
- Genre'lar listelenecek
- **"Community Picks"** bölümü olacak → puanı en yüksek tarifler burada gösterilecek
 
### Create Recipe Page (Tarif Oluşturma Sayfası)
- **İlk sayfa:** Free text ve voice recipe girme seçenekleri olacak
- "Description" alanı kaldırılacak → doğrudan recipe içeriği girilecek
- **Genre** ve **variety** alanları zorunlu olacak
- Malzeme ekleme:
  - Sadece mevcut malzemeleri seçme özelliği
  - Eksik malzemeleri ekleme özelliği
  - **Unit** ve **tool** verileri backend'den çekilecek
- Adımlarda (steps) **timestamp** girilecek
  - Video yüklendiyse timestamp istenmeyecek
- **Çoklu dil desteği (TR/EN):**
  - Örnek: Ayşe Teyze Türkçe tarif girecek → Hans o tarifi İngilizce olarak okuyabilecek
 
---
 
## ⚙️ BACKEND
 
### Recipe CRUD
- Create recipe sırasında **timestamp** ekleme desteği sağlanacak
- Recipe'leri **variety bazında** çekebilme endpoint'i gerekiyor
- Recipe **filtreleme**: variety ile çekme işlevi
 
### Veri Modeli / API
- **Unit** ve **tool** verileri için endpoint gerekli (frontend'e serve edilecek)
- Genre ve variety bilgisi recipe'ye zorunlu alan olarak eklenecek
 
### Çoklu Dil Desteği (i18n)
- Tarifler **Türkçe ve İngilizce** tam dil desteğine sahip olacak
- Kullanıcı kendi dilinde tarif oluşturacak, diğer kullanıcılar kendi dillerinde okuyabilecek
- Akış: Ayşe recipe yaratacak → Hans bu recipe'ye bakacak (farklı dilde)
 
### Search & Discovery
- Search endpoint'i **genre + variety** bazında çalışacak
- Community picks için **en yüksek puanlı** tarifleri dönen endpoint gerekli
 
---
 
## ✅ Özet Aksiyon Listesi
 
| # | Görev | Taraf | Öncelik |
|---|-------|-------|---------|
| 1 | Discovery page'de genre + variety arama UI'ı | Frontend | Yüksek |
| 2 | Variety tıklanınca cultural recipe sıralama | Frontend | Yüksek |
| 3 | Home page'de genre listesi + community picks | Frontend | Yüksek |
| 4 | Create recipe: free text + voice input ilk sayfa | Frontend | Yüksek |
| 5 | Create recipe: genre & variety zorunlu alanlar | Frontend | Yüksek |
| 6 | Steps'e timestamp input ekleme (video yoksa) | Frontend | Orta |
| 7 | Unit & tool verilerini backend'den çekme | Frontend | Orta |
| 8 | Çoklu dil desteği UI (TR/EN) | Frontend | Yüksek |
| 9 | Recipe create endpoint'ine timestamp desteği | Backend | Yüksek |
| 10 | Variety bazında recipe çekme endpoint'i | Backend | Yüksek |
| 11 | Genre + variety search endpoint'i | Backend | Yüksek |
| 12 | Unit & tool verileri API endpoint'i | Backend | Orta |
| 13 | Tarif çoklu dil desteği (i18n) altyapısı | Backend | Yüksek |
| 14 | Community picks (en yüksek puan) endpoint'i | Backend | Orta |