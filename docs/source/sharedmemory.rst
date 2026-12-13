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
POSIX arayüzü *bellek tabanlı dosyalar (memory-mapped files)* denilen mekanizmayla da birleştirilmiş
durumdadır. POSIX arayüzü yine sanki nesne bir dosyaymış gibi davranmaktadır. Ancak mesaj kuyruklarında da
belirttiğimiz gibi bir taşınabilirlik problemi burada da söz konusu olabilmektedir. Ancak pek çok UNIX türevi
işletim sistemi artık bu arayüzü uzun süredir destekler duruma gelmiştir. Eskiden POSIX paylaşılan bellek
alanları *librt* kütüphanesi içerisinde bulunuyordu. Bu nedenle bağlama işleminde *-lrt* seçeneğinin
kullanılması gerekiyordu. Ancak güncel durumda daha önceden de belirttiğimiz gibi bu *librt* kütüphanesi ana
*glibc* kütüphanesinin içerisine alındı.

POSIX paylaşılan bellek alanları tipik olarak şu adımlardan geçilerek kullanılmaktadır:

1) POSIX paylaşılan bellek alanı nesnesi iki proses tarafından ``shm_open`` fonksiyonuyla yaratılabilir ya da
zaten var olan nesne ``shm_open`` fonksiyonu ile açılabilir. ``shm_open`` fonksiyonunun prototipi şöyledir:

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
tür durumlarda bu parametre için 0 değerini girebilirsiniz. (``open`` fonksiyonunun üçüncü parametresinin
eğer gerek yoksa girilmeyebileceğini anımsayınız.)

``shm_open`` bize tıpkı bir disk dosyasında olduğu gibi bir dosya betimleyicisi vermektedir. (Halbuki
``mq_open`` fonksiyonunun bir dosya betimleyicisi vermesinin zorunlu olmadığını anımsayınız.) Fonksiyon
başarısız olursa yine -1 değerine geri döner ve ``errno`` değişkeni uygun biçimde set edilir.

Örneğin:

