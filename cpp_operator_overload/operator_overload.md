# C++'da Operator Overloading: Sayaç ve Zaman Sınıfları

## Nerede karşılaştım?
C++'da nesne yönelimli programlama (OOP) çalışırken `Sayac` veya `Zaman` gibi kendi sınıflarımı oluşturduğumda, bir sayacı `++s` ile artırmak ya da iki zaman süresini `t1 + t2` şeklinde toplamak ve `cout << t1` ile ekrana yazdırmak istediğimde karşılaştım.

## Ne öğrendim?
C++'da **operator overloading**, `operator` anahtar kelimesini kullanarak standart operatörlere (`++`, `+`, `<<`, `==` vb.) `Sayac` veya `Zaman` gibi sınıflar için özel davranışlar kazandırmaktır. Önek artırma (`++s`) parametresiz `operator++()` olarak tanımlanırken, sonek artırma (`s++`) ayırt etmek için `operator++(int)` imzasını kullanır. Akış çıkarma (`<<`) ise sol tarafta `std::ostream` bulunduğu için genellikle `friend` fonksiyon olarak yazılır.

## Örnek
```cpp
#include <iostream>

class Sayac {
public:
    int deger;
    Sayac(int d = 0) : deger(d) {}

    // Önek artırma: ++s
    Sayac& operator++() {
        ++deger;
        return *this;
    }

    // Sonek artırma: s++
    Sayac operator++(int) {
        Sayac eski = *this;
        ++deger;
        return eski;
    }
};

class Zaman {
public:
    int dakika;
    Zaman(int dk = 0) : dakika(dk) {}

    // İki zaman süresini toplama: t1 + t2
    Zaman operator+(const Zaman& diger) const {
        return Zaman(dakika + diger.dakika);
    }

    // Ekrana yazdırma: cout << t
    friend std::ostream& operator<<(std::ostream& os, const Zaman& z) {
        os << z.dakika << " dk";
        return os;
    }
};

int main() {
    Sayac s(5);
    ++s;
    std::cout << "Sayac: " << s.deger << std::endl; // Çıktı: Sayac: 6

    Zaman t1(45), t2(30);
    Zaman toplam = t1 + t2;
    std::cout << "Toplam sure: " << toplam << std::endl; // Çıktı: Toplam sure: 75 dk
    return 0;
}
```

## Kaynak
[cppreference - Operator overloading](https://en.cppreference.com/w/cpp/language/operators)
