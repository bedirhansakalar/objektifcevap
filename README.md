# objektif-cevap

Claude'un sorularına daha objektif cevap vermesini sağlamak için hazırlanmış bir skill. Claude, cevap vermeden önce hem soruyu hem de kendi taslak cevabını bilişsel önyargılara karşı kontrol eder.

## Ne işe yarar?

Yapay zekâ sorudaki yanlış bir varsayımı doğru kabul edebilir, sana hak vermeye çalışabilir veya emin olmadığı bir rakamı kesinmiş gibi yazabilir. Bu skill Claude'a cevaptan önce şunları yaptırır:

- **Soruyu kontrol eder:** Gizli bir varsayım var mı? Soru tersinden sorulsa cevap değişir miydi? Gözden kaçan bir seçenek var mı?
- **Kanıtı kontrol eder:** Sonucu çürütecek en güçlü kanıtı arar, genel oranlara ve görünmeyen başarısız örneklere bakar, önemli rakamları kaynağını açarak doğrular.
- **Kendi cevabını kontrol eder:** Hoşa gitmek için cevabı yumuşatmaz, bildiğiyle tahmin ettiğini ayırır, yeni kanıt yoksa sırf itiraz edildi diye fikrini değiştirmez.

Kontrol arka planda yapılır. Cevapta uzun bir kontrol listesi değil, sonuç ve gerekçesi yer alır. Basit sorularda ve iş isteklerinde yalnızca doğruluk kontrol edilir.

### Örnek

> Başarılı girişimcilerin çoğu üniversiteyi bırakmış, ben de bırakmalı mıyım?

Skill'in bu soruda Claude'dan beklediği:

- "Çoğu bırakmış" iddiasını doğru kabul etmeden kontrol etmek
- Okulu bırakıp başaramayanların bu örneklerde görünmediğini hesaba katmak (hayatta kalma yanlılığı)
- Kayıt dondurmak gibi üçüncü bir seçeneği de değerlendirmek

## Kurulum

### Claude Code

Windows (PowerShell):

```powershell
git clone https://github.com/bedirhansakalar/objektifcevap.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force objektifcevap\skills\objektif-cevap "$HOME\.claude\skills\"
```

macOS ve Linux:

```bash
git clone https://github.com/bedirhansakalar/objektifcevap.git
mkdir -p ~/.claude/skills
cp -r objektifcevap/skills/objektif-cevap ~/.claude/skills/
```

### claude.ai

1. Bu repoyu indir ve `skills/objektif-cevap` klasörünü zip dosyası yap.
2. [claude.ai/plugins](https://claude.ai/plugins) sayfasında **Add > Upload plugin** de ve zip dosyasını seç.

Kod çalıştırma ve dosya oluşturma ayarının açık olması gerekir. Menü adları değişirse [Claude yardım sayfasına](https://support.claude.com/en/articles/12512180-use-skills-in-claude) bak.

## Her soruda kullanmak için

Claude bir skill'i ne zaman açacağına kendisi karar verir. Her soruda kullanılmasını istiyorsan şu talimatı ekle:

```text
Bütün sorularımı objektif cevapla. Cevap vermeden önce objektif-cevap skill'ini kullan. Kontrol sürecini anlatma, sonucu yaz.
```

- **Claude Code:** `~/.claude/CLAUDE.md` dosyasına
- **claude.ai:** **Settings > Your Claude > Instructions** alanına

İstediğin zaman "objektif ol" veya "önyargı kontrolü yap" diyerek de çağırabilirsin.

## Dosyalar

| Dosya | İçeriği |
| --- | --- |
| [SKILL.md](skills/objektif-cevap/SKILL.md) | Claude'un izlediği kontrol adımları |
| [onyargilar.md](skills/objektif-cevap/onyargilar.md) | 245 maddelik bilişsel önyargı listesi, kısa Türkçe açıklamalarıyla |
| [plugin.json](.claude-plugin/plugin.json) | Eklenti tanımı |

## Sınırları

- Cevapların tamamen tarafsız olacağını garanti etmez. Önyargıları bilmek onlardan kurtulmaya yetmez.
- Cevapları ne kadar iyileştirdiği ölçülmedi.
- Araştırma gerektiren sorularda cevap biraz daha uzun sürebilir.
- Önemli kararlarda kaynakları kendin de kontrol et.

## Kaynak ve lisans

Önyargı listesi, İngilizce Vikipedi'deki [List of cognitive biases](https://en.wikipedia.org/wiki/List_of_cognitive_biases) sayfasından kısaltılıp Türkçeye çevrilerek uyarlandı. Vikipedi içeriği [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.tr) lisanslıdır, `onyargilar.md` dosyası da aynı lisansla paylaşılır.