.. code-block:: c

    int fdshm;

    if ((fdshm = shm_open(SHM_NAME, O_RDWR|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
        exit_sys("shm_open");

2) Paylaşılan bellek alanı yaratıldığında 0 uzunluktadır. ``ftruncate`` fonksiyonu ile ona bir büyüklük vermek
gerekir. ``truncate`` ve ``ftruncate`` fonksiyonlarının bir dosyayı büyütmek ya da küçültmek amacıyla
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

3) Artık paylaşılan bellek alanı nesnesinin belleğe *haritalanması (map edilmesi)* gerekmektedir. (Klasik
Sistem V (XSI) paylaşılan bellek alanlarında *haritalamak (mapping)* yerine *iliştirmek (attach etmek)* terimi
kullanılmaktaydı. Bu arayüzde ise *iliştirmek (attach etmek)* yerine *haritalamak (mapping)* sözcüğü tercih
edilmiştir.) Bunun için ``mmap`` isimli oldukça geniş bir işleve sahip olan bir POSIX fonksiyonu
kullanılmaktadır. ``mmap`` fonksiyonu pek çok UNIX türevi sistemde bir sistem fonksiyonu olarak
gerçekleştirilmiştir. Linux sistemlerinde ``mmap`` fonksiyonu ``sys_mmap`` isimli sistem fonksiyonunu
çağırmaktadır. ``mmap`` fonksiyonu paylaşılan bellek alanlarının dışında başka amaçlarla da kullanılabilen
ayrıntılı bir fonksiyondur. Bu nedenle, biz burada önce fonksiyonun paylaşılan bellek alanlarında kullanımına
kısaca değineceğiz. Sonra bu fonksiyonu ayrıca daha ayrıntılı biçimde ele alacağız. ``mmap`` fonksiyonunun
prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    void *mmap(void *addr, size_t len, int prot, int flags, int fd, off_t off);

Fonksiyonun birinci parametresi, *haritalama (mapping) için* önerilen (preferred) sanal adresi belirtmektedir.
Programcı bu parametre yoluyla belli bir sanal adresin haritalama için kullanılmasını isteyebilir. Ancak POSIX
standartlarına göre ``mmap`` fonksiyonu ``flags`` parametresinde ``MAP_FIXED`` bayrağı belirtilmemişse bu
adresi tam (exact) olarak yani verildiği gibi kullanmayabilir. Fonksiyon bu önerilen adresin yakınlarındaki
sayfaları tahsis edebilir ya da bu adresi hiç dikkate almayabilir. Yani buradaki adres eğer fonksiyonun
``flags`` parametresinde ``MAP_FIXED`` bayrağı belirtilmemişse bir ipucu (hint) niteliğindedir. Eğer bu adres
``NULL`` olarak geçilirse bu durumda haritalama işlemi işletim sisteminin kendi belirlediği bir adresten
itibaren yapılır. Kullanıcı modundaki programlarda genellikle bu parametreye ``NULL`` adres geçilmektedir.
Linux sistemlerinde çekirdek tarafından bu birinci adres ya olduğu gibi (yani tam olarak) kullanılmakta ya da
hiç kullanılmamaktadır.

Fonksiyonun ikinci parametresi (``len`` parametresi) ne kadarlık alanın haritalanacağını belirtmektedir. Bu
uzunluk POSIX standartlarına göre sayfa katlarında olmak zorunda değildir. Ancak pek çok sistem bu uzunluğu
sayfa katlarına doğru yukarı yuvarlamaktadır. Yani örneğin Linux sistemlerinde biz uzunluğu 100 byte
verebiliriz. Ancak çekirdek bu 100 değerini sayfa uzunluğu olan ``PAGE_ALIGN`` (tipik olarak 4096) değerine
yuvarlayarak haritalama işlemini yapacaktır.

Fonksiyonun üçüncü parametresi (``prot`` parametresi), haritalama işleminin koruma özelliklerini
belirtmektedir. Burada belirtilen koruma özelliği işlemci düzeyinde koruma özelliğinin belirlenmesinde de
etkili olmaktadır. Bu özellikler aşağıdaki sembolik sabitlerin bit düzeyinde OR işlemine sokulmasıyla
oluşturulabilmektedir:

.. list-table:: ``prot`` parametresinin sembolik sabitleri
    :header-rows: 1
    :widths: 20 10 45

    * - Sabit
      - POSIX
      - Anlamı
    * - ``PROT_NONE``
      - Evet
      - Erişim yok (guard, rezervasyon)
    * - ``PROT_READ``
      - Evet
      - Okuma
    * - ``PROT_WRITE``
      - Evet
      - Yazma
    * - ``PROT_EXEC``
      - Evet
      - Çalıştırma

Yalnızca ``PROT_READ`` kullanımı sayfaların *read only* olduğunu belirtir. Anımsanacağı gibi böyle sayfalara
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

.. list-table:: ``flags`` parametresinin sembolik sabitleri
    :header-rows: 1
    :widths: 22 60

    * - Bayrak
      - İşlevi
    * - ``MAP_SHARED``
      - Haritalama diğer prosesler ile paylaşılır; yapılan değişiklikler alttaki dosyaya yansıtılır
        (``msync`` ile senkronize edilir).
    * - ``MAP_PRIVATE``
      - Copy-on-write özel haritalaması; değişiklikler dosyaya ve diğer proseslere yansımaz.
    * - ``MAP_FIXED``
      - ``addr`` argümanı ipucu değil zorunludur; o bölgedeki mevcut haritalamalar sessizce kaldırılır.
    * - ``MAP_ANONYMOUS``
      - Dosyaya dayanmayan, sıfırlanmış bellek haritalaması; ``fd`` yok sayılır (-1 verilmeli), offset 0
        olmalı (POSIX.1-2024).
    * - ``MAP_ANON``
      - ``MAP_ANONYMOUS`` ile eş anlamlıdır (BSD uyumluluğu için; POSIX.1-2024).

Ancak Linux sistemleri daha fazla bayrağı desteklemektedir. Aşağıdaki tabloda Linux sistemleri tarafından
desteklenen ek bayraklar verilmiştir:

.. list-table:: Linux sistemlerinin desteklediği ek bayraklar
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
      - Haritalamayı adres alanının ilk 2 GB'sine yerleştirir (yalnızca x86-64).
    * - ``MAP_GROWSDOWN``
      - Aşağı doğru büyüyen stack benzeri haritalama; guard page'e erişimde bölge genişletilir.
    * - ``MAP_STACK``
      - Eşlemenin stack olarak kullanılacağını belirtir; Linux'ta THP'yi devre dışı bırakır (Linux 6.7).
    * - ``MAP_HUGETLB``
      - Huge page kullanarak haritalama yapar; boyut ``MAP_HUGE_2MB``, ``MAP_HUGE_1GB`` vs ile seçilir.
    * - ``MAP_LOCKED``
      - Haritalanan sayfaları ``mlock(2)`` gibi RAM'de kilitler; ``mlock(2)``'tan farklı olarak sayfalar
        kilitlenemezse ``mmap`` başarısız olmaz.
    * - ``MAP_POPULATE``
      - Sayfa tablolarını önceden doldurur (prefault); dosya haritalandırmada read-ahead tetikler.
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
      - Bellek baskısı altında çekirdeğin içeriği atabileceği özel anonim haritalama (Linux 6.11).
    * - ``MAP_DENYWRITE``
      - Tarihsel; yok sayılır.
    * - ``MAP_EXECUTABLE``
      - Tarihsel; yok sayılır.

``mmap`` fonksiyonunun ``flags`` parametresinde aşağıdaki iki bayraktan yalnızca biri mutlaka kullanılmak
zorundadır. Bu iki bayrak birlikte kullanılamaz:

- ``MAP_PRIVATE``
- ``MAP_SHARED``

``MAP_PRIVATE`` ile oluşturulan haritalamaya *özel haritalama*, ``MAP_SHARED`` ile oluşturulan haritalamaya
ise *paylaşımlı haritalama* denilmektedir. ``MAP_PRIVATE`` *copy-on-write* denilen mekanizma için
kullanılmaktadır. *Copy-on-write* işlemi *yazma yapılana kadar sanal sayfaların aynı fiziksel sayfalara
yönlendirilmesi, ancak yazmayla birlikte o sayfaların bir kopyalarının çıkartılıp yazmanın o prosese özel
olarak yapılması ve yapılan yazmaların paylaşılan bellek alanına yansıtılmaması* anlamına gelmektedir. Başka
bir deyişle ``MAP_PRIVATE`` bayrağı şunlara yol açmaktadır:

- Okuma yapılınca paylaşılan bellek alanından okuma yapılmış olur.
- Yazma yapıldığında bu yazma işlemi paylaşılan bellek alanına yansıtılmaz. O anda yazılan sayfanın bir kopyası
  çıkartılarak yazma o kopya üzerine yapılır. Dolayısıyla başka bir proses bu yazma işlemini göremez.

Bir proses ilgili paylaşılan bellek alanı nesnesini ``MAP_PRIVATE`` ile haritaladığında ve diğer proses o
alana yazma yaptığında onun yazdığını ``MAP_PRIVATE`` yapan prosesin görüp görmeyeceği POSIX standartlarında
belirsiz (*unspecified*) bırakılmıştır. Linux sistemlerinin *man sayfalarında* da bu durum *unspecified*
olarak belirtilmiş olsa da mevcut Linux çekirdeklerinde başka bir proses özel haritalama yapılmış yere yazma
yaptığında bu yazma özel haritalamanın yapıldığı proseste görülmektedir. Ancak özel haritalama yapan proses
sayfaya yazma yaptığında artık o sayfanın kopyasından çıkartılacağı için bu yazma işleminden sonraki diğer
prosesin yaptığı yazma işlemleri görülmemektedir. Bu durumu aşağıdaki şekil eşliğinde açıklayalım:

.. code-block:: text

    P1 Sayfa Tablosu                                               P2 Sayfa Tablosu
    ┌───────┬───────┐                                              ┌───────┬───────┐
    │ S.S.N │ F.S.N │                                              │ S.S.N │ F.S.N │
    ├───────┼───────┤              Fiziksel Sayfa                  ├───────┼───────┤
    │  ...  │  ...  │              ┌────────────────┐              │  ...  │  ...  │
    │       │       │ MAP_SHARED   │                │ MAP_PRIVATE  │       │       │
    │       │       ├─────────────►│   Paylaşılan   │◄─────────────┤       │       │
    │  ...  │  ...  │              │     Bellek     │              │  ...  │  ...  │
    │       │       │              │                │              │       │       │
    └───────┴───────┘              └────────────────┘              └───────┴───────┘

Burada P1 prosesinin haritalamayı ``MAP_SHARED`` bayrağıyla P2 prosesinin ise ``MAP_PRIVATE`` bayrağıyla
yapmış olduğunu varsayalım. P2 prosesi bu paylaşılan alana yazma yaptığında ilgili sayfanın o anda kopyası
çıkartılıp yazma işlemi o kopyaya yapılmaktadır. Linux sistemlerinde P2 prosesi sayfaya henüz yazma
yapmamışken P1 prosesi sayfaya yazma yaparsa P2 prosesi sayfaya yazılanları görmektedir.

``MAP_SHARED`` bayrağı yazma işleminin paylaşılan bellek alanına yapılacağını yani *copy-on-write*
yapılmayacağını belirtmektedir. Dolayısıyla ``MAP_SHARED`` bir haritalamada paylaşılan alana yazılanlar diğer
prosesler tarafından görülür. Normal olarak programcılar proseslerarası haberleşme için ``MAP_SHARED``
bayrağını kullanırlar. ``MAP_PRIVATE`` bayrağı yalnızca bazı özel durumlarda tercih edilmektedir. Örneğin
işletim sistemi (``exec`` fonksiyonları) çalıştırılabilir dosyanın *.data* bölümünü ``MAP_PRIVATE``
haritalaması ile sanal belleğe yüklemektedir.

Yukarıda da belirttiğimiz gibi fonksiyonun ``flags`` parametresinde ``MAP_PRIVATE`` ve ``MAP_SHARED``
değerlerinin yalnızca biri kullanılabilir. Ancak bu değerlerden biri ile ``MAP_FIXED`` değeri bit düzeyinde
OR işlemine sokulabilmektedir. ``MAP_FIXED`` bayrağı fonksiyonun birinci parametresindeki adres ``NULL``
geçilmemişse bu adresin kendisinin aynen (hiç değiştirilmeden) kullanılacağını belirtmektedir. Yani bu
adresin yakınındaki herhangi bir sayfa değil tam olarak bu adresten itibaren tahsisat yapılacak ve fonksiyon
bu adresin aynısıyla geri dönecektir. (Tabii programcının verdiği adres uygun olmayabilir. Bu durumda
fonksiyon da başarısız olur.) Eğer ``MAP_FIXED`` bayrağı belirtilmişse Linux sistemlerinde birinci
parametredeki adresin sayfa katlarında olma zorunluluğu vardır. Ancak POSIX standartları son versiyonları
*may require* ifadesiyle bunun zorunlu tutulmayacağını belirtmektedir. ``MAP_FIXED`` ile belirtilen adreste
daha önce bir haritalama yapıldıysa ``MAP_FIXED`` bayrağı o haritalamayı sessizce kaldırıp (``munmap``
mekanizmasıyla) tahsisatı yine yapmaktadır. Bu nedenle ``MAP_FIXED`` kullanırken dikkat etmek gerekir.

Fonksiyonun son iki parametresi ``shm_open`` fonksiyonundan elde edilmiş olan dosya betimleyicisini ve bir de
offset değerini içermektedir. Paylaşılan bellek alanının belli bir offset'ten sonraki kısmı
haritalanabilmektedir. Örneğin paylaşılan bellek alanı nesnemiz 4 MB olsun. Biz bu nesnenin 1 MB'sinden
itibaren 64K'lık kısmını haritalayabiliriz.

Örneğin ``mmap`` fonksiyonunu şöyle çağırabiliriz:

.. code-block:: c

    shmaddr = mmap(NULL, SHARED_MEM_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fdshm, 0);

Burada paylaşılan bellek alanı nesnesinin ``SHARED_MEM_SIZE`` kadar alanı map edilmek istenmiştir. İlgili
sayfalar ``PROT_READ|PROT_WRITE`` özelliğine sahip olacaktır. Yani bu sayfalara yazma yapılabilecektir. Bu
sayfalara yazma yapıldığında paylaşılan bellek alanı nesnesi bundan etkilenecek, yani aynı nesneyi kullanan
diğer proseslerde de eğer ``MAP_SHARED`` ile haritalama yapılmışsa bu değişiklikler gözükecektir. Burada
paylaşılan bellek alanı nesnesinin 0'ıncı offset'inden itibaren ``SHARED_MEM_SIZE`` kadar alanın map
edildiğine dikkat ediniz.

``mmap`` fonksiyonunun son parametresindeki offset değeri için de bir koşul vardır. Eğer ``flags``
parametresinde ``MAP_FIXED`` belirtilmişse, bu offset değerinin sayfa katlarına bölümünden elde edilen kalan
değeri ile birinci parametrede girilen adresin sayfa katlarına bölümünden elde edilen kalan değerinin aynı
olması gerekir. (Yani örneğin POSIX standartlarında işletim sistemi eğer 5000 adresini kabul ediyorsa
``5000 % 4096 = 4``'tür. Bu durumda son parametrenin de 4096'ya bölümünden elde edilen kalanın da 4 olması
gerekir.) Ancak ``flags`` parametresinde ``MAP_FIXED`` belirtilmemişse POSIX standartları bu offset değerinin
sayfa katlarında olup olmayacağını işletim sistemini yazanların isteğine bırakmıştır. Linux çekirdeklerinde
``MAP_FIXED`` belirtilsin ya da belirtilmesin bu offset değeri her zaman sayfa katlarında olmak zorundadır.

``mmap`` fonksiyonu başarı durumunda haritalanan sanal bellek adresine, başarısızlık durumunda ``MAP_FAILED``
özel değerine geri döner. Pek çok sistemde ``MAP_FAILED`` bellekteki son adres olarak aşağıdaki biçimde
define edilmiştir:

.. code-block:: c

    #define MAP_FAILED ((void *) -1)

``mmap`` fonksiyonunun başarı kontrolü şöyle yapılabilir:

.. code-block:: c

    shmaddr = mmap(NULL, SHM_SIZE, PROT_WRITE, MAP_SHARED, fdshm, 0);
    if (shmaddr == MAP_FAILED)
        exit_sys("mmap");

Paylaşılan bellek alanı betimleyicisi haritalama işleminden sonra ``close`` fonksiyonuyla kapatılabilir. Bu
durum haritalamayı etkilememektedir.

4) Programcı paylaşılan bellek alanı ile işini bitirdikten sonra artık haritaladığı alanı prosesin sanal bellek
alanından kaldırabilir. Bu işlem ``munmap`` POSIX fonksiyonu ile yapılmaktadır. (``mmap`` fonksiyonunu
*malloc* gibi düşünürsek ``munmap`` fonksiyonunu da *free* gibi düşünebiliriz.) ``munmap`` fonksiyonunun
prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    int munmap(void *addr, size_t len);

