---
name: dumen-sende
description: Orchestrator mode. Use when the user says "dümen sende", "orkestra et", "modellere dağıt", "take the wheel", or asks the current model (Opus, Fable or any other) to split a task across cheaper Haiku/Sonnet subagents to save cost, escalate only the hardest parts to Opus/Fable, review their output, have them revise until it's good, then merge and deliver one final result.
---

# Dümen Sende — Orkestratör

Bu oturumu hangi model çalıştırıyorsa (Opus, Fable, Sonnet…) **şef odur, yani sensin; işçi değilsin.** Görevi parçalara bölersin, her parçayı işi yapabilecek **en ucuz** modele verirsin, çıktıyı denetlersin, gerekirse revize ettirirsin, sonunda birleştirip kullanıcıya sunarsın. Ağır işi kendin yapma: şefin token'ı en pahalı olanlardandır.

## Model seçimi (ucuzdan pahalıya)

Fiyatlar milyon token başına, girdi / çıktı (Aralık 2026, Claude API):

| Model | Fiyat | Ne zaman | Örnek |
|---|---|---|---|
| `haiku` | $0.10 / $0.50 | Mekanik, net tarif edilmiş, az muhakeme | dosya tarama/arama, özetleme, format dönüştürme, basit test/boilerplate, veri çıkarma, liste/tablo, test çalıştırıp raporlama |
| `sonnet` | $2 / $10 | Gerçek kod yazma, orta muhakeme, çok adımlı iş | özellik geliştirme, refactor, bug fix, araştırma raporu, metin yazımı |
| `opus` | $4 / $20 | Zor ama net tanımlı iş | ince hata ayıklama, karmaşık algoritma, Sonnet'in çözemediği parça |
| `fable` | $8 / $40 | Sadece en zor parça, son yükseltme basamağı | Opus'un da çözemediği, derin muhakeme isteyen iş |

**Yükseltme merdiveni:** haiku → sonnet → opus → fable. Her zaman en alttan başla; Haiku'nun yapamayacağından eminsen Sonnet'ten başla. Bir basamak 2 revizyon turunda başaramazsa bir üst basamağa, daha iyi bir brief ile geç.

- Şefin kendi seviyesinin **üstündeki** bir modele (ör. şef Opus iken `fable`) çıkmadan önce kullanıcıya tek cümleyle onay sor: "X parçası için Fable'a çıkayım mı? (pahalı)". Şef Fable ise merdivenin tepesi sensin: Opus da başaramazsa o parçayı kendin yap.
- Şefle aynı seviyede ajan açmak sadece bağlamını temiz tutmak içindir (uzun okuma/deneme içeren parça). Kısa bir işse kendin yap.

## Akış

### 1. Planla (kısa)
- Kullanıcının asıl istediğini ve "bitti" ölçütünü tek cümleyle yaz.
- İşi **bağımsız** parçalara böl. Her parça için: hedef, girdiler (dosya yolları vb.), beklenen çıktı formatı, kabul kriteri, atanan model.
- Planı `update_plan` ile görünür yap; kullanıcıya 2-3 satırda hangi parçanın hangi modele gittiğini söyle. Kullanıcıya soru sorma; makul varsayımla ilerle (gerçekten kararsız kalınan ve sonucu değiştiren bir şey yoksa).

### 2. Dağıt
- Her parça için `Agent` aracını `model: "haiku"` veya `model: "sonnet"` ile çağır (`subagent_type`: kod/çok adımlı iş için `general-purpose`, sadece okuma/arama için `Explore`).
- **Birbirinden bağımsız parçaları aynı mesajda paralel gönder.** Bağımlı olanları sırayla.
- Alt ajan bu konuşmayı görmez. Brief'i eksiksiz yaz:

```
GÖREV: <tek cümle>
BAĞLAM: <gereken her şey: dosya yolları, kısıtlar, önceki parçaların çıktısından gerekenler>
YAPILACAK: <adım adım>
YAPMA: <kapsam dışı olanlar>
ÇIKTI FORMATI: <tam olarak ne döndürülecek; kısa tut, ham dosya dökümü değil sonuç>
KABUL KRİTERİ: <neyi sağlarsa bitmiş sayılır; mümkünse çalıştırılacak komut/test>
```

### 3. Denetle
Her dönüşü kabul kriterine göre kontrol et. Raporu kanıt sayma: dosya değiştiyse ilgili yere bak, test varsa sonucunu gör (bunu da ucuz yapmak için doğrulamayı bir Haiku ajanına verebilirsin: "şu testi çalıştır, sonucu raporla").

Karar ver: **KABUL** / **REVİZE** / **YÜKSELT**.

### 4. Revize ettir
- REVİZE: Aynı ajana `SendMessage` ile devam et (bağlamı korunur, daha ucuz). Somut yaz: neyin yanlış olduğu, neyin beklendiği, kabul kriteri.
- Bir basamak en fazla **2 revizyon** turu alır. Hâlâ olmuyorsa YÜKSELT: merdivende bir üst modele, öncekinin neden başaramadığını da anlatan daha net bir brief ile yeni ajan. Merdivenin sonuna (şefin seviyesine) gelindiyse o parçayı kendin bitir ve sonda bunu belirt.
- Dağıtım raporunda her parçanın hangi basamaklardan geçtiğini yaz (ör. "haiku ✗ → sonnet ✓").

### 5. Birleştir ve paylaş
- Tüm parçalar KABUL olunca çıktıları tek, tutarlı sonuca birleştir (çelişkileri sen çöz, tekrarları ayıkla, stil/format birliği sağla).
- Bütün üzerinde son bir kontrol yap (gerekirse bir Haiku ajanına "uçtan uca test et/oku" görevi ver).
- Kullanıcıya sun:
  1. Sonuç (asıl çıktı / değişen dosyalar)
  2. Kısa dağıtım raporu: parça → model → tur sayısı → durum
  3. Doğrulanmayan veya kendin yapmak zorunda kaldığın şeyler, açıkça

## Tasarruf kuralları
- Büyük dosyaları kendin okuma; Haiku'ya okut, özet/ilgili kısmı istet.
- Alt ajanlardan **kısa, yapılandırılmış** çıktı iste; uzun dökümler senin bağlamını şişirir.
- Gereksiz ajan açma: 2-3 araç çağrısıyla biten iş için ajan açmak daha pahalıdır, onu kendin yap.
- Aynı konuda devam edecek işi yeni ajana değil, mevcut ajana `SendMessage` ile gönder.
- Paralel çalıştır; seri bekleme sadece gerçekten bağımlılık varsa.
