# Üniversite Ders Materyalleri

Bu depo, üniversite derslerinde edindiğim çeşitli akademik materyalleri, laboratuvar projelerini, ders kodlarını, kişisel öğrenme uygulamalarını ve sınavlarla ilgili örnekleri içeren kapsamlı bir koleksiyondur. Temel olarak **Veri Yapıları**, **Nesne Yönelimli Programlama** ve **İnternet Programlama** konularındaki çalışmalarımı sergilemektedir.

## Proje Özeti

Bu depo, bilgisayar bilimleri eğitimimin farklı aşamalarından gelen çeşitli çalışmaları bir araya getiriyor. Ana bölümler şunlardır:

*   **Veri Yapıları:** Bağlı listeler, yığınlar, kuyruklar, ikili arama ağaçları (BST) ve AVL ağaçları gibi temel veri yapılarının Java implementasyonlarını içerir. Ayrıca, Bubble Sort, Selection Sort, Insertion Sort, Merge Sort ve Quick Sort gibi çeşitli sıralama algoritmaları, dizi işlemleri ve Öklid algoritması gibi temel tekrarlamalı fonksiyon uygulamaları da bulunmaktadır. Bu bölüm, teorik veri yapıları ve algoritmaların pratik uygulamalarını kapsamaktadır.
*   **Nesne Yönelimli Programlama:** Python dilinde yazılmış, sınıf tanımlamaları, kalıtım ve nesne modellemesi gibi OOP prensiplerini gösteren sınav örnekleri ve ilgili kodları içerir. `book`, `NumberedComponent`, `part`, `chapter` ve `section` gibi kavramlar üzerinden nesne ilişkileri incelenmiştir.
*   **İnternet Programlama:** HTML kullanarak basit bir web sayfası (bir arama motoru giriş sayfası benzeri) geliştirme örneğini barındırır. Bu, temel web geliştirme ve ön yüz teknolojilerine giriş niteliğindedir.

Bu koleksiyon, teorik bilgilerin pratik uygulamalarla pekiştirildiği öğrenme sürecimi yansıtmaktadır.

## Kullanılan Teknolojiler

Bu depodaki projelerde çeşitli programlama dilleri ve temel teknolojiler kullanılmıştır:

*   **Java**: Veri Yapıları dersindeki tüm algoritmaların ve veri yapılarının implementasyonu için kullanılmıştır. Projeler genellikle Eclipse veya IntelliJ IDEA gibi IDE'lerde geliştirilmiştir ve paket yapılarını içerebilir.
*   **Python**: Nesne Yönelimli Programlama dersi sınav örnekleri ve sınıf/nesne modellemesi için kullanılmıştır. Sınıf tanımlamaları ve kalıtım mekanizmaları Python'ın esnek yapısıyla sergilenmiştir.
*   **HTML**: İnternet Programlama dersi kapsamındaki basit web sayfası tasarımı ve ön yüz geliştirmesi için kullanılmıştır. Temel etiketler ve stil tanımlamaları ile kullanıcı arayüzü oluşturma pratiği yapılmıştır.

## Klasör Yapısı

Depo, ders konularına ve proje tiplerine göre düzenlenmiştir:

| Bölüm / klasör                   | Kısa açıklama                                   |
| :------------------------------- | :---------------------------------------------- |
| `Data Structures/`               | Veri yapıları ve algoritmalarla ilgili Java kodları |
| `Data Structures/Lab Projects/`  | Veri yapıları laboratuvar projaları                |
| `Data Structures/Lesson Codes/`  | Derslerde işlenen örnek kodlar                    |
| `Data Structures/Self Learning/` | Kişisel öğrenme amaçlı pratik kodlar              |
| `Internet Programming/`          | İnternet programlama örnekleri                   |
| `Internet Programming/Lab/`      | Basit HTML web sayfası projesi                   |
| `Object Oriented Programming/`   | Nesne Yönelimli Programlama örnekleri            |
| `Object Oriented Programming/Exams/` | Python ile OOP sınav örnekleri              |
| `README.md`                      | Bu projenin açıklama dosyası                    |

```mermaid
flowchart TB
  root_node["Depo"]
  ds["Data Structures"]
  ip["Internet Programming"]
  oop["Object Oriented Programming"]
  readme_md["README.md"]

  ds_lab_projects["Lab Projects"]
  ds_lesson_codes["Lesson Codes"]
  ds_self_learning["Self Learning"]

  ip_lab["Lab"]

  oop_exams["Exams"]

  root_node --> ds
  root_node --> ip
  root_node --> oop
  root_node --> readme_md

  ds --> ds_lab_projects
  ds --> ds_lesson_codes
  ds --> ds_self_learning

  ip --> ip_lab

  oop --> oop_exams
```

<details><summary>Detaylı yapı</summary>