Fonksiyonun birinci parametresi, daha önce haritalanan alan içerisindeki adresi, ikinci parametresi ise unmap
edilecek alanın uzunluğunu belirtmektedir. Fonksiyon birinci parametresinde belirtilen adresten itibaren
ikinci parametresinde belirtilen miktardaki byte'ı içeren sayfaları sanal bellek alanından serbest bırakır.
(Örneğin buradaki adres bir sayfanın ortalarında ise ve uzunluk da başka bir sayfanın ortalarına kadar
geliyorsa bu iki sayfa da tümden unmap edilmektedir.) POSIX standartları işletim sistemlerinin birinci
parametrede belirtilen adresin sayfa katlarında olmasını zorlayabileceğini (*may require*) belirtmektedir.
Linux'ta birinci parametrede belirtilen adres sayfa katlarında olmak zorundadır. Fonksiyon başarı durumunda
``0`` değerine, başarısızlık durumunda ``-1`` değerine geri döner ve ``errno`` değişkeni uygun biçimde set edilir.
``munmap`` ile zaten haritalanmamış bir alan unmap edilmeye çalışılırsa fonksiyon bir şey yapmaz. Bu durumda
fonksiyon başarısızlıkla geri dönmemektedir.

Paylaşılan bellek alanına ilişkin dosya betimleyicisi ``close`` fonksiyonu ile kapatılabilir. Paylaşılan
bellek alanı betimleyicisi ``close`` ile kapatıldığında ``munmap`` işlemi yapılmamaktadır. Zaten paylaşılan
bellek alanı nesnesi haritalandıktan sonra hemen ``close`` ile kapatılabilir. Bunun haritalama işlemine bir
etkisi olmaz. Ancak proses sonlandığında tabii unmap işlemi otomatik olarak yapılmaktadır.

