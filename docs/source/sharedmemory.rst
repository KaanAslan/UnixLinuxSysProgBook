==============================
**Paylaşılan Bellek Alanları**
==============================

Diğer önemli bir proseslerarası haberleşme yöntemi de *paylaşılan bellek alanları (shared memory)* denilen
yöntemdir. Paylaşılan bellek alanlarında işletim sistemi iki prosesin sayfa tablosundaki farklı sanal sayfa
numaralarını aynı fiziksel sayfaya yönlendirir. Böylece iki proses, farklı sanal adreslerle aynı fiziksel
sayfaya erişir. Proseslerden biri oraya bir şey yazdığında diğeri onu hemen görür. Bu durumu şöyle bir şekille 
betimleyebiliriz:

.. image:: _static/shared-physical-page.png
   :align: center
   :width: 60%

Burada iki proses farklı sanal adreslerle aynı fiziksel sayfaya erişmektedir.

Paylaşılan bellek alanları ile proseslerarası haberleşme çok hızlıdır. Ancak bu yöntem kendi içerisinde bir
senkronizasyon içermemektedir. Dolayısıyla senkronizasyonun sağlanması için semaphore gibi bir senkronizasyon
nesnesine de gereksinim duyulmaktadır. Zaten IPC nesnelerine semaphore'lar bu nedenle eklenmiştir.

Paylaşılan bellek alanları da UNIX/Linux dünyasında tıpkı mesaj kuyruklarında olduğu gibi iki arayüzle
kullanılabilmektedir: *Klasik Sistem V (XSI) paylaşılan bellek alanları* ve *POSIX paylaşılan bellek
alanları*. Biz de burada önce *klasik Sistem V (XSI) paylaşılan bellek alanlarını* sonra da *POSIX paylaşılan
bellek alanlarını* göreceğiz.

Sistem V (XSI) Paylaşılan Bellek Alanları
=========================================

Klasik Sistem V (XSI) paylaşılan bellek alanları tipik olarak aşağıdaki adımlardan geçilerek oluşturulmaktadır:

| **1.** Paylaşılan bellek alanı ``shmget`` fonksiyonu ile anahtar verilerek yaratılır ya da zaten yaratılmış olan
  paylaşılan bellek alanı açılır. Yine ID değerleri sistem genelinde tektir. Yani ``shmget`` fonksiyonunun
  verdiği ID değeri diğer prosesler tarafından biliniyorsa erişim hakları da uygunsa doğrudan kullanılabilir.
  ``shmget`` fonksiyonunun prototipi şöyledir:

.. code-block:: c

  #include <sys/shm.h>

  int shmget(key_t key, size_t size, int shmflg);

Fonksiyonun birinci parametresi yine paylaşılan bellek alanının anahtar değerini belirtir. Aynı anahtar
için aynı ID değerleri elde edilmektedir. Fonksiyonun ikinci parametresi yaratılacak paylaşılan bellek
alanının büyüklüğünü belirtmektedir. Bu büyüklük normal olarak sayfa katlarına ilişkin bir değer olarak
girilir. Ancak POSIX standartları bunu zorunlu hale getirmemiştir. Örneğin biz bu büyüklüğü 5000 olarak
girdiğimizde sayfa büyüklüğü 4096 byte ise işletim sistemi 4096'lık iki sayfayı eşler. Dolayısıyla
genellikle burada girilen değer sayfa katlarına bakılarak yukarıya doğru yuvarlanmaktadır. (Yani biz bu
değeri örneğin Linux sistemlerinde 5000 girsek de fonksiyon sistem 2 \* 4096 = 8192 girmişiz gibi işlem
uygulamaktadır.) Yukarıda da belirttiğimiz gibi buradaki büyüklüğün sayfa katlarına yukarıya doğru
yuvarlanması POSIX standartlarında belirtilmemiştir. Ancak Linux dokümanlarında (Linux *man* sayfalarında)
belirtilmiştir. Fonksiyonun son parametresi, IPC nesnesinin erişim haklarını ve yaratım bayraklarını
belirtmektedir. Yaratım bayrakları tıpkı ``msgget`` fonksiyonunda olduğu gibi ``IPC_CREAT``, ya da
``IPC_CREAT|IPC_EXCL`` bayraklarından oluşturulabilir. ``IPC_CREAT`` bayrağı girilmişse nesnenin
yaratılması söz konusu olacağı için nesnenin erişim hakları da belirtilmelidir. Eğer paylaşılan bellek alanı
zaten yaratılmışsa bu parametrede belirtilen erişim hakları dikkate alınmamaktadır. Bu parametre 0
geçilebilir. Bu durumda fonksiyonun başarılı olması için paylaşılan bellek alanının yaratılmış olması
gerekir. Görüldüğü gibi bu parametrenin ``msgget`` fonksiyonundaki ilgili parametreden bir farkı yoktur.
Erişim hakları ``S_IXXX`` sembolik sabitleriyle oluşturulabilir ya da POSIX 2008 ve sonrasında doğrudan
sayısal değerlerle oluşturulabilir. Yine tıpkı ``msgget`` fonksiyonunda olduğu gibi birinci parametreye
``IPC_PRIVATE`` değeri geçilebilir. Bu durumda nesne çakışmayan bir anahtarla yaratılır ve IPC nesnesinin
ID değeri elde edilir. Bu ID değeri, diğer proseslere gönderilirse onlar bu IPC nesnesini doğrudan
kullanabilirler.

``shmget`` fonksiyonu başarı durumunda IPC nesnesinin ID değerine geri dönmektedir. Elde edilen bu ID değeri 
yine sistem genelinde paylaşılan bellek alanları içerisinde tek olan (unique) bir değer belirtmektedir. 
Bu ID değeri başka proseslere gönderilirse onlar tarafından da kullanılabilir. Fonksiyon başarısız olursa ``-1`` 
değerine geri döner ve ``errno`` değişkeni uygun biçimde set edilmektedir. Linux'ta, fonksiyonun son parametresinde 
Linux'a özgü birkaç standart olmayan bayrak da kullanılabilmektedir. Biz kursumuzda Linux'a özgü olan bu bayraklardan 
bahsetmeyeceğiz. Bu bayrakları ilgili *man* sayfalarından inceleyebilirsiniz.

Sistemde o ana kadar yaratılmış olan paylaşılan bellek alanlarını *ipcs* komutuyla ``-m`` seçeneğini
kullanarak görüntüleyebiliriz. (*ipcs* komutunda seçenek kullanılmazsa tüm Sistem V (XSI) IPC nesnelerinin
hepsinin görüntülendiğini anımsayınız.) Örneğin:

.. code-block:: console

  $ ipcs -m

  ----- Paylaşımlı Bellek Bölütleri -----
  anahtar    shmid      sahibi     izinler    bayt       ekSayısı durum
  0x00000000 98305      kaan       600        4194304    2          hedef
  0x00000000 98321      kaan       600        524288     2          hedef
  0x00000000 19         kaan       600        67108864   2          hedef
  0x00000000 65556      kaan       600        524288     2          hedef
  0x00000000 131099     kaan       606        10437756   2          hedef
  0x00000000 131100     kaan       606        10437756   2          hedef
  0x00012345 131101     kaan       644        4096       0
  0x00000000 65570      kaan       600        4194304    2          hedef
  0x00000000 51         kaan       600        4194304    2          hedef
  0x00000000 59         kaan       600        524288     2          hedef

Aslında daha önceden de belirttiğimiz gibi *ipcs* komutu bu bilgileri ``/proc/sysvipc`` dizinindeki üç
dosyadan elde etmektedir. Klasik Sistem V (XSI) paylaşılan bellek alanları için ``/proc/sysvipc/shm`` dosyası
kullanılmaktadır. Örneğin:

.. code-block:: console

  $ cat /proc/sysvipc/shm

``shmget`` fonksiyonunun çağrısına şöyle bir örnek verebiliriz:

.. code-block:: c

  int shmid;
  /* ... */

  if ((shmid = shmget(SHM_KEY, 4096, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|SI_IROTH)) == -1)
      exit_sys("shmget");

| **2.** Bundan sonra sanal bellek alanı nesnesinin prosesin sanal bellek alanında oluşturulması gerekir. Buna
  klasik Sistem V (XSI) paylaşılan bellek alanları terminolojisinde "paylaşılan bellek alanının prosesin 
  sanal bellek alanına iliştirilmesi (*attach* edilmesi)" denilmektedir. Bu işlem sırasında işletim sistemi 
  ilgili prosesin sayfa tablosunda bu paylaşılan bellek alanına erişmekte kullanılacak sanal adresi oluşturmaktadır. 
  Bu işlem ``shmat`` fonksiyonuyla yapılmaktadır. (İsimdeki *at* eki *attach* sözcüğünden kısaltmadır.) ``shmat`` 
  fonksiyonunun prototipi şöyledir:

.. code-block:: c

  #include <sys/shm.h>

  void *shmat(int shmid, const void *shmaddr, int shmflg);

Fonksiyonun birinci parametresi paylaşılan bellek alanının ID'sini, ikinci parametresi önerilen (preferred) 
sanal adresi belirtmektedir. Programcı işletim sistemine "şu sanal adres yoluyla
paylaşılan bellek alanına erişmek istiyorum" diyebilmektedir. Ancak programcının önerdiği adres
kullanılıyor olabilir ya da işletim sistemi tarafından kullanılamaz bir adres olabilir. Bu durumda
fonksiyon başarısız olur. Bu parametre için ``NULL`` adres geçilebilir. Bu durumda, işletim sistemi paylaşılan
bellek alanına erişmek için kullanılacak sanal adresi kendisi tespit eder. Normal olarak bu adresin sayfa
katlarında olması beklenmektedir. Ancak programcı bu adresi sayfa katları olarak vermezse ve fonksiyonun
üçüncü parametresinde ``SHM_RND`` bayrağını kullanırsa bu durumda programcının verdiği adres sayfa
katlarına aşağıya doğru yuvarlanmaktadır. Örneğin programcı ikinci parametreye ``0x4A6C324`` biçiminde bir
adres girmiş olsun ve sayfa büyüklüğünün ``4096`` olduğunu varsayalım. Eğer fonksiyonun son parametresi ``SHM_RND`` 
olarak girilirse bu adres ``4096``'nın katlarına aşağıya doğru yuvarlanmaktadır. Yani bu durumda adres ``0x4A6C000``
biçimine dönüştürülecektir. Tabii programcının verdiği adres sayfa katlarında olsa bile işletim sistemi tarafından 
kabul edilmeyebilir. Çünkü sanal adres alanı içerisinde özel bölgeler, kullanılmayan alanlar bulunabilir, verilen adres proses
tarafından zaten tahsis edilmiş olabilir. Eğer ikinci parametreye bir adres girilirse ve bu adres sayfa
katlarında değilse, üçüncü parametrede de ``SHM_RND`` girilmezse fonksiyon başarısız olacaktır. POSIX
standartlarında sayfa katları yerine, ``SHMLBA`` sembolik sabiti kullanılmıştır. Yani standartlar anlatımı *SHMLBA
katlarına aşağıya yuvarlama* biçiminde ifade etmektedir. ``SHMLBA`` sembolik sabiti ``<sys/shm.h>``
içerisinde bildirilmiştir ve tipik olarak zaten sayfa uzunluğunu belirtmektedir.

Fonksiyonun son parametresi 0 geçilebilir ya da bu parametre için bazı bayraklar kullanılabilir. Yukarıda da
belirttiğimiz gibi eğer ikinci parametrede bir adres girilmişse üçüncü parametrede ``SHM_RND`` bayrağı bu
adresin sayfa katlarına (``SHMLBA`` değerine) aşağıya doğru yuvarlanacağını belirtmektedir. Üçüncü parametredeki 
``SHM_RDONLY`` bayrağı ilgili paylaşılan bellek alanına *read-only* erişim için kullanılmaktadır. Bu durumda, bu 
sayfaya yazma yapıldığında *sayfa hatası (page fault)* oluşacak ve işletim sistemi prosesi sonlandıracaktır. Bu bayrak
belirtilmezse erişim *read-write* yapılmaktadır. Linux sistemlerinde son parametrede Linux'a özgü başka bayraklar
da kullanılabilmektedir. Biz kitabımızda Linux'a özgü bu bayrakları ele almayacağız.

İkinci parametredeki (``shmaddr``) adresin ve üçüncü parametrede (``shmflg``) ``SHM_RND`` bayrağının
kullanılıp kullanılmadığına göre fonksiyonun başarı durumunu aşağıdaki tabloda özetliyoruz:

.. list-table:: 
  :header-rows: 1
  :align: center

  * - ``shmaddr``
    - ``SHM_RND``
    - Ek koşul
    - İliştirme adresi
    - Sonuç
  * - ``NULL``
    - Fark etmez
    - Yeterli adres alanı var
    - Sistem seçer
    - Başarılı
  * - ``NULL``
    - Fark etmez
    - Yeterli adres alanı yok
    - \-
    - ``ENOMEM``
  * - ``NULL`` değil
    - Yok
    - ``shmaddr`` tahsis edilebilir
    - ``shmaddr``
    - Başarılı
  * - ``NULL`` değil
    - Yok
    - ``shmaddr`` tahsis edilemez
    - \-
    - ``EINVAL``
  * - ``NULL`` değil
    - Var
    - Yuvarlanan adres tahsis edilebilir
    - ``shmaddr - (shmaddr % SHMLBA)``
    - Başarılı
  * - ``NULL`` değil
    - Var
    - Yuvarlanan adres tahsis edilemez
    - \-
    - ``EINVAL``

Programcı aynı paylaşılan bellek alanı nesnesini ``shmat`` fonksiyonuyla farklı sanal adreslere birden fazla
kez iliştirebilir. Ancak genellikle böyle bir duruma gereksinim duyulmamaktadır.

