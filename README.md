# Üniversite Ders Materyalleri

Bu depo, bir üniversite öğrencisinin Veri Yapıları, Nesne Yönelimli Programlama ve İnternet Programlama dersleri kapsamında geliştirdiği çeşitli akademik materyalleri, laboratuvar projelerini, ders kodlarını, kişisel öğrenme uygulamalarını ve sınav örneklerini içeren kapsamlı bir koleksiyondur. Öğrenilen teorik bilgilerin pratik uygulamalarla pekiştirildiği bir öğrenme sürecini yansıtır ve temel bilgisayar bilimleri kavramlarını çeşitli dillerde somut örneklerle sunmayı hedefler.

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
Bu depo, bilgisayar bilimleri eğitiminin çeşitli aşamalarından elde edilen ders materyallerini, kod örneklerini ve projeleri bir araya getiren bir öğrenim portföyüdür. Temel olarak Veri Yapıları, Nesne Yönelimli Programlama ve İnternet Programlama alanlarındaki çalışmaların uygulanmasını ve anlaşılmasını sağlamaktadır. Kullanıcılar ve geliştiriciler için temel algoritmaların, veri yapılarının ve programlama paradigmalarının Java, Python ve HTML gibi dillerdeki somut örneklerini bulabilirler. Bu koleksiyon, teorik bilgilerin pratik uygulamalarla pekiştirildiği bir öğrenme yolculuğunun ürünlerini sergilemektedir. Her bir bölüm, ilgili dersin temel prensiplerini ve uygulamalarını keşfetmek için tasarlanmıştır.

## Özellikler
*   Çeşitli veri yapılarının (bağlı listeler, yığınlar, kuyruklar, AVL ve BST ağaçları) Java ile implementasyonlarını içerir.
*   Farklı sıralama algoritmalarının (Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort) Java ile uygulanmış örneklerini sunar.
*   Dizi işlemleri (ekleme, silme, arama) ve özyinelemeli fonksiyonlar gibi temel algoritma pratiklerini barındırır.
*   Nesne Yönelimli Programlama (OOP) prensiplerini Python dilinde sınıf, kalıtım ve nesne modelleme örnekleriyle gösterir.
*   Java dilinde sınıflar, nesneler, metotlar ve kullanıcı girişi gibi OOP temellerini uygulayan laboratuvar projelerini sunar.
*   HTML kullanarak basit bir web sayfasının nasıl oluşturulacağını gösteren bir İnternet Programlama örneği içerir.
*   Derslerde işlenen konuları pekiştirmek için hazırlanmış ders kodlarını ve kişisel öğrenme amaçlı pratik uygulamaları içerir.
*   Öğrenme ve pratik yapma süreçlerini destekleyen yapılandırılmış bir klasör organizasyonu sağlar.
*   Her bir proje veya örnek, ilgili konunun anlaşılmasına yardımcı olacak doğrudan, sade kodlama yaklaşımlarını benimser.

## Gereksinimler
Bu depodaki projeleri çalıştırmak için aşağıdaki yazılımların sisteminizde yüklü olması gerekmektedir:

*   **Git**: Depoyu klonlamak için.
*   **Java Development Kit (JDK) 8 veya üzeri**: Java tabanlı tüm projeleri (Veri Yapıları, OOP örnekleri) derlemek ve çalıştırmak için.
*   **Python 3.x**: Python tabanlı Nesne Yönelimli Programlama örneklerini çalıştırmak için.
*   **Modern Web Tarayıcısı**: HTML dosyalarını (örn. Chrome, Firefox, Edge) görüntülemek için.

## Kurulum ve çalıştırma

Projeleri yerel makinenizde kurmak ve çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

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
1.  Tercih ettiğiniz bir Entegre Geliştirme Ortamı'nı (IDE) (örneğin IntelliJ IDEA, Eclipse, VS Code) açın.
2.  "Open Project" veya "Import Project" seçeneğini kullanarak çalıştırmak istediğiniz projenin ana klasörünü (örneğin `Data Structures/Lab Projects/Essay-1/Project`) seçin.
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
2.  `ilkProgram.html` dosyasını doğrudan tercih ettiğiniz bir web tarayıcısında açın. Bunu dosya gezgininizden çift tıklayarak veya tarayıcınızın adres çubuğuna dosya yolunu (örneğin `file:///path/to/your/repo/Internet%20Programming/Lab/Essay-1/ilkProgram.html`) yazarak yapabilirsiniz.

## Yapılandırma
Bu depo, akademik öğrenme ve örnek kodları içerdiğinden, herhangi bir harici yapılandırma dosyası (örneğin `.env` dosyası) veya özelleştirilebilir ortam değişkenleri içermemektedir. Tüm bağımlılıklar ve ayarlar doğrudan kaynak kodunda veya temel çalışma zamanı ortamında (Java JDK, Python yorumlayıcısı) yönetilir.

| Değişken | Açıklama | Zorunlu |
|---|---|---|
| Yok | Bu depoda doğrudan yapılandırılması gereken harici değişkenler bulunmamaktadır. | Yok |

## Kullanılan teknolojiler
Bu depodaki projelerde çeşitli programlama dilleri ve temel teknolojiler kullanılmıştır:

*   **Java**: Veri Yapıları dersindeki tüm algoritmaların ve veri yapılarının implementasyonu, ayrıca Nesne Yönelimli Programlama'ya giriş seviyesi örnekler için kullanılmıştır.
*   **Python**: Nesne Yönelimli Programlama dersi sınav örnekleri ve sınıf/nesne modellemesi için kullanılmıştır.
*   **HTML**: İnternet Programlama dersi kapsamındaki basit web sayfası tasarımı ve ön yüz geliştirmesi için kullanılmıştır.

## Mimari ve klasör yapısı
Depo, üniversite ders konularına göre ana bölümlere ayrılmıştır: `Data Structures` (Veri Yapıları), `Internet Programming` (İnternet Programlama) ve `Object Oriented Programming` (Nesne Yönelimli Programlama). Her bir ana bölüm kendi içinde laboratuvar projeleri, ders kodları ve kişisel öğrenme materyallerini barındıracak şekilde daha alt kategorilere ayrılmıştır. Bu yapı, belirli bir dersle ilgili içerikleri kolayca bulmayı ve projeler arasında gezinmeyi amaçlamaktadır.

| Bölüm / klasör | Kısa açıklama |
|---|---|
| `Data Structures/` | Veri yapıları ve algoritmaları üzerine Java kodları ve projeleri. |
| `Data Structures/Lab Projects/` | Veri Yapıları dersi laboratuvar projeleri. |
| `Data Structures/Lesson Codes/` | Veri Yapıları dersi sırasında yazılan örnek kodlar. |
| `Data Structures/Self Learning/` | Veri yapıları ve algoritmaları için kişisel öğrenme ve pratik kodları. |
| `Internet Programming/` | Temel internet programlama örnekleri. |
| `Internet Programming/Lab/` | İnternet Programlama dersi laboratuvar çalışmaları. |
| `Object Oriented Programming/` | Nesne Yönelimli Programlama örnekleri. |
| `Object Oriented Programming/Exams/` | Nesne Yönelimli Programlama dersi sınav ve örnek kodları. |
| `README.md` | Projenin genel açıklamalarını içeren bu dosya. |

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

## API veya uç noktalar
Bu depo, yerel olarak çalıştırılmak üzere tasarlanmış akademik kod örnekleri ve uygulamalar içermektedir. Herhangi bir harici API veya ağ üzerinden erişilebilen uç nokta tanımlanmamıştır. İnternet Programlama bölümündeki HTML dosyası da yerel bir dosya olarak görüntülenir ve herhangi bir sunucu etkileşimi gerektirmez.

## Test ve kalite
Bu depoda, test otomasyonu için özel bir yapılandırma (örneğin `package.json` scripts, `composer scripts` veya CI/CD boru hattı) bulunmamaktadır. Ancak, yazılım kalitesini artırmak için aşağıdaki test ve kalite güvence yaklaşımları önerilir:

*   **Birim Testleri**: Her bir sınıf ve metot için girdi-çıktı davranışlarını doğrulayan birim testleri (Java için JUnit, Python için unittest/pytest) yazılması.
*   **Entegrasyon Testleri**: Birden fazla bileşenin bir araya gelerek doğru çalışıp çalışmadığını kontrol eden entegrasyon testleri eklenmesi.
*   **Kod Standardı ve Statik Analiz**: Kodun okunabilirliğini ve bakımını iyileştirmek için Java için Checkstyle/PMD, Python için Pylint/Flake8 gibi statik analiz araçlarının kullanılması.

## Dağıtım ve üretim notları
Bu depo, çoğunlukla akademik çalışma ve öğrenme amaçlı kod örneklerinden oluşmaktadır ve üretim ortamında dağıtım için hazır bir yapılandırma içermemektedir. Örneğin, Dockerfile, docker-compose veya bulut platformlarına özgü dağıtım betikleri bulunmamaktadır. Üretim ortamında dağıtım planlanması durumunda, her bir projenin diline ve çerçevesine uygun olarak aşağıdaki adımların belgelenmesi ve uygulanması önerilir:

*   **Bağımlılık Yönetimi**: Üretim bağımlılıklarının kesinleştirilmesi ve yönetilmesi.
*   **Derleme/Paketleme Adımları**: Java uygulamaları için JAR/WAR oluşturma gibi derleme adımlarının otomatikleştirilmesi.
*   **Ortam Değişkeni Yönetimi**: Veritabanı bağlantı bilgileri, API anahtarları gibi hassas bilgilerin güvenli bir şekilde yönetilmesi.
*   **Dağıtım Betikleri**: Uygulamanın sunuculara veya konteyner ortamlarına dağıtımını otomatikleştiren betiklerin (örneğin Docker) oluşturulması.

## Katkıda bulunma
Bu depo, kişisel akademik çalışmaların bir derlemesi olsa da, öğrenmeyi ve gelişimi destekleyici her türlü katkıya açıktır. Kod iyileştirmeleri, yeni özellikler, hata düzeltmeleri veya dokümantasyon geliştirmeleri gibi konularda katkıda bulunmak isterseniz, lütfen bir "issue" açarak veya bir "pull request" göndererek iletişime geçmekten çekinmeyin.

## Lisans
Lisans dosyası belirtilmemiştir; `LICENSE` eklenmesi önerilir.