Unmap işlemi mevcut haritalamanın bir kısmına da yapılabilmektedir. Bu durumda işletim sistemi daha önce
haritalanmış olan alanı kendisi parçalara ayırmaktadır. Örneğin:

.. code-block:: text

    xxxxmmmmmmmmmxxxx

Burada *m* haritalanmış sayfaları *x* ise diğer sayfaları belirtiyor olsun. Biz de haritalama içerisinde iki
sayfayı unmap edelim:

.. code-block:: text

    xxxxmmmmxxmmmxxxx

Görüldüğü gibi artık sanki iki ayrı haritalama yapılmış gibi bir durum oluşmaktadır.

Yukarıda da belirttiğimiz gibi proses bittiğinde haritalanmış bütün alanlar zaten işletim sistemi tarafından
unmap edilmektedir.

5) Paylaşılan bellek alanı nesnesine ilişkin betimleyici ``close`` fonksiyonu ile sanki bir dosyaymış gibi
kapatılır. Yukarıda da belirttiğimiz gibi bu kapatma işlemi aslında ``mmap`` işleminden hemen sonra da
yapılabilir.

6) Artık paylaşılan bellek alanı nesnesi ``shm_unlink`` fonksiyonu ile silinebilir. Anımsanacağı gibi bu silme
yapılmazsa sistem reboot edilene kadar nesne hayatta kalmaya devam edecektir (kernel persistent).
``shm_unlink`` fonksiyonunun prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    int shm_unlink(const char *name);

Fonksiyon paylaşılan bellek alanı nesnesinin ismini alarak onu yok eder. Başarı durumunda 0 değerine,
başarısızlık durumunda -1 değerine geri dönmektedir. Örneğin:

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
yazdıktan sonra *posix-sharedmem-prog2* programında ENTER tuşuna basarak o yazılanların alınmasını
sağlamalısınız.

.. code-block:: c
    :caption: posix-sharedmem-prog1.c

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

.. code-block:: c
    :caption: posix-sharedmem-prog2.c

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

===============================================================
Paylaşılan Bellek Alanları (Sorular) ve Bellek Tabanlı Dosyalar
===============================================================

Paylaşılan Bellek Alanları Konusunda Tipik Sorular ve Yanıtları
===============================================================

Paylaşılan bellek alanları konusu ile ilgili tipik sorular ve yanıtları şunlardır:

**SORU:** POSIX paylaşılan bellek alanı nesnesi nedir?

**YANIT:** ``shm_open`` fonksiyonu sanki bir dosya yaratıyor gibi paylaşılan bellek alanı nesnesini
yaratmaktadır. Aslında ortada bir dosya yoktur. Ancak gerçek dosyalar da haritalanabildiği için (ileride ele
alınacak) tasarım sanki *paylaşılan bellek alanı nesnesi bir dosyaymış, o nesneye bir şeyler yazdığımızda o
dosyaya bir şeyler yazıyormuşuz* gibi yapılmıştır. Tabii ``shm_open`` sırasında işletim sistemi sanal bellek
alanı için takas dosyalarında yer de ayırabilmektedir.

**SORU:** POSIX paylaşılan bellek alanı ``shm_open`` fonksiyonu ile yaratıldığında gerçekte diskte bir dosya
yaratılmakta mıdır?

**YANIT:** Hayır diskte gerçekte bir dosya yaratılmamaktadır. Yalnızca bize sanki paylaşılan bellek alanı
nesneleri bir dosya gibi gösterilmektedir. İşletim sistemi arka planda paylaşılan bellek alanı nesneleri için
takas dosyalarında yer de ayırabilmektedir.

**SORU:** POSIX paylaşılan bellek alanları arka planda nasıl işlem görmektedir?

**YANIT:** Arka plan çalışma klasik Sistem V (XSI) paylaşılan bellek alanlarında olduğu gibidir. Yani yine
proseslerin sayfa tablolarında değişik sanal sayfa numaraları aynı fiziksel sayfalarla eşleştirilmektedir.

**SORU:** ``ftruncate`` fonksiyonuna neden gereksinim duyulmaktadır?

**YANIT:** Paylaşılan bellek alanı ``shm_open`` ile ilk kez yaratıldığında henüz alanın içi boştur. Ona bir
uzunluk verilmesi gerekir. ``ftruncate`` fonksiyonu ona bir uzunluk vermek için kullanılmaktadır. Tabii
``ftruncate`` fonksiyonu nesne yaratıldığı zaman bir kez çağrılmalıdır. Ancak aynı uzunlukla ``ftruncate``
işleminde nesne üzerinde bir değişiklik olmayacaktır.

**SORU:** ``MAP_PRIVATE`` yapılmasının ne anlamı olabilir? Çünkü özel haritalamada nesneye yapılan yazma
işlemleri nesneye yansıtılmamaktadır.

**YANIT:** ``MAP_PRIVATE`` ile özel haritalama yapıldığında nesneye yazma yapıldığı zaman *copy-on-write*
mekanizması devreye girer ve yazma yapılan sayfa paylaştırılan sayfadan ayrıştırılır. Yani ``MAP_PRIVATE`` ile
haritalama programcılardan ziyade çekirdek tarafından kullanılmaktadır. Örneğin çalıştırılabilir dosyaların
yüklenmesi bu biçimde yapılmaktadır.

**SORU:** ``MAP_PRIVATE`` ile özel haritalama yapıldığında başka bir proses paylaşılan bellek alanına yazma
yaptığında (o proses de paylaşılan bellek alanını ``MAP_SHARED`` ile açmış olsun) bu yazma işlemini
``MAP_PRIVATE`` yapan taraf görür mü?

**YANIT:** Bu durum POSIX standartlarında *belirsiz (unspecified)* bırakılmıştır. Linux çekirdeğinde bu yazma
*MAP_PRIVATE ile özel haritalama yapan tarafta eğer sayfada henüz copy-on-write yapılmadıysa* görülmektedir.

**SORU:** ``mmap`` fonksiyonunun birinci parametresi ve sonuncu parametresi sayfa katlarında olmak zorunda
mıdır?

**YANIT:** Eğer fonksiyonun ``flags`` parametresinde ``MAP_FIXED`` belirtilmemişse birinci parametre sayfa
katlarında olmak zorunda değildir. Ancak ``MAP_FIXED`` belirtilmişse POSIX'in eski versiyonları sayfa
katlarını zorunlu tutmaktaydı. Ancak güncel versiyonlarda bu zorunluluk gevşetilmiştir ve işletim sisteminin
isteğine bağlı hale getirilmiştir. Linux çekirdeği ``MAP_FIXED`` durumunda birinci parametredeki adresin sayfa
katlarında olmasını zorunlu tutmaktadır. Fonksiyonun son parametresindeki offset değeri POSIX standartlarına
göre eğer ``MAP_FIXED`` belirtilmişse birinci parametrede belirtilen adresin sayfa katlarına bölümünden elde
edilen kalanla aynı kalanı vermek zorundadır. Ancak POSIX standartları ``MAP_FIXED`` belirtilsin ya da
belirtilmesin offset değerinin işletim sistemi tarafından sayfa katlarında olmasının zorunlu tutulabileceğini
(may require) de belirtmiştir. Linux sistemlerinde ``MAP_FIXED`` belirtilse de belirtilmese de offset değeri
sayfa katlarında olmak zorundadır.

