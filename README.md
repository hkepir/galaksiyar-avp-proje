# Galaksiyar

Galaksiyar, C ile geliştirilmiş metin tabanlı bir galaksiler arası macera oyunudur. Oyuncu kendi kahramanını oluşturur; farklı bölgeleri keşfeder, görevleri tamamlar, uzaylı korsanlarla savaşır ve karakterinin ihtiyaçları ile becerilerini yönetir.

Proje, Bursa Teknik Üniversitesi Bilgisayar Mühendisliği Bölümü **Algoritmalar ve Programlama** dersi kapsamında hazırlanmıştır.

## Özellikler

- İsim ve element seçerek karakter oluşturma
- Sağlık, can, tokluk, uyku, temizlik, deneyim, seviye ve altın yönetimi
- Güç, çeviklik, dayanıklılık, karizma ve toplama becerileri
- Dünya, Lumoria Galaxy, Uzay Panayırı, Floria Galaxy ve Tropika Galaxy bölgeleri
- Hazine arama, keşif görevleri ve uzaylı korsanlarla sıra tabanlı savaş
- Yiyecek, içecek, ekipman, kıyafet ve aksesuar alışverişi
- Element değiştirme ve gösteri yaparak altın kazanma
- Rastgele ödül, başarı ve eşya bulma mekanikleri
- Deneyim kazanma, seviye atlama ve beceri puanı dağıtma

## Gereksinimler

- C11 destekli bir C derleyicisi
  - GCC veya MinGW-w64
  - Clang
- Terminal veya komut istemi

Proje yalnızca C standart kütüphanelerini kullanır; ek bir bağımlılık kurulması gerekmez.

## Derleme ve Çalıştırma

Önce projeyi bilgisayarınıza indirin ve proje klasörüne geçin.

### Windows

GCC veya MinGW `PATH` değişkenine ekliyse:

```powershell
gcc -std=c11 -O2 -Wall -Wextra -o galaksiyar.exe AvpProjeKodHkMy.c
.\galaksiyar.exe
```

Code::Blocks ile gelen MinGW kullanılacaksa derleyicinin tam yolu da verilebilir:

```powershell
& "C:\Program Files\CodeBlocks\MinGW\bin\gcc.exe" -std=c11 -O2 -Wall -Wextra -o galaksiyar.exe AvpProjeKodHkMy.c
.\galaksiyar.exe
```

### Linux ve macOS

```bash
gcc -std=c11 -O2 -Wall -Wextra -o galaksiyar AvpProjeKodHkMy.c
./galaksiyar
```

Clang kullanıyorsanız komutlardaki `gcc` yerine `clang` yazabilirsiniz.

## Nasıl Oynanır?

1. Oyunu başlatmayı onaylayın.
2. Kahramanınızın adını ve kullanacağı elementi girin.
3. Ana menüde yapmak istediğiniz işlemin numarasını yazıp `Enter` tuşuna basın.
4. Görevlerden ve gösterilerden altın ile deneyim kazanın.
5. Yiyecek, içecek, dinlenme ve şifa seçenekleriyle karakterinizin değerlerini dengede tutun.
6. Deneyiminiz 100'e ulaştığında seviye atlayarak beş beceri puanı dağıtın.

Ana menü seçenekleri:

1. Dünya'ya git
2. Lumoria Galaxy'ye git
3. Uzay Panayırı'na git
4. Maceraya çık
5. Seviye atla
6. Karakter durumunu göster
7. Oyundan çık

Her ana menü turunun sonunda tokluk ve uyku değerleri azalır. Bu değerlerin sıfıra düşmesi sağlığı azaltır; can veya sağlık sıfıra ulaştığında oyun sona erer.

## Oyun Bölgeleri

### Dünya

Element kullanma, okyanusa dalma ve bulutların üzerinde uyuma gibi temel eylemler burada yapılır.

### Lumoria Galaxy

Şifa istasyonunda karakter değerleri yenilenebilir. Altın karşılığında silah, zırh veya toplama becerisi geliştirmesi satın alınabilir.

### Uzay Panayırı

Yiyecek ve içecek satın alınabilir, element gösterisiyle altın ve deneyim kazanılabilir, element değiştirilebilir ve kozmetik ürünler alınabilir.

### Macera Alanı

Oyuncu hazine arayabilir, farklı zorluklardaki keşif görevlerine katılabilir veya uzaylı korsanlarla savaşabilir. Floria Galaxy'de şifalı bitki ve kuantum enerjisi, Tropika Galaxy'de ise tropik meyve aranabilir.

## Karakter Sistemi

Karakterin temel değerleri `Karakter` yapısında tutulur:

| Grup | Değerler |
| --- | --- |
| Kimlik | İsim, element |
| Temel durum | Sağlık, can, tokluk, uyku, temizlik |
| İlerleme | Deneyim, seviye, altın |
| Beceriler | Güç, çeviklik, dayanıklılık, karizma, toplama |

Temel durum değerleri çoğunlukla 0-100, beceriler ise 0-25 aralığında sınırlandırılır. Karakter oyuna 1. seviyede ve 10 altınla başlar.

## Proje Yapısı

```text
.
├── AvpProjeKodHkMy.c   # Oyunun kaynak kodu
├── ProjeRaporu.docx    # Projenin teknik raporu
└── README.md           # Kurulum ve kullanım bilgileri
```

## Bilinen Sınırlamalar

- Oyun yalnızca terminalde çalışır; grafik ve ses içermez.
- Ana menüde sayı dışı girişler kontrol edilir ancak bazı alt menülerde geçersiz metin girişi beklenmeyen davranışlara yol açabilir.
- Oyunun durumu dosyaya kaydedilmez; program kapandığında ilerleme kaybolur.
- Açılış metnindeki harf harf yazdırma gecikmesi işlemci hızına göre farklı sürebilir.

## Geliştiriciler

- Hilal Kepir
- Madina Yusupova

## Kaynaklar

Proje geliştirilirken aşağıdaki kaynaklardan yararlanılmıştır:

- [GeeksforGeeks — Structures in C](https://www.geeksforgeeks.org/structures-c/)
- [GeeksforGeeks — Time Delay in C](https://www.geeksforgeeks.org/time-delay-c/)
- Paul Deitel ve Harvey Deitel, *C How to Program*
- Nergiz Ercil Çağıltay ve diğerleri, *C Dersi: Programlamaya Giriş*
