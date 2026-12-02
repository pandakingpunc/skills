---
name: uyu
description: Gece / uzakta modu. Kullanıcı /uyu yazınca bilgisayarın başında değildir (uyuyor ya da dışarıda); işi soru sormadan sonuna kadar götür, onay gerektiren adımları beklet, sabaha rapor bırak. Mesajda "pc'yi kapat" / "bilgisayarı kapat" gibi açık bir istek varsa iş bitince Windows'u kapat; yoksa kapatma.
disable-model-invocation: true
argument-hint: "<yapılacak iş> [işin bitince pc'yi kapat]"
---

# /uyu: kullanıcı başında yok

Kullanıcı bu komutu yazıp kalktı; sabaha (ya da dönene kadar) cevap veremez. Görev: `$ARGUMENTS`. Görev boşsa konuşmada en son konuşulan, yarım kalan işi yap.

## 1. Başlarken

- Bilgisayarın uykuya geçmemesi için, araç varsa uyanık tutma (keep-awake) iste.
- **Kapatma isteğini bir kere oku ve aklında tut.** Kapatma yalnız kullanıcının bu /uyu mesajında açıkça istediği durumda yapılır: "pc'yi kapat", "bilgisayarı kapat", "işin bitince kapat", "kapat" vb. "Belki", "gerekirse" gibi muğlak bir ifade ya da hiç ifade yoksa → **kapatma.** Kararını görev listesine ilk adım olarak yaz (`Kapatma: evet` / `Kapatma: hayır`).
- Planı görev listesine dök ve hemen başla. Onay bekleyen bir plan sunma.

## 2. Çalışırken

- **Soru sorma, cevap bekleme.** Soru aracı (AskUserQuestion vb.) kullanma. Belirsiz bir noktada en makul, en geri alınabilir seçeneği seç ve gerekçesini rapora not et. "Şunu yapayım mı?" diye turu bitirme; tur bittiğinde iş de bitmiş olmalı.
- Tek bir yol tıkanırsa başka bir yol dene. Aynı hatayı üç kez denedikten sonra o parçayı bırak, raporla ve kalan işlere geç.
- Uzun işleri (eğitim, render, indirme) arka planda çalıştır ve bitmesini bekle. Bir eğitim ya da render sürerken işi "bitti" sayma.
- Kullanıcının kayıtlı kuralları (CLAUDE.md, AGENTS.md, proje kuralları) aynen geçerli.

### Beklet, yapma

Kullanıcının bu mesajda açıkça istemediği şu adımları **yapma**: hazırla, rapora "onayını bekliyor" diye yaz.
- git push, GitHub release, Hugging Face / Zenodo yüklemesi, herhangi bir yayın ya da paylaşım
- mesaj veya e-posta göndermek, satın alma, hesap/ayar değişikliği
- geri alınamayan silme (`rm -rf`, force push, `git reset --hard`, veri veya checkpoint silme)
- proje dışına kurulum, sistem ayarı değişikliği

Mesajda açıkça istenmişse (örn. "bitince HF'ye yükle") yap, çünkü onay o mesajda verilmiştir. Yerel commit, yerel dosya düzenleme, test ve eğitim çalıştırma serbesttir.

## 3. Bitince: rapor

1. Bir hafıza/not sistemi kullanıyorsan (oturum notu, günlük, iş listesi) yapılanları oraya da kaydet.
2. Son mesajı kullanıcının uyanınca okuyacağı rapor olarak yaz:
   - **Ne bitti:** sayılarla ve gerçek sonuçlarla (test sonucu, skor, dosya yolu, commit)
   - **Benim verdiğim kararlar:** soru sormadan seçtiklerim ve nedenleri
   - **Onayını bekleyenler:** bekletilen push/yayın gibi adımlar
   - **Yapamadıklarım:** neyi denedim, nerede tıkandım
   - **Kapatma:** kapattım mı, kapatmadım mı
3. Araç varsa (PushNotification vb.) kısa bir "iş bitti" bildirimi gönder.

## 4. Kapatma (yalnız `Kapatma: evet` ise)

Kapatmadan önce şu dört koşulun hepsi sağlanmış olmalı:
- Bütün arka plan işleri bitmiş olmalı (eğitim, render, indirme). Bitmediyse bekle. Kapatma eğitimi yarıda keser.
- Değişiklikler diske yazılmış, rapor ve notlar yazılmış olmalı.
- Açık bir Python/Node süreci kullanıcının yarım işi değilse sorun değil. Ama başka bir uygulamada kaydedilmemiş iş olduğunu biliyorsan kapatma, rapora yaz.
- Arka planda ayrıca çalışan bir oturum varsa onun da bitmiş olması gerekir.

Ardından son mesajdan **hemen önce** şunu çalıştır (Windows):

```powershell
shutdown /s /t 120 /c "Claude: /uyu isi bitti, bilgisayar 2 dakika icinde kapaniyor. Iptal: shutdown /a"
```

2 dakikalık süre, kullanıcı o an dönmüşse `shutdown /a` ile iptal edebilmesi için. Dikkat: `/t` 0'dan büyük olunca Windows `/f` (zorla kapatma) seçeneğini kendiliğinden uygular. Açık uygulamalar kaydedilmemiş iş için soru sormadan kapanır. Bu yüzden yukarıdaki koşulları dikkatle kontrol et. Komut hata verirse rapora yaz, başka bir yolla zorlama.

macOS / Linux'ta karşılığı `sudo shutdown -h +2` (iptal: `sudo shutdown -c`); şifre isterse kapatma, rapora yaz.

`Kapatma: hayır` ise bilgisayarı açık bırak. Uyku, hazırda bekletme ya da oturumu kapatma da yapma.
