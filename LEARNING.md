# Öğrenme Rehberi

Bu proje, HTML ve CSS temellerini gerçek bir sayfa üzerinde denemek için hazırlandı. Proje örnekleri öğrenme çalışmalarıdır; profesyonel deneyim iddiası değildir.

## Dosyalar ne işe yarıyor?

- `index.html`: Sayfanın içeriği ve HTML5 semantik yapısı. `header`, `nav`, `main`, `section`, `article`, `form` ve `footer` içerik türlerini anlamlandırır.
- `scss/_variables.scss`: Renk, yazı tipi, genişlik ve köşe ölçüsü gibi tekrar kullanılabilir değerler.
- `scss/_mixins.scss`: `@mixin` ile ortak stiller. `respond()` medya sorgusu üretir; `@include` ile kullanılır. `@if` / `@else if` koşulu, verilen ekran adına göre doğru genişliği seçer.
- `scss/_functions.scss`: `accent-for()` fonksiyonu `@return` ile bir renk döndürür. İçindeki `@if` / `@else`, seviye değerine göre renk seçer. `@while`, sayaç 3 olana dek yardımcı boşluk sınıfları oluşturur; sayaç her tur artırılır.
- `scss/_navbar.scss`: Marka, üst menü ve mobil menü düğmesinin stilleri.
- `scss/_components.scss`: Hero, kartlar, projeler, form ve footer bileşenleri. İç içe seçiciler ve `&` kullanımı burada görülebilir. `@for ... to` örneği son sayıyı dışarıda bırakır (1, 2, 3); `@for ... through` son sayıyı da dahil eder (1, 2, 3, 4).
- `scss/_responsive.scss`: Tablet ve telefon ölçülerinde düzen değişiklikleri; mixin'ler `@include` ile çağrılır.
- `scss/style.scss`: Ana Sass giriş dosyası. `@use` modülleri içe alır. `.learning-panel`, `@extend` ile kartın ortak kurallarını paylaşır.
- `css/style.css`: Tarayıcının kullandığı stil dosyası. Bu çalışma ortamında npm ağı erişilemediği için hemen görüntülenebilsin diye elle yazılmış CSS yedeğidir; Sass kurulduktan sonra `npm run sass:build` ile gerçek derlenmiş CSS çıktısı olarak yenilenir. Kaynağı değiştirmek için `scss/` dosyalarını düzenle.
- `assets/favicon.svg`: Sekme simgesi.
- `package.json`: Sass bağımlılığı ile `sass:build`, `sass:watch`, `build` komutları.
- `.gitignore`: Git'in `node_modules/`, `.env`, `.DS_Store` ve oluşturulabilecek demo GIF'i izlememesini sağlar.
- `README.md`: İngilizce proje tanıtımı ve kurulum adımları.

### SCSS sözdizimi kısa örnekleri

```scss
$accent: #a78bfa;                         // variable
.card { color: $accent; }                 // nesting ve variable
.card { &:hover { transform: translateY(-3px); } } // & = .card:hover
@mixin rounded { border-radius: 12px; }   // mixin tanımı
.card { @include rounded; }               // include
@function gap-size($n) { @return $n * 8px; } // function + return
@if $n > 2 { color: white; } @else { color: gray; } // koşul
@for $n from 1 to 4 { /* 1, 2, 3 */ }
@for $n from 1 through 4 { /* 1, 2, 3, 4 */ }
@each $name in alpha, beta { .#{$name} { display: block; } }
@while $n < 4 { $n: $n + 1; }
%shared { padding: 1rem; }                // extend için placeholder örneği
```

`@each` örneği `_components.scss` içinde renk haritasından `.tag--html`, `.tag--css` ve `.tag--exploring` sınıflarını üretir. Bunlar etiketlere ince bir renkli çerçeve ekler. Yeni etiket rengi eklemek için haritaya yeni bir ad ve renk çifti koy:

```scss
@each $name, $tone in (html: $purple, css: $purple-bright, exploring: #75dec0) {
  .tag--#{$name} { border: 1px solid rgba($tone, .2); }
}
```

## Git komutları

```bash
git init                                  # Bu klasörde yerel depo başlatır
git status                                # Değişiklikleri gösterir
git add index.html scss css               # Belirli dosyaları staging alanına alır
git add .                                 # Tüm yeni/değişen dosyaları staging'e alır
git commit -m "Build portfolio page"     # Yerel geçmişe kayıt ekler
git log --oneline                         # Kısa commit geçmişini gösterir
```

GitHub'a gönderme için önce GitHub'da yeni bir depo açılır, sonra `git remote add origin <URL>` ile bağlanıp `git push -u origin main` çalıştırılır. Paylaşmadan önce içerikleri ve hedef depoyu kontrol et.

## 15 dakikalık mini görevler

1. **Renk değiştir (2 dk):** `_variables.scss` içindeki `$purple` değerini değiştir; Sass'ı derle.
2. **Kart metni (3 dk):** `index.html` içindeki Frontend açıklamasını kendi cümlenle değiştir.
3. **Yeni etiket (3 dk):** Bir `.tag-list` içine yeni bir `<span>` ekle; dar ekranda satırın nasıl kırıldığını gözle.
4. **Mobil ölçü (3 dk):** `_responsive.scss` dosyasında telefon breakpoint'ini 560px'ten 600px'e çıkar; derle ve pencereyi daralt.
5. **Form denemesi (4 dk):** Mesaj alanındaki `minlength="10"` değerini 20 yap; kısa mesajla form doğrulamasını dene.

Her görevden sonra `npm run sass:build` komutunu çalıştır (HTML değişikliğinde derleme gerekmez), sayfayı yenile ve `git status` ile hangi dosyaların değiştiğini kontrol et.