shmat fonksiyonu başarı durumunda paylaşılan bellek alanına erişmekte kullanılan sanal adrese, başarısızlık
durumunda ``(void *)-1`` adresine (yani en yüksek sanal bellek adresine) geri dönmektedir. Bu değer SHM_FAILED 
sembolik sabiti biçiminde de define edilmiştir. Başarısızlık durumunda ``errno`` değişkeni uygun biçimde set edilmektedir. (Fonksiyonun 
``NULL`` adrese geri dönmemesinin nedeni bazı sistemlerde ``0`` adresinin geçerli bir biçimde kullanılabiliyor olmasındandır.) 
Tabii fonksiyon bize sayfa katlarına ilişkin bir adres vermektedir. (Yani ``4096``'lık sayfaların kullanıldığı sistemlerde
verilen sanal adreslerin düşük anlamlı ``3`` hex digit'i ``0`` olacaktır.) Örneğin:

.. code-block:: c

  int shmid;
  char *shmaddr;

  if ((shmid = shmget(SHM_KEY, 4096, 0)) == -1)
      exit_sys("shmget");

  if ((shmaddr = (char *)shmat(shmid, NULL, 0)) == (void *)-1)
      exit_sys("shmat");

| **3.** Artık iki proses de muhtemelen farklı sanal adresler yoluyla aynı fiziksel sayfaya erişmektedir. Proseslerden
  biri o bölgeye bir şeyler yazarsa diğeri onu görür ve elde edebilir. Tabii burada bir senkronizasyonun
  sağlanması gerekmektedir. Daha önce görmüş olduğumuz borular ve mesaj kuyruklarında zaten bu organizasyon bu
  nesneler tarafından sağlanmaktadır. Bir tarafın paylaşılan bellek alanına bir şeyleri yazdığı diğerinin
  okuduğu bu tür senkronizasyon problemlerine *üretici tüketici problemi (producer consumer problem)*
  denilmektedir. Biz bu problemin çözümünü thread'ler konusunda ele alacağız.

| **4.** Proses paylaşılan bellek alanının kullanımını bitirdikten sonra o alanı prosesin sanal bellek alanından
  çıkartmalıdır. İngilizce terminolojide paylaşılan bellek alanının prosesin bellek alanına iliştirilmesine *attach*
  denirken bunun tersine *detach* denilmektedir. (Yani ``shmat`` fonksiyonunu *malloc* fonksiyonuna benzetirsek
  bunun bir de *free* gibi serbest bırakan bir karşılığının olması gerekir.) İşte ``shmat`` ile yapılan işlemi
  geri almak için ``shmdt`` fonksiyonu kullanılmaktadır (buradaki *dt* eki *detach* sözcüğünden kısaltılmıştır).
  Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <sys/shm.h>

    int shmdt(const void *shmaddr);

Fonksiyon parametre olarak ``shmat`` fonksiyonundan elde edilen sanal adresi alır, başarı
durumunda ``0`` değerine, başarısızlık durumunda ``-1`` değerine geri döner. Her şey düzgün yapılmışsa
fonksiyonun başarısının kontrol edilmesine de gerek yoktur. Eğer programcı bu ``shmdt`` işlemini yapmazsa
proses sonlanırken bu işlem zaten yapılmaktadır. Örneğin:

.. code-block:: c

    int shmid;
    char *shmaddr;
    /* ... */

    if ((shmid = shmget(SHM_KEY, 4096, 0)) == -1)
        exit_sys("shmget");

    if ((shmaddr = (char *)shmat(shmid, NULL, 0)) == (void *)-1)
        exit_sys("shmat");

    /* ... */

    if (shmdt(shmaddr) == -1)
        exit_sys("shmdt");

Proses hiç ``shmdt`` fonksiyonunu çağırmasa bile proses sonlandığında tahsis edilen paylaşılan alanlar *detach*
edilmektedir.

| **5.** Paylaşılan bellek alanlarının *detach* edilmesi ilgili nesnenin yok edileceği anlamına gelmemektedir.
  Programcı *detach* işlemi sonrasında yeniden *attach* işlemi yapabilir. Paylaşılan bellek alanları nesnesi,
  diğer IPC nesnelerinde olduğu gibi açıkça silinene kadar ya da sistem reboot işlemine kadar yaşamaya devam
  etmektedir.

| **6.** Klasik Sistem V (XSI) paylaşılan bellek alanları nesneleri için işletim sistemi ``shmid_ds`` isimli bir yapı
  oluşturmaktadır. Bu yapıda paylaşılan bellek alanına ilişkin bazı önemli bilgiler tutulmaktadır. Bu bilgileri
  elde etmek için, set etmek için ya da IPC nesnesini yok etmek için ``shmctl`` isimli fonksiyon
  kullanılmaktadır. Bu fonksiyonun işlevi, klasik Sistem V (XSI) mesaj kuyruklarındaki ``msgctl`` fonksiyonuna
  benzetilebilir. ``shmctl`` fonksiyonunun parametrik yapısı şöyledir:

.. code-block:: c

    #include <sys/shm.h>

    int shmctl(int shmid, int cmd, struct shmid_ds *buf);

Fonksiyonun birinci parametresi paylaşılan bellek alanının ID değerini, ikinci parametresi ise uygulanacak
işlemi belirtmektedir. Fonksiyonun üçüncü parametresinde belirtilen yapı şöyledir:

.. code-block:: c

    struct ipc_perm {
        uid_t          uid;      /* Effective UID of owner */
        gid_t          gid;      /* Effective GID of owner */
        uid_t          cuid;     /* Effective UID of creator */
        gid_t          cgid;     /* Effective GID of creator */
        unsigned short mode;     /* Permissions + SHM_DEST and
                                    SHM_LOCKED flags */
    };

    struct shmid_ds {
        struct ipc_perm shm_perm;    /* Ownership and permissions */
        size_t          shm_segsz;   /* Size of segment (bytes) */
        time_t          shm_atime;   /* Last attach time */
        time_t          shm_dtime;   /* Last detach time */
        time_t          shm_ctime;   /* Creation time/time of last
                                        modification via shmctl() */
        pid_t           shm_cpid;    /* PID of creator */
        pid_t           shm_lpid;    /* PID of last shmat(2)/shmdt(2) */
        shmatt_t        shm_nattch;  /* No. of current attaches */
    };

Biz daha önce ``ipc_perm`` yapısını görmüştük. Bu yapı içerisinde IPC nesnesinin o anki kullanıcı ve grup
ID'leri, nesneyi yaratan prosesin kullanıcı ve grup ID'leri ve nesnenin erişim hakları bulunuyordu.
``shmid_ds`` yapısının diğer elemanları sırasıyla şu bilgileri barındırmaktadır:

.. list-table:: 
    :header-rows: 1

    * - Eleman
      - Tür
      - Açıklama
    * - ``shm_segsz``
      - ``size_t``
      - Alanın byte cinsinden uzunluğu (``shmget``'e verilen size değeri)
    * - ``shm_atime``
      - ``time_t``
      - Son ``shmat()`` çağrısının zamanı (başlangıçta 0)
    * - ``shm_dtime``
      - ``time_t``
      - Son ``shmdt()`` çağrısının zamanı (başlangıçta 0)
    * - ``shm_ctime``
      - ``time_t``
      - Yaratılma zamanı ya da son ``IPC_SET`` ile değiştirilme zamanı
    * - ``shm_cpid``
      - ``pid_t``
      - Alanı yaratan prosesin PID değeri
    * - ``shm_lpid``
      - ``pid_t``
      - Son ``shmat()``/``shmdt()`` yapan prosesin PID değeri
    * - ``shm_nattch``
      - ``shmatt_t``
      - Alanın o anda attach edildiği adres alanı sayısı

``shmctl`` fonksiyonunun ikinci parametresine şunlardan biri girilebilir:

``IPC_STAT``: Bu durumda paylaşılan bellek alanına ilişkin bilgiler fonksiyonun üçüncü parametresiyle
belirtilen yapı nesnesine doldurulur.

``IPC_SET``: Bu durumda ``shmid_ds`` nesnesinin adresini programcı üçüncü parametre olarak girer, yapının
yalnızca aşağıdaki elemanları set edilmektedir:

| ``shm_perm.uid``
| ``shm_perm.gid``
| ``shm_perm.mode``

Yapının diğer elemanları dikkate alınmamaktadır. Tabii set işleminin yapılabilmesi için prosesin etkin
kullanıcı ID'sinin ``shm_perm.uid`` ya da ``shm_perm.cuid`` değerine eşit olması ya da prosesin uygun önceliğe
sahip olması gerekmektedir.

``IPC_RMID``: Bu parametre değeri IPC nesnesini silmek için kullanılmaktadır. Benzer biçimde bu işlemin
yapılabilmesi için de ``IPC_SET`` komutunda belirtilen koşulların sağlanması gerekmektedir. Paylaşılan bellek
alanları nesnesini bunu yaratan prosesin silmesi uygun olur. Klasik Sistem V (XSI) mesaj kuyruklarında, bir proses
mesaj kuyruğunu silerse mesaj kuyruğu hemen siliniyordu. Dolayısıyla onu kullanan bir proses ilgili
işlemlerde başarısızlıkla karşılaşıyordu. Ancak paylaşılan bellek alanlarında durum böyle değildir. Bir
klasik Sistem V (XSI) paylaşılan bellek alanı, ``shmctl`` fonksiyonu ile bir proses tarafından silinse bile
gerçek silinme onu kullanan tüm proseslerin bellek alanını *detach* yapmasıyla gerçekleşmektedir. IPC nesnesi,
``IPC_RMID`` parametresiyle silinecekse artık fonksiyonun son parametresi kullanılmaz, bu parametre için ``NULL`` adres
geçilebilir.

Paylaşılan bellek alanları komut satırında *ipcrm* komutuyla da silinebilmektedir. Komutta ``-M`` seçeneği
anahtar ile silmek için ``-m`` seçeneği ID ile silmek için kullanılmaktadır. Örneğin:

.. code-block:: text

    $ ipcrm -m 131135

Burada 131135 ID'sine sahip paylaşılan bellek alanı silinmektedir. Tabii bize ait olmayan paylaşılan bellek
alanlarını silmek için ``sudo`` uygulamak gerekir.

``shmctl`` fonksiyonu başarı durumunda ``0`` değerine, başarısızlık durumunda ``-1`` değerine geri dönmektedir.

Aşağıdaki örnekte *shm-prog1* programı paylaşılan bellek alanına bir yazı yerleştirir. *shm-prog2* programı da
bu yazıyı oradan alıp ekrana (``stdout`` dosyasına) yazdırmaktadır. Paylaşılan bellek alanı *shm-prog1*
programı tarafından yok edilmektedir. Paylaşılan bellek alanının yaratımı *shm-prog1* programı tarafından
yapılmaktadır. *shm-prog2* programı yaratılmış olan paylaşılan bellek alanını açmaktadır.

``shm-prog1.c``

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <sys/stat.h>
    #include <sys/shm.h>

    void exit_sys(const char *msg);

    int main(void)
    {
        key_t shmkey;
        int shmid;
        void *ptr;

        if ((shmkey = ftok(".", 'x')) == -1)
            exit_sys("ftok");

        if ((shmid = shmget(shmkey, 4096, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
            exit_sys("shmget");

        if ((ptr = shmat(shmid, NULL, 0)) == (void *)-1)
            exit_sys("shmat");

        printf("Shared memory virtual address: %p\n", ptr);

        strcpy((char *)ptr, "this is a test");

        printf("Press ENTER to exit...");
        fflush(stdout);

        getchar();

        if (shmdt(ptr) == -1)
            exit_sys("shmdt");

        if (shmctl(shmid, IPC_RMID, NULL) == -1)
            exit_sys("shmctl");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

``shm-prog2.c``

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <sys/stat.h>
    #include <sys/shm.h>

    void exit_sys(const char *msg);

    int main(void)
    {
        key_t shmkey;
        int shmid;
        void *ptr;

        if ((shmkey = ftok(".", 'x')) == -1)
            exit_sys("ftok");

        if ((shmid = shmget(shmkey, 4096, 0)) == -1)
            exit_sys("shmget");

        if ((ptr = shmat(shmid, NULL, 0)) == (void *)-1)
            exit_sys("shmat");

        printf("Shared memory virtual address: %p\n", ptr);

        puts((char *)ptr);

        printf("Press ENTER to exit...\n");
        fflush(stdout);

        getchar();

        if (shmdt(ptr) == -1)
            exit_sys("shmdt");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

Sistem V (XSI) Paylaşılan Bellek Alanına İlişkin Limitler
---------------------------------------------------------

Her ne kadar POSIX standartlarında belirtilmiş olmasa da işletim sistemleri, paylaşılan bellek alanları için
çeşitli sınır değerler oluşturmaktadır. Linux sistemlerinde paylaşılan bellek alanlarına ilişkin sınırlar
şöyledir:

``SHMALL``: Sistemdeki tüm paylaşılan bellek alanlarının kaplayabileceği toplam alanı sayfa sayısı cinsinden
belirtmektedir. Bu değer Linux sistemlerinde ``/proc/sys/kernel/shmall`` dosyasından elde edilebilir ve
değiştirilebilir. Buradaki default değer çok büyüktür yani adeta bir sınır olmadığını belirtmektedir.

``SHMMAX``: Bu sınır belli bir prosesin ``shmget`` fonksiyonu ile oluşturabileceği maksimum paylaşılabilen
bellek alanı büyüklüğüdür. Yani ``shmget`` fonksiyonunda belirtilen büyüklüğün üst sınırını belirtmektedir. Bu
sınır da *proc* dosya sisteminde ``/proc/sys/kernel/shmmax`` dosyası ile elde edilebilir ve değiştirilebilir.
Bu değer byte cinsindendir. Şu andaki Linux sistemlerindeki varsayılan değer çok büyüktür. Adeta sınırsız gibi
ele alınabilir.

``SHMMIN``: Bu sınır ``shmget`` ile oluşturulabilecek minimum bellek alanının uzunluğunu belirtmektedir.
Şimdiki Linux sistemlerinde bu değer ``1``'dir. Ancak tabii biz ``shmget`` ile ``1`` byte alan oluşturmak istesek
bile ``shmget`` bize en az bir sayfa tahsis etmektedir. Bunun için *proc* dosya sisteminde bir giriş
bulunmamaktadır.

``SHMMNI``: Bu sınır sistem genelinde yaratılabilecek maksimum paylaşılan bellek alanlarının sayısını
belirtmektedir. Bu değer *proc* dosya sisteminde ``/proc/sys/kernel/shmmni`` dosyası ile elde edilebilir ve
değiştirilebilir. Mevcut Linux sistemlerinde bu dosyada varsayılan değer olarak ``4096`` değeri bulunmaktadır.

POSIX Paylaşılan Bellek Alanları
================================

Paylaşılan bellek alanları da *POSIX paylaşılan bellek alanları* denilen alternatif bir arayüze sahiptir.
POSIX paylaşılan bellek alanları daha önce görmüş olduğumuz POSIX mesaj kuyruklarına benzer bir arayüz
sunmaktadır. Yani burada farklı prosesler anahtarlarla değil yine kök dizindeki dosya isimleriyle anlaşma
sağlarlar. POSIX arayüzü, tıpkı mesaj kuyruklarında olduğu gibi daha modern bir tasarıma sahiptir. Ayrıca
POSIX arayüzü *bellek eşlemli dosyalar (memory-mapped files)* denilen mekanizmayla da birleştirilmiş
durumdadır. POSIX arayüzü yine sanki nesne bir dosyaymış gibi davranmaktadır. Ancak mesaj kuyruklarında da
belirttiğimiz gibi özellikle eski sistemler göz önüne alındığında bir taşınabilirlik problemi burada da söz konusu 
olabilmektedir. Ancak pek çok UNIX türevi işletim sistemi artık bu arayüzü uzun süredir destekler duruma gelmiştir. 
Eskiden POSIX paylaşılan bellek alanları *librt* kütüphanesi içerisinde bulunuyordu. Bu nedenle bağlama işleminde *-lrt* seçeneğinin
kullanılması gerekiyordu. Ancak güncel durumda daha önceden de belirttiğimiz gibi bu *librt* kütüphanesi ana
*glibc* kütüphanesinin içerisine alınmıştır.

POSIX paylaşılan bellek alanları tipik olarak şu adımlardan geçilerek kullanılmaktadır:

| **1.** POSIX paylaşılan bellek alanı nesnesi proseslerden biri tarafından ``shm_open`` fonksiyonuyla yaratılabilir ya da zaten
  var olan nesne iki proses tarafından ``shm_open`` fonksiyonu ile açılabilir. ``shm_open`` fonksiyonunun prototipi
  şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    int shm_open(const char *name, int oflag, mode_t mode);

Fonksiyonun birinci parametresi paylaşılan bellek alanı nesnesinin ismini belirtmektedir. Tıpkı POSIX mesaj
kuyruklarında olduğu gibi bu ismin kök dizinde bir dosya ismi gibi verilmesi gerekmektedir. (Bazı sistemlerin,
buradaki dosya isminin başka dizinlerde olmasına izin verebildiğini belirtmiştik.) Fonksiyonun ikinci
parametresi paylaşılan bellek alanının açış bayraklarını belirtmektedir. Bu bayraklar şunlardan birini
içerebilir:

- ``O_RDONLY``: Bu durumda paylaşılan bellek alanından yalnızca okuma yapılabilir.
- ``O_RDWR``: Bu durumda paylaşılan bellek alanından hem okuma yapılabilir hem de oraya yazma yapılabilir.

Aşağıdaki bayraklar da açış moduna eklenebilir:

- ``O_CREAT``: Paylaşılan bellek alanı yoksa yaratılır, varsa olan açılır.
- ``O_EXCL``: ``O_CREAT`` bayrağı ile birlikte kullanılabilir. Paylaşılan bellek alanı zaten varsa fonksiyon
  başarısız olur.
- ``O_TRUNC``: Paylaşılan bellek alanı varsa sıfırlanarak açılır. Bu bayrak ``O_RDWR`` ile birlikte
  kullanılabilir.

Fonksiyonun üçüncü parametresi paylaşılan bellek alanının erişim haklarını belirtmektedir. Tabii ancak ikinci
parametrede ``O_CREAT`` bayrağı kullanılmışsa bu parametreye gereksinim duyulmaktadır. İkinci parametrede
``O_CREAT`` bayrağı kullanılmamışsa üçüncü parametre fonksiyon tarafından dikkate alınmamaktadır. Ancak
``shm_open`` fonksiyonunun bu üçüncü parametresi kullanılmayacak olsa bile girilmek zorundadır. Örneğin bu
tür durumlarda bu parametre için ``0`` değerini girebilirsiniz. (``open`` fonksiyonunun üçüncü parametresinin
eğer gerek yoksa girilmeyebileceğini anımsayınız.)

``shm_open`` bize tıpkı bir disk dosyasında olduğu gibi bir dosya betimleyicisi vermektedir. (Halbuki
``mq_open`` fonksiyonunun bir dosya betimleyicisi vermesinin zorunlu olmadığını anımsayınız.) Fonksiyon
başarısız olursa yine ``-1`` değerine geri döner ve ``errno`` değişkeni uygun biçimde set edilir.

Örneğin:

.. code-block:: c

    int fdshm;

    if ((fdshm = shm_open(SHM_NAME, O_RDWR|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
        exit_sys("shm_open");

| **2.** Paylaşılan bellek alanı yaratıldığında ``0`` uzunluktadır. ``ftruncate`` fonksiyonu ile onu büyütmek gerekir. 
  ``truncate`` ve ``ftruncate`` fonksiyonlarının bir dosyayı büyütmek ya da küçültmek amacıyla
  kullanıldığını anımsayınız. Örneğin:

.. code-block:: c

    if (ftruncate(fdshm, SHM_SIZE) == -1)
        exit_sys("ftruncate");

Tabii paylaşılan bellek alanı zaten yaratılmışsa ve biz onu açıyorsak ``ftruncate`` fonksiyonunu aynı
uzunlukta çağırdığımızda aslında fonksiyon herhangi bir şey yapmayacaktır. Yani aslında ``ftruncate``
fonksiyonu paylaşılan bellek alanı ilk kez yaratılırken bir kez çağrılır. Ancak yukarıda da belirttiğimiz
gibi aynı uzunlukta uygulanan ``ftruncate`` işleminin bir etkisi yoktur.

POSIX paylaşılan bellek alanı nesneleri Linux'ta dosya sisteminde ``/dev/shm`` dizini içerisinde
görüntülenmektedir. Yani programcı isterse bu dizin içerisindeki nesneleri komut satırında *rm* komutuyla
silebilir.

| **3.** Artık paylaşılan bellek alanı nesnesinin belleğe *eşlenmesi (map edilmesi)* gerekmektedir. (Klasik
  Sistem V (XSI) paylaşılan bellek alanlarında *eşlemek (mapping)* yerine *iliştirmek (attach etmek)* terimi
  kullanılmaktaydı. Bu arayüzde ise *iliştirmek (attach etmek)* yerine *eşlemek (mapping)* sözcüğü tercih
  edilmiştir.) Bunun için ``mmap`` isimli oldukça geniş bir işleve sahip olan bir POSIX fonksiyonu
  kullanılmaktadır. ``mmap`` fonksiyonu pek çok UNIX türevi sistemde bir sistem fonksiyonu olarak
  gerçekleştirilmiştir. Linux sistemlerinde ``mmap`` fonksiyonu ``sys_mmap`` isimli sistem fonksiyonunu
  çağırmaktadır. ``mmap`` fonksiyonu paylaşılan bellek alanlarının dışında başka amaçlarla da kullanılabilen
  ayrıntılı işlevlere sahip  bir fonksiyondur. Bu nedenle, biz burada önce fonksiyonun paylaşılan bellek alanlarında 
  kullanımına kısaca değineceğiz. Sonra bu fonksiyonu ayrıca daha ayrıntılı biçimde ele alacağız. ``mmap`` fonksiyonunun
  prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    void *mmap(void *addr, size_t len, int prot, int flags, int fd, off_t off);

Fonksiyonun birinci parametresi, *eşleme (mapping) için* önerilen (*preferred*) sanal adresi belirtmektedir.
Programcı bu parametre yoluyla belli bir sanal adresin eşleme için kullanılmasını isteyebilir. Ancak POSIX
standartlarına göre ``mmap`` fonksiyonu ``flags`` parametresinde ``MAP_FIXED`` bayrağı belirtilmemişse bu
adresi tam (*exact*) olarak yani verildiği gibi kullanmayabilir. Fonksiyon bu önerilen adresin yakınlarındaki
sayfaları tahsis edebilir ya da bu adresi hiç dikkate almayabilir. Yani buradaki adres eğer fonksiyonun
``flags`` parametresinde ``MAP_FIXED`` bayrağı belirtilmemişse bir ipucu (hint) niteliğindedir. Eğer bu adres
``NULL`` olarak geçilirse bu durumda eşleme işlemi işletim sisteminin kendi belirlediği bir adresten
itibaren yapılır. Kullanıcı modundaki programlarda genellikle bu parametreye ``NULL`` adres geçilmektedir.
Linux sistemlerinde çekirdek tarafından bu birinci adres ya olduğu gibi (yani tam olarak) kullanılmakta ya da
hiç kullanılmamaktadır.

Fonksiyonun ikinci parametresi (``len`` parametresi) ne kadarlık alanın eşleneceğini belirtmektedir. Bu
uzunluk POSIX standartlarına göre sayfa katlarında olmak zorunda değildir. Ancak pek çok sistem bu uzunluğu
sayfa katlarına doğru yukarı yuvarlamaktadır. Yani örneğin Linux sistemlerinde biz uzunluğu ``100`` byte
verebiliriz. Ancak çekirdek bu ``100`` değerini sayfa uzunluğu olan ``PAGE_ALIGN`` (tipik olarak ``4096``) değerine
yuvarlayarak eşleme işlemini yapacaktır.

Fonksiyonun üçüncü parametresi (``prot`` parametresi), eşleme işleminin koruma özelliklerini
belirtmektedir. Burada belirtilen koruma özelliği işlemci düzeyinde koruma özelliğinin belirlenmesinde de
etkili olmaktadır. Bu özellikler aşağıdaki sembolik sabitlerin bit düzeyinde OR işlemine sokulmasıyla
oluşturulabilmektedir:

.. list-table:: 
    :header-rows: 1
    :widths: 20 10 45

    * - Sabit
      - POSIX
      - Anlamı
    * - ``PROT_NONE``
      - Evet
      - Erişim yok (koruma (*guard*) amaçlı)
    * - ``PROT_READ``
      - Evet
      - Okuma
    * - ``PROT_WRITE``
      - Evet
      - Yazma
    * - ``PROT_EXEC``
      - Evet
      - Çalıştırma

Yalnızca ``PROT_READ`` kullanımı sayfaların *read-only* olarak tahsis edileceğini belirtir. Anımsanacağı gibi böyle sayfalara
yazma yapılırsa, işlemci exception oluşturur ve proses ``SIGSEGV`` sinyali ile sonlandırılır. ``PROT_WRITE``,
sayfalara yazma yapılabileceğini belirtmektedir. Örneğin ``PROT_READ|PROT_WRITE`` hem okuma hem de yazma
anlamına gelmektedir. ``PROT_EXEC`` ilgili sayfada bir kod varsa (örneğin oraya bir fonksiyon
yerleştirilmişse) o kodun çalıştırılabilirliği üzerinde etkili olmaktadır. Örneğin Intel ve ARM
işlemcilerinde, fiziksel sayfa ``PROT_EXEC`` ile özelliklendirilmemişse o sayfadaki kodlar
çalıştırılamamaktadır. ``PROT_NONE`` o sayfaya herhangi bir erişimin mümkün olamayacağını belirtmektedir.
Yani ``PROT_NONE`` olan bir sayfa ne okunabilir ne de yazılabilir. Bu tür sayfa özellikleri *koruma sayfası
(guard page)* oluşturmak için kullanılmaktadır. Bir sayfanın koruma özelliği daha sonra da
değiştirilebilmektedir. Aslında bütün işlemciler buradaki koruma özelliklerinin hepsini desteklemeyebilir.
Örneğin Intel işlemcilerinde ``PROT_WRITE`` zaten okuma özelliğini de kapsamaktadır. Bazı işlemciler
sayfalarda ``PROT_EXEC`` özelliğini hiç bulundurmamaktadır. Ancak ne olursa olsun programcı sanki bu
özelliklerin hepsi kodun çalıştırıldığı işlemcide varmış gibi bu parametreyi oluşturmalıdır. Böylece kodun
başka bir işlemcinin bulunduğu sistemde de düzgün çalışması sağlanacaktır.

Fonksiyonun dördüncü parametresi (``flags`` parametresi) aşağıdaki sembolik sabitlerden
oluşturulmaktadır:

.. list-table:: 
    :header-rows: 1
    :widths: 22 60

    * - Bayrak
      - İşlevi
    * - ``MAP_SHARED``
      - Eşleme diğer prosesler ile paylaşılır; yapılan değişiklikler alttaki dosyaya yansıtılır
        (``msync`` ile senkronize edilir).
    * - ``MAP_PRIVATE``
      - Copy-on-write özel eşlemesi; değişiklikler dosyaya ve diğer proseslere yansımaz.
    * - ``MAP_FIXED``
      - ``addr`` argümanı ipucu değil zorunludur; o bölgedeki mevcut eşlemeler sessizce kaldırılır.
    * - ``MAP_ANONYMOUS``
      - Dosyaya dayanmayan, sıfırlanmış bellek eşlemesi; ``fd`` yok sayılır (``-1`` verilmeli), offset ``0``
        olmalı (POSIX.1-2024).
    * - ``MAP_ANON``
      - ``MAP_ANONYMOUS`` ile eş anlamlıdır (BSD uyumluluğu için; POSIX.1-2024).

Ancak Linux sistemleri daha fazla bayrağı desteklemektedir. Aşağıdaki tabloda Linux sistemleri tarafından
desteklenen ek bayraklar verilmiştir:

.. list-table::
    :header-rows: 1
    :widths: 25 60

    * - Bayrak
      - İşlevi
    * - ``MAP_SHARED_VALIDATE``
      - ``MAP_SHARED`` gibidir, ancak çekirdek bilinmeyen bayrakları ``EOPNOTSUPP`` ile reddeder (Linux 4.15).
    * - ``MAP_FIXED_NOREPLACE``
      - ``MAP_FIXED`` gibidir, ancak bölge doluysa ``EEXIST`` ile başarısız olur (Linux 4.17).
    * - ``MAP_FILE``
      - Uyumluluk amaçlıdır; Linux'ta yok sayılır.
    * - ``MAP_32BIT``
      - Eşlemeyi adres alanının ilk ``2 GB``'sine yerleştirir (yalnızca x86-64).
    * - ``MAP_GROWSDOWN``
      - Aşağı doğru büyüyen stack benzeri eşleme; koruma sayfasına erişimde bölge genişletilir.
    * - ``MAP_STACK``
      - Eşlemenin stack olarak kullanılacağını belirtir; Linux'ta THP'yi devre dışı bırakır (Linux 6.7).
    * - ``MAP_HUGETLB``
      - Huge page kullanarak eşleme yapar; boyut ``MAP_HUGE_2MB``, ``MAP_HUGE_1GB`` vs ile seçilir.
    * - ``MAP_LOCKED``
      - Eşlenen sayfaları ``mlock(2)`` gibi RAM'de kilitler; ``mlock(2)``'tan farklı olarak sayfalar
        kilitlenemezse ``mmap`` başarısız olmaz.
    * - ``MAP_POPULATE``
      - Sayfa tablolarını önceden doldurur (prefault); dosya eşlemede read-ahead tetikler.
    * - ``MAP_NONBLOCK``
      - ``MAP_POPULATE`` ile anlamlıdır; Linux 2.6.23'ten beri ``MAP_POPULATE``'i etkisiz kılar.
    * - ``MAP_NORESERVE``
      - Swap alanı rezerve edilmez; overcommit politikasına bağlı olarak ``SIGSEGV`` riski doğar.
    * - ``MAP_SYNC``
      - DAX dosyalarında senkron page fault semantiği sağlar; ``MAP_SHARED_VALIDATE`` ile kullanılır
        (Linux 4.15).
    * - ``MAP_UNINITIALIZED``
      - Anonim sayfalar sıfırlanmaz; yalnızca ``CONFIG_MMAP_ALLOW_UNINITIALIZED`` ile (genellikle NOMMU)
        etkindir.
    * - ``MAP_DROPPABLE``
      - Bellek baskısı altında çekirdeğin içeriği atabileceği özel anonim eşleme (Linux 6.11).
    * - ``MAP_DENYWRITE``
      - Tarihsel; yok sayılır.
    * - ``MAP_EXECUTABLE``
      - Tarihsel; yok sayılır.

``mmap`` fonksiyonunun ``flags`` parametresinde aşağıdaki iki bayraktan yalnızca biri mutlaka kullanılmak
zorundadır. Bu iki bayrak birlikte kullanılamaz:

| ``MAP_PRIVATE``
| ``MAP_SHARED``

``MAP_PRIVATE`` ile oluşturulan eşlemeye *özel eşleme*, ``MAP_SHARED`` ile oluşturulan eşlemeye
ise *paylaşımlı eşleme* denilmektedir. ``MAP_PRIVATE`` *copy-on-write* denilen mekanizma için
kullanılmaktadır. *Copy-on-write* işlemi "yazma yapılana kadar sanal sayfaların aynı fiziksel sayfalara
yönlendirilmesi, ancak yazmayla birlikte o sayfaların bir kopyalarının çıkartılıp yazmanın o prosese özel
olarak yapılması ve yapılan yazmaların paylaşılan bellek alanına yansıtılmaması" anlamına gelmektedir. Başka
bir deyişle ``MAP_PRIVATE`` bayrağı şunlara yol açmaktadır:

- Okuma yapılınca paylaşılan bellek alanından okuma yapılmış olur.
- Yazma yapıldığında bu yazma işlemi paylaşılan bellek alanına yansıtılmaz. O anda yazılan sayfanın bir kopyası
  çıkartılarak yazma o kopya üzerine yapılır. Dolayısıyla başka bir proses bu yazma işlemini göremez.

Bir proses ilgili paylaşılan bellek alanı nesnesini ``MAP_PRIVATE`` ile eşlediğinde ve diğer proses o
alana yazma yaptığında onun yazdığını ``MAP_PRIVATE`` yapan prosesin görüp görmeyeceği POSIX standartlarında
belirsiz (*unspecified*) bırakılmıştır. Linux sistemlerinin *man* sayfalarında da bu durum *unspecified*
olarak belirtilmiş olsa da mevcut Linux çekirdeklerinde başka bir proses özel eşleme yapılmış yere yazma
yaptığında bu yazma özel eşlemenin yapıldığı proseste görülmektedir. Ancak özel eşleme yapan proses
sayfaya yazma yaptığında artık o sayfanın kopyasından çıkartılacağı için bu yazma işleminden sonraki diğer
prosesin yaptığı yazma işlemleri görülmemektedir. Bu durumu aşağıdaki şekil eşliğinde açıklayalım:

.. figure:: _static/mmap-shared-memory.png
   :align: center
   :width: 820px

Burada P1 prosesinin eşlemeyi ``MAP_SHARED`` bayrağıyla P2 prosesinin ise ``MAP_PRIVATE`` bayrağıyla
yapmış olduğunu varsayalım. P2 prosesi bu paylaşılan alana yazma yaptığında ilgili sayfanın o anda kopyası
çıkartılıp yazma işlemi o kopyaya yapılmaktadır. Linux sistemlerinde P2 prosesi sayfaya henüz yazma
yapmamışken P1 prosesi sayfaya yazma yaparsa P2 prosesi sayfaya yazılanları görmektedir.

``MAP_SHARED`` bayrağı yazma işleminin paylaşılan bellek alanına yapılacağını yani *copy-on-write*
yapılmayacağını belirtmektedir. Dolayısıyla ``MAP_SHARED`` bir eşlemede paylaşılan alana yazılanlar diğer
prosesler tarafından görülür. Normal olarak programcılar proseslerarası haberleşme için ``MAP_SHARED``
bayrağını kullanırlar. ``MAP_PRIVATE`` bayrağı yalnızca bazı özel durumlarda tercih edilmektedir. Örneğin
işletim sistemi (``exec`` fonksiyonları) çalıştırılabilir dosyanın *.data* bölümünü ``MAP_PRIVATE``
eşlemesi ile sanal belleğe yüklemektedir.

Yukarıda da belirttiğimiz gibi fonksiyonun ``flags`` parametresinde ``MAP_PRIVATE`` ve ``MAP_SHARED``
değerlerinin yalnızca biri kullanılabilir. Ancak bu değerlerden biri ile ``MAP_FIXED`` değeri bit düzeyinde
OR işlemine sokulabilmektedir. ``MAP_FIXED`` bayrağı fonksiyonun birinci parametresindeki adres ``NULL``
geçilmemişse bu adresin kendisinin aynen (hiç değiştirilmeden) kullanılacağını belirtmektedir. Yani bu
adresin yakınındaki herhangi bir sayfa değil tahsisat tam olarak bu adresten itibaren yapılacak ve fonksiyon
bu adresin aynısıyla geri dönecektir. (Tabii programcının verdiği adres uygun olmayabilir. Bu durumda
fonksiyon da başarısız olur.) Eğer ``MAP_FIXED`` bayrağı belirtilmişse Linux sistemlerinde birinci
parametredeki adresin sayfa katlarında olma zorunluluğu vardır. Ancak POSIX standartları *may require* ifadesiyle
bunun işletim sistemine bağlı olarak zorunlu tutulabileceğini belirtmektedir. ``MAP_FIXED`` ile belirtilen adreste
daha önce bir eşleme yapıldıysa ``MAP_FIXED`` bayrağı o eşlemeyi sessizce kaldırıp (``munmap``
mekanizmasıyla) tahsisatı yine yapmaktadır. Bu nedenle ``MAP_FIXED`` kullanırken dikkat etmek gerekir.

Fonksiyonun son iki parametresi ``shm_open`` fonksiyonundan elde edilmiş olan dosya betimleyicisini ve bir de
offset değerini içermektedir. Paylaşılan bellek alanının belli bir offset'ten sonraki kısmı
eşlenebilmektedir. Örneğin paylaşılan bellek alanı nesnemiz ``4 MB`` olsun. Biz bu nesnenin ``1 MB``'sinden
itibaren ``64K``'lık kısmını eşleyebiliriz.

Örneğin ``mmap`` fonksiyonunu şöyle çağırabiliriz:

.. code-block:: c

    shmaddr = mmap(NULL, SHARED_MEM_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fdshm, 0);

Burada paylaşılan bellek alanı nesnesinin ``SHARED_MEM_SIZE`` kadar alanı eşlenmek istenmiştir. İlgili
sayfalar ``PROT_READ|PROT_WRITE`` özelliğine sahip olacaktır. Yani bu sayfalara yazma yapılabilecektir. Bu
sayfalara yazma yapıldığında paylaşılan bellek alanı nesnesi bundan etkilenecek, yani aynı nesneyi kullanan
diğer proseslerde de eğer ``MAP_SHARED`` ile eşleme yapılmışsa bu değişiklikler gözükecektir. Burada
paylaşılan bellek alanı nesnesinin ``0``'ıncı offset'inden itibaren ``SHARED_MEM_SIZE`` kadar alanın eşlendiğine
dikkat ediniz.

``mmap`` fonksiyonunun son parametresindeki offset değeri için de bir koşul vardır. Eğer ``flags``
parametresinde ``MAP_FIXED`` belirtilmişse, bu offset değerinin sayfa katlarına bölümünden elde edilen kalan
değeri ile birinci parametrede girilen adresin sayfa katlarına bölümünden elde edilen kalan değerinin aynı
olması gerekir. (Yani örneğin POSIX standartlarında işletim sistemi eğer ``5000`` adresini kabul ediyorsa
``5000 % 4096 = 4``'tür. Bu durumda son parametrenin de 4096'ya bölümünden elde edilen kalanın da ``4`` olması
gerekir.) Ancak ``flags`` parametresinde ``MAP_FIXED`` belirtilmemişse POSIX standartları bu offset değerinin
sayfa katlarında olup olmayacağını işletim sistemini yazanların isteğine bırakmıştır. Linux çekirdeklerinde
``MAP_FIXED`` belirtilsin ya da belirtilmesin bu offset değeri her zaman sayfa katlarında olmak zorundadır.

``mmap`` fonksiyonu başarı durumunda eşlenen sanal bellek adresine, başarısızlık durumunda ``MAP_FAILED``
özel değerine geri döner. Pek çok sistemde ``MAP_FAILED`` bellekteki son adres olarak aşağıdaki biçimde
define edilmiştir:

.. code-block:: c

    #define MAP_FAILED ((void *) -1)

``mmap`` fonksiyonunun başarı kontrolü şöyle yapılabilir:

.. code-block:: c

    shmaddr = mmap(NULL, SHM_SIZE, PROT_WRITE, MAP_SHARED, fdshm, 0);
    if (shmaddr == MAP_FAILED)
        exit_sys("mmap");

Paylaşılan bellek alanı betimleyicisi eşleme işleminden sonra ``close`` fonksiyonuyla kapatılabilir. Bu
durum eşlemeyi etkilememektedir.

| **3.** Programcı paylaşılan bellek alanı ile işini bitirdikten sonra artık eşlediği alanı prosesin sanal bellek
  alanından kaldırabilir. Bu işlem ``munmap`` POSIX fonksiyonu ile yapılmaktadır. (``mmap`` fonksiyonunu
  *malloc* gibi düşünürsek ``munmap`` fonksiyonunu da *free* gibi düşünebiliriz.) ``munmap`` fonksiyonunun
  prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    int munmap(void *addr, size_t len);

Fonksiyonun birinci parametresi, daha önce eşlenen alan içerisindeki adresi, ikinci parametresi ise unmap
edilecek alanın uzunluğunu belirtmektedir. Fonksiyon birinci parametresinde belirtilen adresten itibaren
ikinci parametresinde belirtilen miktardaki byte'ı içeren sayfaları sanal bellek alanından serbest bırakır.
(Örneğin buradaki adres bir sayfanın ortalarında ise ve uzunluk da başka bir sayfanın ortalarına kadar
geliyorsa bu iki sayfa da tümden unmap edilmektedir.) POSIX standartları işletim sistemlerinin birinci
parametrede belirtilen adresin sayfa katlarında olmasını zorlayabileceğini (*may require*) belirtmektedir.
Linux'ta birinci parametrede belirtilen adres sayfa katlarında olmak zorundadır. Fonksiyon başarı durumunda
``0`` değerine, başarısızlık durumunda ``-1`` değerine geri döner ve ``errno`` değişkeni uygun biçimde set edilir.
``munmap`` ile zaten eşlenmemiş bir alan unmap edilmeye çalışılırsa fonksiyon bir şey yapmaz. Bu durumda
fonksiyon başarısızlıkla geri dönmemektedir.

Paylaşılan bellek alanına ilişkin dosya betimleyicisi ``close`` fonksiyonu ile kapatılabilir. Paylaşılan
bellek alanı betimleyicisi ``close`` ile kapatıldığında ``munmap`` işlemi yapılmamaktadır. Zaten paylaşılan
bellek alanı nesnesi eşlendikten sonra hemen ``close`` ile kapatılabilir. Bunun eşleme işlemine bir
etkisi olmaz. Ancak proses sonlandığında tabii unmap işlemi otomatik olarak yapılmaktadır.

Unmap işlemi mevcut eşlemenin bir kısmına da yapılabilmektedir. Bu durumda işletim sistemi daha önce
eşlenmiş olan alanı kendisi parçalara ayırmaktadır. Örneğin:

.. code-block:: text

    xxxxmmmmmmmmmxxxx

Burada *m* eşlenmiş sayfaları *x* ise diğer sayfaları belirtiyor olsun. Biz de eşleme içerisinde iki
sayfayı unmap edelim:

.. code-block:: text

    xxxxmmmmxxmmmxxxx

Görüldüğü gibi artık sanki iki ayrı eşleme yapılmış gibi bir durum oluşmaktadır.

Yukarıda da belirttiğimiz gibi proses bittiğinde eşlenmiş bütün alanlar zaten işletim sistemi tarafından
unmap edilmektedir.

| **5.** Paylaşılan bellek alanı nesnesine ilişkin betimleyici ``close`` fonksiyonu ile sanki bir dosyaymış gibi
  kapatılır. Yukarıda da belirttiğimiz gibi bu kapatma işlemi aslında ``mmap`` işleminden hemen sonra da
  yapılabilir.

| **6.** Artık paylaşılan bellek alanı nesnesi ``shm_unlink`` fonksiyonu ile silinebilir. Anımsanacağı gibi bu silme
  yapılmazsa sistem reboot edilene kadar nesne hayatta kalmaya devam edecektir (kernel persistent).
  ``shm_unlink`` fonksiyonunun prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    int shm_unlink(const char *name);

Fonksiyon paylaşılan bellek alanı nesnesinin ismini alarak onu yok eder. Başarı durumunda ``0`` değerine,
başarısızlık durumunda ``-1`` değerine geri dönmektedir. Örneğin:

.. code-block:: c

    if (shm_unlink(SHM_NAME) == -1)
        exit_sys("shm_unlink");

Tıpkı POSIX mesaj kuyruklarında olduğu gibi bir proses paylaşılan bellek alanını ``shm_unlink`` fonksiyonu
ile silse bile paylaşılan bellek alanını kullanan diğer prosesler unmap işlemi yapana kadar nesne gerçek
anlamda silinmemektedir.

Aşağıdaki örnekte *posix-sharedmem-prog1* programı paylaşılan bellek alanına bir yazı yazmakta
*posix-sharedmem-prog2* programı da bu yazıyı alarak ekrana (``stdout`` dosyasına) yazdırmaktadır. Tabii
*posix-sharedmem-prog1* programı sürekli paylaşılan bellek alanının başına eskisini ezecek biçimde yazıları
yazar. Programı test ederken *posix-sharedmem-prog1* programında paylaşılan bellek alanına bir şeyler
yazdıktan sonra *posix-sharedmem-prog2* programında *ENTER* tuşuna basarak o yazılanların alınmasını
sağlamalısınız.

``posix-sharedmem-prog1.c``

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <sys/stat.h>
    #include <fcntl.h>
    #include <unistd.h>
    #include <sys/mman.h>

    #define SHM_NAME       "/posix_shared_memory"

    void exit_sys(const char *msg);

    int main(void)
    {
        int fdshm;
        char *shmaddr;
        char buf[4096];
        char *str;

        if ((fdshm = shm_open(SHM_NAME, O_RDWR|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
            exit_sys("shm_open");

        if (ftruncate(fdshm, 4096) == -1)
            exit_sys("ftruncate");

        if ((shmaddr = (char *) mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_SHARED, fdshm, 0)) == MAP_FAILED)
            exit_sys("mmap");

         for (;;) {
            printf("Text:");
            fflush(stdout);

            /* okuma doğrudan paylaşılan bellek alanına da yapılabilir */

            if (fgets(buf, 4096, stdin) == NULL)
                continue;
            if ((str = strchr(buf, '\n')) != NULL)
                *str = '\0';
            strcpy(shmaddr, buf);
            if (!strcmp(buf, "quit"))
                break;
        }

        if (munmap(shmaddr, 4096) == -1)
            exit_sys("unmap");

        close(fdshm);

        if (shm_unlink(SHM_NAME) == -1)
            exit_sys("shm_unlink");

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

``posix-sharedmem-prog2.c``

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <sys/stat.h>
    #include <fcntl.h>
    #include <unistd.h>
    #include <sys/mman.h>

    #define SHM_NAME       "/posix_shared_memory"

    void exit_sys(const char *msg);

    int main(void)
    {
        int fdshm;
        char  *shmaddr;

        if ((fdshm = shm_open(SHM_NAME, O_RDWR, 0)) == -1)
            exit_sys("shm_open");

        if ((shmaddr = (char *)mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_SHARED, fdshm, 0)) == MAP_FAILED)
            exit_sys("mmap");

        for (;;) {
            printf("Press ENTER to read...");
            fflush(stdout);

            getchar();
            puts(shmaddr);
            if (!strcmp(shmaddr, "quit"))
                break;
        }

        if (munmap(shmaddr, 4096) == -1)
            exit_sys("unmap");

        close(fdshm);

        return 0;
    }

    void exit_sys(const char *msg)
    {
        perror(msg);
        exit(EXIT_FAILURE);
    }

POSIX Paylaşılan Bellek Alanları Konusunda Tipik Sorular ve Yanıtları
---------------------------------------------------------------------

Paylaşılan bellek alanları konusu ile ilgili tipik sorular ve yanıtları şunlardır:

.. admonition:: POSIX paylaşılan bellek alanı nesnesi nedir?
   :class: note question

   ``shm_open`` fonksiyonu sanki bir dosya gibi paylaşılan bellek alanı nesnesini yaratmaktadır. Aslında ortada bir
   dosya yoktur. Ancak gerçek dosyalar da eşlenebildiği için (ileride ele alınacak) tasarım sanki *paylaşılan bellek
   alanı nesnesi bir dosyaymış, o nesneye bir şeyler yazdığımızda o dosyaya bir şeyler yazıyormuşuz* gibi yapılmıştır.
   Tabii ``shm_open`` sırasında işletim sistemi sanal bellek alanı için takas dosyalarında yer de ayırabilmektedir.

.. admonition:: POSIX paylaşılan bellek alanı ``shm_open`` fonksiyonu ile yaratıldığında gerçekte diskte bir
   dosya yaratılmakta mıdır?
   :class: note question

   Hayır, diskte gerçekte bir dosya yaratılmamaktadır. Yalnızca bize sanki paylaşılan bellek alanı nesneleri bir dosya
   gibi gösterilmektedir. Ancak işletim sistemi arka planda paylaşılan bellek alanı nesneleri için takas dosyalarında
   yer de ayırabilmektedir.

.. admonition:: POSIX paylaşılan bellek alanları arka planda nasıl işlem görmektedir?
   :class: note question

   Arka plan çalışma klasik Sistem V (XSI) paylaşılan bellek alanlarında olduğu gibidir. Yani yine proseslerin sayfa
   tablolarında değişik sanal sayfa numaraları aynı fiziksel sayfalarla eşleştirilmektedir.

.. admonition:: ``ftruncate`` fonksiyonuna neden gereksinim duyulmaktadır?
   :class: note question

   Paylaşılan bellek alanı ``shm_open`` fonksiyonu ile ilk kez yaratıldığında henüz alanın içi boştur. Ona bir uzunluk
   verilmesi gerekir. ``ftruncate`` fonksiyonu ona bir uzunluk vermek için kullanılmaktadır. Tabii ``ftruncate``
   fonksiyonu nesne yaratıldığı zaman bir kez çağrılmalıdır. Ancak mevcut uzunlukla ``ftruncate`` işleminde nesne
   üzerinde bir değişiklik olmayacaktır.

.. admonition:: ``MAP_PRIVATE`` yapılmasının ne anlamı olabilir? Çünkü özel eşlemede nesneye yapılan yazma
   işlemleri nesneye yansıtılmamaktadır.
   :class: note question

   ``MAP_PRIVATE`` ile özel eşleme yapıldığında nesneye yazma yapıldığı zaman *copy-on-write* mekanizması devreye girer
   ve yazma yapılan sayfa paylaştırılan sayfadan ayrıştırılır. Yani ``MAP_PRIVATE`` ile eşleme programcılardan ziyade
   çekirdek tarafından kullanılmaktadır.

.. admonition:: ``MAP_PRIVATE`` ile özel eşleme yapıldığında başka bir proses paylaşılan bellek alanına yazma
   yaptığında (o proses de paylaşılan bellek alanını ``MAP_SHARED`` ile açmış olsun) bu yazma işlemini ``MAP_PRIVATE``
   yapan taraf görür mü?
   :class: note question

   Bu durum POSIX standartlarında *belirsiz (unspecified)* bırakılmıştır. Linux çekirdeğinde bu yazma, ``MAP_PRIVATE``
   ile özel eşleme yapan tarafta eğer sayfada henüz *copy-on-write* yapılmadıysa görülmektedir.

.. admonition:: ``mmap`` fonksiyonunun birinci parametresi ve sonuncu parametresi sayfa katlarında olmak zorunda
   mıdır?
   :class: note question

   Eğer fonksiyonun ``flags`` parametresinde ``MAP_FIXED`` belirtilmemişse birinci parametre sayfa katlarında olmak
   zorunda değildir. Ancak ``MAP_FIXED`` belirtilmişse POSIX'in eski versiyonları sayfa katlarını zorunlu tutmaktaydı.
   Ancak güncel versiyonlarda bu zorunluluk gevşetilmiştir ve işletim sisteminin isteğine bağlı hale getirilmiştir.
   Linux çekirdeği ``MAP_FIXED`` durumunda birinci parametredeki adresin sayfa katlarında olmasını zorunlu tutmaktadır.
   Fonksiyonun son parametresindeki offset değeri POSIX standartlarına göre eğer ``MAP_FIXED`` belirtilmişse birinci
   parametrede belirtilen adresin sayfa katlarına bölümünden elde edilen kalanla aynı kalanı vermek zorundadır. Ancak
   POSIX standartları ``MAP_FIXED`` belirtilsin ya da belirtilmesin offset değerinin işletim sistemi tarafından sayfa
   katlarında olmasının zorunlu tutulabileceğini (*may require*) de belirtmiştir. Linux sistemlerinde ``MAP_FIXED``
   belirtilse de belirtilmese de offset değeri sayfa katlarında olmak zorundadır.

.. admonition:: Paylaşılan bellek alanları ``shmget`` ya da ``shm_open`` fonksiyonuyla oluşturulduktan sonra
   neden onların belleğe iliştirilmesi (*attach* edilmesi) ya da eşlenmesi (*map* edilmesi) gerekmektedir?
   :class: note question

   Klasik Sistem V'teki ``shmget`` ve POSIX'teki ``shm_open`` fonksiyonları nesnenin kendisini oluşturur. Bu nesnenin
   proseste kullanılabilmesi için prosesin adres alanı içerisine iliştirilmesi ya da eşlenmesi gerekmektedir. Yani
   nesnenin var olması ayrı bir durumdur, onun proses tarafından kullanılır duruma getirilmesi ayrı bir durumdur. Kaldı
   ki aynı nesne aynı prosesin adres alanı içerisinde birden fazla kez de iliştirilebilir ya da eşlenebilir. Örneğin
   tipik olarak işletim sistemi ``shm_open`` fonksiyonu ile bir paylaşılan bellek alanı oluşturulduğunda o alan için
   takas dosyası içerisinde bir yer ayırmaktadır. Sonra bu paylaşılan bellek alanı prosesin sanal bellek alanına
   eşlendiğinde işletim sistemi prosesin sayfa tablosunda ilgili girişleri ayırır ve paylaşılan bellek alanı
   kullanılmaya başlandığında onu RAM'e çeker. Başka bir proses de onu kullanmak isterse o prosesin sayfa tablosunda o
   girişleri aynı fiziksel sayfaya yönlendirir.

.. admonition:: Paylaşılan bellek alanı ``shm_open`` ile açıldıktan sonra bu betimleyiciyi ne zaman
   kapatmalıyız?
   :class: note question

   Aslında eşleme işlemi yapıldıktan sonra bu betimleyiciyi hemen kapatabiliriz. Ancak bazen bu betimleyici ile başka
   işlemlerin yapılması da gerekebilmektedir. Örneğin ``fstat`` fonksiyonu ile bu betimleyiciyi kullanarak paylaşılan
   bellek alanının büyüklüğünü elde edebiliriz.
   