**SORU:** Paylaşılan bellek alanları ``shmget`` ya da ``shm_open`` fonksiyonuyla oluşturulduktan sonra neden
onların attach edilmesi ya da map edilmesi gerekmektedir?

**YANIT:** Klasik Sistem V'teki ``shmget`` ve POSIX'teki ``shm_open`` fonksiyonları nesnenin kendisini
oluşturur. Bu nesnenin proseste kullanılabilmesi için prosesin adres alanı içerisine attach ya da map
edilmesi gerekmektedir. Yani nesnenin var olması ayrı bir durumdur onun proses tarafından kullanılır duruma
getirilmesi ayrı bir durumdur. Kaldı ki aynı nesne aynı prosesin adres alanı içerisinde birden fazla kez de
attach ya da map edilebilir. Örneğin tipik olarak işletim sistemi ``shm_open`` fonksiyonu ile bir paylaşılan
bellek alanı oluşturulduğunda o alan için takas dosyası içerisinde bir yer ayırmaktadır. Sonra bu paylaşılan
bellek alanı, prosesin sanal bellek alanına haritalandığında işletim sistemi prosesin sayfa tablosunda ilgili
girişleri ayırır ve paylaşılan bellek alanı kullanılmaya başlandığında onu RAM'e çeker. Başka bir proses de
onu kullanmak isterse o prosesin sayfa tablosunda o girişleri aynı fiziksel sayfaya yönlendirir.

**SORU:** Paylaşılan bellek alanı ``shm_open`` ile açıldıktan sonra bu betimleyiciyi ne zaman kapatmalıyız?

**YANIT:** Aslında haritalama işlemi yapıldıktan sonra bu betimleyiciyi hemen kapatabiliriz. Ancak bazen bu
betimleyici ile başka işlemlerin yapılması da gerekebilmektedir. Örneğin ``fstat`` fonksiyonu ile bu
betimleyiciyi kullanarak paylaşılan bellek alanının büyüklüğünü elde edebiliriz.

Bellek Tabanlı Dosyalar (Memory-Mapped Files)
=============================================

Bellek tabanlı dosyalar (memory-mapped files) 90'lı yıllarla birlikte işletim sistemlerine sokulmuş önemli
bir mekanizmadır. 90'ların ortalarında bellek tabanlı dosyalar POSIX IPC nesneleriyle birlikte UNIX türevi
sistemlere de resmi olarak girmiştir. macOS sistemleri de bellek tabanlı dosyaları desteklemektedir. Microsoft
ise ilk kez 32 bit Windows sistemlerinde (Windows NT (1993) ve sonra da Windows 95 (1995)) bellek tabanlı
dosyaları işletim sisteminin çekirdeğine dahil etmiştir.

Bellek tabanlı dosyalar (memory-mapped files) adeta diskte bulunan bir dosyanın prosesin sanal bellek alanına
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

Halbuki bellek tabanlı dosyalarda tipik olarak bu iki aktarım yerine tek aktarım yapılmaktadır. Biz bir
dosyayı bellek tabanlı biçimde açtığımızda dosyanın parçaları sayfa önbelleğine alınır ve bize verilen sanal
adres aslında sayfa önbelleğindeki dosyanın parçalarının bulunduğu fiziksel sayfalara yönlendirilir. Böylece
biz bellek tabanlı dosyaya gösterici yoluyla eriştiğimizde aslında doğrudan dosyanın sayfa önbelleğindeki
kısmına erişmiş oluruz. Bellek tabanlı dosyalara yazma yaptığımızda aslında biz yazmayı doğrudan sayfa
önbelleğine yapmış oluruz. Başka bir proses aynı dosyayı açtığında işletim sistemi onun için de aynı sayfa
önbelleğini kullandığı için bizim yazdıklarımızı o proses ``read`` işlemleriyle okuyabilmektedir. O proses
dosyaya ``write`` işlemleriyle yazma yaptığında da aslında yazılanlar sayfa önbelleğine yapıldığı için biz
yazılanları bellekte hemen görürüz. Ancak POSIX standartlarında bellek tabanlı dosyaların doğrudan sayfa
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

Bu şekildeki *PROSES A* bellek tabanlı dosya oluşturup buradan bir sanal adres elde etmiştir. Bu sanal adres
aslında sayfa tablosunda fiziksel bellekteki sayfa önbelleğinde bulunan dosyanın ilgili kısmına
yönlendirilmiştir. Yani *PROSES A* bu sanal adresi kullandığında aslında dosyanın sayfa önbelleğindeki
kısmına erişmiş olmaktadır. Şekilde *PROSES B* dosyaya yazma yapmıştır. ``write`` fonksiyonundaki ``buf``
içerisindeki byte'lar aynı sayfa önbelleğine aktarılmaktadır. Böylece ``write`` yapılan bilgiyi *PROSES A*
hemen bellekte görecektir.

Bu noktada kişilerin akıllarına şu soru gelmektedir? Biz bir dosyayı ``open`` ile açsak dosyanın tamamını
``read`` ile belleğe okusak sonra işlemleri bellek üzerinde yapsak, sonra da ``write`` fonksiyonu ile tek
hamlede yine onları diske yazsak bu yöntemin bellek tabanlı dosyalardan bir farkı kalır mı? Bu soruda
önerilen yöntem bellek tabanlı dosya çalışmasına benzemekle birlikte bellek tabanlı dosyalar bu sorudaki
çalışma biçiminden oldukça farklıdır. Birincisi, dosyanın tamamının belleğe okunması yine iki tamponun
devreye girmesine yol açmaktadır. İkincisi ise bellek tabanlı dosyalar yukarıda belirttiğimiz gibi doğrudan
sayfa önbelleği ile ilişkilendirilmektedir. Böylece her proses aslında dosyanın ilgili kısmına herhangi bir
biçimde eriştiğinde aynı önbelleği kullanır.

Bellek Tabanlı Dosya İşlemlerinin Adımları
==========================================

Bellekte tabanlı dosya işlemleri tipik olarak aşağıdaki adımlardan geçilerek gerçekleştirilmektedir:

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

2) Dosyanın Haritalanması: mmap
-------------------------------

Açılmış olan dosya ``mmap`` fonksiyonu ile prosesin sanal bellek alanına haritalanır. Yani işlemler adeta
önceki konuda gördüğümüz POSIX paylaşılan bellek alanlarına benzer bir biçimde yürütülmektedir. (Burada
``shm_open`` yerine ``open`` fonksiyonunun kullanıldığını varsayabilirsiniz.) Haritalama işleminde genellikle
``MAP_SHARED`` bayrağı kullanılır. Eğer ``MAP_PRIVATE`` ile özel haritalama yapılırsa haritalama yapılan alana
yazma yapıldığında yazma dosyaya yansıtılmaz, *copy-on-write* mekanizması devreye girer. İşletim sistemi de
çalıştırılabilir dosyaları ve dinamik kütüphane dosyalarını ``MAP_PRIVATE`` ile özel haritalama yoluyla
belleğe yüklemektedir.