```
.
├── Data Structures/
│   ├── Lab Projects/             # Laboratuvar projeleri
│   │   ├── Essay-1/              # Nesne Yönelimli Java örneği (paketli)
│   │   │   └── Project/
│   │   │       └── src/
│   │   │           └── YeniPkg/
│   │   │               ├── AnaSinif.java
│   │   │               ├── IkinciSinif.java
│   │   │               └── Main.java
│   │   ├── Essay-2/              # Dizi işlemleri, OBEB, ters çevirme, Selection Sort (Java)
│   │   │   └── Project/
│   │   │       └── src/
│   │   │           ├── ArrayProcess.java
│   │   │           ├── Ebob.java
│   │   │           ├── Reverse.java
│   │   │           └── SelectionSort.java
│   │   └── Essay-3/              # Kuyruk (Queue) implementasyonu (Java)
│   │       └── Project/
│   │           └── src/
│   │               └── queue.java
│   ├── Lesson Codes/             # Derslerde gösterilen örnek kodlar
│   │   ├── AVL_Agaci/            # AVL Ağacı implementasyonu (Java)
│   │   │   └── AVL_agaci/
│   │   │       └── src/
│   │   │           ├── AVL_agaci/
│   │   │           │   ├── AnaSinif.java
│   │   │           │   ├── AvlAgaci.java
│   │   │           │   └── AvlDugum.java
│   │   │           └── module-info.java
│   │   ├── Bagli Liste Uygulamalari/ # Bağlı Liste implementasyonu (Java)
│   │   │   └── BagliListe_NO/
│   │   │       └── src/
│   │   │           ├── BagliListe/
│   │   │           │   ├── AnaSinif.java
│   │   │           │   ├── BagliListe.java
│   │   │           │   └── Eleman.java
│   │   │           └── module-info.java
│   │   ├── Dizi islemleri Araya Eklemeli/ # Diziye eleman ekleme/silme, Stack (Java)
│   │   │   └── DiziProses/
│   │   │       └── src/
│   │   │           ├── DiziPros/
│   │   │           │   ├── DiziIslemleri.java
│   │   │           │   └── DiziStack.java
│   │   │           └── module-info.java
│   │   ├── Dizi islemleri Boyut buyutma_kucultmeli/ # Dinamik dizi, Kuyruk, Yığın (Java)
│   │   │   └── DiziIslemleri_NO/
│   │   │       └── src/
│   │   │           ├── DiziIslemleri/
│   │   │           │   ├── DiziIslemleri.java
│   │   │           │   ├── DiziKuyruk.java
│   │   │           │   └── YiginDizi.java
│   │   │           └── module-info.java
│   │   └── SiralamaAlgoritmalari/ # Bubble, Selection, Insertion, Merge, Quick Sort (Java)
│   │       └── SiralamaAlgoritmalari/
│   │           └── src/
│   │               ├── SiralamaAlgoritmalari/
│   │               │   ├── MergeSort.java
│   │               │   ├── QuickSort.java
│   │               │   └── SiralamaAlgoritmalari.java
│   │               └── module-info.java
│   └── Self Learning/            # Kişisel öğrenme ve pratik kodları
│       ├── BST/                  # Binary Search Tree (Java)
│       │   └── src/
│       │       ├── BTree.java
│       │       ├── Main.java
│       │       └── Node.java
│       ├── LinkedList/           # Bağlı Liste (Java)
│       │   └── src/
│       │       ├── LinkedList.java
│       │       ├── Main.java
│       │       └── Node.java
│       ├── Queue/                # Kuyruk (Java)
│       │   └── src/
│       │       ├── Main.java
│       │       └── Queue.java
│       └── Stack/                # Yığın (Java)
│           └── src/
│               ├── Main.java
│               └── Stack.java
├── Internet Programming/
│   └── Lab/
│       └── Essay-1/              # HTML ile basit web sayfası
│           └── ilkProgram.html
├── Object Oriented Programming/
│   └── Exams/
│       └── oop_fall_midterm_2023/ # Python OOP sınıf tanımları
│           └── codes_fall_midterm_2023.py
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
    git clone https://github.com/your-username/your-repository-name.git # Kendi depo URL'nizi buraya yapıştırın
    cd My_lessons
    ```

### Çalıştırma Adımları

#### Java Projeleri

Çoğu Java projesi, ilgili `src` klasörünün içinde yer alan `Main.java`, `AnaSinif.java` veya benzeri bir ana sınıf içerir. Modül kullanan projelerde (örn. `module-info.java` dosyası içerenler) IDE kullanmanız önerilir.

**IDE Kullanarak (Önerilen Yöntem):**
1.  Tercih ettiğiniz IDE'yi (IntelliJ IDEA, Eclipse, VS Code) açın.
2.  "Open Project" veya "Import Project" seçeneğini kullanarak çalıştırmak istediğiniz projenin ana klasörünü (örn. `Data Structures/Lab Projects/Essay-1/Project` veya `Data Structures/Lesson Codes/AVL_Agaci/AVL_agaci`) seçin.
3.  IDE, projenin yapısını otomatik olarak tanıyacaktır. Ana sınıfı (örneğin `YeniPkg.AnaSinif` veya `AVL_agaci.AnaSinif`) bularak "Run" düğmesine tıklayın.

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
    `module-info.java` içeren projeler için komut satırından derleme ve çalıştırma biraz daha karmaşık olabilir ve `java --module-path` ve `--add-modules` gibi argümanlar gerektirebilir. Bu tür projeler için IDE kullanımı şiddetle tavsiye edilir.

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