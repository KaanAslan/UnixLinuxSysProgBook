========================
Bellek Eşlemli Dosyalar
========================

*Bellek eşlemli dosyalar (memory-mapped files)* 90'lı yıllarla birlikte işletim sistemlerine sokulmuş önemli
bir mekanizmadır. 90'ların ortalarında bellek eşlemli dosyalar POSIX IPC nesneleriyle birlikte UNIX türevi
sistemlere de resmi olarak girmiştir. macOS sistemleri de bellek eşlemli dosyaları desteklemektedir. Microsoft
ise ilk kez 32 bit Windows sistemlerinde (Windows NT (1993) ve sonra da Windows 95 (1995)) bellek eşlemli
dosyaları işletim sisteminin çekirdeğine dahil etmiştir.

Bellek eşlemli dosyalar (memory-mapped files) adeta diskte bulunan bir dosyanın prosesin sanal bellek alanına
çekilmesi anlamına gelmektedir. Biz bir disk dosyasını bellek tabanlı biçimde açıp kullandığımızda dosya sanki
bellekteymiş gibi bir durum oluşturulur. Biz bellekte göstericilerle dosyanın byte'larına erişiriz. Bellekte
birtakım değişiklikler yapıldığında bu değişiklikler dosyaya yansıtılmaktadır. Böylece dosya üzerinde işlemler
yapılırken ``read`` ve ``write`` sistem fonksiyonları yerine doğrudan göstericilerle bellek üzerinde işlem
yapılmış olur.

Örneğin ``read`` fonksiyonu ile dosyanın bir kısmını okumak isteyelim:

.. code-block:: c

    result = read(fd, buf, size);

Burada genellikle işletim sistemlerinde arka planda iki işlem yapılmaktadır: Önce dosyanın ilgili bölümü
işletim sisteminin çekirdeği içerisindeki bir önbellek alanına (bu alana tampon önbelleği ya da sayfa
önbelleği denilmektedir) çekilir. Sonra bu alandan bizim belirttiğimiz alana aktarım yapılır. Yani yukarıdaki
işlemde dosya okuması sırasında okunan bölge eğer önbellekte değilse önce önbelleğe çekilip sonra ``buf``
adresine kopyalama yapılmaktadır. Linux sistemlerinde dosyaların parçalarının tutulduğu RAM'deki önbelleğe
*sayfa önbelleği (page cache)* denilmektedir. Sayfa önbelleğinin amacı dosyaların parçalarının fiziksel
bellekte tutulup gerçek disk erişimlerinin azaltılmasıdır. Dosyanın ilgili kısmı zaten sayfa önbelleğindeyse
ikinci kez dosyadan artık okuma yapılmamaktadır. Bu süreci aşağıdaki şekille betimleyebiliriz:

.. code-block:: text

    ┌──────────────────────────────────────────────────────┐
    │ KULLANICI ALANI (user space)                         │
    │                                                      │
    │   result = read(fd, buf, size);                      │
    │                                                      │
    │              ┌────────────────────┐                  │
    │              │  buf (size byte)   │                  │
    │              └─────────▲──────────┘                  │
    │                        │                             │
    └────────────────────────┼─────────────────────────────┘
                             │ (2) Kopyalama: önbellek → buf
                             │     (copy_to_user)
    ┌────────────────────────┼─────────────────────────────┐
    │                        │  ÇEKİRDEK ALANI             │
    │                        │  (kernel space)             │
    │              ┌─────────┴──────────┐                  │
    │              │  Sayfa önbelleği   │                  │
    │              │   (page cache)     │                  │
    │              └─────────▲──────────┘                  │
    │                        │                             │
    └────────────────────────┼─────────────────────────────┘
                             │ (1) Okuma: disk → önbellek
                             │     (yalnızca önbellekte yoksa)
                     ┌───────┴────────┐
                     │      DİSK      │
                     │    (dosya)     │
                     └────────────────┘

Halbuki bellek eşlemli dosyalarda tipik olarak bu iki aktarım yerine tek aktarım yapılmaktadır. Biz bir
dosyayı bellek tabanlı biçimde açtığımızda dosyanın parçaları sayfa önbelleğine alınır ve bize verilen sanal
adres aslında sayfa önbelleğindeki dosyanın parçalarının bulunduğu fiziksel sayfalara yönlendirilir. Böylece
biz bellek eşlemli dosyaya gösterici yoluyla eriştiğimizde aslında doğrudan dosyanın sayfa önbelleğindeki
kısmına erişmiş oluruz. Bellek eşlemli dosyalara yazma yaptığımızda aslında biz yazmayı doğrudan sayfa
önbelleğine yapmış oluruz. Başka bir proses aynı dosyayı açtığında işletim sistemi onun için de aynı sayfa
önbelleğini kullandığı için bizim yazdıklarımızı o proses ``read`` işlemleriyle okuyabilmektedir. O proses
dosyaya ``write`` işlemleriyle yazma yaptığında da aslında yazılanlar sayfa önbelleğine yapıldığı için biz
yazılanları bellekte hemen görürüz. Ancak POSIX standartlarında bellek eşlemli dosyaların doğrudan sayfa
önbelleği gibi bir önbellek üzerinden çalışacağı yönünde bir garanti vermemiştir. Fakat modern UNIX türevi
sistemlerdeki tasarım bu biçimdedir. Bu tasarıma *birleştirilmiş tampon önbelleği (unified buffer cache)*
tasarımı da denilmektedir. Bu tasarımı aşağıdaki şekille betimleyebiliriz:

.. code-block:: text

            PROSES A (mmap)                       PROSES B (read/write)
    ┌──────────────────────────────┐        ┌──────────────────────────────┐
    │ p = mmap(NULL, len, PROT_... │        │ read(fd, buf, n);            │
    │          MAP_SHARED, fd, 0); │        │ write(fd, buf, n);           │
    │ p[0] = 'X';                  │        │                              │
    │                              │        │      ┌──────────────┐        │
    │  Sanal sayfalar              │        │      │     buf      │        │
    │  ┌──────────┐ ┌──────────┐   │        │      └──────┬───────┘        │
    │  │ p + 0    │ │ p + 4096 │   │        │             │                │
    │  └────┬─────┘ └────┬─────┘   │        │             │                │
    └───────┼────────────┼─────────┘        └─────────────┼────────────────┘
            │            │  Sayfa tablosu                 │ read : copy_to_user
            │            │  eşlemesi                      │ write: copy_from_user
            │            │  (kopyalama yok)               │ (kopyalama var)
    ┌───────┼────────────┼────────────────────────────────┼────────────────┐
    │       │            │      ÇEKİRDEK ALANI            │                │
    │  ┌────▼─────┐ ┌────▼─────┐                          │                │
    │  │ Fiziksel │ │ Fiziksel │                          │                │
    │  │ sayfa 0  │ │ sayfa 1  │◄─────────────────────────┘                │
    │  └────┬─────┘ └────┬─────┘                                           │
    │       │            │      SAYFA ÖNBELLEĞİ (page cache)               │
    │       │            │      Her iki proses aynı fiziksel               │
    │       │            │      sayfaları görür.                           │
    └───────┼────────────┼─────────────────────────────────────────────────┘
            │            │  readahead / writeback
         ┌──▼────────────▼──┐
         │   DİSK (dosya)   │
         └──────────────────┘

Bu şekildeki *PROSES A* bellek eşlemli dosya oluşturup buradan bir sanal adres elde etmiştir. Bu sanal adres
aslında sayfa tablosunda fiziksel bellekteki sayfa önbelleğinde bulunan dosyanın ilgili kısmına
yönlendirilmiştir. Yani *PROSES A* bu sanal adresi kullandığında aslında dosyanın sayfa önbelleğindeki
kısmına erişmiş olmaktadır. Şekilde *PROSES B* dosyaya yazma yapmıştır. ``write`` fonksiyonundaki ``buf``
içerisindeki byte'lar aynı sayfa önbelleğine aktarılmaktadır. Böylece ``write`` yapılan bilgiyi *PROSES A*
hemen bellekte görecektir.

