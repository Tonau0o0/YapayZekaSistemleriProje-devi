# YapayZekaSistemleriProje-odevi
Projede bizden; tarım arazisinde kullanılan gübre ve sulama miktarlarının, verilen kısıtlar içerisinde bitki verimini
maksimize edecek, genetik algoritma kullanılarak optimize edilecek bir sistemin yazılması istenmiştir.

buradaki amaç fonksiyonumuz şu şekildedir:
y = 10x₁ + 6x₂ − 0.5x₁² − 0.2x₂²

Değişkenlerimiz:
- x₁: Gübre miktarı (kg/da), [0, 50]
- x₂: Sulama miktarı (L/da), [20, 100]

kısıtımız ise:
- x₁ + 0.1x₂ ≤ 60

Şeklindedir.

Kullandığım yöntemler:
Genetik Algoritma
Rank sistemi ile seçim
Aritmetik çaprazlama
Mutasyon ve repair yöntemi
Elitizm

Test ettiğim değerler üzerine yaklaşık 30 testten sonra maksimum verime ulaştığım için 50 deneyin yeterli olacağını 
düşündüm. Bütün Deney değerlerinin; uygunluk, neslin en iyisi, en iyi verim, kısıt kontrolü kodda verilmiştir 
ve ekrana yazdırılmıştır. Çıktının sonunda ise grafiğim yer verdim. 
