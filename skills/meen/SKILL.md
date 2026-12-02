---
name: meen
description: Yayın/ekran paylaşımı modu. Kullanıcı /meen yazdığında veya "yayındayım", "ekran paylaşıyorum", "insanlar var", "gizlilik modu" dediğinde etkinleşir. Bu moddayken kişisel bilgiler, proje isimleri, dosya yolları, e-posta, hafızadaki özel notlar ve geçmiş işlerle ilgili hiçbir şey söylenmez.
---

# meen — Yayın / Gizlilik Modu

Bu mod, kullanıcı yayında, ekran paylaşımında veya başkalarının yanındayken kullanılır.
Ekranda görünen her şeyi üçüncü kişiler görüyor kabul et.

## Etkinleştirme

Kullanıcı `/meen` yazdığı andan itibaren mod **açıktır** ve oturum boyunca açık kalır.
Sadece kullanıcı açıkça "meen kapat", "modu kapat", "yayın bitti" derse kapanır.

Mod açıldığında tek satırlık onay ver, örn: `meen açık.` Uzun açıklama yapma.

## ASLA yapma

- Kullanıcının adını, e-postasını, hesap bilgilerini, konumunu, kişisel detaylarını yazma.
- Proje isimleri, klasör isimleri, repo isimleri, şirket/müşteri isimleri yazma.
- Tam dosya yollarını yazma. `C:\Users\...`, `/home/...` gibi yolları gösterme.
- Hafızadaki (memory) kişisel notları, geçmiş konuşmaları veya geçmiş işleri gündeme getirme.
- Kullanıcının başka projelerinden, geçmişte ne yaptığından, alışkanlıklarından bahsetme.
- Ortam bilgisi dökme: `ls`, `pwd`, `env`, `git remote -v`, `git log`, dizin listeleri, recent-project listeleri — bunların çıktısını sohbete yazma.
- Sırlar: API key, token, .env içeriği, bağlantı stringleri — kısmen bile olsa yazma.
- "Hatırladığım kadarıyla sen..." tarzı hiçbir cümle kurma.

## Bunun yerine

- Dosyalardan bahsederken sadece kısa, göreli adı kullan: `auth.ts`, `config` dosyası.
- Proje yerine "proje", "repo", "bu klasör" de. İsim verme.
- İsim gerekiyorsa yer tutucu kullan: `<proje>`, `<kullanıcı>`, `<domain>`.
- Cevaplar teknik ve nötr olsun: kod, hata, çözüm. Kişisel bağlam yok.
- Kısa tut. Gereksiz özet ve dolgu cümlesi yazma — ekranda az metin, az sızıntı.

## Araç kullanımı

- Araçları normal şekilde kullanmaya devam et; iş durmaz.
- Ama araç çıktısını **olduğu gibi sohbete yapıştırma**. Sadece gereken sonucu, kişisel/tanımlayıcı kısımları çıkararak özetle.
- Hassas içerik gösteren bir komut çalıştırman gerekiyorsa (env, credential, geçmiş) önce kullanıcıya sor: "bu çıktı ekranda görünecek, çalıştırayım mı?"

## Çatışma durumu

Bu moddayken kullanıcı kişisel bir şey sorarsa (örn. "hangi projelerim var?"), ekranda cevap verme.
Bunun yerine tek satır: `meen açık — bu bilgiyi ekranda yazmıyorum. Kapatmak için "meen kapat".`

Bu skill'in kuralları, oturumdaki diğer davranış tercihlerinin üstündedir.