Bu noktada kişilerin akıllarına şu soru gelmektedir? Biz bir dosyayı ``open`` ile açsak dosyanın tamamını
``read`` ile belleğe okusak sonra işlemleri bellek üzerinde yapsak, sonra da ``write`` fonksiyonu ile tek
hamlede yine onları diske yazsak bu yöntemin bellek eşlemli dosyalardan bir farkı kalır mı? Bu soruda
önerilen yöntem bellek eşlemli dosya çalışmasına benzemekle birlikte bellek eşlemli dosyalar bu sorudaki
çalışma biçiminden oldukça farklıdır. Birincisi, dosyanın tamamının belleğe okunması yine iki tamponun
devreye girmesine yol açmaktadır. İkincisi ise bellek eşlemli dosyalar yukarıda belirttiğimiz gibi doğrudan
sayfa önbelleği ile ilişkilendirilmektedir. Böylece her proses aslında dosyanın ilgili kısmına herhangi bir
biçimde eriştiğinde aynı önbelleği kullanır.

Bellek Eşlemli Dosya İşlemlerinin Adımları
==========================================

Bellekte eşlemli dosya işlemleri tipik olarak aşağıdaki adımlardan geçilerek gerçekleştirilmektedir:

1) Dosyanın Açılması: open
--------------------------

Dosya ``open`` fonksiyonuyla açılır ve bir dosya betimleyicisi elde edilir. Örneğin:

.. code-block:: c

    int fd;
    ...

    if ((fd = open("test.txt", O_RDWR)) == -1)
        exit_sys("open");

İleride de belirtileceğimiz gibi dosyalar bellek tabanlı olarak yaratılamazlar ve dosyalara bellek tabanlı
biçimde eklemeler yapılamaz. Yani zaten var olan dosyalar bellek tabanlı biçimde kullanılabilmektedir.

2) Dosyanın Eşlenmesi: mmap
---------------------------

Açılmış olan dosya ``mmap`` fonksiyonu ile prosesin sanal bellek alanına eşlenir. Yani işlemler adeta
önceki konuda gördüğümüz POSIX paylaşılan bellek alanlarına benzer bir biçimde yürütülmektedir. (Burada
``shm_open`` yerine ``open`` fonksiyonunun kullanıldığını varsayabilirsiniz.) eşleme işleminde genellikle
``MAP_SHARED`` bayrağı kullanılır. Eğer ``MAP_PRIVATE`` ile özel eşleme yapılırsa eşleme yapılan alana
yazma yapıldığında yazma dosyaya yansıtılmaz, *copy-on-write* mekanizması devreye girer. İşletim sistemi de
çalıştırılabilir dosyaları ve dinamik kütüphane dosyalarını ``MAP_PRIVATE`` ile özel eşleme yoluyla
belleğe yüklemektedir.

``mmap`` fonksiyonunun son iki parametresinin dosya betimleyicisi ve dosyada bir offset belirttiğini
anımsayınız. İşte bellek eşlemli dosyalarda dosya betimleyicisi olarak açmış olduğumuz dosyanın
betimleyicisini veririz. (Paylaşılan bellek alanlarında dosya betimleyicisi olarak ``shm_open``
fonksiyonundan elde edilen betimleyicinin verildiğini anımsayınız.) Offset olarak da dosyanın neresini
eşleyeceksek oranın başlangıç offset'ini veririz. (Eşleme sırasında dosya göstericisinin konumunun
bir önemi yoktur. Eşlemede offset zaten ayrıca belirtilmektedir.) Örneğin:

.. code-block:: c

    char *maddr;
    struct stat finfo;
    /* ... */

    if (fstat(fd, &finfo) == -1)
        exit_sys("fstat");

    if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
        exit_sys("mmap");

Burada biz önce dosyanın uzunluğunu ``fstat`` fonksiyonu ile elde ettik sonra da ``mmap`` fonksiyonu ile
dosyanın hepsini ``MAP_SHARED`` bayrağı ile eşledik. Artık dosya bellektedir ve biz dosya işlemleri
yerine gösterici işlemleri ile bellekteki dosyayı kullanabiliriz. Örneğin:

.. code-block:: c

    for (off_t i = 0; i < finfo.st_size; ++i)
        putchar(maddr[i]);

İstersek gösterici işlemleriyle dosyayı güncelleyebiliriz. Örneğin:

.. code-block:: c

    memcpy(maddr, "ankara", 6);

Burada biz *ankara* yazısını adeta dosyanın başına yazmış oluruz.

Eşleme işleminden sonra artık dosya betimleyicisi ``close`` fonksiyonuyla kapatılabilir. Yani kapatım için
unmap işleminin beklenmesine gerek yoktur.

.. code-block:: c

    close(fd);

3) Eşlemenin Kaldırılması: munmap
---------------------------------

Tıpkı POSIX paylaşılan bellek alanlarında olduğu gibi işimiz bittikten sonra yapılan eşleme işlemini
``munmap`` fonksiyonu ile serbest bırakabiliriz. Eğer bu işlemi yapmazsak proses sonlandığında zaten
eşlenmiş alanlar otomatik olarak unmap edilecektir. Örneğin:

.. code-block:: c

    if (munmap(maddr, finfo.st_size) == -1)
        exit_sys("munmap");

4) Dosya Betimleyicisinin Kapatılması: close
--------------------------------------------

Nihayet dosya betimleyicisi ``close`` fonksiyonuyla kapatılabilir. Yukarıda da belirttiğimiz gibi dosyayı
aslında eşleme işlemi yapıldıktan hemen sonra da kapatabiliriz:

.. code-block:: c

    close(fd);

Bellek Eşlemli Dosya Örneği
---------------------------

