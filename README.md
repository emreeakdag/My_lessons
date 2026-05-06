# Üniversite Ders Materyalleri

Bu depo, üniversite derslerinde edindiğim çeşitli akademik materyalleri, laboratuvar projelerini, ders kodlarını, kişisel öğrenme uygulamalarını ve sınavlarla ilgili örnekleri içeren kapsamlı bir koleksiyondur. Temel olarak Veri Yapıları, Nesne Yönelimli Programlama ve İnternet Programlama konularındaki çalışmalarımı sergilemektedir.

## İçindekiler
* [Özet](#özet)
* [Özellikler](#özellikler)
* [Gereksinimler](#gereksinimler)
* [Kurulum ve çalıştırma](#kurulum-ve-çalıştırma)
* [Yapılandırma](#yapılandırma)
* [Kullanılan teknolojiler](#kullanılan-teknolojiler)
* [Mimari ve klasör yapısı](#mimari-ve-klasör-yapısı)
* [API veya uç noktalar](#api-veya-uç-noktalar)
* [Test ve kalite](#test-ve-kalite)
* [Dağıtım ve üretim notları](#dağıtım-ve-üretim-notları)
* [Katkıda bulunma](#katkıda-bulunma)
* [Lisans](#lisans)

## Özet
Bu proje, bilgisayar bilimleri eğitiminin farklı aşamalarından gelen çeşitli akademik çalışmaları bir araya getiren kapsamlı bir depodur. Temel olarak Veri Yapıları, Nesne Yönelimli Programlama ve İnternet Programlama derslerindeki uygulama ve örnekleri içerir. Öğrencilerin veya konuyla ilgilenenlerin temel algoritma ve veri yapısı implementasyonlarını, nesne yönelimli tasarım prensiplerini ve basit web geliştirme pratiklerini incelemesine olanak tanır. Proje, teorik bilgilerin pratik uygulamalarla pekiştirildiği bir öğrenme sürecini yansıtarak, gelecekteki çalışmalar için bir referans kaynağı olmayı hedefler. Temel programlama ve bilgisayar bilimleri kavramlarını pekiştirmek isteyen herkes ana hedef kullanıcı kitlesidir.

## Özellikler
*   Çeşitli veri yapılarının (bağlı listeler, yığınlar, kuyruklar, ikili arama ağaçları, AVL ağaçları) Java implementasyonlarını içerir.
*   Temel sıralama algoritmalarının (Bubble, Selection, Insertion, Merge, Quick Sort) Java örneklerini sunar.
*   Dizi üzerinde eleman ekleme, silme, sayma ve indeksleme gibi temel işlemleri gösteren Java kodları barındırır.
*   Özyinelemeli (recursive) metotlar kullanarak OBEB (En Büyük Ortak Bölen) hesaplama ve dizi/karakter dizisi tersine çevirme örnekleri mevcuttur.
*   Nesne Yönelimli Programlama (OOP) prensiplerini (sınıf, kalıtım, nesne modellemesi) Python ile gösteren örnekler sunar.
*   Basit HTML yapısı ve web sayfası tasarımı uygulamalarını barındırır.
*   Ders materyalleri, laboratuvar projeleri ve kişisel öğrenme çalışmaları olmak üzere düzenli bir kategori yapısına sahiptir.
*   Her bir ana konu alanı (Veri Yapıları, OOP, İnternet Programlama) altında özel proje ve ders kodu klasörleri bulunur.
*   Java projeleri, genellikle `Scanner` sınıfı ile kullanıcıdan girdi alarak interaktif çalışma imkanı sunar.
*   `module-info.java` dosyaları ile Java modül sistemi hakkında bilgi edinimi sağlanır (modül yapılandırması).

## Gereksinimler
Bu depodaki projeleri çalıştırmak için aşağıdaki yazılımlara ihtiyacınız olacaktır:

*   **Git**: Depoyu klonlamak için.
*   **Java Development Kit (JDK)**: Java projelerini derlemek ve çalıştırmak için minimum önerilen sürüm 8 veya üzeridir.
*   **Python 3.x**: Python projelerini çalıştırmak için minimum önerilen sürüm 3.6 veya üzeridir.
*   **Modern Web Tarayıcısı**: HTML dosyalarını görüntülemek için (örneğin Chrome, Firefox, Edge).

## Kurulum ve çalıştırma
Projeleri yerel makinenizde kurmak ve çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

### Kurulum Adımları

1.  **Depoyu Klonlayın**:
    ```bash
    git clone https://github.com/KULLANICI_ADINIZ/My_lessons.git # Kendi depo URL'nizi buraya yapıştırın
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

## Yapılandırma
Bu depoda yer alan projeler için özel bir yapılandırma dosyası (örneğin `.env.example`) veya karmaşık ortam değişkenleri tanımlanmamıştır. Çoğu Java ve Python örneği, doğrudan kaynak kod içinde tanımlanmış değerlerle veya basit komut satırı girdileriyle çalışacak şekilde tasarlanmıştır.

Genel olarak, bu tür akademik projelerde genellikle veritabanı bağlantı bilgileri, API anahtarları veya harici hizmet URL'leri gibi hassas veya ortama özel değişkenlerin bir yapılandırma dosyası aracılığıyla yönetilmesi önerilir. Ancak mevcut bağlamda böyle bir gereksinim doğrulanmadı.

## Kullanılan teknolojiler
Bu depodaki projelerde çeşitli programlama dilleri ve temel teknolojiler kullanılmıştır:

*   **Java**: Veri Yapıları dersindeki tüm algoritmaların ve veri yapılarının implementasyonu, ayrıca Nesne Yönelimli Programlama'ya giriş seviyesi örnekler için kullanılmıştır.
*   **Python**: Nesne Yönelimli Programlama dersi sınav örnekleri ve sınıf/nesne modellemesi için kullanılmıştır.
*   **HTML**: İnternet Programlama dersi kapsamındaki basit web sayfası tasarımı ve ön yüz geliştirmesi için kullanılmıştır.

## Mimari ve klasör yapısı
Depo, üniversite ders konularına ve proje tiplerine göre mantıksal olarak düzenlenmiştir. Ana dizinde üç büyük kategori bulunur: `Data Structures`, `Internet Programming` ve `Object Oriented Programming`. Bu yapı, farklı derslerden gelen materyalleri açıkça ayırarak gezinmeyi kolaylaştırır. Her bir ana kategori altında, konuların derinliğine ve türüne göre alt klasörler mevcuttur; örneğin `Data Structures` altında laboratuvar projeleri (`Lab Projects`), ders kodları (`Lesson Codes`) ve kişisel öğrenme çalışmaları (`Self Learning`) bulunur.

Bu hiyerarşik yapı, özellikle eğitim materyallerinin yönetimi için tasarlanmıştır. Her bir dersin altındaki klasörler, belirli konulara veya ödevlere odaklanarak modüler bir yaklaşım sunar. Örneğin, `Data Structures/Lesson Codes` içinde AVL ağaçları, bağlı listeler ve sıralama algoritmaları gibi spesifik konulara ayrılmış bağımsız projeler görülebilir. Bu düzen, kodun anlaşılırlığını artırırken, her bir bölümün bağımsız olarak incelenmesine ve çalıştırılmasına olanak tanır.

| Bölüm / klasör | Kısa açıklama |
|---|---|
| `Data Structures` | Veri yapıları ve algoritmaları üzerine Java projeleri ve öğrenme materyalleri. |
| `Internet Programming` | İnternet programlama (HTML) dersine ait uygulamalar. |
| `Object Oriented Programming` | Nesne yönelimli programlama (Python) dersine ait materyaller. |
| `README.md` | Depo hakkında genel bilgi içeren ana belge. |
| `Data Structures/Lab Projects` | Veri yapıları dersi için hazırlanan laboratuvar projeleri. |
| `Data Structures/Lesson Codes` | Veri yapıları dersinde işlenen konulara ait örnek kodlar. |
| `Data Structures/Self Learning` | Kişisel gelişim amacıyla hazırlanan veri yapıları örnekleri. |
| `Internet Programming/Lab` | İnternet programlama dersi laboratuvar çalışmaları. |
| `Object Oriented Programming/Exams` | Nesne yönelimli programlama sınavlarına ait kod örnekleri. |

```mermaid
flowchart TB
  root_node["Depo"]
  ds["Data Structures"]
  ip["Internet Programming"]
  oop["Object Oriented Programming"]
  ds_lab["Lab Projects"]
  ds_lesson["Lesson Codes"]
  ds_self["Self Learning"]
  ip_lab["Lab"]
  oop_exams["Exams"]

  root_node --> ds
  root_node --> ip
  root_node --> oop

  ds --> ds_lab
  ds --> ds_lesson
  ds --> ds_self

  ip --> ip_lab

  oop --> oop_exams
```

<details><summary>Detaylı yapı</summary>

```
Data Structures/Lab Projects/Essay-1/Project/src/YeniPkg/AnaSinif.java
Data Structures/Lab Projects/Essay-1/Project/src/YeniPkg/IkinciSinif.java
Data Structures/Lab Projects/Essay-1/Project/src/YeniPkg/Main.java
Data Structures/Lab Projects/Essay-2/Project/src/ArrayProcess.java
Data Structures/Lab Projects/Essay-2/Project/src/Ebob.java
Data Structures/Lab Projects/Essay-2/Project/src/Reverse.java
Data Structures/Lab Projects/Essay-2/Project/src/SelectionSort.java
Data Structures/Lab Projects/Essay-3/Project/src/queue.java
Data Structures/Lesson Codes/AVL_Agaci/AVL_agaci/src/AVL_agaci/AnaSinif.java
Data Structures/Lesson Codes/AVL_Agaci/AVL_agaci/src/AVL_agaci/AvlAgaci.java
Data Structures/Lesson Codes/AVL_Agaci/AVL_agaci/src/AVL_agaci/AvlDugum.java
Data Structures/Lesson Codes/AVL_Agaci/AVL_agaci/src/module-info.java
Data Structures/Lesson Codes/Bagli Liste Uygulamalari/BagliListe_NO/src/BagliListe/AnaSinif.java
Data Structures/Lesson Codes/Bagli Liste Uygulamalari/BagliListe_NO/src/BagliListe/BagliListe.java
Data Structures/Lesson Codes/Bagli Liste Uygulamalari/BagliListe_NO/src/BagliListe/Eleman.java
Data Structures/Lesson Codes/Bagli Liste Uygulamalari/BagliListe_NO/src/module-info.java
Data Structures/Lesson Codes/Dizi islemleri Araya Eklemeli/DiziProses/src/DiziPros/DiziIslemleri.java
Data Structures/Lesson Codes/Dizi islemleri Araya Eklemeli/DiziProses/src/DiziPros/DiziStack.java
Data Structures/Lesson Codes/Dizi islemleri Araya Eklemeli/DiziProses/src/module-info.java
Data Structures/Lesson Codes/Dizi islemleri Boyut buyutma_kucultmeli/DiziIslemleri_NO/src/DiziIslemleri/DiziIslemleri.java
Data Structures/Lesson Codes/Dizi islemleri Boyut buyutma_kucultmeli/DiziIslemleri_NO/src/DiziIslemleri/DiziKuyruk.java
Data Structures/Lesson Codes/Dizi islemleri Boyut buyutma_kucultmeli/DiziIslemleri_NO/src/DiziIslemleri/YiginDizi.java
Data Structures/Lesson Codes/Dizi islemleri Boyut buyutma_kucultmeli/DiziIslemleri_NO/src/module-info.java
Data Structures/Lesson Codes/SiralamaAlgoritmalari/SiralamaAlgoritmalari/src/SiralamaAlgoritmalari/MergeSort.java
Data Structures/Lesson Codes/SiralamaAlgoritmalari/SiralamaAlgoritmalari/src/SiralamaAlgoritmalari/QuickSort.java
Data Structures/Lesson Codes/SiralamaAlgoritmalari/SiralamaAlgoritmalari/src/SiralamaAlgoritmalari/SiralamaAlgoritmalari.java
Data Structures/Lesson Codes/SiralamaAlgoritmalari/SiralamaAlgoritmalari/src/module-info.java
Data Structures/Self Learning/BST/src/BTree.java
Data Structures/Self Learning/BST/src/Main.java
Data Structures/Self Learning/BST/src/Node.java
Data Structures/Self Learning/LinkedList/src/LinkedList.java
Data Structures/Self Learning/LinkedList/src/Main.java
Data Structures/Self Learning/LinkedList/src/Node.java
Data Structures/Self Learning/Queue/src/Main.java
Data Structures/Self Learning/Queue/src/Queue.java
Data Structures/Self Learning/Stack/src/Main.java
Data Structures/Self Learning/Stack/src/Stack.java
Internet Programming/Lab/Essay-1/ilkProgram.html
Object Oriented Programming/Exams/oop_fall_midterm_2023/codes_fall_midterm_2023.py
README.md
```
</details>

## API veya uç noktalar
Bu depo, web tabanlı bir API veya uygulama uç noktaları içermemektedir. İçerik, ağırlıklı olarak veri yapıları, algoritmalar ve nesne yönelimli programlama kavramlarının yerel olarak çalıştırılabilir kod örneklerinden oluşmaktadır. Mevcut `Internet Programming` bölümü de sadece basit bir HTML dosyasını barındırmaktadır ve herhangi bir sunucu tarafı mantık veya API etkileşimi bulunmamaktadır. Eğer bu bir web projesi olsaydı, `routes` dizini veya OpenAPI/Swagger dokümantasyonu gibi bölümler API uç noktalarını listelerdi. Bu depoda doğrulanamadı; eklenmesi önerilir.

## Test ve kalite
Bu depoda herhangi bir otomatik test komutu, test dosyası veya kalite kontrol (linting) yapılandırması (örneğin `package.json` içindeki `scripts` veya CI/CD ayarları) doğrulanmadı. Projenin genel olarak öğrenme amaçlı olması nedeniyle, manuel testler veya kod incelemeleri öngörülüyor olabilir.

Projenin sürdürülebilirliği ve kalitesi için aşağıdaki türde komutların eklenmesi önerilir:
*   **Birim Testleri:** Her bir algoritma ve veri yapısı implementasyonu için ayrı ayrı testler yazılması (`JUnit` veya `pytest` gibi çerçevelerle).
*   **Entegrasyon Testleri:** Birden fazla modülün birlikte çalışmasını doğrulayan testler.
*   **Kod Stili ve Biçimlendirme:** Otomatik kod biçimlendirme araçları (örneğin `Prettier`, `Black` veya `Spotless`) kullanılarak kodun tutarlı bir stile sahip olması sağlanabilir.
*   **Statik Kod Analizi:** Kod kalitesi ve potansiyel hatalar için `SonarQube` veya `Pylint` gibi araçlarla statik analiz yapılması önerilir.

## Dağıtım ve üretim notları
Bu depo, çoğunlukla akademik ve öğrenme amaçlı kod örneklerinden oluştuğu için herhangi bir üretim ortamına dağıtım için özel bir yapılandırma (Dockerfile, docker-compose.yml, Procfile, Nginx veya Apache yapılandırmaları gibi) içermemektedir. Kodlar yerel geliştirme ortamında çalıştırılmak üzere tasarlanmıştır.

Bir uygulamanın üretim ortamında sorunsuz ve güvenli bir şekilde çalışması için aşağıdaki adımların dokümante edilmesi önerilir:
*   Bağımlılık yönetimi ve kurulumu.
*   Ortam değişkenlerinin güvenli bir şekilde yönetilmesi.
*   Derleme ve paketleme süreçleri.
*   Güvenlik denetimleri ve zafiyet taramaları.
*   Performans optimizasyonları ve yük dengeleme stratejileri.
*   Günlükleme (logging) ve izleme (monitoring) çözümleri.
*   Otomatik testlerin üretim öncesi çalıştırılması.

## Katkıda bulunma
Bu depo, kişisel akademik materyallerin bir koleksiyonudur. Ancak, herhangi bir öneri veya iyileştirme için katkılar her zaman memnuniyetle karşılanır. Eğer bir hata bulursanız veya bir özelliği geliştirmek isterseniz:
1.  Lütfen bir `issue` açarak sorunu veya öneriyi detaylandırın.
2.  `main` dalından yeni bir dal (branch) oluşturarak değişikliklerinizi yapın.
3.  Değişikliklerinizi içeren bir `pull request` gönderin.

Lütfen kod standartlarına ve Türkçe açıklamalara uygun katkıda bulunmaya özen gösterin.

## Lisans
Lisans dosyası belirtilmemiştir; `LICENSE` eklenmesi önerilir.