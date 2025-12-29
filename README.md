# ATM Simulation in C

Bu proje, C programlama dili kullanılarak geliştirilmiş basit ve güvenli bir ATM (Bankamatik) simülasyonudur. 
Kullanıcıdan PIN doğrulaması yapar ve aşağıdaki işlemleri destekler:

## 🚀 Özellikler
- 🔐 PIN ile giriş (3 deneme hakkı)
- 💰 Para yatırma
- 🏧 Para çekme
- 📌 Bakiye görüntüleme
- 🔄 Sürekli çalışan menü sistemi
- 🛡️ Hatalı girişlere karşı güvenli yapı

## 📷 Konsol Örneği
```
------ ATM MENÜ ------
1 - Para Yatır
2 - Para Çek
3 - Bakiye Görüntüle
4 - Çıkış
----------------------
```

## 🛠️ Kullanım
Projeyi derlemek için:

### Windows (MinGW / GCC)
```
gcc main.c -o atm
atm.exe
```

### Linux / Mac
```
gcc main.c -o atm
./atm
```

## 📦 Başlangıç Bakiye
- Varsayılan bakiye: **1000**
- Varsayılan PIN: **1234**

## 👨‍💻 Geliştirici
Bu proje eğitim amaçlı geliştirilmiştir.

