# skills

Claude Code için Türkçe skill'ler. *Turkish-language skills for Claude Code.*

| Skill | Komut | Ne yapar |
|---|---|---|
| [uyu](skills/uyu/SKILL.md) | `/uyu <iş> [bitince pc'yi kapat]` | Gece / uzakta modu. Ajan işi soru sormadan sonuna kadar götürür, push ve yayın gibi onay isteyen adımları bekletir, sabaha rapor bırakır. Mesajda açıkça istenirse iş bitince bilgisayarı 2 dakika gecikmeyle kapatır (`shutdown /a` ile iptal edilebilir). |
| [meen](skills/meen/SKILL.md) | `/meen` | Yayın / ekran paylaşımı modu. Açıkken ajan kişisel bilgi, proje adı, tam dosya yolu, e-posta, sır ve hafızadaki özel notları ekrana yazmaz. "meen kapat" ile kapanır. |

## Kurulum

`skills` CLI ile:

```bash
npx skills add pandakingpunc/skills
```

Ya da elle: istediğin skill klasörünü `~/.claude/skills/` altına kopyala.

```bash
git clone https://github.com/pandakingpunc/skills
cp -r skills/skills/uyu skills/skills/meen ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/pandakingpunc/skills
Copy-Item -Recurse skills\skills\uyu, skills\skills\meen "$env:USERPROFILE\.claude\skills\"
```

Claude Code'u yeniden başlat; komutlar `/uyu` ve `/meen` olarak görünür.

## Örnek

```
/uyu testleri düzelt, hepsi geçince yerelde commit at. işin bitince pc'yi kapat
```

```
/meen
```

## Notlar

- `/uyu` yalnız elle çağrılır (`disable-model-invocation: true`); ajan kendiliğinden gece moduna geçmez.
- Kapatma yalnız mesajda açıkça istenirse yapılır. "Belki", "gerekirse" gibi ifadeler kapatma sayılmaz.
- `/meen` bir davranış talimatıdır, teknik bir filtre değildir. Araç çıktıları (terminal, dosya önizlemesi) yine ekranda görünebilir.

## Lisans

MIT
