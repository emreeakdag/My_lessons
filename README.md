# Üniversite Ders Materyalleri

Bu depo, üniversite derslerinde edindiğim çeşitli akademik materyalleri, laboratuvar projelerini, ders kodlarını, kişisel öğrenme uygulamalarını ve sınavlarla ilgili örnekleri içeren kapsamlı bir koleksiyondur. Temel olarak Veri Yapıları, Nesne Yönelimli Programlama ve İnternet Programlama konularındaki çalışmalarımı sergilemektedir.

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

Depo, ders konularına ve proje tiplerine göre düzenlenmiştir:

| Bölüm / klasör | Kısa açıklama |
|---|---|
| `Data Structures/` | Veri yapıları ve algoritmaları üzerine Java implementasyonları. |
| &nbsp;&nbsp;&nbsp;&nbsp;`Lab Projects/` | Üniversite laboratuvarlarında yapılan projeler. |
| &nbsp;&nbsp;&nbsp;&nbsp;`Lesson Codes/` | Derslerde anlatılan konulara ait kod örnekleri. |
| &nbsp;&nbsp;&nbsp;&nbsp;`Self Learning/` | Kişisel öğrenme ve pratik amacıyla yazılan kodlar. |
| `Internet Programming/` | İnternet programlama dersine ait materyaller. |
| &nbsp;&nbsp;&nbsp;&nbsp;`Lab/` | İnternet programlama laboratuvarı çalışmaları. |
| `Object Oriented Programming/` | Nesne Yönelimli Programlama dersine ait materyaller. |
| &nbsp;&nbsp;&nbsp;&nbsp;`Exams/` | Sınav hazırlığı için örnek kodlar. |
| `README.md` | Projenin genel açıklamasını içeren bu belge. |

```mermaid
flowchart TB
  root["."]<style>root fill:#f9f,stroke:#333,stroke-width:2px;</style>
  subgraph DataStructures["Data Structures/"]
    DSLP["Lab Projects/"]
    DSLC["Lesson Codes/"]
    DSSL["Self Learning/"]
  end
  subgraph InternetProgramming["Internet Programming/"]
    IPLab["Lab/"]
  end
  subgraph ObjectOrientedProgramming["Object Oriented Programming/"]
    OOPE["Exams/"]
  end

  root --> DataStructures
  root --> InternetProgramming
  root --> ObjectOrientedProgramming
  root --> README_md["README.md"]

  DataStructures --> DSLP
  DataStructures --> DSLC
  DataStructures --> DSSL

  InternetProgramming --> IPLab

  ObjectOrientedProgramming --> OOPE
```

<details>
<summary>Detaylı yapı</summary>

```
.
├── Data Structures/
│   ├── Lab Projects/
│   │   ├── Essay-1/Project/src/YeniPkg/ (Java OOP sınıf örnekleri)
│   │   ├── Essay-2/Project/src/ (Java dizi işlemleri, OBEB, ters çevirme, Selection Sort)
│   │   └── Essay-3/Project/src/queue.java (Java kuyruk implementasyonu)
│   ├── Lesson Codes/
│   │   ├── AVL_Agaci/AVL_agaci/src/ (Java AVL Ağacı implementasyonu)
│   │   ├── Bagli Liste Uygulamalari/BagliListe_NO/src/ (Java bağlı liste implementasyonu)
│   │   ├── Dizi islemleri Araya Eklemeli/DiziProses/src/ (Java diziye eleman ekleme/silme, Yığın (Stack))
│   │   ├── Dizi islemleri Boyut buyutma_kucultmeli/DiziIslemleri_NO/src/ (Java dinamik dizi, Kuyruk, Yığın)
│   │   └── SiralamaAlgoritmalari/SiralamaAlgoritmalari/src/ (Java sıralama algoritmaları: Merge, Quick, Bubble, Selection, Insertion Sort)
│   └── Self Learning/
│       ├── BST/src/ (Java İkili Arama Ağacı)
│       ├── LinkedList/src/ (Java Bağlı Liste)
│       ├── Queue/src/ (Java Kuyruk)
│       └── Stack/src/ (Java Yığın)
├── Internet Programming/
│   └── Lab/
│       └── Essay-1/ilkProgram.html (Basit HTML sayfası)
├── Object Oriented Programming/
│   └── Exams/
│       └── oop_fall_midterm_2023/codes_fall_midterm_2023.py (Python OOP sınıf tanımları)
└── README.md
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
    cd My_lessons
    ```

### Çalıştırma Adımları

#### Java Projeleri

Çoğu Java projesi, ilgili `src` klasörünün içinde yer alan `Main.java`, `AnaSinif.java` veya benzeri bir ana sınıf içerir.

**IDE Kullanarak (Önerilen Yöntem):**
1.  Tercih ettiğiniz IDE'yi (IntelliJ IDEA, Eclipse, VS Code) açın.
2.  "Open Project" veya "Import Project" seçeneğini kullanarak çalıştırmak istediğiniz projenin ana klasörünü (örn. `Data Structures/Lab Projects/Essay-1/Project`) seçin.
3.  IDE, projenin yapısını otomatik olarak tanıyacaktır. Ana sınıfı (örneğin `YeniPkg.AnaSinif`) bularak "Run" düğmesine tıklayın.

**Komut Satırı Kullanarak:**
1.  Çalıştırmak istediğiniz Java projesinin `src` dizinine gidin. Örneğin:
    ```bash
    cd "Data Structures/Lab Projects/Essay-1/Project/src"
    ```
2.  Java kaynak dosyalarını derleyin. Aynı paket içindeki tüm dosyaları veya ana sınıfı ve bağımlılıklarını derlemeniz gerekebilir:
    ```bash
    # Tüm Java dosyalarını derleyin
    javac YeniPkg/*.java
    # veya spesifik dosyaları:
    # javac YeniPkg/AnaSinif.java YeniPkg/IkinciSinif.java

    # Ana sınıfı çalıştırın. `YeniPkg` paketinde olduğu için tam nitelikli adını kullanın.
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