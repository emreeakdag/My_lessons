# Üniversite Ders Materyalleri

Bu depo, üniversite derslerinde edindiğim çeşitli akademik materyalleri, laboratuvar projelerini, ders kodlarını, kişisel öğrenme uygulamalarını ve sınavlarla ilgili örnekleri içeren kapsamlı bir koleksiyondur. Temel olarak Veri Yapıları, Nesne Yönelimli Programlama ve İnternet Programlama konularındaki çalışmalarımı sergilemektedir.

## Proje Özeti

Bu depo, bilgisayar bilimleri eğitimimin farklı aşamalarından gelen çeşitli çalışmaları bir araya getiriyor. Ana bölümler şunlardır:

*   **Veri Yapıları:** Java ile implemente edilmiş temel veri yapıları (bağlı listeler, yığınlar, kuyruklar, ikili arama ağaçları (BST), AVL ağaçları) ve çeşitli sıralama algoritmaları (Kabarcık Sıralama (Bubble Sort), Seçmeli Sıralama (Selection Sort), Eklemeli Sıralama (Insertion Sort), Birleştirmeli Sıralama (Merge Sort), Hızlı Sıralama (Quick Sort)) uygulamalarını içerir. Ayrıca, dinamik dizi işlemleri, diziye araya eleman ekleme/silme ve özyinelemeli fonksiyon örnekleri de bulunmaktadır.
*   **Nesne Yönelimli Programlama (OOP):** Python dilinde yazılmış, sınıf tanımlamaları, kalıtım ve nesne modellemesi gibi temel OOP prensiplerini gösteren örnek kodları ve sınav materyallerini içerir.
*   **İnternet Programlama:** HTML kullanarak basit web sayfası geliştirme örneklerini barındırır, temel web tasarımına giriş niteliğindedir.

Bu koleksiyon, teorik bilgilerin pratik uygulamalarla pekiştirildiği öğrenme sürecimi yansıtmaktadır.

## Kullanılan Teknolojiler

Bu depodaki projelerde çeşitli programlama dilleri ve temel teknolojiler kullanılmıştır:

*   **Java**: Veri Yapıları dersindeki tüm algoritmaların ve veri yapılarının implementasyonu, ayrıca Nesne Yönelimli Programlama'ya giriş seviyesi örnekler için kullanılmıştır.
*   **Python**: Nesne Yönelimli Programlama dersi sınav örnekleri ve sınıf/nesne modellemesi için kullanılmıştır.
*   **HTML**: İnternet Programlama dersi kapsamındaki basit web sayfası tasarımı ve ön yüz geliştirmesi için kullanılmıştır.

## Klasör Yapısı

Depo, ders konularına ve proje tiplerine göre düzenlenmiştir:

