# MoodMovie 🎬

MoodMovie, kullanıcıların o anki ruh hallerine ve ayırabilecekleri zamana göre onlara en uygun filmleri öneren interaktif bir web uygulamasıdır. 

## 🌟 Özellikler

- **Duygu Durumu Seçimi:** Mutlu 😊, Üzgün 😔, Korku 😱 veya Heyecanlı ⚡ gibi ruh hallerine göre filtreleme yapabilme.
- **Zaman Filtresi:** İzleyicinin müsait olduğu süreye (dakika bazında) uygun uzunluktaki filmleri listeleme.
- **Adım Adım İlerleyen Arayüz (Stepper):** Kullanıcıyı yormayan, dinamik ve akıcı geçişler.

## 🛠️ Kullanılan Teknolojiler

- **HTML5:** Sayfa iskeleti ve anlamsal (semantic) etiketler.
- **CSS3:** Görsel hiyerarşi, gizleme/gösterme durumları (`hidden` class'ı) ve geçiş animasyonları (`style.css`).
- **JavaScript:** Uygulamanın mantığı, DOM manipülasyonu, kullanıcı seçimlerini tutma ve uygun filmleri getirme işlemleri (`script.js`).

## 🚀 Nasıl Çalışır?

Proje temelde 3 ana bölümden (section) oluşur ve JavaScript ile bu bölümler arası geçiş sağlanır:

1. **Ruh Hali Ekranı (`#step-mood`):** 
   Kullanıcı siteye girdiğinde ilk olarak "Nasıl Hissediyorsun?" sorusuyla karşılaşır. Seçilen emoji, DOM üzerinden `selectMood(duygu)` fonksiyonunu tetikler ve bir sonraki aşama görünür hale gelir.
2. **Süre Seçimi (`#step-time`):** 
   Ruh halini seçen kullanıcı, JavaScript tabanlı bir seçici (`#timePicker`) üzerinden film için ayırabileceği maksimum dakikayı belirler. "Filmleri Getir" butonuna basılmasıyla `showMovies()` fonksiyonu ateşlenir.
3. **Sonuç Ekranı (`#step-results`):** 
   Algoritma (veya API) tarafından filtrelenen öneriler, DOM üzerinde dinamik olarak yaratılıp `#movieRow` içerisine yerleştirilir. "Başa Dön" butonu ile sayfa yenilenerek döngü başa alınabilir.

## 💻 Kurulum ve Çalıştırma

Projeyi yerel ortamınızda denemek çok basittir:

1. Proje dosyalarını bilgisayarınıza indirin.
2. Klasör içindeki `index.html` dosyasını tarayıcınızda (Chrome, Safari vb.) açın.
3. Uygulama anında çalışmaya başlayacaktır.

> **Geliştirme Notu:** Bu önyüz (frontend) projesi; ilerleyen aşamalarda Python, Flask veya benzeri bir arka uç (backend) mimarisiyle birleştirilerek, filmleri bir veritabanından veya harici bir sinema API'sinden (örn: TMDB) dinamik olarak çekecek şekilde kolayca ölçeklenebilir.

## 🤝 Katkıda Bulunma

Eğer projeye katkı sağlamak (yeni duygu durumları, animasyonlar veya API bağlantısı eklemek) isterseniz *Pull Request* gönderebilirsiniz!
