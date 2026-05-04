# Üniversite Ders Materyalleri

Bu depo, üniversite derslerinde edindiğim çeşitli akademik materyalleri, laboratuvar projelerini, ders kodlarını, kişisel öğrenme uygulamalarını ve sınavlarla ilgili örnekleri içeren kapsamlı bir koleksiyondur. Temel olarak Veri Yapıları, Nesne Yönelimli Programlama ve İnternet Programlama konularındaki çalışmaları sergilemektedir.

## Proje Özeti

Bu depo, bilgisayar bilimleri eğitimimin farklı aşamalarından gelen çeşitli çalışmaları bir araya getiriyor. Ana bölümler şunlardır:

*   **Veri Yapıları:** Bağlı listeler, yığınlar, kuyruklar, ağaçlar (AVL, BST) ve çeşitli sıralama algoritmaları (Merge Sort, Quick Sort, Selection Sort, Bubble Sort, Insertion Sort) gibi temel veri yapılarının ve algoritmaların Java ile implementasyonlarını içerir. Ayrıca, dizi işlemleri ve tekrarlamalı fonksiyon uygulamaları da bulunmaktadır.
*   **Nesne Yönelimli Programlama:** Python dilinde yazılmış, sınıf, kalıtım ve nesne modellemesi gibi OOP prensiplerini gösteren örnek kodları içerir.
*   **İnternet Programlama:** HTML kullanarak basit web sayfası geliştirme örneklerini barındırır.

Bu koleksiyon, teorik bilgilerin pratik uygulamalarla pekiştirildiği öğrenme sürecimi yansıtmaktadır.

## Kullanılan Teknolojiler

Bu depodaki projelerde çeşitli programlama dilleri ve temel teknolojiler kullanılmıştır:

*   **Java**: Veri Yapıları dersindeki tüm algoritmaların ve veri yapılarının implementasyonu, ayrıca Nesne Yönelimli Programlama'ya giriş seviyesi örnekler için kullanılmıştır.
*   **Python**: Nesne Yönelimli Programlama dersi sınav örnekleri ve sınıf/nesne modellemesi için kullanılmıştır.
*   **HTML**: İnternet Programlama dersi kapsamındaki basit web sayfası tasarımı ve ön yüz geliştirmesi için kullanılmıştır.

## Klasör Yapısı

Depo, ders konularına ve proje tiplerine göre düzenlenmiştir.

| Bölüm / klasör | Kısa açıklama |
|---|---|
| `.` | Projenin kök dizini |
| `Data Structures/` | Veri yapıları ve algoritmaları üzerine Java çalışmaları |
| `Data Structures/Lab Projects/` | Veri yapıları laboratuvar projeleri |
| `Data Structures/Lab Projects/Essay-1/` | Nesne yönelimli Java örneği (paketli) |
| `Data Structures/Lab Projects/Essay-2/` | Dizi işlemleri, OBEB, ters çevirme, Selection Sort |
| `Data Structures/Lab Projects/Essay-3/` | Kuyruk (Queue) implementasyonu |
| `Data Structures/Lesson Codes/` | Derslerde anlatılan temel veri yapısı kodları |
| `Data Structures/Lesson Codes/AVL_Agaci/` | AVL Ağacı implementasyonu |
| `Data Structures/Lesson Codes/Bagli Liste Uygulamalari/` | Bağlı Liste implementasyonu |
| `Data Structures/Lesson Codes/Dizi islemleri Araya Eklemeli/` | Dinamik diziye eleman ekleme/silme ve Stack implementasyonu |
| `Data Structures/Lesson Codes/Dizi islemleri Boyut buyutma_kucultmeli/` | Dinamik boyutlu dizi, Kuyruk ve Yığın implementasyonu |
| `Data Structures/Lesson Codes/SiralamaAlgoritmalari/` | Çeşitli sıralama algoritmaları (Bubble, Selection, Insertion, Merge, Quick Sort) |
| `Data Structures/Self Learning/` | Kişisel öğrenme amaçlı veri yapısı uygulamaları |
| `Data Structures/Self Learning/BST/` | Binary Search Tree (İkili Arama Ağacı) implementasyonu |
| `Data Structures/Self Learning/LinkedList/` | Bağlı Liste implementasyonu |
| `Data Structures/Self Learning/Queue/` | Kuyruk (Queue) implementasyonu |
| `Data Structures/Self Learning/Stack/` | Yığın (Stack) implementasyonu |
| `Internet Programming/` | İnternet programlama dersi materyalleri (HTML) |
| `Internet Programming/Lab/` | İnternet programlama laboratuvar çalışmaları |
| `Internet Programming/Lab/Essay-1/` | Basit bir HTML web sayfası örneği |
| `Object Oriented Programming/` | Nesne Yönelimli Programlama dersi materyalleri (Python) |
| `Object Oriented Programming/Exams/` | OOP dersi sınavlarına ait örnekler |
| `Object Oriented Programming/Exams/oop_fall_midterm_2023/` | Python ile OOP sınıf tanımlamaları örneği |
| `README.md` | Bu depoyu açıklayan ana README dosyası |