```
.
├── Data Structures/
│   ├── Lab Projects/                       # Veri Yapıları Laboratuvar Projeleri
│   │   ├── Essay-1/                        # Java OOP Temelleri: Sınıf ve Nesne Etkileşimi
│   │   │   └── Project/src/YeniPkg/
│   │   │       ├── AnaSinif.java           # Ana sınıf, IkinciSinif nesneleri ve dizisi ile etkileşim
│   │   │       ├── IkinciSinif.java        # Araba özelliklerini tutan sınıf
│   │   │       └── Main.java               # Boş yardımcı sınıf
│   │   ├── Essay-2/                        # Java Temelleri ve Algoritmalar
│   │   │   └── Project/src/
│   │   │       ├── ArrayProcess.java       # Dizi işlemleri (ekleme, silme, sayma, indeksleme, özyinelemeli gezinti)
│   │   │       ├── Ebob.java               # Özyinelemeli OBEB (GCD) hesaplama
│   │   │       ├── Reverse.java            # Özyinelemeli dizi ters çevirme
│   │   │       └── SelectionSort.java      # Seçmeli Sıralama (Selection Sort) algoritması
│   │   └── Essay-3/                        # Java Veri Yapıları: Kuyruk
│   │       └── Project/src/
│   │           └── queue.java              # Dizi tabanlı dairesel kuyruk (Queue) implementasyonu
│   ├── Lesson Codes/                       # Veri Yapıları Ders Kodları
│   │   ├── AVL_Agaci/                      # AVL Ağacı implementasyonu
│   │   │   └── AVL_agaci/src/AVL_agaci/
│   │   │       ├── AnaSinif.java           # AVL Ağacına eleman ekleme ve ara gezinti testi
│   │   │       ├── AvlAgaci.java           # AVL Ağacı sınıfı (ekleme ve rotasyonlar)
│   │   │       └── AvlDugum.java           # AVL Ağacı düğüm yapısı
│   │   │   └── AVL_agaci/src/module-info.java # Java modül bilgisi
│   │   ├── Bagli Liste Uygulamalari/       # Bağlı Liste uygulamaları
│   │   │   └── BagliListe_NO/src/BagliListe/
│   │   │       ├── AnaSinif.java           # Bağlı liste işlemleri testi
│   │   │       ├── BagliListe.java         # Tek yönlü bağlı liste sınıfı (ekleme, silme, yazdırma)
│   │   │       └── Eleman.java             # Bağlı liste eleman yapısı (kişi bilgileri)
│   │   │   └── BagliListe_NO/src/module-info.java # Java modül bilgisi
│   │   ├── Dizi islemleri Araya Eklemeli/  # Dizi ve Yığın İşlemleri
│   │   │   └── DiziProses/src/DiziPros/
│   │   │       ├── DiziIslemleri.java      # Diziye araya eleman ekleme/silme ve DiziStack kullanımı
│   │   │       └── DiziStack.java          # Dizi tabanlı yığın (Stack) implementasyonu
│   │   │   └── DiziProses/src/module-info.java # Java modül bilgisi
│   │   ├── Dizi islemleri Boyut buyutma_kucultmeli/ # Dinamik Dizi, Kuyruk ve Yığın
│   │   │   └── DiziIslemleri_NO/src/DiziIslemleri/
│   │   │       ├── DiziIslemleri.java      # Boyut büyütme/küçültme özellikli dizi
│   │   │       ├── DiziKuyruk.java         # Dizi tabanlı dairesel kuyruk
│   │   │       └── YiginDizi.java          # Dizi tabanlı yığın
│   │   │   └── DiziIslemleri_NO/src/module-info.java # Java modül bilgisi
│   │   └── SiralamaAlgoritmalari/          # Çeşitli Sıralama Algoritmaları
│   │       └── SiralamaAlgoritmalari/src/SiralamaAlgoritmalari/
│   │           ├── MergeSort.java          # Birleştirmeli Sıralama (Merge Sort)
│   │           ├── QuickSort.java          # Hızlı Sıralama (Quick Sort)
│   │           ├── SiralamaAlgoritmalari.java # Kabarcık, Seçmeli, Eklemeli Sıralama metodları
│   │       └── SiralamaAlgoritmalari/src/module-info.java # Java modül bilgisi
│   └── Self Learning/                      # Kişisel Öğrenme ve Pratik Kodları
│       ├── BST/                            # İkili Arama Ağacı (Binary Search Tree)
│       │   ├── BTree.java                  # BST sınıfı (ekleme, gezintiler)
│       │   ├── Main.java                   # BST testi
│       │   └── Node.java                   # BST düğüm yapısı
│       ├── LinkedList/                     # Bağlı Liste
│       │   ├── LinkedList.java             # Tek yönlü bağlı liste sınıfı (başa/sona ekleme, yazdırma)
│       │   ├── Main.java                   # Bağlı liste testi
│       │   └── Node.java                   # Bağlı liste düğüm yapısı
│       ├── Queue/                          # Kuyruk
│       │   ├── Main.java                   # Kuyruk testi
│       │   └── Queue.java                  # Dizi tabanlı dairesel kuyruk implementasyonu
│       └── Stack/                          # Yığın
│           ├── Main.java                   # Yığın testi
│           └── Stack.java                  # Dizi tabanlı yığın implementasyonu
├── Internet Programming/
│   └── Lab/
│       └── Essay-1/                        # HTML ile Basit Web Sayfası
│           └── ilkProgram.html             # Google benzeri arama alanı içeren basit HTML sayfası
├── Object Oriented Programming/
│   └── Exams/
│       └── oop_fall_midterm_2023/          # OOP Güz Dönemi Vize Sınavı Örnekleri
│           └── codes_fall_midterm_2023.py  # Python'da sınıf ve kalıtım örnekleri
└── README.md                               # Bu depo için ana README dosyası
```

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
    git clone https://github.com/KULLANICI_ADINIZ/REPO_ADINIZ.git # Kendi depo URL'nizi buraya yapıştırın
    cd REPO_ADINIZ # Klonladığınız depo klasörüne gidin
    ```

### Çalıştırma Adımları

#### Java Projeleri

Çoğu Java projesi, ilgili `src` klasörünün içinde yer alan `Main.java`, `AnaSinif.java` veya benzeri bir ana sınıf içerir ve `main` metodu ile çalıştırılabilir.

**IDE Kullanarak (Önerilen Yöntem):**
1.  Tercih ettiğiniz IDE'yi (IntelliJ IDEA, Eclipse, VS Code) açın.
2.  "Open Project" veya "Import Project" seçeneğini kullanarak çalıştırmak istediğiniz projenin ana klasörünü (örneğin `Data Structures/Lab Projects/Essay-1/Project` veya `Data Structures/Lesson Codes/AVL_Agaci/AVL_agaci`) seçin.
3.  IDE, projenin yapısını (paketler dahil) otomatik olarak tanıyacaktır. İlgili ana sınıfı (genellikle `main` metodunu içeren sınıf) bularak "Run" düğmesine tıklayın.

**Komut Satırı Kullanarak:**

*   **Paketli Java Projeleri (Örn: `Data Structures/Lab Projects/Essay-1/Project`)**:
    1.  Çalıştırmak istediğiniz projenin `src` dizinine gidin:
        ```bash
        cd "Data Structures/Lab Projects/Essay-1/Project/src"
        ```
    2.  Java kaynak dosyalarını derleyin. Aynı paketteki tüm dosyaları veya ana sınıfı ve bağımlılıklarını derlemeniz gerekebilir:
        ```bash
        # Tüm Java dosyalarını derleyin
        javac YeniPkg/*.java
        # veya spesifik dosyaları:
        # javac YeniPkg/AnaSinif.java YeniPkg/IkinciSinif.java
        ```
    3.  Ana sınıfı çalıştırın. `YeniPkg` paketinde olduğu için tam nitelikli adını kullanın:
        ```bash
        java YeniPkg.AnaSinif
        ```

*   **Paket Kullanmayan Tek Dosyalık Java Projeleri (Örn: `Data Structures/Lab Projects/Essay-2/Project/src/ArrayProcess.java`)**:
    1.  Çalıştırmak istediğiniz projenin `src` dizinine gidin:
        ```bash
        cd "Data Structures/Lab Projects/Essay-2/Project/src"
        ```
    2.  Kaynak dosyayı derleyin:
        ```bash
        javac ArrayProcess.java
        ```
    3.  Derlenmiş sınıfı çalıştırın:
        ```bash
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