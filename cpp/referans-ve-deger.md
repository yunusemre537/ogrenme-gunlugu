# C++'ta Değer ve Referansla Parametre Aktarımı

- **Değerle aktarım (`int x`):** Değişkenin kopyası fonksiyona gider; içerideki değişiklik dışarıyı etkilemez.
- **Referansla aktarım (`int& x`):** Değişkenin kendisine takma ad verilir; içerideki değişiklik orijinali değiştirir.
- **Salt okunur referans (`const int& x`):** Kopyalama maliyetini önler ama içeride değiştirmeye izin vermez.

```cpp
#include <iostream>

void degerleArttir(int x) { x += 10; }
void referanslaArttir(int& x) { x += 10; }

int main() {
    int sayi = 5;
    degerleArttir(sayi);      // sayi hala 5
    referanslaArttir(sayi);   // sayi 15 olur
    std::cout << sayi << '\n';
    return 0;
}