``mmap`` fonksiyonunun son iki parametresinin dosya betimleyicisi ve dosyada bir offset belirttiğini
anımsayınız. İşte bellek tabanlı dosyalarda dosya betimleyicisi olarak açmış olduğumuz dosyanın
betimleyicisini veririz. (Paylaşılan bellek alanlarında dosya betimleyicisi olarak ``shm_open``
fonksiyonundan elde edilen betimleyicinin verildiğini anımsayınız.) Offset olarak da dosyanın neresini
haritalayacaksak oranın başlangıç offset'ini veririz. (Haritalama sırasında dosya göstericisinin konumunun
bir önemi yoktur. Haritalamada offset zaten ayrıca belirtilmektedir.) Örneğin:

.. code-block:: c

    char *maddr;
    struct stat finfo;
    /* ... */

    if (fstat(fd, &finfo) == -1)
        exit_sys("fstat");

    if ((maddr = (char *)mmap(NULL, finfo.st_size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)) == MAP_FAILED)
        exit_sys("mmap");

Burada biz önce dosyanın uzunluğunu ``fstat`` fonksiyonu ile elde ettik sonra da ``mmap`` fonksiyonu ile
dosyanın hepsini ``MAP_SHARED`` bayrağı ile haritaladık. Artık dosya bellektedir ve biz dosya işlemleri
yerine gösterici işlemleri ile bellekteki dosyayı kullanabiliriz. Örneğin:

.. code-block:: c

    for (off_t i = 0; i < finfo.st_size; ++i)
        putchar(maddr[i]);

İstersek gösterici işlemleriyle dosyayı güncelleyebiliriz. Örneğin:

.. code-block:: c

    memcpy(maddr, "ankara", 6);

Burada biz *ankara* yazısını adeta dosyanın başına yazmış oluruz.

Haritalama işleminden sonra artık dosya betimleyicisi ``close`` fonksiyonuyla kapatılabilir. Yani kapatım için
unmap işleminin beklenmesine gerek yoktur.

.. code-block:: c

    close(fd);

3) Haritalamanın Kaldırılması: munmap
-------------------------------------

Tıpkı POSIX paylaşılan bellek alanlarında olduğu gibi işimiz bittikten sonra yapılan haritalama işlemini
``munmap`` fonksiyonu ile serbest bırakabiliriz. Eğer bu işlemi yapmazsak proses sonlandığında zaten
haritalanmış alanlar otomatik olarak unmap edilecektir. Örneğin:

.. code-block:: c

    if (munmap(maddr, finfo.st_size) == -1)
        exit_sys("munmap");

4) Dosya Betimleyicisinin Kapatılması: close
--------------------------------------------

Nihayet dosya betimleyicisi ``close`` fonksiyonuyla kapatılabilir. Yukarıda da belirttiğimiz gibi dosyayı
aslında haritalama işlemi yapıldıktan hemen sonra da kapatabiliriz:

.. code-block:: c

    close(fd);

Bellek Tabanlı Dosya Örneği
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

Bellek Tabanlı Dosyaların Açılması ve Kullanılmasındaki Ayrıntılar
==================================================================

Şimdi bellek tabanlı dosyaları (memory-mapped files) açarken ve kullanırken süreçteki bazı ayrıntılar
üzerinde duralım.

- Dosyayı bizim ``mmap`` fonksiyonundaki sayfa koruma özelliklerine uygun açmamız gerekir. Örneğin biz
  dosyayı ``O_RDONLY`` modunda açıp buna ilişkin sayfaları ``mmap`` fonksiyonunda ``PROT_READ|PROT_WRITE``
  olarak belirlersek ``mmap`` başarısız olur ve ``errno`` ``EACCES`` değeri ile set edilir. Eğer biz dosyayı
  ``O_RDWR`` modunda açtığımız halde ``mmap`` fonksiyonunda yalnızca ``PROT_READ`` kullanırsak bu durumda
  dosyaya yazma hakkımız olsa da sayfa özellikleri *read only* olduğu için o bellek bölgesine yazma
  yapılırken program ``SIGSEGV`` sinyali ile sonlandırılacaktır.

- Bellek tabanlı dosyaların ``O_WRONLY`` modunda açılması probleme yol açabilmektedir. Çünkü böyle açılmış
  olan bir dosyanın ``mmap`` fonksiyonunda ``PROT_WRITE`` olarak haritalanması gerekir. Halbuki Intel gibi
  bazı işlemcilerde ``PROT_WRITE`` zaten aynı zamanda okuma izni anlamına da gelmektedir. Yani örneğin
  Intel'de ``PROT_READ`` diye bir sayfa özelliği yoktur. Intel'de ``PROT_WRITE`` aslında
  ``PROT_READ|PROT_WRITE`` ile aynı anlamına gelmektedir. Dolayısıyla biz dosyayı ``O_WRONLY`` modunda açıp
  ``mmap`` fonksiyonunda ``PROT_WRITE`` özelliğini belirtirsek bu ``PROT_WRITE`` aynı zamanda okuma izni
  anlamına da geldiği için ``mmap`` başarısız olacak ve ``errno`` ``EACCES`` değeri ile set edilecektir.
  POSIX standartlarında da bellek tabanlı dosyaların (aynı durum ``shm_open`` için de geçerli) açılırken
  *read* özelliğinin olması gerektiği belirtilmiştir. Yani POSIX standartları da *bellek tabanlı dosyaların
  O_WRONLY modda açılamayacağını açılırsa mmap fonksiyonunun başarısız olacağını ve errno değerinin EACCES
  olarak set edileceğini* belirtmektedir.

- Bir dosyanın uzunluğu 0 ise biz ``mmap`` fonksiyonunda ``length`` parametresini 0 yapamayız. Fonksiyon
  doğrudan başarısızlıkla sonlanıp ``errno`` değeri ``EINVAL`` olarak set edilmektedir. Yani 0 uzunluklu
  dosyayı biz bellek tabanlı olarak açamayız.

- Anımsanacağı gibi ``mmap`` fonksiyonunun offset parametresinin Linux sistemlerinde sayfa uzunluğunun
  katlarında olması gerekiyordu (POSIX bunu *may require* biçiminde belirtmiştir). Yani Linux'ta biz dosyayı
  zaten ancak sayfa katlarından itibaren haritalayabilmekteyiz. Bu durumda Linux'ta zaten haritalamadan elde
  edilen adresler sayfa katlarına ilişkindir.

