# 🎛️ Dümen Sende

> Pahalı model şef olsun, işi ucuz modeller yapsın: görevi parçala, Haiku/Sonnet'e dağıt, denetle, gerekirse revize ettir, birleştirip tek sonuç sun.

Dümen Sende, bir Claude Code skill'idir. Oturumu çalıştıran model (Opus, Fable gibi) **şef** olur: işi parçalara böler, her parçayı işi yapabilecek en ucuz modele verir, çıktıyı kendisi denetler ve sonunda tek, tutarlı bir sonuç sunar.

## Neden?

- **Maliyet:** Ağır üretim işi Haiku ve Sonnet'e gider; pahalı model sadece planlama, denetleme ve birleştirme yapar.
- **Kademeli yükseltme:** Her parça en alttan başlar. Bir model iki revizyon turunda başaramazsa bir üst basamağa geçer.
- **Kalite kontrolü:** Alt ajanların raporu kanıt sayılmaz; şef dosyaya bakar, testi kendisi veya ucuz bir ajanla çalıştırır.
- **Şeffaflık:** Sonunda hangi parçanın hangi modelden, kaç turda geçtiğini gösteren bir dağıtım raporu verilir.

## Nasıl çalışır?

1. **Planla:** Asıl istek ve "bitti" ölçütü tek cümleyle yazılır; iş bağımsız parçalara bölünür.
2. **Dağıt:** Her parça `haiku` veya `sonnet` alt ajanına gider. Bağımsız parçalar paralel çalışır.
3. **Denetle:** Çıktı kabul kriterine göre kontrol edilir. Karar: **KABUL**, **REVİZE** veya **YÜKSELT**.
4. **Revize ettir:** REVİZE kararında aynı ajanla `SendMessage` üzerinden devam edilir. En fazla 2 tur; olmazsa bir üst modele geçilir.
5. **Birleştir ve sun:** Parçalar tutarlı hale getirilir, son kontrol yapılır, sonuç ve dağıtım raporu sunulur.

```mermaid
flowchart TD
    A["Şef: görevi ve bitti ölçütünü belirle"] --> B["Parçalara böl"]
    B --> C{"Parça ne kadar zor?"}
    C -->|"Mekanik iş"| D["Haiku"]
    C -->|"Kod, orta muhakeme"| E["Sonnet"]
    D --> F["Şef denetler"]
    E --> F
    F -->|"KABUL"| G["Birleştir"]
    F -->|"REVİZE (en fazla 2 tur)"| H["SendMessage ile düzelt"]
    H --> F
    F -->|"Başaramadı"| I["Bir üst basamak: Opus / Fable"]
    I --> F
    G --> J["Sonuç + dağıtım raporu"]
```

### Denetim kararları

- **KABUL:** Çıktı kabul kriterini karşılıyor; parça tamamlandı.
- **REVİZE:** Hata var ama düzeltilebilir. Aynı ajana somut geri bildirim gönderilir.
- **YÜKSELT:** İki revizyon turunda da olmadı. Bir üst modele, neyin neden tutmadığını anlatan daha net bir brief ile geçilir.

Şef, alt ajanın raporunu tek başına kanıt saymaz: değişen dosyaya bakar, testi çalıştırır ya da doğrulamayı ucuz bir ajana verir.

## Model merdiveni

Fiyatlar milyon token başına girdi / çıktı olarak verilmiştir (Aralık 2026, Claude API).

| Model | Fiyat (girdi / çıktı) | Ne için kullanılır |
|---|---|---|
| `haiku` | $0.10 / $0.50 | Tarama, özetleme, format dönüştürme, basit test ve boilerplate, liste/tablo çıkarma |
| `sonnet` | $2 / $10 | Gerçek kod yazma, refactor, bug fix, araştırma raporu, metin yazımı |
| `opus` | $4 / $20 | İnce hata ayıklama, karmaşık algoritma, Sonnet'in çözemediği parça |
| `fable` | $8 / $40 | Yalnızca en zor parça; Opus'un da çözemediği derin muhakeme işi |