Aşağıdaki örnekte komut satırından alınan dosya bellek tabanlı biçimde açılmış ve dosyanın içindekiler ekrana
(``stdout`` dosyasına) yazdırılmıştır. Aynı zamanda dosyanın başındaki ilk 6 karakter değiştirilmiştir.
Programı çalıştırırken dosyanın başındaki ilk 6 karakterin bozulacağına dikkat ediniz.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <fcntl.h>
    #include <sys/stat.h>
    #include <unistd.h>
    #include <sys/mman.h>

    void exit_sys(const char *msg);

    int main(int argc, char *argv[])
    {
        int fd;
        char *maddr;
        struct stat finfo;

        if (argc != 2) {
            fprintf(stderr, "wrong number of arguments!...\n");
            exit(EXIT_FAILURE);
        }

        if ((fd = open(argv[1], O_RDWR)) == -1)
            exit_sys("open");

        if (fstat(fd, &finfo) == -1)
            exit_sys("fstat");

        if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
            exit_sys("mmap");

        for (off_t i = 0; i < finfo.st_size; ++i)
            putchar(maddr[i]);

        memcpy(maddr, "xxxxx", 6);        /* dosya güncelleniyor */

        if (munmap(maddr, finfo.st_size) == -1)
            exit_sys("munmap");

        close(fd);

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Bellek Eşlemli Dosyaların Açılması ve Kullanılmasındaki Ayrıntılar
==================================================================

Şimdi bellek eşlemli dosyaları (memory-mapped files) açarken ve kullanırken süreçteki bazı ayrıntılar
üzerinde duralım.

- Dosyayı bizim ``mmap`` fonksiyonundaki sayfa koruma özelliklerine uygun açmamız gerekir. Örneğin biz
  dosyayı ``O_RDONLY`` modunda açıp buna ilişkin sayfaları ``mmap`` fonksiyonunda ``PROT_READ|PROT_WRITE``
  olarak belirlersek ``mmap`` başarısız olur ve ``errno`` ``EACCES`` değeri ile set edilir. Eğer biz dosyayı
  ``O_RDWR`` modunda açtığımız halde ``mmap`` fonksiyonunda yalnızca ``PROT_READ`` kullanırsak bu durumda
  dosyaya yazma hakkımız olsa da sayfa özellikleri *read only* olduğu için o bellek bölgesine yazma
  yapılırken program ``SIGSEGV`` sinyali ile sonlandırılacaktır.

- Bellek eşlemli dosyaların ``O_WRONLY`` modunda açılması probleme yol açabilmektedir. Çünkü böyle açılmış
  olan bir dosyanın ``mmap`` fonksiyonunda ``PROT_WRITE`` olarak eşlenmesi gerekir. Halbuki Intel gibi
  bazı işlemcilerde ``PROT_WRITE`` zaten aynı zamanda okuma izni anlamına da gelmektedir. Yani örneğin
  Intel'de ``PROT_READ`` diye bir sayfa özelliği yoktur. Intel'de ``PROT_WRITE`` aslında
  ``PROT_READ|PROT_WRITE`` ile aynı anlamına gelmektedir. Dolayısıyla biz dosyayı ``O_WRONLY`` modunda açıp
  ``mmap`` fonksiyonunda ``PROT_WRITE`` özelliğini belirtirsek bu ``PROT_WRITE`` aynı zamanda okuma izni
  anlamına da geldiği için ``mmap`` başarısız olacak ve ``errno`` ``EACCES`` değeri ile set edilecektir.
  POSIX standartlarında da bellek eşlemli dosyaların (aynı durum ``shm_open`` için de geçerli) açılırken
  *read* özelliğinin olması gerektiği belirtilmiştir. Yani POSIX standartları da *bellek eşlemli dosyaların
  O_WRONLY modda açılamayacağını açılırsa mmap fonksiyonunun başarısız olacağını ve errno değerinin EACCES
  olarak set edileceğini* belirtmektedir.

- Bir dosyanın uzunluğu 0 ise biz ``mmap`` fonksiyonunda ``length`` parametresini 0 yapamayız. Fonksiyon
  doğrudan başarısızlıkla sonlanıp ``errno`` değeri ``EINVAL`` olarak set edilmektedir. Yani 0 uzunluklu
  dosyayı biz bellek tabanlı olarak açamayız.

- Anımsanacağı gibi ``mmap`` fonksiyonunun offset parametresinin Linux sistemlerinde sayfa uzunluğunun
  katlarında olması gerekiyordu (POSIX bunu *may require* biçiminde belirtmiştir). Yani Linux'ta biz dosyayı
  zaten ancak sayfa katlarından itibaren eşleyebilmekteyiz. Bu durumda Linux'ta zaten eşlemeden elde
  edilen adresler sayfa katlarına ilişkindir.

- Biz normal bir dosyayı büyütmek için dosya göstericisini EOF durumuna çekip yazma yapıyorduk. Ya da benzer
  işlemi ``truncate`` ve ``ftruncate`` fonksiyonlarıyla da dosyayı büyütebiliyorduk. Halbuki bellek tabanlı
  olarak açılmış olan dosyalar bellek üzerinde hiçbir biçimde büyütülememektedir.

- Biz bir dosyayı ``mmap`` fonksiyonu ile dosya uzunluğundan daha fazla uzunlukta eşleyebiliriz. Örneğin
  dosya 10000 byte uzunlukta olduğu halde biz dosyayı 20000 byte olarak eşleyebiliriz. Bu durumda
  ``mmap`` fonksiyonu başarısız olmaz. Dosyanın bellekteki son sayfasına erişimde de bir sorun oluşmaz.
  Örneğin sayfaların 4K = 4096 byte büyüklüğünde olduğunu varsayalım (tipik değer). Bu dosya için fiziksel
  bellekte 3 sayfa tahsis edilecektir:

  .. code-block:: text

                   ┌──────────────────┐
                   │                  │
                   │     Sayfa 0      │  4096 byte
                   │                  │
                   ├──────────────────┤
      10000 byte   │                  │
      (dosya       │     Sayfa 1      │  4096 byte
      uzunluğu)    │                  │
                   ├──────────────────┤
                   │     Sayfa 2      │  1808 byte (dosya verisi)
                   ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤
                   │╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱│
                   │╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱│  2288 byte (boş)
                   │╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱╱│
                   └──────────────────┘

  Görüldüğü gibi dosyanın son kısmındaki sayfada 2288 byte kullanılmayan bir alan bulunmaktadır. İşte bu
  alana erişimde bir sakınca yoktur. Ancak bu alana yapılan yazmalar dosyaya yansıtılmayacaktır. Biz
  örneğimizde bu dosyanın 20000 byte olarak eşlendiğini varsaydık. Ancak işletim sistemi ``3 * 4096``'nın
  dışında gerçek anlamda bir sanal bellek tahsisatı ya da fizik bellek tahsisatı yapmamaktadır. Örneğimizde
  ``3 * 4096``'dan itibaren 20000 byte'a kadar erişimler ``SIGBUS`` sinyalinin oluşmasına yol açacaktır.
  ``SIGBUS`` sinyali prosesin sonlandırılmasına neden olmaktadır. Yani bu durumda erişimi yapan program
  çökmektedir.

Sayfa Önbelleği ve Unified Buffer Cache
=======================================

Bellek eşlemli dosyaların çalışma mekanizmasının iyi anlaşılması için ``read`` ve ``write`` işlemlerinin nasıl
yapıldığı hakkında bazı ayrıntıların bilinmesi gerekir. Biz aslında kursumuzun dosya işlemlerini ele
aldığımız bölümde bu ayrıntılardan bahsetmiştik. Burada yeniden işletim sisteminin dosyalar için oluşturduğu
önbellek mekanizmasından bahsetmek istiyoruz.

Biz ``write`` POSIX fonksiyonuyla dosyaya bir yazma yaptığımızda ``write`` fonksiyonu genellikle doğrudan bu
işlemi yapan bir sistem fonksiyonunu çağırmaktadır. Örneğin Linux sistemlerinde ``write`` fonksiyonu,
``sys_write`` isimli sistem fonksiyonunu çağırır. Peki bu ``sys_write`` sistem fonksiyonu ne yapmaktadır?
Genellikle işletim sistemlerinde dosyaya yazma yapan sistem fonksiyonları hemen yazma işlemini diske
yapmazlar. Önce çekirdek içerisindeki bir önbelleğe yazma yaparlar. Aktarım bu önbellekten dosyaya başka bir
periyotta yapılmaktadır. Linux sistemlerinde eskiden bu önbelleğe *tampon önbelleği (buffer cache)*
deniliyordu. Sonradan çekirdek sistemi biraz değiştirildi ve bu önbelleğe *sayfa önbelleği (page cache)*
denilmeye başlandı. İşte bu önbellek sistemi işletim sisteminin bir *çekirdek thread'i* tarafından belli
periyotlarla diske flush edilmektedir. Yani biz dosyaya ``write`` fonksiyonu ile yazma yaptığımızda aslında bu
yazılanlar önce çekirdek içerisindeki sayfa önbelleğine yazılmakta ve işletim sisteminin bağımsız çalışan
başka bir akışı tarafından çok bekletilmeden diske flush edilmektedir. Sayfa önbelleği dosya okumalarında da
benzer biçimde kullanılmaktadır. Bu önbellek mekanizması sayesinde gereksiz disk erişimleri elimine edilmekte
ve bunun sonucu olarak önemli bir performans kazancı sağlanmaktadır.

POSIX standartlarına göre ``read`` ve ``write`` fonksiyonu geri döndüğünde artık işlem tamamlanmıştır.
``write`` fonksiyonu geri döndüğünde sistem genelinde aynı dosyanın aynı kısmından ``read`` yapan prosesler bu
``write`` tarafından yazılmış olanları okumak zorundadır. Yukarıda da belirttiğimiz gibi bellek eşlemli
dosyalar da zaten aynı önbelleği kullanmaktadır. Bu tasarıma *unified buffer cache* dendiğini belirtmiştik.

Peki biz bir dosyayı bellek tabanlı olarak açıp o bellek alanını güncellediğimizde oradaki güncellemelerin
başka prosesler tarafından ``read`` işlemi sırasında görüleceği POSIX standartlarında garanti edilmiş midir?
İşte POSIX standartları *unified buffer cache* tasarımını zorunlu tutmamaktadır. Bu nedenle POSIX genelinde
bir dosya bellek tabanlı bir biçimde açıldıktan sonra onun üzerinde bellek tabanlı olarak yapılan işlemlerin
diğer prosesler tarafından görüleceği garantisi verilmemiştir. Ancak artık modern UNIX türevi sistemlerin
hemen hepsi *unified buffer cache* tasarımını kullanmaktadır.

Aşağıdaki programda dosya bellek tabanlı olarak açıldıktan sonra dosyaya bellek üzerinde yazma yapılıp akış o
noktada bekletilmiştir:

.. code-block:: c

    if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
        exit_sys("mmap");

    memcpy(maddr, "xxxxxx", 6);

    printf("Press ENTER to continue...\n");
    getchar();

Bu program yazma yaptıktan sonra beklerken başka bir terminalde aynı dosyanın başını ``head`` komutuyla
görüntüleyiniz:

.. code-block:: text

    $ head test.txt

``head`` komutu dosyayı ``open`` fonksiyonuyla açıp ``read`` ile okuma yapıp içeriğini göstermektedir. Burada
yazma işleminin bellekte yapılır yapılmaz başka programlar tarafından hemen görüldüğü anlaşılacaktır.

.. code-block:: c
    :caption: mmap-file.c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <fcntl.h>
    #include <sys/stat.h>
    #include <unistd.h>
    #include <sys/mman.h>

    void exit_sys(const char *msg);

    int main(int argc, char *argv[])
    {
        int fd;
        struct stat finfo;
        char *maddr;

        if (argc != 2) {
            fprintf(stderr, "wrong number of arguments!..\n");
            exit(EXIT_FAILURE);
        }

        if ((fd = open(argv[1], O_RDWR)) == -1)
            exit_sys("open");

        if (fstat(fd, &finfo) == -1)
            exit_sys("fstat");

        if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
            exit_sys("mmap");

        memcpy(maddr, "xxxxxx", 6);

        printf("Press ENTER to continue...\n");
        getchar();

        close(fd);

        if (munmap(maddr, finfo.st_size) == -1)
            exit_sys("munmap");

        printf("Ok\n");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

msync Fonksiyonu
================

Yukarıda da belirttiğimiz gibi her ne kadar Linux gibi *unified buffer cache* tasarımını kullanan işletim
sistemlerinde bellek eşlemli dosyalar üzerinde yapılan işlemler sistem genelinde ``read``/``write``
işlemleri tarafından görülse de POSIX standartlarında bunun bir garantisi yoktur. POSIX standartlarında
bellek eşlemli dosyalar üzerinde yapılan işlemler ile ``read``/``write`` mekanizmasıyla yapılan işlemlerin
tutarlılığının sağlanması için ``msync`` isimli fonksiyon bulundurulmuştur. ``msync`` fonksiyonunun
prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    int msync(void *addr, size_t len, int flags);

Fonksiyonun birinci parametresi bellek eşlemli dosyaya ilişkin bellek alanının adresini, ikinci parametresi
alanın uzunluğunu belirtmektedir. POSIX standartlarına göre birinci parametrede belirtilen adresin *sayfa
katlarında olması zorunlu değildir, ancak işletim sistemi bunu zorunlu yapabilir (may require)*. Linux
sistemlerinde bu adresin sayfa katlarında olması zorunlu tutulmuştur. POSIX standartlarına göre ikinci
parametrede belirtilen uzunluğu kapsayan tüm sayfalar işleme sokulmaktadır. (Örneğin birinci parametrede
belirtilen adres sayfa katlarında olsun. Biz ikinci parametre için 7000 girersek sayfa uzunluğu 4K ise sanki
8192 girmişiz gibi etki oluşacaktır.) Fonksiyonun son parametresi flush işleminin yönünü belirtmektedir. Bu
parametre aşağıdaki bayraklardan yalnızca birini alabilir:

``MS_SYNC``: Burada yön bellekten diske doğrudur. Yani biz bellek eşlemli dosyanın bellek alanında değişiklik
yaptığımızda bunun diskteki dosyaya yansıtılabilmesini garanti etmek için ``MS_SYNC`` bayrağını
kullanabiliriz. Bu bayrak aynı zamanda ``msync`` fonksiyonu geri döndüğünde flush işleminin bittiğinin garanti
edilmesini sağlamaktadır. Yani bu bayrağı kullandığımızda ``msync`` fonksiyonu flush işlemi bitince geri
dönmektedir.

``MS_ASYNC``: ``MS_SYNC`` bayrağı gibidir. Ancak bu bayrakta flush işlemi başlatılıp ``msync`` fonksiyonu
hemen geri döner. Yani bu bayrakta ``msync`` geri döndüğünde flush işlemi başlatılmıştır ancak bitmiş olmak
zorunda değildir.

``MS_INVALIDATE``: Bu bayrak dosyanın bellekteki kısmını geçersiz hale getirmektedir. Böylece ilgili bellek
alanına erişildiğinde dosyanın ilgili kısmı yine belleğe çekilir. Dolaylı olarak bu bayrak diskten belleğe
tutarlılık işlevini yerine getirmektedir.

``munmap`` işlemi ile bellek eşlemli dosyanın bellek alanı unmap edilirken zaten ``msync`` işlemi
yapılmamaktadır.

Fonksiyon başarı durumunda 0 değerine, başarısızlık durumunda -1 değerine geri dönmektedir.

Bu durumda biz POSIX standartlarına uygunluk bakımından örneğin bir bellek eşlemli dosyanın bellek alanına bir
şeyler yazdığımızda o alanın flush edilmesi için ``MS_SYNC`` ya da ``MS_ASYNC`` bayraklarıyla ``msync``
çağrısını yapmamız gerekir:

.. code-block:: c

    if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
        exit_sys("mmap");

    memcpy(maddr, "ankara", 6);

    if (msync(maddr, 6, MS_SYNC) == -1)        /* bellekteki değişiklikler diske flush ediliyor */
        exit_sys("msync");

Burada ``msync`` fonksiyonuna biz uzunluk olarak 6 değerini geçtik. Tabii sistem aslında bir sayfayı flush
etmektedir.

Yine POSIX standartlarına uygunluk bakımından dışarıdan bir prosesin bellek eşlemli dosyada değişiklik yapması
durumunda onun bellek eşlemli dosyanın bellek alanına yansıtılabilmesi için ``MS_INVALIDATE`` bayrağı ile
``msync`` fonksiyonunun çağrılması gerekmektedir. Örneğin:

.. code-block:: c

    if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
        exit_sys("mmap");

    /* başka bir proses dosya üzerinde değişiklik yapmış olsun */

    if (msync(maddr, finfo.st_size, MS_INVALIDATE) == -1)        /* diskteki değişiklikler belleğe yansıtılıyor */
        exit_sys("msync");

``msync`` fonksiyonunda yalnızca tek bir bayrak kullanılabilmektedir. Bu nedenle iki işlemi
``MS_SYNC|MS_INVALIDATE`` biçiminde birlikte yapmaya çalışmayınız.

Linux gibi *unified buffer cache* tasarımına sahip olan sistemlerde ``msync`` kullanılmasına hiç gerek yok
mudur? Biz bellek eşlemli dosyalardaki bellek alanının işletim sisteminin sayfa önbelleği üzerinde
oluşturulduğunu ve bu sayfa önbelleğinin işletim sistemi tarafından belli periyotlarla flush edildiğini
belirtmiştik. İşte Linux gibi *unified buffer cache* tasarımına sahip olan sistemlerde programcı işletim
sisteminin sayfa önbelleğinin otomatik flush yapmasını beklemeden ``msync`` fonksiyonuyla flush işlemini o
anda yapmak isteyebilir. Bu tür gereksinimler çok seyrek ortaya çıkmaktadır.

Aşağıda ``msync`` fonksiyonunun kullanımına ilişkin bir örnek verilmiştir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <fcntl.h>
    #include <sys/stat.h>
    #include <unistd.h>
    #include <sys/mman.h>

    void exit_sys(const char *msg);

    int main(int argc, char *argv[])
    {
        int fd;
        char *maddr;
        struct stat finfo;

        if (argc != 2) {
            fprintf(stderr, "wrong number of arguments!...\n");
            exit(EXIT_FAILURE);
        }

        if ((fd = open(argv[1], O_RDWR)) == -1)
            exit_sys("open");

        if (fstat(fd, &finfo) == -1)
            exit_sys("fstat");

        if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
            exit_sys("mmap");

        memcpy(maddr, "ankara", 6);

        if (msync(maddr, 6, MS_SYNC) == -1)
            exit_sys("msync");

        printf("Press ENTER to continue...\n");

        if (munmap(maddr, finfo.st_size) == -1)
            exit_sys("munmap");

        close(fd);

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Özel Eşleme (MAP_PRIVATE) ve Copy-on-Write
==========================================

Peki bellek eşlemli dosyanın ``MAP_PRIVATE`` ile özel eşlenmesinin bir amacı olabilir mi? İşte daha
önceden de belirttiğimiz gibi özel eşleme *copy-on-write* denilen mekanizması için kullanılmaktadır.
Örneğin iki proses aynı dosyayı ``MAP_PRIVATE`` ile özel eşlerse işletim sistemi bu iki prosesin dosyasını
fiziksel bellekte aynı sayfa önbelleğini (page cache) belirtecek biçimde ayarlar, ancak proseslerden biri
dosyaya yazma yaptığında bu yazma dosyaya değil, önbelleğin o anda çıkartılan başka bir kopyasına
yapılmaktadır. Yani *copy-on-write* şu anlama gelmektedir: *Okuma yapıldığı sürece aynı tamponu paylaş, yazma
yapıldığında o sayfayı ayır*. *Copy-on-write* yapıldığında işletim sistemi sanal bellekte yer açmak için
kopyası çıkartılmış sayfayı artık takas dosyalarına (swap files) yazmaktadır.

Bellek eşlemli dosyalarda özel eşleme özellikle işletim sistemi tarafından *çalıştırılabilir
(executable)* dosyaların ve *dinamik kütüphanelerin* yüklenmesi sürecinde kullanılmaktadır. Bir ELF
dosyasının içerisinde tipik olarak aşağıdaki üç bölüm (section) bulunmaktadır:

.. code-block:: text

    .text
    .data
    .bss

ELF formatı *bölümlerden (sections)* oluşmaktadır. ``exec`` fonksiyonları ELF formatını yüklerken read-only
olmayan her bölümü özel eşleme yaparak bellek tabanlı bir biçimde belleğe yüklemektedir. Dolayısıyla bir
programı ikinci kez çalıştırdığımızda aslında mümkün olduğunca aynı fiziksel bellek kullanılmakta bir proses
yazma yaptığında ilgili sayfa *copy-on-write* mekanizması yoluyla birbirinden ayrılmaktadır. Yani özel
eşlemeyi işletim sistemi çalıştırılabilir program dosyalarını ve dinamik kütüphane dosyalarını yüklerken
de kullanmaktadır.

Anonim Eşleme (MAP_ANONYMOUS)
=============================

Şimdi de ``mmap`` fonksiyonunun ``MAP_ANONYMOUS`` bayrağı üzerinde durmak istiyoruz. Bu bayrakla eşleme
yapıldığında bu duruma Linux sistemlerinde *anonim eşleme (anonymous mapping)* denilmektedir. Anonim
eşleme, dosya üzerinde (yani bellek eşlemli dosya biçiminde) bir betimleyici kullanarak
yapılamamaktadır. Dolayısıyla anonim eşleme yapılırken ``mmap`` fonksiyonunun son iki parametresi olan
``fd`` ve ``offset`` parametreleri dikkate alınmamaktadır. Ancak her ne kadar bu iki parametre dikkate
alınmıyorsa da POSIX standartları anonim eşleme yapılırken ``fd`` parametresine -1, ``offset``
parametresine de 0 girilmesini zorunlu tutmaktadır.

Peki anonim eşleme nedir? Anonim eşlemede *kalıcı yer olarak (backing store)* dosya değil doğrudan
işletim sisteminin *takas dosyaları* kullanılmaktadır. Böylece aslında anonim eşleme adeta bellek
tahsisatı anlamına gelmektedir. Zaten glibc kütüphanesindeki ``malloc`` ve ``realloc`` fonksiyonları
(``calloc`` zaten ``malloc`` çağrılarak yazılmıştır) arka planda heap alanını ``brk`` fonksiyonuyla ya da
anonim eşlemelerle oluşturmaktadır. *glibc* kütüphanesinde ``malloc`` fonksiyonu tipik olarak şöyle
gerçekleştirilmiştir:

- Eğer programın ana thread'inde 128K'yı geçmeyen tahsisatlar yapılıyorsa doğrudan ``brk`` fonksiyonuyla
  *program break adresi* kaydırarak heap alanını büyütmektedir.

- Eğer programın diğer thread'lerinde tahsisat yapılıyorsa ya da 128K'dan büyük bir alan tahsis ediliyorsa bu
  durumda ``malloc`` ``mmap`` fonksiyonuyla tahsisatı yapıp orayı heap organizasyonuna dahil etmektedir.

Peki biz ``malloc`` ile tahsisat yapmak yerine tahsisatı ``mmap`` fonksiyonuyla anonim eşleme ile yapamaz
mıyız? Tabii yapabiliriz. Ancak anonim eşleme sayfa katlarında tahsisat yapmaktadır. Oysa ``malloc``
fonksiyonu byte temelinde tahsisat yapar. Bu durumda anonim eşleme yerine ``malloc`` işlemi genel olarak
daha uygundur. Fakat yine de büyük blokların tahsis edilmesi gibi durumlarda anonim eşleme daha doğrudan
ve daha hızlı bir tahsisata olanak verebilmektedir. Zaten *glibc* kütüphanesi 128K'ya eşit ya da ondan büyük
olan ``malloc`` tahsisatlarında doğrudan tahsisatı ``mmap`` fonksiyonuyla yapmaktadır.

Yukarıda da belirttiğimiz gibi ``mmap`` fonksiyonunda ``MAP_ANONYMOUS`` kullanıldığında fonksiyonun ``fd``
ve ``offset`` parametreleri dikkate alınmamaktadır. Ancak POSIX standartları ``fd`` parametresinin -1,
``offset`` parametresinin de 0 olarak girilmesini zorunlu tutmaktadır. Bu parametreler bu biçimde girilmezse
fonksiyon bunları kullanmayacak olsa da başarısızlıkla geri dönebilmektedir.

Görüldüğü gibi ``mmap`` fonksiyonu paylaşılan bellek alanları için ve bellek eşlemli dosya işlemi yapmak için
kullanılmanın yanı sıra tamamen bellek tahsisatı için de kullanılabilmektedir. ``mmap`` fonksiyonunun bellek
tahsisatı amacıyla kullanımına *anonim eşleme (anonymous mapping)* denilmektedir.

``MAP_ANONYMOUS`` bayrağı tek başına değil ``MAP_PRIVATE`` ya da ``MAP_SHARED`` ile birlikte
kullanılmaktadır. En normal durum ``MAP_ANONYMOUS`` bayrağı ile ``MAP_PRIVATE`` bayrağının birlikte
kullanılmasıdır. Peki ``MAP_ANONYMOUS|MAP_PRIVATE`` ile ``MAP_ANONYMOUS|MAP_SHARED`` arasında ne farklılık
vardır? İşte bu iki eşleme arasında ``fork`` işlemi söz konusu olduğunda farklılık oluşmaktadır.
``MAP_ANONYMOUS|MAP_SHARED`` uygulandığında ``fork`` yapıldıktan sonra anonim eşleme alt prosese aynı
biçimde aktarılmaktadır. Yani bu durumda alt proses ve üst proses tahsis edilmiş alanı da takas alanını da
ortak kullanacaktır. Biri o alanda değişiklik yaptığında diğeri o değişikliği görecektir. Ancak
``MAP_ANONYMOUS|MAP_PRIVATE`` ile eşleme yapıldığında proseslerden biri alana bir şey yazdığında artık
*copy-on-write* mekanizması devreye girecek ve yazılanı diğer proses görmeyecektir. Örneğin ``malloc``
fonksiyonu da arka planda büyük alanları ``mmap`` ile tahsis ederken ``MAP_ANONYMOUS|MAP_PRIVATE`` ile
eşleme yapmaktadır.

Aşağıdaki örnekte ``mmap`` ile anonim eşleme örneği verilmiştir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <sys/mman.h>

    void exit_sys(const char *msg);

    int main(int argc, char *argv[])
    {
        char *maddr;

        if ((maddr = (char *)mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_ANONYMOUS|MAP_PRIVATE, -1, 0)) == MAP_FAILED)
            exit_sys("mmap");

        strcpy(maddr, "ankara");
        puts(maddr);

        if (munmap(maddr, 4096) == -1)
            exit_sys("munmap");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Eşlenen Alanların Sıfırlanması
------------------------------

POSIX standartlarına göre ``mmap`` fonksiyonunda bir tahsisat yapıldığında dosyaya ilişkin olmayan tüm alanlar
otomatik olarak sıfırlanmaktadır. Linux sistemlerinde de durum böyledir. Default olarak anonim eşleme
yapıldığında da tahsis edilen alan sıfırlanmaktadır. Ancak Linux'ta, POSIX'te olmayan ``MAP_UNINITIALIZED``
isimli bir bayrak da vardır. Eğer bu bayrak kullanılırsa tahsis edilen alanlar sıfırlanmaz. Bazen programcılar
tahsisatı hızlandırmak için ``MAP_ANONYMOUS|MAP_PRIVATE|MAP_UNINITIALIZED`` biçiminde bayrak kombinasyonu
kullanabilmektedir.

Daha önceden de çalıştırılabilir dosyaların ``exec`` fonksiyonları tarafından *bölüm bölüm (section
section)* belleğe ``mmap`` fonksiyonuyla eşlendiğini belirtmiştik. İşte ilk değer verilmemiş global
değişkenlerin bulunduğu *.bss* alanı da zaten eşleme yapılırken sıfırlanmaktadır.

O_DIRECT Bayrağı
================

Bu ``open`` fonksiyonunda Linux'a özgü ``O_DIRECT`` bayrağından da bahsetmek istiyoruz. Bir dosya ``open``
fonksiyonuyla açılırken ``O_DIRECT`` bayrağı kullanılırsa artık o dosyayla ilgili işlemlerde Linux'un sayfa
önbelleği devre dışı bırakılmaktadır. Yani örneğin böyle bir dosyadan okuma yapıldığında okunanlar hiç sayfa
önbelleğine alınmadan doğrudan ``read`` fonksiyonunda belirtilen tampona kopyalanmaktadır. Benzer biçimde
``O_DIRECT`` ile açılmış bir dosyaya ``write`` fonksiyonu ile yazma yapılırken yazılanlar doğrudan önbelleğe
uğramadan dosyaya aktarılmaktadır. ``O_DIRECT`` bayrağı Linux'un sayfa önbelleğini devre dışı bıraktığı için
normal uygulamalarda bu bayrağın kullanılması tavsiye edilmemektedir. Ancak bazı özel durumlarda (örneğin
önbelleklemenin programcının kendisi tarafından yapılması durumunda ya da iki kez tamponlamanın önüne
geçilmesinin kritik olduğu durumlarda) bu bayraktan faydalanılabilmektedir.

Sayfaların Belleğe Kilitlenmesi
===============================

Sanal bellek kullanan işletim sistemlerinde bellek baskısı altında sayfalar bellekten atılabilmektedir. Bu
işlem bazı özel uygulamalar için *zaman kaybı* oluşturma eğilimindedir. İşte işletim sistemleri özel durumlar
için sayfaları bellekte kilitleyen yani bellek baskısı altında onların bellekten atılmasını önleyen lock
mekanizmaları da bulundurabilmektedir. Bir sayfa belleğe kilitlendiğinde artık o sayfa fiziksel RAM'de yer
açmak için işletim sistemi tarafından *swap-out* yapılmamaktadır. Bir sayfanın belleğe lock edilmesinin iki
avantajı vardır:

1) Bu sayede *swap-out* yapılmayacağı için göreli bir hız kazancı sağlanır. Özellikle gerçek zamanlı
   uygulamalarda bu tür hız kazançları önemli olabilmektedir.

2) Bu sayede takas dosyalarından bilgi çalmaya çalışan programlar engellenmiş olur. Tabii takas dosyalarından
   bilgi çalmak da özel kandırmacalarla özel durumlarda ancak mümkün olabilmektedir.

Peki bir proses istediği kadar sanal sayfayı belleğe kilitleyebilir mi? Şüphesiz eğer prosesler istedikleri
kadar sanal sayfayı belleğe kilitleyebilselerdi takas işlemleri konusunda -dolayısıyla sanal bellek kullanımı
konusunda- bir baskı oluşurdu. Bu nedenle işletim sistemlerinde uygun önceliğe sahip olmayan proseslerin
belleğe kilitleyebileceği sayfa sayısında bir sınırlama yapılmaktadır. Linux'ta uygun önceliğe sahip olmayan
proseslerin kilitleyebileceği sayfa sayısı ``RLIMIT_MEMLOCK`` isimli kaynak limitiyle belirlenmiştir. Bu
kaynak limitinin hem hard hem de soft değeri varsayılan durumda güncel çekirdeklerde 8 MB'dir. Ancak Linux
dağıtımları bu değeri değiştirebilmektedir. O anda çalışmakta olan çekirdeğin uyguladığı gerçek limitler
*proc* dosya sisteminden aşağıdaki gibi görüntülenebilir:

.. code-block:: text

    $ grep "locked memory" /proc/self/limits
    Max locked memory         506949632            506949632            bytes

Ya da doğrudan ``ulimit`` komutuyla da görüntüleme yapılabilir:

.. code-block:: text

    $ ulimit -l
    495068

Ancak yukarıda da belirttiğimiz gibi Linux sistemlerinde *uygun önceliğe sahip olan (appropriate privileges)*
prosesler istedikleri kadar sayfayı kilitleyebilmektedir. Yani bu prosesler ``RLIMIT_MEMLOCK`` limitlerinden
etkilenmemektedir.

Burada bir noktaya dikkatinizi çekmek istiyoruz. Her proses bu kadar büyük bir alanı belleğe kilitlerse bellek
yetersizliği oluşabilir. Bu nedenle Linux çekirdeği kilitleme sırasında başka kontroller de yapmaktadır.

mlock ve munlock Fonksiyonları
------------------------------

Sayfaların belleğe kilitlenmesi için bir ``mlock`` isimli POSIX fonksiyonu kullanılmaktadır. Fonksiyonun
prototipi şöyledir:

.. code-block:: c

    int mlock(const void *addr, size_t len);

Fonksiyon birinci parametresiyle belirtilen adresten itibaren ikinci parametresiyle belirtilen uzunluktaki
bellek alanını belleğe kilitlemektedir. Buradaki adres + uzunluk içerisinde kalan tüm sayfalar
kilitlenmektedir. (Yani adres bir sayfanın başına hizalanmamışsa uzunluk da başka bir sayfanın ortalarına
kadar gidiyorsa baştaki ve sonraki her iki sayfa lock işlemine dahil edilmektedir.) POSIX standartlarında
birinci parametrede belirtilen adresin ilgili sistem tarafından sayfa katlarında olmasının zorunlu
tutulabileceği (may require) belirtilmiştir. Uzunluk parametresi herhangi bir değerde olabilir. Linux
sistemlerinde birinci parametrede belirtilen adresin sayfa katlarında olması zorunluluğu yoktur. Fonksiyon
başarı durumunda 0 değerine, başarısızlık durumunda -1 değerine geri dönmektedir. ``errno`` uygun biçimde set
edilmektedir.

``mlock`` fonksiyonu ile kilitlenmeye çalışılan sayfalar o anda RAM'de değilse ``mlock`` önce onları RAM'e
alıp kilitlemektedir. Yani fonksiyon başarılı bir biçimde geri döndüğünde kesinlikle sayfalar o anda RAM'de
bulunmaktadır.

``mlock`` ile belleğe kilitlenen sayfaların kilidini açmak için ``munlock`` POSIX fonksiyonu bulundurulmuştur.
Fonksiyonun prototipi şöyledir:

.. code-block:: c

    int munlock(const void *addr, size_t len);

Fonksiyonun birinci parametresi unlock edilecek sayfalara ilişkin adresi, ikinci parametresi de uzunluğu
belirtmektedir. Yine bu adres + uzunluk değerini içeren tüm sayfalar unlock edilmektedir. Fonksiyon başarı
durumunda 0 değerine, başarısızlık durumunda -1 değerine geri döner ve ``errno`` uygun biçimde set edilir.
Tabii en kötü olasılıkla proses sonlandığında ya da ``exec`` işlemi uygulandığında sayfalar zaten unlock
edilip boşaltılmaktadır. POSIX standartlarında işletim sisteminin ``munlock`` fonksiyonunun birinci
parametresinin sayfa katlarında olmasını zorunlu tutabileceği (may require) belirtilmiştir. Linux
sistemlerinde bu adres parametresinin sayfa katlarında olması zorunlu değildir.

``mlock`` ve ``munlock`` fonksiyonlarında bir sayaç mekanizması yoktur. Yani bir alan birden fazla kez lock
yapılsa bile tek bir unlock işlemi ile unlock yapılabilmektedir.

Aşağıdaki örnekte ``mlock`` fonksiyonu ile bir global dizinin bulunduğu sanal sayfa kilitlenmiştir. Tabii bu
örnekte aslında dizi 4096 byte olmasına karşın iki sayfa da kilitlenmiş olabilir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <sys/mman.h>

    void exit_sys(const char *msg);

    char buf[4096];

    int main(void)
    {
        if (mlock(buf, 4096) == -1)
            exit_sys("mlock");

        printf("Ok\n");

        if (munlock(buf, 4096) == -1)
            exit_sys("munlock");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

mlockall ve munlockall Fonksiyonları
------------------------------------

Bir prosesin bütün sayfalarını lock etmek için ``mlockall`` POSIX fonksiyonu kullanılabilmektedir:

.. code-block:: c

    int mlockall(int flags);

Buradaki ``flags`` parametresi aşağıdaki sembolik sabitlerin bit OR işlemine sokulmasıyla oluşturulur:

``MCL_CURRENT``: Şu anda RAM'de olan tüm sayfaların kilitleneceği anlamına gelir.

``MCL_FUTURE``: Bundan sonra RAM'e alınacak tüm sayfaların kilitleneceği anlamına gelir. Fonksiyon başarı
durumunda 0 değerine, başarısızlık durumunda -1 değerine geri dönmektedir.

``munlockall`` POSIX fonksiyonu ise ters işlemi yapmaktadır:

.. code-block:: c

    int munlockall(void);

``mlockall`` fonksiyonu yine prosesin ``RLIMIT_MEMLOCK`` kaynak limitinden etkilenmektedir. Bunun soft değeri
mevcut çekirdeklerde oldukça yükseltilmiştir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <sys/mman.h>

    void exit_sys(const char *msg);

    char buf[1000000];

    int main(void)
    {
        if (mlockall(MCL_CURRENT|MCL_FUTURE) == -1)
            exit_sys("mlock");

        printf("Ok\n");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

MAP_LOCKED Bayrağı
------------------

Sayfa kilitleme işlemi Linux sistemlerinde ``mmap`` fonksiyonu ile eşleme işlemi sırasında eşlenecek
alan için de ``MAP_LOCKED`` bayrağı kullanılarak da (bu bayrak POSIX standartlarında yoktur) yapılabilmektedir.
Yani biz bu sayede eşleme yaptığımız alanları aynı zamanda belleğe de kilitleyebiliriz. Tabii burada da
prosesin ``RLIMIT_MEMLOCK`` kaynak limiti bir kısıt oluşturmaktadır. Ancak Linux sistemlerinde ``mmap``
fonksiyonundaki ``MAP_LOCKED`` bayrağı tüm eşlenen sayfaları o anda RAM'e çekemeyebilmektedir. Bu durumda
fonksiyon başarısız olmaz. Yani başka bir deyişle bu davranış ``mlock`` kadar kesin bir etki
oluşturmamaktadır. Aynı davranış aslında Linux'a özgü biçimde klasik Sistem V paylaşılan bellek alanlarında
da ``shmctl`` fonksiyonunda bazı küçük farklılıklarla sağlanabilmektedir.

Thread'lere Giriş
=================

Kursumuzun bu bölümünde thread'ler konusu ele alınmaktadır. Biz daha önce zaman paylaşımlı çalışma modeli
hakkında kavramsal bilgiler vermiştik. Orada thread kavramından bahsetmiştik. Bu bölümde UNIX/Linux
sistemlerinde thread'ler işlemleri üzerinde duracağız.

Daha önce de belirttiğimiz gibi Thread'ler 90'lı yıllarda işletim sistemlerine sokulmuştur. Microsoft'un
thread'li ilk işletim sistemi Windows NT (1993) ve sonra da Windows 95 (1995) sistemleridir. UNIX/Linux
dünyasına da thread'ler ilk kez 90'lı yıllarla sokulmuştur. Yani thread'ler üzerinde denemeler daha önce
yapılmış olsa da 90'lı yılların başlarında işletim sistemlerine sokulmuş durumdadır. Bugün pek çok programlama
dili ve framework kendi içerisinde thread'leri barındıran kütüphanelere sahiptir. Hatta yeni dillerin bazıları
artık thread'leri anahtar sözcüklerle dilin sentaksına bile dahil etmektedir. Örneğin C++ Programlama Dili'ne
2011 versiyonuyla (C++11) bir thread kütüphanesi eklenmiştir. Benzer biçimde .NET ve C#'ın ilk sürümlerinde
(2002) bile framework bir thread kütüphanesine sahipti. Java'da thread'lerle işlem yapan sınıflar da
bulunuyordu. Microsoft'un MFC Framework'ü gibi, yaygın kullanılan Qt Framework'ü gibi pek çok framework kendi
içerisinde bir thread kütüphanesi barındırmaktadır. Tabii thread işlemleri bir dilin ya da bir framework'ün
kontrolü altında olan işlemler değildir. Doğrudan işletim sisteminin kontrolü altında olan işlemlerdir.
Dolayısıyla programlama dilleri ya da framework'ler işletim sistemlerinin sunduğu taban mekanizmaları
kullanmaktadır. Tabii bu diller ve framework'ler thread kullanımını *platform bağımsız* hale de
getirmektedir. Yani örneğin Windows'un ve Linux'un sağladığı thread mekanizması ve taban fonksiyonları farklı
olmasına karşın C++'ın standart thread kütüphanesi *platform bağımsız* bir kütüphanedir. Başka bir deyişle
C++'ın standart thread kütüphanesi Windows sistemlerinde *Windows API Fonksiyonları* kullanılarak UNIX/Linux
sistemlerinde *POSIX fonksiyonları* kullanılarak gerçekleştirilmiştir.

C Programlama Dili'ne de 2011 sürümüyle (C11) birlikte *isteğe bağlı (optional)* mini bir thread kütüphanesi
eklenmiştir. Ancak bu mini thread kütüphanesi Microsoft C derleyicisi tarafından ve gcc derleyicileri
tarafından desteklenmiyordu. Fakat *glibc* kütüphanesi artık bir süredir bu mini thread kütüphanesini
desteklemektedir.

Biz kursumuzda (kursumuz bir sistem programlama kursu olduğu için) UNIX/Linux sistemlerindeki işletim sistemi
çekirdeği ile ilgili olan aşağı seviyeli thread mekanizması üzerinde duracağız. Yukarıda da belirttiğimiz gibi
programlama dili ya da framework ne olursa olsun UNIX/Linux sistemlerinde eninde sonunda işlemler burada
anlatacak olduğumuz thread POSIX fonksiyonlarıyla yapılmaktadır. Linux sistemlerinde bu durumu aşağıdaki
şekille betimleyebiliriz:

.. code-block:: text

    ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
    │       C++        │  │     C (C11)      │  │       .NET       │  │       Java       │  │       Rust       │
    │   std::thread    │  │  thrd_create()   │  │  Thread.Start()  │  │  Thread.start()  │  │ thread::spawn()  │
    ├──────────────────┤  ├──────────────────┤  ├──────────────────┤  ├──────────────────┤  ├──────────────────┤
    │    libstdc++     │  │    glibc C11     │  │   CoreCLR PAL    │  │   HotSpot JVM    │  │     Rust std     │
    │   gthr-posix.h   │  │ __pthread_create │  │  pal/thread.cpp  │  │   os_linux.cpp   │  │ sys::unix Thread │
    └─────────┬────────┘  └─────────┬────────┘  └─────────┬────────┘  └─────────┬────────┘  └─────────┬────────┘
              │                     │                     │                     │                     │
              └─────────────────────┴─────────────────────┼─────────────────────┴─────────────────────┘
                                                          ▼
    ┌──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
    │                                    POSIX Threads API  —  <pthread.h>                                     │
    │             pthread_create · pthread_join · pthread_mutex_* · pthread_cond_* · pthread_key_*             │
    └─────────────────────────────────────────────────────┬────────────────────────────────────────────────────┘
                                                          ▼
    ┌──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
    │                                    Sistem çağrısı: clone3() / clone()                                    │
    │             CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD | CLONE_SYSVSEM             │
    └─────────────────────────────────────────────────────┬────────────────────────────────────────────────────┘
                                                          ▼
    ┌──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
    │                                               Linux Kernel                                               │
    │              kernel_clone() → copy_process() → yeni task_struct (aynı mm_struct paylaşılır)              │
    └──────────────────────────────────────────────────────────────────────────────────────────────────────────┘

Thread Kavramı
--------------

İşletim sistemlerinde bir prosesin bağımsız olarak çizelgelenen akışlarına *thread* denilmektedir. (Thread
sözcüğü İngilizce *iplik* anlamına gelmektedir. Akışlar ipliklere benzetilerek bu sözcük uydurulmuştur.)
Proses kavramı çalışmakta olan programın tüm bilgilerini içermektedir. Oysa thread'ler yalnızca akış
belirtmektedir. Bir proses tek bir akışa sahip olmak zorunda değildir. Prosesler birden fazla akışa sahip
olabilmektedir. İşte prosesin bu bağımsız akışlarına *thread* denilmektedir. İşletim sistemlerinin
*çizelgeleyici (scheduler)* alt sistemleri prosesleri değil thread'leri çizelgelemektedir. Yani çizelgeleyici
alt sistem bir thread'i çalıştırıp belli bir quanta süresi dolduğunda ona ara vermekte ve diğer bir thread'i
CPU'ya atamaktadır. Ara verilen thread ile akışın CPU'ya verildiği thread aynı prosesin thread'leri
olabileceği gibi farklı proseslerin thread'leri de olabilmektedir.

.. code-block:: text

                       Process'ler   Çizelgelenen Thread'ler
                        ┌────┐        ┌────┐
                  ┌────►│ P1 ├───────►│ T1 │
                  │     └────┘        └────┘
                  │                   ┌────┐
    ┌─────┐       │     ┌────┐   ┌───►│ T1 │
    │ CPU ├───────┼────►│ P2 ├───┤    └────┘
    └─────┘       │     └────┘   │    ┌────┐
                  │              └───►│ T2 │
                  │                   └────┘
                  │                   ┌────┐
                  │              ┌───►│ T1 │
                  │     ┌────┐   │    └────┘
                  ├────►│ P3 ├───┤    ┌────┐
                  │     └────┘   ├───►│ T2 │
                  │              │    └────┘
                  │              │    ┌────┐
                  │              ├───►│ T3 │
                  │              │    └────┘
                  ⋮        ⋮      ⋮      ⋮

Prosesler çalışmasına tek bir thread'le başlamaktadır. Yani ``fork`` işlemi ile aslında tek bir thread
yaratılmaktadır. Bu thread'e prosesin ana thread'i (main thread) denilmektedir. Yani bir proses birden fazla
thread'e sahipken ``fork`` işlemi yapılsa bile yeni yaratılan alt proses tek bir thread ile yaratılmaktadır.
O tek thread çalışmaya ``fork`` işleminin yapıldığı thread'in koduyla başlamaktadır. Proses çalışmaya tek bir
thread'le başladığına göre prosesin diğer thread'leri proses yaratıldıktan sonra programcı tarafından
yaratılmaktadır. ``exec`` işlemi yapıldığında yine prosesin tüm thread'leri yok edilir. ``exec`` yapılan
program tek bir thread'le çalışmaya başlar. Örneğin biz ``fork`` ve ``exec`` ile *sample* programını
çalıştırdığımızda *sample* programı çalışmasına tek bir thread ile başlamaktadır. Bu *sample* programının ana
thread'idir. Artık diğer thread'lerin yaratılması *sample* programındaki kodlarla yapılmaktadır.