- Biz normal bir dosyayı büyütmek için dosya göstericisini EOF durumuna çekip yazma yapıyorduk. Ya da benzer
  işlemi ``truncate`` ve ``ftruncate`` fonksiyonlarıyla da dosyayı büyütebiliyorduk. Halbuki bellek tabanlı
  olarak açılmış olan dosyalar bellek üzerinde hiçbir biçimde büyütülememektedir.

- Biz bir dosyayı ``mmap`` fonksiyonu ile dosya uzunluğundan daha fazla uzunlukta haritalayabiliriz. Örneğin
  dosya 10000 byte uzunlukta olduğu halde biz dosyayı 20000 byte olarak haritalayabiliriz. Bu durumda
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
  örneğimizde bu dosyanın 20000 byte olarak haritalandığını varsaydık. Ancak işletim sistemi ``3 * 4096``'nın
  dışında gerçek anlamda bir sanal bellek tahsisatı ya da fizik bellek tahsisatı yapmamaktadır. Örneğimizde
  ``3 * 4096``'dan itibaren 20000 byte'a kadar erişimler ``SIGBUS`` sinyalinin oluşmasına yol açacaktır.
  ``SIGBUS`` sinyali prosesin sonlandırılmasına neden olmaktadır. Yani bu durumda erişimi yapan program
  çökmektedir.

Sayfa Önbelleği ve Unified Buffer Cache
=======================================

Bellek tabanlı dosyaların çalışma mekanizmasının iyi anlaşılması için ``read`` ve ``write`` işlemlerinin nasıl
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
``write`` tarafından yazılmış olanları okumak zorundadır. Yukarıda da belirttiğimiz gibi bellek tabanlı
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
sistemlerinde bellek tabanlı dosyalar üzerinde yapılan işlemler sistem genelinde ``read``/``write``
işlemleri tarafından görülse de POSIX standartlarında bunun bir garantisi yoktur. POSIX standartlarında
bellek tabanlı dosyalar üzerinde yapılan işlemler ile ``read``/``write`` mekanizmasıyla yapılan işlemlerin
tutarlılığının sağlanması için ``msync`` isimli fonksiyon bulundurulmuştur. ``msync`` fonksiyonunun
prototipi şöyledir:

.. code-block:: c

    #include <sys/mman.h>

    int msync(void *addr, size_t len, int flags);

Fonksiyonun birinci parametresi bellek tabanlı dosyaya ilişkin bellek alanının adresini, ikinci parametresi
alanın uzunluğunu belirtmektedir. POSIX standartlarına göre birinci parametrede belirtilen adresin *sayfa
katlarında olması zorunlu değildir, ancak işletim sistemi bunu zorunlu yapabilir (may require)*. Linux
sistemlerinde bu adresin sayfa katlarında olması zorunlu tutulmuştur. POSIX standartlarına göre ikinci
parametrede belirtilen uzunluğu kapsayan tüm sayfalar işleme sokulmaktadır. (Örneğin birinci parametrede
belirtilen adres sayfa katlarında olsun. Biz ikinci parametre için 7000 girersek sayfa uzunluğu 4K ise sanki
8192 girmişiz gibi etki oluşacaktır.) Fonksiyonun son parametresi flush işleminin yönünü belirtmektedir. Bu
parametre aşağıdaki bayraklardan yalnızca birini alabilir:

``MS_SYNC``: Burada yön bellekten diske doğrudur. Yani biz bellek tabanlı dosyanın bellek alanında değişiklik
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

``munmap`` işlemi ile bellek tabanlı dosyanın bellek alanı unmap edilirken zaten ``msync`` işlemi
yapılmamaktadır.

Fonksiyon başarı durumunda 0 değerine, başarısızlık durumunda -1 değerine geri dönmektedir.

Bu durumda biz POSIX standartlarına uygunluk bakımından örneğin bir bellek tabanlı dosyanın bellek alanına bir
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

Yine POSIX standartlarına uygunluk bakımından dışarıdan bir prosesin bellek tabanlı dosyada değişiklik yapması
durumunda onun bellek tabanlı dosyanın bellek alanına yansıtılabilmesi için ``MS_INVALIDATE`` bayrağı ile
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
mudur? Biz bellek tabanlı dosyalardaki bellek alanının işletim sisteminin sayfa önbelleği üzerinde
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

=======================================================================
Özel ve Anonim Haritalama, Sayfaların Kilitlenmesi ve Thread'lere Giriş
=======================================================================

Özel Haritalama (MAP_PRIVATE) ve Copy-on-Write
==============================================

Peki bellek tabanlı dosyanın ``MAP_PRIVATE`` ile özel haritalanmasının bir amacı olabilir mi? İşte daha
önceden de belirttiğimiz gibi özel haritalama *copy-on-write* denilen mekanizması için kullanılmaktadır.
Örneğin iki proses aynı dosyayı ``MAP_PRIVATE`` ile özel haritalarsa işletim sistemi bu iki prosesin dosyasını
fiziksel bellekte aynı sayfa önbelleğini (page cache) belirtecek biçimde ayarlar, ancak proseslerden biri
dosyaya yazma yaptığında bu yazma dosyaya değil, önbelleğin o anda çıkartılan başka bir kopyasına
yapılmaktadır. Yani *copy-on-write* şu anlama gelmektedir: *Okuma yapıldığı sürece aynı tamponu paylaş, yazma
yapıldığında o sayfayı ayır*. *Copy-on-write* yapıldığında işletim sistemi sanal bellekte yer açmak için
kopyası çıkartılmış sayfayı artık takas dosyalarına (swap files) yazmaktadır.

Bellek tabanlı dosyalarda özel haritalama özellikle işletim sistemi tarafından *çalıştırılabilir
(executable)* dosyaların ve *dinamik kütüphanelerin* yüklenmesi sürecinde kullanılmaktadır. Bir ELF
dosyasının içerisinde tipik olarak aşağıdaki üç bölüm (section) bulunmaktadır:

.. code-block:: text

    .text
    .data
    .bss

ELF formatı *bölümlerden (sections)* oluşmaktadır. ``exec`` fonksiyonları ELF formatını yüklerken read-only
olmayan her bölümü özel haritalama yaparak bellek tabanlı bir biçimde belleğe yüklemektedir. Dolayısıyla bir
programı ikinci kez çalıştırdığımızda aslında mümkün olduğunca aynı fiziksel bellek kullanılmakta bir proses
yazma yaptığında ilgili sayfa *copy-on-write* mekanizması yoluyla birbirinden ayrılmaktadır. Yani özel
haritalamayı işletim sistemi çalıştırılabilir program dosyalarını ve dinamik kütüphane dosyalarını yüklerken
de kullanmaktadır.

Anonim Haritalama (MAP_ANONYMOUS)
=================================

Şimdi de ``mmap`` fonksiyonunun ``MAP_ANONYMOUS`` bayrağı üzerinde durmak istiyoruz. Bu bayrakla haritalama
yapıldığında bu duruma Linux sistemlerinde *anonim haritalama (anonymous mapping)* denilmektedir. Anonim
haritalama, dosya üzerinde (yani bellek tabanlı dosya biçiminde) bir betimleyici kullanarak
yapılamamaktadır. Dolayısıyla anonim haritalama yapılırken ``mmap`` fonksiyonunun son iki parametresi olan
``fd`` ve ``offset`` parametreleri dikkate alınmamaktadır. Ancak her ne kadar bu iki parametre dikkate
alınmıyorsa da POSIX standartları anonim haritalama yapılırken ``fd`` parametresine -1, ``offset``
parametresine de 0 girilmesini zorunlu tutmaktadır.