```mermaid
flowchart TB
  repo["Depo Kökü"]
  ds["Data Structures"]
  ip["Internet Programming"]
  oop["Object Oriented Programming"]

  ds_lab["Lab Projeleri"]
  ds_lesson["Ders Kodları"]
  ds_self["Kişisel Öğrenme"]

  ip_lab["Lab"]

  oop_exams["Sınavlar"]

  repo --> ds
  repo --> ip
  repo --> oop

  ds --> ds_lab
  ds --> ds_lesson
  ds --> ds_self

  ip --> ip_lab

  oop --> oop_exams
```

<details>
<summary>Detaylı yapı</summary>

```
.
├── Data Structures/
│   ├── Lab Projects/             # Laboratuvar projeleri
│   │   ├── Essay-1/              # Nesne Yönelimli Java örneği (paketli)
│   │   ├── Essay-2/              # Dizi işlemleri, OBEB, ters çevirme, Selection Sort (Java)
│   │   └── Essay-3/              # Kuyruk (Queue) implementasyonu (Java)
│   ├── Lesson Codes/             # Derslerde gösterilen örnek kodlar
│   │   ├── AVL_Agaci/            # AVL Ağacı implementasyonu (Java)
│   │   ├── Bagli Liste Uygulamalari/ # Bağlı Liste implementasyonu (Java)
│   │   ├── Dizi islemleri Araya Eklemeli/ # Diziye eleman ekleme/silme, Stack (Java)
│   │   ├── Dizi islemleri Boyut buyutma_kucultmeli/ # Dinamik dizi, Kuyruk, Yığın (Java)
│   │   └── SiralamaAlgoritmalari/ # Bubble, Selection, Insertion, Merge, Quick Sort (Java)
│   └── Self Learning/            # Kişisel öğrenme ve pratik kodları
│       ├── BST/                  # Binary Search Tree (Java)
│       ├── LinkedList/           # Bağlı Liste (Java)
│       ├── Queue/                # Kuyruk (Java)
│       └── Stack/                # Yığın (Java)
├── Internet Programming/
│   └── Lab/
│       └── Essay-1/              # HTML ile basit web sayfası
├── Object Oriented Programming/
│   └── Exams/
│       └── oop_fall_midterm_2023/ # Python OOP sınıf tanımları
└── README.md                     # Bu dosya
```

</details>

## Kurulum ve Çalıştırma Adımları

Projeleri yerel makinenizde kurmak ve çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

### Gereksinimler

*   **Git**: Depoyu klonlamak için.
*   **Java Development Kit (JDK)** (sürüm 8 veya üzeri): Java projelerini derlemek ve çalıştırmak için.
*   **Python 3.x**: Python projelerini çalıştırmak için.
*   **Modern Web Tarayıcısı**: HTML dosyalarını görüntülemek için (örneğin Chrome, Firefox, Edge).
*   **İsteğe Bağlı**: IntelliJ IDEA, Eclipse veya VS Code gibi bir Entegre Geliştirme Ortamı (IDE) Java ve Python projelerini daha kolay yönetmek için önerilir.

