# Katkı Rehberi

Bu depoya katkıda bulunmak istediğiniz için teşekkürler! Yeni bir not, kaynak ya da belge ekleyebilir, mevcut belgelerdeki hataları düzeltebilirsiniz.

## Hata bildirmek

Bir belgede yanlış bilgi, yazım hatası ya da bozuk bir görünüm fark ederseniz bir **issue** açın. Şunları belirtmeniz yeterli:

- Dosya yolu ve sayfa/slayt numarası (ör. `year-1/fall/algorithm-design/Lesson 3.pdf`, sayfa 7)
- Hatanın ne olduğu ve doğrusu
- Mümkünse doğruyu gösteren bir kaynak

## Yeni içerik eklemek (Pull Request)

1. Depoyu **fork**layın ve yeni bir dal açın (ör. `add/year-2-fall-lesson-6`).
2. Dosyanızı doğru klasöre koyun: `year-N/fall|spring/<ders-adi>/<dosya>`
   - Yeni bir ders ekliyorsanız klasör adını İngilizce, küçük harf ve tireli yazın (ör. `data-structures`).
   - Dosya adlarında klasördeki düzeni izleyin (ör. `Lesson 6.pdf`, `Summary.docx`).
3. Değişikliklerinizi commitleyin ve bir **Pull Request** açın.
4. PR açıklaması aşağıdaki taslakla otomatik dolar; alanları doldurup kontrol listesini işaretleyin.

### PR taslağı

```markdown
## Eklenen / değiştirilen içerik

- **Yıl:** year-2
- **Dönem:** fall
- **Ders:** nature-of-science-and-critical-thinking
- **Dosya(lar):** Lesson 6.pptx
- **Değişiklik türü:** yeni not

## Açıklama

Bilimsel Devrim konusunu (Kopernik, Kepler, Galileo) anlatan 6. ders notu.

## Kaynaklar

[1] Görsel: "Galileo Galilei.jpg", J. Sustermans, Kamu Malı, https://commons.wikimedia.org/...

## Kontrol listesi

- [x] İçerik özgün; başkasına ait belge kopyası yok.
- [x] Kurum veya kişi bilgisi yok.
- [x] Üst veriler temizlendi.
- [x] Kaynaklar [n] ile atıflandı ve Kaynakça'ya eklendi.
- [x] Görseller özgür lisanslı.
- [x] Dosya doğru klasörde ve doğru adlandırıldı.
- [x] Katkım CC BY-NC-SA 4.0 ile yayımlanabilir.
```

## İçerik kuralları

Katkıların kabul edilmesi için şu kurallara uyulmalıdır:

- **Özgünlük:** İçerik kendi cümlelerinizle hazırlanmalı. Öğretim elemanlarına ait sunumlar, ders kitapları, PDF'ler veya başka kişilerin notları **olduğu gibi eklenmez**.
- **Gizlilik:** Üniversite, fakülte, bölüm adı, logo, ders kodu, öğretim elemanı ya da öğrenci adı, e-posta gibi bilgiler yer almaz. Örneklerde genel, kurgusal adlar kullanın. Dosyanın yazar bilgisini (üst veri) silin.
- **Atıf:** Dış bir kaynaktan bilgi, kısa alıntı ya da görsel kullanıyorsanız metinde **[n]** ile atıf yapın ve belgenin sonuna bir **Kaynakça** sayfası ekleyin (yazar, lisans, bağlantı).
- **Görseller:** Yalnızca özgür lisanslı görseller (ör. Wikimedia Commons) ya da kendi çizdiğiniz şemalar kullanılır.
- **Doğruluk:** Bir hatayı düzeltiyorsanız belgede kısa bir **“Düzeltme”** notuyla neyin neden değiştiğini belirtin.
- **Biçim:** Okuma notları için PDF, düzenlenebilir sunumlar için PPTX, doldurulabilir alıştırmalar için DOCX tercih edin. Dersin dili Türkçeyse belge Türkçe, İngilizceyse İngilizce olmalıdır.

## Lisans

Katkıda bulunarak eklediğiniz içeriğin depo lisansı olan [CC BY-NC-SA 4.0](LICENSE) ile yayımlanmasını kabul etmiş olursunuz.