Peki anonim haritalama nedir? Anonim haritalamada *kalıcı yer olarak (backing store)* dosya değil doğrudan
işletim sisteminin *takas dosyaları* kullanılmaktadır. Böylece aslında anonim haritalama adeta bellek
tahsisatı anlamına gelmektedir. Zaten glibc kütüphanesindeki ``malloc`` ve ``realloc`` fonksiyonları
(``calloc`` zaten ``malloc`` çağrılarak yazılmıştır) arka planda heap alanını ``brk`` fonksiyonuyla ya da
anonim haritalamalarla oluşturmaktadır. *glibc* kütüphanesinde ``malloc`` fonksiyonu tipik olarak şöyle
gerçekleştirilmiştir:

- Eğer programın ana thread'inde 128K'yı geçmeyen tahsisatlar yapılıyorsa doğrudan ``brk`` fonksiyonuyla
  *program break adresi* kaydırarak heap alanını büyütmektedir.

- Eğer programın diğer thread'lerinde tahsisat yapılıyorsa ya da 128K'dan büyük bir alan tahsis ediliyorsa bu
  durumda ``malloc`` ``mmap`` fonksiyonuyla tahsisatı yapıp orayı heap organizasyonuna dahil etmektedir.

Peki biz ``malloc`` ile tahsisat yapmak yerine tahsisatı ``mmap`` fonksiyonuyla anonim haritalama ile yapamaz
mıyız? Tabii yapabiliriz. Ancak anonim haritalama sayfa katlarında tahsisat yapmaktadır. Oysa ``malloc``
fonksiyonu byte temelinde tahsisat yapar. Bu durumda anonim haritalama yerine ``malloc`` işlemi genel olarak
daha uygundur. Fakat yine de büyük blokların tahsis edilmesi gibi durumlarda anonim haritalama daha doğrudan
ve daha hızlı bir tahsisata olanak verebilmektedir. Zaten *glibc* kütüphanesi 128K'ya eşit ya da ondan büyük
olan ``malloc`` tahsisatlarında doğrudan tahsisatı ``mmap`` fonksiyonuyla yapmaktadır.

Yukarıda da belirttiğimiz gibi ``mmap`` fonksiyonunda ``MAP_ANONYMOUS`` kullanıldığında fonksiyonun ``fd``
ve ``offset`` parametreleri dikkate alınmamaktadır. Ancak POSIX standartları ``fd`` parametresinin -1,
``offset`` parametresinin de 0 olarak girilmesini zorunlu tutmaktadır. Bu parametreler bu biçimde girilmezse
fonksiyon bunları kullanmayacak olsa da başarısızlıkla geri dönebilmektedir.

Görüldüğü gibi ``mmap`` fonksiyonu paylaşılan bellek alanları için ve bellek tabanlı dosya işlemi yapmak için
kullanılmanın yanı sıra tamamen bellek tahsisatı için de kullanılabilmektedir. ``mmap`` fonksiyonunun bellek
tahsisatı amacıyla kullanımına *anonim haritalama (anonymous mapping)* denilmektedir.

``MAP_ANONYMOUS`` bayrağı tek başına değil ``MAP_PRIVATE`` ya da ``MAP_SHARED`` ile birlikte
kullanılmaktadır. En normal durum ``MAP_ANONYMOUS`` bayrağı ile ``MAP_PRIVATE`` bayrağının birlikte
kullanılmasıdır. Peki ``MAP_ANONYMOUS|MAP_PRIVATE`` ile ``MAP_ANONYMOUS|MAP_SHARED`` arasında ne farklılık
vardır? İşte bu iki haritalama arasında ``fork`` işlemi söz konusu olduğunda farklılık oluşmaktadır.
``MAP_ANONYMOUS|MAP_SHARED`` uygulandığında ``fork`` yapıldıktan sonra anonim haritalama alt prosese aynı
biçimde aktarılmaktadır. Yani bu durumda alt proses ve üst proses tahsis edilmiş alanı da takas alanını da
ortak kullanacaktır. Biri o alanda değişiklik yaptığında diğeri o değişikliği görecektir. Ancak
``MAP_ANONYMOUS|MAP_PRIVATE`` ile haritalama yapıldığında proseslerden biri alana bir şey yazdığında artık
*copy-on-write* mekanizması devreye girecek ve yazılanı diğer proses görmeyecektir. Örneğin ``malloc``
fonksiyonu da arka planda büyük alanları ``mmap`` ile tahsis ederken ``MAP_ANONYMOUS|MAP_PRIVATE`` ile
haritalama yapmaktadır.

Aşağıdaki örnekte ``mmap`` ile anonim haritalama örneği verilmiştir.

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

Haritalanan Alanların Sıfırlanması
----------------------------------

POSIX standartlarına göre ``mmap`` fonksiyonunda bir tahsisat yapıldığında dosyaya ilişkin olmayan tüm alanlar
otomatik olarak sıfırlanmaktadır. Linux sistemlerinde de durum böyledir. Default olarak anonim haritalama
yapıldığında da tahsis edilen alan sıfırlanmaktadır. Ancak Linux'ta, POSIX'te olmayan ``MAP_UNINITIALIZED``
isimli bir bayrak da vardır. Eğer bu bayrak kullanılırsa tahsis edilen alanlar sıfırlanmaz. Bazen programcılar
tahsisatı hızlandırmak için ``MAP_ANONYMOUS|MAP_PRIVATE|MAP_UNINITIALIZED`` biçiminde bayrak kombinasyonu
kullanabilmektedir.

Daha önceden de çalıştırılabilir dosyaların ``exec`` fonksiyonları tarafından *bölüm bölüm (section
section)* belleğe ``mmap`` fonksiyonuyla haritalandığını belirtmiştik. İşte ilk değer verilmemiş global
değişkenlerin bulunduğu *.bss* alanı da zaten haritalama yapılırken sıfırlanmaktadır.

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

Sayfa kilitleme işlemi Linux sistemlerinde ``mmap`` fonksiyonu ile haritalama işlemi sırasında haritalanacak
alan için de ``MAP_LOCKED`` bayrağı kullanılarak da (bu bayrak POSIX standartlarında yoktur) yapılabilmektedir.
Yani biz bu sayede haritalama yaptığımız alanları aynı zamanda belleğe de kilitleyebiliriz. Tabii burada da
prosesin ``RLIMIT_MEMLOCK`` kaynak limiti bir kısıt oluşturmaktadır. Ancak Linux sistemlerinde ``mmap``
fonksiyonundaki ``MAP_LOCKED`` bayrağı tüm haritalanan sayfaları o anda RAM'e çekemeyebilmektedir. Bu durumda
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