Merdiven: **haiku → sonnet → opus → fable**. Şefin seviyesinin üstüne çıkmadan önce kullanıcıya onay sorulur.

## Kurulum

Repoyu indirip `SKILL.md` dosyasını Claude Code skill klasörüne kopyalayın.

**Windows (PowerShell):**

```powershell
git clone https://github.com/Ahmet-Yagiz-Devravut/dumen-sende
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills\dumen-sende" | Out-Null
Copy-Item .\dumen-sende\SKILL.md "$HOME\.claude\skills\dumen-sende\SKILL.md"
```

**macOS / Linux:**

```bash
git clone https://github.com/Ahmet-Yagiz-Devravut/dumen-sende
mkdir -p ~/.claude/skills/dumen-sende
cp dumen-sende/SKILL.md ~/.claude/skills/dumen-sende/SKILL.md
```

Kurulumdan sonra Claude Code oturumunu yeniden başlatın.

## Kullanım

Skill'i şu ifadelerden biriyle çağırabilirsiniz: `dümen sende`, `orkestra et`, `modellere dağıt`, `take the wheel` veya doğrudan `/dumen-sende`.

Örnek istem:

```text
Dümen sende: Türkçe metinlerdeki kelime frekansını bulan bir komut satırı aracı yaz.
Stopword listesi, birim testleri ve kısa bir README olsun. Sonucu birleştirip sun.
```

Skill çalıştığında kullanıcıya sonuçta şunlar sunulur:

1. **Sonuç:** Asıl çıktı veya değişen dosyalar.
2. **Dağıtım raporu:** Parça → model → tur sayısı → durum.
3. **Doğrulanmayan işler:** Şefin kendisinin yapmak zorunda kaldığı ya da doğrulayamadığı kısımlar, açıkça belirtilir.

Pahalı bir modele (şefin üstündeki bir basamağa) çıkmadan önce tek cümlelik onay sorulur. Bu soru, kullanıcının maliyet kontrolünü elinde tutması içindir.

## Örnek çalışma

Gerçek bir denemede, Türkçe kelime frekansı CLI aracı bu skill ile yaptırıldı:

| Parça | Model | Tur | Durum |
|---|---|---|---|
| Stopword listesi (90 kelime) ve örnek metin | Haiku | 1 | ✅ Kabul |
| `kelime_analiz.py` ve 13 unittest | Sonnet | 1 | ✅ Kabul |
| README | Haiku (aynı ajan, `SendMessage` ile devam) | 1 | ✅ Kabul |

İlk iki parça paralel çalıştı. Şef, Sonnet'in testlerini kendisi tekrar çalıştırdı: 13/13 geçti. Bu denemede revizyon ve yükseltme yolu tetiklenmedi.

## Sınırlamalar

- Alt ajan tetikleme mekanizması Claude Code'a özgüdür; başka araçlarda aynı şekilde çalışmayabilir.
- Fiyatlar değişebilir; yukarıdaki tablo Aralık 2026 tarihlidir.
- Abonelik kullanıyorsanız maliyet dolar olarak değil, kullanım limitinizin azalması olarak yansır.
- Revizyon ve yükseltme yolu henüz gerçek bir işte denenmedi; yalnızca kabul akışı doğrulandı.
- Parçalar birbirine bağlıysa paralel çalıştırma kazancı azalır; bu durumda işler sırayla yapılır.
- Ucuz modelin ürettiği çıktı, şefin denetim kalitesine bağlıdır; denetim atlanırsa kalite garanti edilmez.

## Ne zaman kullanılmalı, ne zaman kullanılmamalı?

**Uygun olanlar:** Birbirinden bağımsız parçalara bölünebilen, birden fazla dosya ya da adımdan oluşan işler; mekanik işin büyük kısmının ucuz modele bırakılabileceği durumlar.

**Uygun olmayanlar:** Tek dosyalık küçük değişiklikler, 2-3 araç çağrısıyla biten işler ve her adımı birbirine bağlı olan işler. Bunlar için alt ajan açmak, işi kendi başına yapmaktan daha pahalıya gelir.

## Lisans

MIT