### Kurulum Adımları

1.  **Depoyu Klonlayın**:
    ```bash
    git clone <depo_url> # Kendi depo URL'nizi buraya yapıştırın
    cd My_lessons # Klonladığınız depoya giriş yapın
    ```

### Çalıştırma Adımları

#### Java Projeleri

Çoğu Java projesi, ilgili `src` klasörünün içinde yer alan `Main.java`, `AnaSinif.java` veya benzeri bir ana sınıf içerir.

**IDE Kullanarak (Önerilen Yöntem):**
1.  Tercih ettiğiniz IDE'yi (IntelliJ IDEA, Eclipse, VS Code) açın.
2.  "Open Project" veya "Import Project" seçeneğini kullanarak çalıştırmak istediğiniz projenin ana klasörünü (örn. `Data Structures/Lab Projects/Essay-1/Project`) seçin.
3.  IDE, projenin yapısını otomatik olarak tanıyacaktır. Ana sınıfı (örneğin `YeniPkg.AnaSinif`) bularak "Run" düğmesine tıklayın.

**Komut Satırı Kullanarak:**
1.  Çalıştırmak istediğiniz Java projesinin `src` dizinine gidin. Örneğin, `Data Structures/Lab Projects/Essay-1/Project/src` için:
    ```bash
    cd "Data Structures/Lab Projects/Essay-1/Project/src"
    ```
2.  Java kaynak dosyalarını derleyin. Aynı paket içindeki tüm dosyaları veya ana sınıfı ve bağımlılıklarını derlemeniz gerekebilir:
    ```bash
    # Tüm Java dosyalarını derleyin (örn. YeniPkg paketi için)
    javac YeniPkg/*.java
    # veya spesifik dosyaları (eğer sadece belirli bir dosya pakette ise):
    # javac YeniPkg/AnaSinif.java YeniPkg/IkinciSinif.java
    ```
3.  Ana sınıfı çalıştırın. `YeniPkg` paketinde olduğu için tam nitelikli adını kullanın:
    ```bash
    java YeniPkg.AnaSinif
    ```
    **Not:** Paket kullanmayan tek dosyalık projeler için (örneğin `Data Structures/Lab Projects/Essay-2/Project/src/ArrayProcess.java`):
    ```bash
    cd "Data Structures/Lab Projects/Essay-2/Project/src"
    javac ArrayProcess.java
    java ArrayProcess
    ```

#### Python Projeleri

1.  Python dosyasının bulunduğu dizine gidin:
    ```bash
    cd "Object Oriented Programming/Exams/oop_fall_midterm_2023"
    ```
2.  `codes_fall_midterm_2023.py` dosyası genellikle sınıf tanımlamaları içerir ve doğrudan çalıştırılabilir bir `main` bloğu yoktur. Bu sınıfları başka bir Python betiğinde içe aktararak veya etkileşimli bir Python kabuğunda test edebilirsiniz.
    Eğer dosya içinde çalıştırılabilir bir kod olsaydı (örneğin bir `if __name__ == "__main__":` bloğu):
    ```bash
    python codes_fall_midterm_2023.py
    ```

#### HTML Projeleri

1.  HTML dosyasının bulunduğu dizine gidin:
    ```bash
    cd "Internet Programming/Lab/Essay-1"
    ```
2.  `ilkProgram.html` dosyasını doğrudan tercih ettiğiniz bir web tarayıcısında açın. Bunu dosya gezgininizden çift tıklayarak veya tarayıcınızın adres çubuğuna dosya yolunu (örn. `file:///path/to/your/repo/Internet%20Programming/Lab/Essay-1/ilkProgram.html`) yazarak yapabilirsiniz.