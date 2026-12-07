====================
**Mesaj Kuyrukları**
====================

Bu bölümde önemli bir proseslerarası haberleşme yöntemi olan *mesaj kuyrukları (message queues)* üzerinde duracağız.
Bölümün başında önce UNIX/Linux sistemlerinin *IPC nesnelerine* genel olarak değineceğiz, sonra *Sistem V (XSI)* ve *POSIX* 
mesaj kuyruklarını ele alacağız.

UNIX/Linux dünyasında *IPC fonksiyonları* denildiğinde geleneksel olarak *mesaj kuyrukları*, *paylaşılan bellek alanları*,  
ve *semaphore'lar* anlaşılmaktadır. *IPC fonksiyonları* yerine *IPC nesneleri* terimi de kullanılabilmektedir. Borular 
IPC mekanizması oluşturdukları halde UNIX/Linux dünyasında IPC fonksiyonları denildiğinde borular anlaşılmamaktadır. 
Semaphore'lar senkronizasyon konusu ile ilgilidir. Ancak bir anlamda IPC mekanizması ile de ilişkilidir. Biz semaphore'ları 
thread'lerin anlatıldığı bölümde ele alacağız.

Yukarıda da belirttiğimiz gibi UNIX/Linux dünyasında boruların dışında üç IPC mekanizması vardır:

- **Mesaj Kuyrukları (Message Queues)**
- **Paylaşılan Bellek Alanları (Mhared Memory)**
- **Semaphore'lar (Semaphores)**

UNIX/Linux dünyasında IPC mekanizması için iki farklı arayüz (fonksiyon grubu) kullanılmaktadır:

| **1.** Eskiden beri var olan geniş bir taşınabilirliğe sahip olan ismine *Sistem V IPC fonksiyonları* ya da *XSI
   IPC fonksiyonları* denilen klasik IPC fonksiyonları.

| **2.** 1990'lı yılların ortalarında *Real Time Extensions* eklemeleriyle POSIX dünyasına katılan ismine *POSIX IPC
   fonksiyonları* denilen yeni ve daha modern IPC fonksiyonları.

Her ne kadar ikinci grup fonksiyonlara *POSIX IPC fonksiyonları* deniliyorsa da her iki fonksiyon grubu da
POSIX standartlarında bulunmaktadır. Klasik (XSI) IPC fonksiyonlarının yanında XSI uyum kategorisine ilişkin marjin
kodlar yerleştirilmiştir.

Her iki arayüzdeki fonksiyonların parametrik yapıları ve isimleri o arayüze uygun biçimde belirlenmiştir. Bu
nedenle örneğin Sistem V (XSI) ve POSIX IPC fonksiyonlarının isimlendirmeleri ve kullanımları kendi aralarında
birbirine benzerdir. Aşağıda isimsel benzerliğin kavranması için her iki arayüzdeki yaratıcı fonksiyonların isimleri 
verilmiştir:

.. list-table:: 
   :header-rows: 1
   :widths: 50 50
   :align: center

   * - Sistem V IPC Fonksiyonları
     - POSIX IPC Fonksiyonları
   * - ``msgget`` (mesaj kuyruğu)
     - ``mq_open`` (mesaj kuyruğu)
   * - ``shmget`` (paylaşılan bellek alanları)
     - ``shm_open`` (paylaşılan bellek alanları)
   * - ``semget`` (semaphore'lar)
     - ``sem_open`` (semaphore'lar)

Peki mademki klasik (Sistem V) IPC nesneleri 70'lerden beri kullanılmaktadır ve oldukça taşınabilir
durumdadır. O halde neden 90'lı yıllarda yeni bir arayüze gereksinim duyulmuştur? İşte bunun nedeni klasik IPC
nesnelerinin genel tasarımında olan bazı sorunlardır. POSIX IPC fonksiyonlarıyla bu sorunlar giderilmeye
çalışılmıştır. 

POSIX IPC fonksiyonları Linux çekirdeğine çok sonraları eklenmiştir. Hala bazı UNIX türevi sistemlerde (örneğin 
macOS ve OpenBSD gibi) bu fonksiyonlar tam desteklenmemektedir. Yani POSIX IPC nesneleri taşınabilirlik konusunda daha 
problemlidir. Gerçi seneler içerisinde bu IPC nesneleri daha çok sistem tarafından desteklenmiştir ve bugünlerde bu 
taşınabilirlik problemi büyük ölçüde ortadan kalkmıştır.

UNIX/Linux dünyasındaki IPC mekanizmalarının incelenmesi süreci iki biçimde yürütülebilir. Önce klasik Sistem V IPC 
fonksiyonları görülüp sonra bunların POSIX IPC karşılıkları incelenebilir ya da her IPC mekanizmasının klasik Sistem V ve
POSIX karşılıkları paralel biçimde incelenebilir. Biz bu kursumuzda ikinci yöntemi izleyeceğiz.

Peki biz programcı olarak hangi grup IPC fonksiyonlarını kullanmalıyız? İşte bu iki grubun birbirlerine göre
amaca yönelik bazı avantajları ve dezavantajları söz konusu olmaktadır. Ancak artık programcıların özel bir
durum yoksa modern POSIX IPC fonksiyonlarını tercih etmesi daha uygundur. Sizler de özel bir durum yoksa
modern POSIX IPC fonksiyonlarını tercih etmelisiniz.

Mesaj kuyrukları paket tabanlı bir proseslerarası haberleşme yöntemidir. Mesaj kuyrukları adeta boru haberleşmesinin 
paket tabanlı bir biçimi gibidir. Bu bölümde klasik Sistem V ve POSIX mesaj kuyruklarını eele alacağız.

Haberleşmeler biçimsel olarak *stream tabanlı* ve *paket tabanlı* olmak üzere ikiye ayrılmaktadır. Stream 
tabanlı haberleşme hakkında açıklamalar yapmıştık. Anımsayacağınız gibi stream tabanlı haberleşme denildiğinde 
yazan tarafın tek bir hamlede (örneğin tek bir ``write`` ile) yazdığını okuyan tarafın tek hamlede (tek bir read ile) 
okumasının zorunlu olmadığı kastediliyordu. Örneğin bir proses tek hamlede haberleşme kanalına ``100`` byte göndermiş 
olabilir. Stream tabanlı haberleşmede okuma yapan taraf bu ``100`` byte'ı tek hamlede değil birden fazla okuma 
yaparak elde edebilir. Yani stream tabanlı haberleşmede okuyan taraf haberleşme kanalından istediği kadar byte 
okuyabilmektedir. 

Paket tabanlı haberleşmelerde ise gönderen taraf bir grup byte'ı paket adı altında tek hamlede gönderir. Okuyan 
taraf bunu tek hamlede okumak zorundadır. Örneğin yazan taraf paket adı altında haberleşme kanalına ``100`` byte göndermiş 
olabilir. Bu ``100`` byte'lık paketi diğer taraf parça parça okuyamaz. Tek hamlede okumak zorundadır. Yani okuyan taraf 
bu paketi ya okumaz ya da okursa hepsini okur. Paket tabanlı haberleşmedeki byte topluluklarını anlatan paket terimi 
yerine bağlama göre *datagram* ya da *mesaj* terimleri de kullanılabilmektedir.

Boru haberleşmesi stream tabanlı haberleşmeye tipik bir örnektir. Biz boruya ``100`` byte yazdığımızda okuyan taraf bu 
``100`` byte'ı tek hamlede okumak zorunda değildir. Örneğin bunu ``10``'ar byte ``10``'ar byte okuyabilir. Oysa mesaj 
kuyruklarında kuyruğa yazan taraf *mesaj* adı altında bir grup byte'ı bir paket olarak yazar. Okuyan taraf da bunu 
paket olarak tek hamlede okur.

Örneğin IP protokol ailesinde TCP denilen aktarım (transport) katmanı protokolü stream tabanlıdır. Yani TCP
haberleşmesi boru haberleşmesine benzemektedir. Bu protokol ailesindeki UDP protokolü ise paket tabanlıdır.
IP Protokol ailesinde *paket* terimi yerine *datagram* terimi kullanılmaktadır. 

Mesaj kuyrukları paket tabanlı bir proseslerarası haberleşme yöntemidir. Mesaj kuyrukları adeta boru haberleşmesinin 
paket tabanlı bir biçimi gibidir. Bu bölümde klasik Sistem V ve POSIX mesaj kuyruklarını ele alacağız.

Sistem V (XSI) Mesaj Kuyrukları
===============================

Konuya başlamadan önce klasik System V (XSI) IPC nesnelerinin bazı temel özelliklerinden bahsetmek istiyoruz.

Klasik sistem V (XSI) IPC mekanizmasında iki farklı prosesin aynı IPC nesnesi üzerinde anlaşabilmesi için
*anahtar (key)* ve *id* kavramları kullanılmaktadır. Bu arayüzlerde ``xxxget`` fonksiyonlarına programcı bir
anahtar verir. Bu anahtar sayısal bir değerdir. İki proses (daha fazla da olabilir) aynı anahtarı verirse aynı 
nesneyi kullanır. Bu ``xxxget`` fonksiyonları verilen anahtara ilişkin bir ID değeri geri döndürmektedir. Bu ID değeri 
aslında diğer fonksiyonlarda *handle* olarak kullanılmaktadır. Buradaki bir sorun verilen anahtarın tesadüfen 
sistemdeki başka bir prosesin kullandığı anahtarla çakışabilmesidir. Bunun için bazı kontrollerin yapılması
gerekebilmektedir. ``xxxget`` fonksiyonlarının verdiği ID değerleri sistem genelinde *tek (unique)* olan değerlerdir. 
Yani aslında bu ID değerleri diğer proseslere proseslerarası haberleşme yöntemleriyle gönderilse diğer prosesler hiç
``xxxget`` işlemi yapmadan bu ID değerlerini doğrudan kullanabilmektedir. Başka bir deyişle birden fazla proses ``xxxget``
fonksiyonlarında aynı anahtarı verdiğinde aslında aynı ID'yi elde etmektedir.

Klasik Sistem V (XSI) IPC mekanizmasında ``xxxget`` fonksiyonlarında kullanılan anahtarlar IPC nesnesinin türüne 
göre ayrı bir isim alanındadır. Yani örneğin `12345`` gibi bir anahtar paylaşılan bellek alanları için ayrı bir anahtar, 
mesaj kuyrukları için ayrı bir anahtar durumundadır.

Klasik Sistem V IPC nesneleri yaratıldıktan sonra yok edilene kadar ya da sistem reboot edilene kadar yaşamaktadır. 
Bu duruma bu terminolojide *çekirdek kalıcılığı (kernel persistency)* denilmektedir. Halbuki örneğin borular öyle değildir. 
Bir isimli boru yaratılmış ve bir proses onu açıp onun içerisine bir şeyler yazmış olsun. Prosesler boruyu kapatınca artık 
borunun içerisindekiler yok olur. Halbuki klasik Sistem V IPC nesnelerinde bir proses IPC nesnesini silmedikten sonra 
sistem reboot edilene kadar nesnenin içerisindeki bilgiler kalmaya devam etmektedir.

Sistem V IPC nesnelerine ilişkin ortak birtakım yapılar, tür isimleri ve sembolik sabitler ``<sys/ipc.h>`` dosyası içerisinde
bildirilmiştir. Bu dosya IPC nesnelerine ilişkin başlık dosyalarından zaten include edilmektedir. 

System V (XSI) IPC mekanizması hakkında temel bazı bilgileri verdikten sonra şimdi mesaj kuyruklarının bu
arayüzde kullanımını ele alalım.

Klasik Sistem V (XSI) mesaj kuyruklarında dört fonksiyon vardır: ``msgget``, ``msgsnd``, ``msgrcv`` ve ``msgctl``
fonksiyonları. ``msgget`` fonksiyonu mesaj kuyruğunu yaratır ya da yaratılmış olanı açar. ``msgget`` fonksiyonunu ``open``
fonksiyonuna benzetebiliriz. Mesaj kuyruğuna bir grup byte'ı mesaj olarak yerleştirmek için ``msgsnd`` fonksiyonu,
mesaj kuyruğundan mesaj almak için ``msgrcv`` fonksiyonu ve mesaj kuyruğu üzerinde silme de dahil olmak üzere bazı
diğer işlemleri yapabilmek için ``msgctl`` fonksiyonu kullanılmaktadır.

msgget Fonksiyonu
-----------------

Klasik Sistem V mesaj kuyrukları ``msgget`` fonksiyonuyla yaratılabilir ya da zaten var olan mesaj kuyrukları kullanım için
``msgget`` fonksiyonuyla  açılabilir. Fonksiyonun prototipi şöyledir:

.. code-block:: c

   #include <sys/msg.h>

   int msgget(key_t key, int msgflg);

Fonksiyonun birinci parametresi bir anahtarı belirtmektedir. ``key_t`` türü POSIX standartlarına göre ``<sys/ipc.h>`` dosyası 
içerisinde herhangi bir aritmetik tür (tamsayı ve gerçek sayı türleri kastediliyor) olacak biçimde ``typedef`` edilmiş olmalıdır. 
Linux'ta ``key_t`` türü ``int`` olarak ``typedef`` edilmiştir. POSIX standartlarına göre ``<sys/ipc.h>`` dosyası ``<sys/msg.h>`` 
dosyası tarafından include edilmek zorundadır. 

Fonksiyonun ikinci parametresinde şu bayraklar kullanılabilir:

``IPC_CREAT``: Burada ilgili anahtara ilişkin bir mesaj kuyruğu varsa olan mesaj kuyruğu açılır ancak yoksa
yeni bir mesaj kuyruğu yaratılır. Buradaki semantik ``open`` fonksiyonundaki ``O_CREAT`` semantiğine benzemektedir.

``IPC_EXCL``: Bu bayrak tek başına değil ``IPC_CREAT`` ile birlikte ``IPC_CREAT|IPC_EXCL`` biçiminde kullanılabilir.
Semantik ``open`` fonksiyonundaki ``O_EXCL`` bayrağındaki gibidir. Yani daha önce başka prosesler tarafından aynı
anahtara ilişkin bir mesaj kuyruğu zaten yaratılmışsa ``msgget`` fonksiyonu bu durumda başarısız olur ve ``errno``
değişkeni ``EEXIST`` ile set edilir.

Eğer ``IPC_CREAT`` kullanılmazsa zaten var olan anahtara ilişkin mesaj kuyruğunun açılmak istendiği
anlaşılmaktadır. Bu parametre 0 olarak da girilebilir. 

Buradaki sembolik sabitler ``<sys/ipc.h>`` dosyası içerisinde define edilmiştir. 

Eğer mesaj kuyruğunun yaratılma olasılığı varsa (yani ``IPC_CREAT`` bayrağı belirtilmişse) aynı zamanda
oluşturulacak mesaj kuyruğu için erişim haklarının da programcı tarafından belirtilmesi gerekir. Mesaj
kuyrukları bir dosya olmasa da sanki dosya gibi erişim haklarına sahiptir. Dolayısıyla erişim hakları için
yine ``<sys/stat.h>`` içerisindeki ``S_IXXX`` sembolik sabitleri ya da bunların sayısal değerleri kullanılır. Bu
erişim haklarının ``IPC_CREAT`` ve ``IPC_EXCL`` ile bit OR işlemine sokulması gerekmektedir. Örneğin:

.. code-block:: c

   msgid = msgget(0x12345, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH);

Anımsanacağı gibi POSIX 2008 standardı ile bu S_IXXX sembolik sabitlerine sayısal değerler de karşılık
getirilmişti. O halde POSIX 2008 ve sonrasında bu işlemi şöyle de yapabiliriz:

.. code-block:: c

   msgid = msgget(0x12345, IPC_CREAT|0644);

Tabii anahtara ilişkin mesaj kuyruğu zaten varsa buradaki erişim haklarının ve ``O_CREAT`` bayrağının hiçbir
etkisi yoktur. Erişim hakları, nesne gerçekten yaratılacaksa kullanılmaktadır.

``msgget`` fonksiyonunda (diğer ``xxxget`` fonksiyonlarında da böyle) birinci parametre olan anahtar ``IPC_PRIVATE``
olarak girilirse bu durumda kullanılmayan bir anahtar oluşturulup mesaj kuyruğu yaratılır. ``msgget`` fonksiyonu
da bu mesaj kuyruğunun ID değerine geri döner. Örneğin:

.. code-block:: c

   msgid = msgget(IPC_PRIVATE, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH);

Burada olmayan bir anahtardan hareketle mesaj kuyruğu yaratıldığı için bir çakışma söz konusu olmayacaktır.
Tabii bu durumda bu ID değerinin (anahtarı bilmiyoruz) diğer prosese aktarılması gerekmektedir. Bu aktarım da
olsa olsa komut satırı argümanıyla ya da başka bir proseslerarası haberleşme yöntemiyle olabilir. ``IPC_PRIVATE``
bayrağı anahtar çakışma sorununu çözüyor gibi gözükse de genel olarak kullanışsızdır.

Bir program mesaj kuyruğunu yaratıp sonlanabilir. Bu durumda yukarıda da belirttiğimiz gibi mesaj kuyruğu
yaratılmış biçimde kalmaya devam eder. Ta ki ``msgctl`` fonksiyonu ile silinene kadar ya da sistem reboot edilene
kadar.

``msgget`` fonksiyonu başarı durumunda yaratılan ya da zaten var olan mesaj kuyruğunun ID değerine, başarısızlık
durumunda ``-1`` değerine geri dönmektedir. ``errno`` değişkeni uygun biçimde set edilmektedir.

Aşağıdaki örnekte program belli bir anahtar kullanarak klasik Sistem V (XSI) mesaj kuyruğunu yaratmıştır. Aynı
anahtarı kullanan başka bir proses aynı mesaj kuyruğunu açabilir. Bu durumda aynı anahtarı kullanan
proseslerin hepsi aynı ID'yi elde edeceklerdir.

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x12345678

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       printf("Ok\n");

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

msgsnd Fonksiyonu
-----------------

Mesaj kuyruğu haberleşmesinde proseslerden biri mesajı gönderir, diğeri mesajı alır. Tabii aslında gönderen
taraf ve alan taraflar birden fazla da olabilir. Mesaj kuyruğuna mesaj göndermek için ``msgsnd`` POSIX
fonksiyonu kullanılmaktadır. Fonksiyonun prototipi şöyledir:

.. code-block:: c

   #include <sys/msg.h>

   int msgsnd(int msqid, const void *msgp, size_t msgsz, int msgflg);

Fonksiyonun birinci parametresi ``msgget`` fonksiyonundan  elde edilen mesaj kuyruğunun ID değerini almaktadır. (Tabii
yukarıda da belirttiğimiz gibi ID değerleri sistem genelinde tektir. Dolayısıyla proses mesaj kuyruğunun ID değerini 
biliyorsa anahtardan hareketle ID değerini elde etmek zorunda değildir.) Fonksiyonun ikinci ve üçüncü parametreleri 
mesajı oluşturan byte yığınının adresini ve uzunluğunu almaktadır. Son parametre ``IPC_NOWAIT`` ya da 0 geçilebilir. 
Normal olarak mesaj kuyruğu doluysa (mesaj kuyruğunun bazı limitleri vardır) ``msgsnd`` bloke oluşturmaktadır. Eğer 
mesaj kuyruğu dolu olduğu halde bloke oluşmasın isteniyorsa (yani blokesiz işlem yapılmak isteniyorsa) bu durumda 
fonksiyonun son parametresine ``IPC_NOWAIT`` değeri geçirilir. Eğer bu değer geçilmeyecekse bu parametre 0 olarak 
girilebilir. (Sistem V (XSI) mesaj kuyruklarında blokesiz işlem yapmak için ``O_NONBLOCK`` bayrağı değil ```IPC_NOWAIT`` 
bayrağı kullanılmaktadır.)

Fonksiyonun ikinci parametresine mesajı oluşturan byte topluluğunun adresinin girildiğini belirtmiştik.
Üçüncü parametre de mesaj uzunluğunu belirtmekteydi. İşte mesaj aslında şöyle oluşturulmak zorundadır: Mesajın
başında ``long`` bir alan olmalıdır. Bu ``long`` alan mesajın türünü (önceliğini de diyebiliriz)
belirtmektedir. Bu mesaj türü 0'dan büyük pozitif bir değer biçiminde girilmelidir. Bu ``long`` alandan sonra
mesajın byte'ları gelmelidir ve bu ``long`` alan ile mesaj byte'ları ardışıl olmalıdır. Programcı tipik olarak 
bu koşulları sağlamak için bir mesaj yapısı oluşturur. Örneğin:

.. code-block:: c

   struct MSG {
       long mtype;
       char msg[1024];
   };

   struct MSG msg;

Burada yapının ``msg`` elemanı (yani nesnenin ``long`` kısımdan sonra gelen kısmını temsil eden kısım) için ``1024`` byte
yer ayrılmıştır. Gönderilecek mesaj ``1024`` byte'tan daha kısa ise burada gereksiz boş alan kalır. ``1024`` byte'tan daha
uzun bir mesajı bu yapıya yerleştiremeyiz. Bu sorun için ilk akla gelen yöntem yapının mesaj uzunluğuna
bağlı olarak dinamik bir biçimde tahsis edilmesidir. Tabii ``long`` alandan sonraki adresi pratik bir biçimde
elde edebilmemiz için yine ``long`` alandan sonra ``1`` byte uzunlukta bir dizi bulundurabiliriz:

.. code-block:: c

   struct MSG {
       long mtype;
       char msg[1];
   };

C99 ile birlikte bir yapının son elemanı dizi ise o dizi elemanında uzunluk belirtilmeyebilir. Buna C
standartlarında *flexible array member* denilmektedir. Örneğin:

.. code-block:: c

   struct MSG {
       long mtype;
       char msg[];
   };

Burada ``msg`` elemanı yapıda yer kaplamamaktadır. Yalnızca bir yer tutucudur, ``mtype`` elemanından sonraki
adresi belirtmektedir.

Şimdi mesajın ``n`` byte uzunlukta olduğunu tespit etmiş olalım (kontroller koddan kaldırılmıştır):

.. code-block:: c

   struct MSG *msg;

   msg = (struct MSG *)malloc(sizeof(long) + n);
   msg->mtype = 1;
   memcpy(msg->msg, mesage_content);
   /* ...*/
   free(msg);

Tabii bu işlem biraz zahmetlidir. Bu nedenle genellikle programcılar baştan maksimum mesaj uzunluğunu tespit
edip buna uygun bir yapı tanımlarlar. Örneğin kullanılacak maksimum mesaj uzunluğu ``8192`` olsun:

.. code-block:: c

   struct MSG {
       long mtype;
       char msg[8192];
   };

``msgsnd`` fonksiyonundaki üçüncü parametre olan mesaj uzunluğuna mesajın başındaki ``long`` alan dahil
değildir. Yalnızca mesajın kendi uzunluğu dahildir. Yani ``msgsnd`` fonksiyonunu kullanırken biz mesaj
uzunluğu olarak gerçek mesajın uzunluğunu veririz.

Peki mesajın türü bilgisi anlamına gelmektedir? Mesajın türü bilgisi nedenden dolayı kullanılmaktadır:

| **1.** Mesajları alan taraflar belirli bir türe ilişkin mesajları almak isteyebilirler. Örneğin alan taraf 
  türü ``10`` olan mesajları alırsa kuyruktaki diğer mesajları pas geçer ve kuyrukta 10 türüne sahip ilk mesajı alır. 
  Bu da istemci-sunucu tarzı uygulamalarda tek bir mesaj kuyruğunun kullanılmasını mümkün hale getirmektedir.

| **2.** Tür bilgisi sayesinde kuyruk istenirse *öncelik kuyruğu (priority queue)* gibi de kullanılmaktadır.

Mesaj kuyruklarının tıpkı borularda olduğu gibi belli bir limiti vardır. Bu limite gelindiğinde ``msgsnd``
fonksiyonu eğer son parametresinde ``IPC_NOWAIT`` belirtilmemişse bloke olur ve mesaj kuyruğunda yer açılana
kadar blokede kalır. Böylece tıpkı borularda olduğu gibi bir senkronizasyon da sağlanmış olmaktadır. Ancak
``msgsnd`` fonksiyonunun son parametresi ``IPC_NOWAIT`` girilirse ve bu durumda mesaj kuyruğunun limiti de
dolmuşsa ``msgsnd`` fonksiyonu blokeye yol açmaz ``-1`` değeri ile geri döner ve ``errno`` değişkeni de ``EAGAIN``
değeriyle set edilir.

``msgsnd`` fonksiyonu başarı durumunda ``0`` değeri ile başarısızlık durumunda ``-1`` değeri ile geri dönmektedir.
Mesaj kuyruğu doluysa ve bloke oluşmuşsa zaten fonksiyon henüz geri dönmemektedir. Örneğin:

.. code-block:: c

   struct MSG {
       long mtype;
       char msg[1024];
   };
   int msgid;
   struct MSG msg;
   /* ... */

   if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
       exit_sys("msgget");

   msg.mtype = 1;
   strcpy(msg.msg, "this is a test");
   if (msgsnd(msgid, &msg, strlen(msg.msg) + 1, 0) == -1)
        exit_sys("msgsnd");

Aşağıdaki programda ``1000000`` tane ``int`` değer mesaj kuyruğuna bir mesaj biçiminde ``msgsnd`` fonksiyonuyla
yazılmak istenmiştir. Tabii mesaj kuyruğunun limitleri dolacağı için bu mesajların hepsi kuyruğa
yazılamayacaktır. Dolayısıyla ``IPC_NOWAIT`` parametresi de geçilmediği için bloke oluşacaktır. Bu programda
mesaj türü (yapının ``mtype`` alanı) ``1`` olarak alınmıştır. Mesaj türü zaten ``0`` olamaz. Eğer mesaj türüyle
programcı ilgilenmeyecekse onu herhangi bir değerde tutabilir.

``msg-prog1.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x1234567

   struct MSG {
       long mtype;
       int val;
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (int i = 0; i < 1000000; ++i) {
           msg.mtype = 1;
           msg.val = i;

           if (msgsnd(msgid, &msg, sizeof(int), 0) == -1)
               exit_sys("msgsnd");
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

msgrcv Fonksiyonu
-----------------

Klasik Sistem V (XSI) mesaj kuyruklarından mesaj okumak için ``msgrcv`` fonksiyonu kullanılmaktadır.
Fonksiyonun prototipi şöyledir:

.. code-block:: c

   #include <sys/msg.h>

   ssize_t msgrcv(int msqid, void *msgp, size_t msgsz, long msgtyp, int msgflg);

Fonksiyonun birinci parametresi mesaj kuyruğunun ID'sini belirtmektedir. Fonksiyonun ikinci ve üçüncü
parametreleri kuyruktan alınan mesajın yerleştirileceği alanın adresini ve uzunluğunu almaktadır. Yine buraya
geçirilecek adresin ilk byte'larında ``long`` bir alan bulunmalıdır. Mesaj bu ``long`` alandan sonraki yere
yerleştirilir. Dolayısıyla programcı genellikle yine ikinci parametreye geçirilecek adresi bir yapı biçiminde
oluşturur. Örneğin:

.. code-block:: c

   struct MSG {
       long mtype;
       char msg[8192];
   };

   struct MSG msg;

Burada fonksiyonun ikinci parametresine bu yapı nesnesinin adresi geçirilir. Fonksiyon kuyruktaki mesajın
türünü ve içeriğini bu yapıya yerleştirecektir. Fonksiyonun üçüncü parametresinde belirtilen uzunluk ``long``
alandan sonraki gerçek mesajın uzunluğudur. Örneğin:

.. code-block:: c

   result = msgrcv(msgid, &msg, 8192, ...);

Fonksiyonun dördüncü parametresi hangi türe ilişkin mesajların alınacağını belirtmektedir. Kuyrukta farklı tür
numaralarına (``mtype``) sahip mesajlar bir arada bulunuyor olabilir. Dördüncü parametre bunların alınış
biçimini belirtir. Bu parametre ``0`` olarak girilirse bu durumda ``msgrcv`` kuyruktaki tür değeri ne olursa
olsun ilk mesajı alır. (``0`` değerinin geçerli bir tür değeri belirtmediğine dikkat ediniz.) Eğer bu parametreye
biz ``0``'dan büyük bir değer girersek bu durumda o tür değerine sahip ilk mesaj kuyruktan alınır. Örneğin biz bu
parametreye ``100`` girmiş olalım. Kuyrukta da ``100`` tür değerine sahip kuyruğun farklı yerlerinde ``4`` tane mesaj
olsun. Biz bu durumda ``100`` tür değerine sahip kuyrukta en öndeki (yani ilk gönderilen) mesajı alırız. Bu sayede
biz kuyrukta belli bir tür değerine ilişkin mesajları elde edebilmekteyiz. Eğer bu parametre negatif bir değer
olarak girilirse bu durumda bu negatif değerin mutlak değerine eşit ya da ondan küçük olan en küçük tür değerine 
sahip kuyruktaki ilk mesaj elde edilir. Yani bu durumda kuyruk sistemi *öncelik kuyruğu (priority
queue)* gibi çalışmaktadır. Örneğin kuyruktaki mesajların mesaj tür değerleri şöyle olsun:

.. code-block:: text

   20 5 30 2 8 40

Şimdi biz ``msgrcv`` fonksiyonunu bir döngü içerisinde dördüncü parametresi ``-10`` olacak biçimde çağırmış
olalım. ``-10`` değerinin mutlak değeri ``10``'dur. ``10``'dan küçük ya da ``10``'a eşit olan en küçük tür değerine sahip 
mesaj, tür değeri ``2`` olan mesajdır. O halde kuyruktan önce bu mesaj, sonra ``5`` tür değerine sahip
olan mesaj, sonra da ``8`` tür değerine sahip olan mesaj alınacaktır. Sonra koşula uygun kuyrukta mesaj
kalmayacağı için ``msgrcv`` artık bloke olacaktır. Fonksiyonun dördüncü parametresi negatif girildiğinde,
artık kuyruğun adeta bir öncelik kuyruğu gibi çalıştığına dikkat ediniz. Ancak burada tür değeri küçük olanlar 
daha öncelikli kabul edilmektedir.

``msgrcv`` fonksiyonunun son parametresi (``msgflg``) mesajın alımına ilişkin bazı özellikleri belirtmektedir.
POSIX standartlarına göre buradaki bayrak değerleri iki bayraktan oluşabilir (bu iki bayrak birlikte de
kullanılabilir):

``IPC_NOWAIT``: Bu durumda blokesiz alım yapılmaktadır. Yani kuyrukta uygun mesaj yoksa ``msgrcv`` başarısız
olur ve ``-1`` değeri ile geri döner, ``errno`` değişkeni ``EAGAIN`` olarak set edilir.

``MSG_NOERROR``: Normal olarak alınan mesajın uzunluğu ``msgrcv`` fonksiyonunun üçüncü parametresinde
belirtilen tampon uzunluğundan büyükse ``msgrcv`` başarısız olur ve ``errno`` değeri ``E2BIG`` değeri ile set
edilir. Ancak son parametrede ``MSG_NOERROR`` bayrağı kullanılırsa bu durumda ``msgrcv`` başarılı olur ancak
kuyruktaki mesaj kırpılarak verdiğimiz tampona yerleştirilir.

Programcı son parametre için herhangi bir bayrak bulundurmak istemiyorsa bu parametreyi ``0`` olarak geçebilir. Bu
durumda ``msgrcv`` kuyrukta ilgilenilen mesaj türüne ilişkin mesaj yoksa blokede bekleyecektir.

``msgrcv`` fonksiyonu başarı durumunda okunan mesajın byte uzunluğuna, başarısızlık durumunda ``-1`` ile geri
dönmektedir. Okunan mesajın byte uzunluğuna ``long`` alan dahil değildir.

Burada özellikle bir noktayı vurgulamak istiyoruz: Klasik Sistem V (XSI) mesaj kuyruklarında karşı tarafın mesaj
kuyruğunu kapatması biçiminde bir eylem yoktur. Dolayısıyla borularda olduğu gibi ``0`` byte okunana kadar yinelenen
bir döngü oluşturulamamaktadır.

Örneğin:

.. code-block:: c

   struct MSG {
       long mtype;
       char msg[1024];
   };

   int msgid;
   struct MSG msg;
   ssize_t result;
   /* ... */

   if ((result = msgrcv(msgid, &msg, 1024, 0, 0)) == -1)
       exit_sys("msgrcv");

Burada fonksiyonun dördüncü parametresine (``msgtyp``) ``0`` geçilmiştir. Bu ``0`` değeri "herhangi bir tür değerine
sahip ilk mesajı al" anlamına gelmektedir. Ayrıca on parametrede herhangi bir bayrağın da belirtilmediğine dikkat ediniz. 
``msgrcv`` mesaj kuyruğu boşsa blokede bekleyecektir.

Mesaj kuyruğundan sürekli mesaj okuyan programları yazarken dikkat ediniz. Çünkü bu programlar kuyrukta uygun
mesaj olmadığı zaman blokeye yol açmaktadır. Örneğin:

.. code-block:: c

   for (;;) {
       if (msgrcv(msgid, &msg, sizeof(int), 0, 0) == -1)
           exit_sys("msgrcv");

       printf("Message type: %ld\n", msg.mtype);
       printf("Message content: %d\n", msg.msg);
   }

Burada ``msgrcv`` kuyruktaki mesajları alıp bitirdikten sonra artık kuyrukta mesaj yoksa bloke oluşacaktır. Peki bu 
durumda bu program nasıl döngüden çıkacaktır? Kuyruktan alınan mesaj incelenip özel bir mesaj alındığında döngüden 
çıkılabilir. Eğer kuyruktaki tüm mesajların alınıp döngüden çıkılması isteniyorsa bu durumda blokesiz okuma yoluna 
da gidilebilir. Örneğin:

.. code-block:: c

   while (msgrcv(msgid, &msg, sizeof(int), 0, IPC_NOWAIT) != -1) {
       printf("Message type: %ld\n", msg.mtype);
       printf("Message content: %d\n", msg.val);
   }
   if (errno != EAGAIN)
       exit_sys("msgrcv");

Aşağıdaki proörnekte *msg-prog1* programı ``100000`` tane ``int`` değeri mesaj kuyruğuna bir mesaj biçiminde
``msgsnd`` fonksiyonuyla yazmaktadır. Bu mesajlar *msg-prog2* programı tarafından alınmaktadır.

``msg-prog1.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x1234567

   struct MSG {
       long mtype;
       int val;
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (int i = 0; i < 100000; ++i) {
           msg.mtype = 1;
           msg.val = i;

           if (msgsnd(msgid, &msg, sizeof(int), 0) == -1)
               exit_sys("msgsnd");
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

``msg-prog2.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x1234567

   struct MSG {
       long mtype;
       int val;
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           if (msgrcv(msgid, &msg, sizeof(int), 0, 0) == -1)
               exit_sys("msgrcv");

           if (msg.val == 100000)
               break;
           printf("Message type: %ld\n", msg.mtype);
           printf("Message content: %d\n", msg.val);
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

Aşağıdaki örnekte *msg-prog1* programı klavyeden (``stdin`` dosyasından) alınan yazıları sonunda null karakter
dahil olmak üzere mesaj kuyruğuna yazmaktadır. Klavyeden *quit* yazısı girildiğinde bu mesaj da mesaj kuyruğuna
yazılır ve  *msg-prog1* programı sonlanır. *msg-prog2* programı da kuyruktan mesajları alarak onları ekrana
(``stdout`` dosyasına) yazdırmaktadır. Programlarda yine mesajların tür değerleri kullanılmamaktadır, tür değerleri 
``1`` olarak kodlanmıştır.

``msg-prog1.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x1234567

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;
       char *str;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       msg.mtype = 1;
       for (;;) {
           printf("Message text:");
           fflush(stdout);

           if (fgets(msg.buf, 8192, stdin) == NULL)
               continue;
           if ((str = strchr(msg.buf, '\n')) != NULL)
               *str = '\0';

           if (msgsnd(msgid, &msg, strlen(msg.buf) + 1, 0) == -1)
               exit_sys("msgsnd");
           if (!strcmp(msg.buf, "quit"))
               break;
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

``msg-prog2.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x1234567

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           if (msgrcv(msgid, &msg, 8192, 0, 0) == -1)
               exit_sys("msgrcv");

           if (!strcmp(msg.buf, "quit"))
               break;

           printf("Message text: %s\n", msg.buf);
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

Aşağıdaki örnekte ise *msg-prog1* programı döngü içerisinde klavyeden (``stdin`` dosyasından) önce mesaj tür 
değerini sonra da mesaj yazısını alıp kuyruğa yollamıştır. *msg-prog2* ise ``msgrcv`` fonksiyonuyla dördüncü 
parametrede ``-100`` geçilerek en düşük mesaj tür değeri önce alınacak biçimde mesajları kuyruktan almıştır. Bu örnekte 
önce *msg-prog1* programını çalıştırınız. *quit* mesajına düşük bir öncelik (yüksek değer) veriniz. Sonra *msg-prog2* 
programını çalıştırarak sonuçları gözden geçiriniz. Örneğin önce *msg-prog1* programında aşağıdaki girişleri yapmış
olalım:

.. code-block:: text

   Message type:10
   Message text:ankara
   Message type:8
   Message text:izmir
   Message type:12
   Message text:adana
   Message type:1
   Message text:samsun
   Message type:100
   Message text:quit

Sonra *msg-prog2* programını çalıştıralım. Ekranda şunları göreceğiz:

.. code-block:: text

   Message type: 1 Message text: samsun
   Message type: 8 Message text: izmir
   Message type: 10 Message text: ankara
   Message type: 12 Message text: adana

Görüldüğü gibi *msg-prog2* kuyruktan mesajları sırasıyla değil, öncelik değerine göre almıştır.

``msg-prog1.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x1234567

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);
   void clear_stdin(void);

   int main(void)
   {
       int msgid;
       struct MSG msg;
       char *str;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           printf("Message type:");
           scanf("%ld", &msg.mtype);

           clear_stdin();

           printf("Message text:");
           fflush(stdout);

           if (fgets(msg.buf, 8192, stdin) == NULL)
               continue;
           if ((str = strchr(msg.buf, '\n')) != NULL)
               *str = '\0';

           if (msgsnd(msgid, &msg, strlen(msg.buf) + 1, 0) == -1)
               exit_sys("msgsnd");
           if (!strcmp(msg.buf, "quit"))
               break;
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

   void clear_stdin(void)
   {
       while (getchar() != '\n')
           ;
   }

``msg-prog2.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY        0x1234567

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           if (msgrcv(msgid, &msg, 8192, -100, 0) == -1)
               exit_sys("msgrcv");

           if (!strcmp(msg.buf, "quit"))
               break;

           printf("Message type: %ld Message text: %s\n", msg.mtype, msg.buf);
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

0 Byte'lık Mesajlar
~~~~~~~~~~~~~~~~~~~

Aslında mesaj kuyruklarına ``0`` byte'lık mesajlar da gönderilebilmektedir. Bu durumda ``0`` byte'lık mesaj kuyruğa
yine tür değeriyle yine yazılır. Mesajı okuyan taraf mesaj boş olsa da mesajın tür değerini elde eder. (``0`` byte'lık 
mesajlar Linux çekirdeği tarafından ``1`` byte'lık mesajlarmış gibi ele alınmaktadır.) Peki ``0`` byte'lık mesajlar
neden gönderilebilir? İşte genellikle ``0`` byte uzunluğunda mesajlar "haberleşmeyi sonlandırmak amacıyla"
gönderilmektedir. Yani bir taraf haberleşmeyi sonlandırmak istediğinde ``0`` byte uzunluğunda mesaj gönderebilir, 
diğer taraf da ``0`` byte uzunluğundaki mesajı aldığında haberleşmenin sonlandırılmak istendiğini anlayabilir. 
Buradaki semantiğin boru haberleşmesinin sonlandırılma sürecine benzediğine dikkat ediniz.

Aşağıdaki örnekte *msg-prog1* programı klavyeden (``stdin`` dosyasından) aldığı yazıyı mesaj kuyruğuna
yazmakta, *msg-prog2* programı da bunu mesaj kuyruğundan okumaktadır. İletişim sonlandırılacağı zaman
*msg-prog1* kuyruğa ``0`` uzunlukta tür değeri ``QUIT_MSG`` olan mesajı bırakır. *msg-prog2*'de bu özel
tür değerini aldığında işlemini sonlandırmaktadır. Tabii aslında sonlandırma mesajını gönderen tarafın
(*msg-prog1*) mesajı özel bir tür değeriyle göndermesine gerek de yoktur. Alan taraf (*msg-prog2*) zaten ``msgrcv``
fonksiyonundan ``0`` ile geri dönüldüğünde mesaj döngüsünü sonlandırabilir.

``msg-prog1.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY             0x1234567
   #define NORMAL_MSG          1
   #define QUIT_MSG            2

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;
       char *str;
       size_t len;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           printf("Message text:");
           fflush(stdout);

           if (fgets(msg.buf, 8192, stdin) == NULL)
               continue;
           if ((str = strchr(msg.buf, '\n')) != NULL)
               *str = '\0';

           if (!strcmp(msg.buf, "quit")) {
               msg.mtype = QUIT_MSG;
               len = 0;
           }
           else {
               msg.mtype = NORMAL_MSG;
               len = strlen(msg.buf) + 1;
           }

           if (msgsnd(msgid, &msg, len, 0) == -1)
               exit_sys("msgsnd");

           if (msg.mtype == QUIT_MSG)
               break;
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

``msg-prog2.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>

   #define MSG_KEY             0x1234567
   #define NORMAL_MSG          1
   #define QUIT_MSG            2

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;

       if ((msgid = msgget(MSG_KEY, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           if (msgrcv(msgid, &msg, 8192, 0, 0) == -1)
               exit_sys("msgrcv");

           if (msg.mtype == QUIT_MSG)
               break;

           printf("Message type: %ld Message text: %s\n", msg.mtype, msg.buf);
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

Sistem V (XSI) Mesaj Kuyruklarıyla İstemci-Sunucu Haberleşmesi
--------------------------------------------------------------

Şimdi Sistem V (XSI) mesaj kuyrukları kullanılarak istemci-sunucu tarzı bir haberleşme yapmak isteyelim. Mesajların tür 
değerlerinden en çok istemci-sunucu tarzı haberleşmelerde faydalanılmaktadır. Bu haberleşmede istemcilerin
sunucudan istekte bulunması için tek bir mesaj kuyruğu yeterlidir. Benzer biçimde sunucunun da istemcilere
yanıtı geri döndürmesi için toplamda tek bir mesaj kuyruğu yeterlidir. (Anımsanacağı isimli borularda, sunucu
yanıtları iletirken mecburen her istemci için ayrı bir isimli boru kullanıyordu.) Haberleşme şöyle 
gerçekleştirilebilir:

- İstemci programlar kendi proses ID'lerini mesaj tür bilgisi olarak kullanıp mesajı önceden belirlenmiş mesaj
  kuyruğuna gönderir. Bu mesaj kuyruğuna *sunucu mesaj kuyruğu* diyelim.

- Sunucu program sunucu mesaj kuyruğundan sıradaki mesajı okur. (``msgrcv`` fonksiyonunun dördüncü parametresi
  ``0`` olarak girilirse kuyruktan sıradaki mesajlar okunmaktadır.) Bunun hangi istemciden geldiğini anlar. İşlemi
  yapar, işlemin sonucunu *istemci mesaj kuyruğu* diye isimlendirdiğimiz mesaj kuyruğuna bir mesaj olarak
  yollar. Ancak yolladığı mesajın tür değeri istemcinin proses ID değeridir.

- Mesajı gönderen istemci program, istemci mesaj kuyruğundan kendi proses ID'sini mesaj tür değeri olarak kullanıp  
  ``msgrcv`` fonksiyonuyla yanıtı elde eder.

Burada da görüldüğü gibi istemci programların hepsi ortak bir mesaj kuyruğundan sunucu yanıtlarını
alabilmektedir. Eğer mesaj kuyruğunun böyle bir tür değeri olmasaydı ve mesaj kuyruğundan belli bir tür
değerine ilişkin mesaj okunamasaydı bu durum mümkün olamazdı.

Peki klasik Sistem V (XSI) mesaj kuyruklarıyla istemci-sunucu tarzı haberleşme programı yazılırken tek bir mesaj kuyruğu 
kullanılabilir mi?  Örneğin bu durumda istemciler yine kendi proses ID'lerini mesaj tür değeri yaparak
kuyruğa sunucu için mesaj bırakır. Sunucu da mesajı işledikten sonra bu kez yanıtı ilgili prosesin ID'sini
mesaj tür bilgisi yaparak aynı kuyruğa yazar. İstemci de kuyruktan kendi mesaj tür bilgisiyle okuma yapabilir.
Ancak tek bir kuyruğun kullanılması aslında iyi bir yöntem değildir. Bu durum haberleşmeyi çok kırılgan hale
getirmektedir. Şöyle ki:

- Bu durum *kilitlenme (deadlock)* denilen soruna kolaylıkla yol açabilmektedir. Mesaj kuyruklarının bir
  mesaj kapasitesi vardır. Kuyruk dolduğunda blokeli yazmalarda kuyruğa mesaj yazacak taraf bloke olmaktadır. Bu
  senaryoda sunucu bir istemcinin isteğini karşılamak için mesaj kuyruğuna yanıt mesajını yazacağı zaman diğer
  istemciler istek yaparak mesaj kuyruğunu doldurmuş olabilir. Bu durumda ne istemciler ne de sunucu kuyruğa 
  mesaj yazabilir. İşte bu tipik bir *kilitlenme (deadlock)* durumudur.

- Bu modelde istemci ilk kez sunucuya kendi proses ID'si ile mesaj gönderirken aynı proses ID ile kuyruktan
  mesaj almaya çalışacağı için kendi yazdığı mesajı da alabilir. Tabii bunu engellemenin çeşitli yolları da
  vardır. Örneğin böylesi bir durumda sunucu elde ettiği proses ID'nin başına bir bilgi ekleyebilir. İstemci
  de okumasını buna göre yapabilir. Ancak bu çözüm de meşgul bir döngü oluşturabilmektedir.

- Bu model, kilitlenme durumu aşılsa bile yavaşlık oluşturacaktır. Çünkü kuyrukların bir mesaj kapasitesi vardır. 
  Bu kapasite dolduğunda blokeler haberleşmeyi yavaşlatacaktır.

İlk açıkladığımız, iki kuyruklu model her ne kadar *kilitlenmeye daha dirençliyse de* yine kırılgan bir yapı
oluşmaktadır. Şöyle ki, belli bir istemci kuyruktan bilgi okumazsa (kasten bunu yapabilir ama istemci programı
da biz yazıyorsak bunu kasten yapmayız) kuyruk dolabilir yine bir kilitlenme oluşabilir. Tabii istemci program
neden kuyruktan mesaj okumayacaktır? İstemci program da bizim tarafımızdan yazıldığına göre genellikle böyle
bir durum söz konusu olmaz. Ancak istemci programların başka yerlerinde yanlış bir teknik kullanılması
nedeniyle bir bloke oluşsa onlar mesajlarını kuyruktan alamayabilirler. Bu durum diğer istemcileri olumsuz
etkileyebilir.

O halde mesaj kuyruklarıyla istemci-sunucu haberleşme daha sağlam bir biçimde yapılacaksa yine her istemci
için ayrı bir mesaj kuyruğunun oluşturulması yoluna gidilebilir.

``ftok`` Fonksiyonu
-------------------

Sistem V (XSI) IPC nesnelerinin önemli sorunlarından biri bunların anahtar (*key*) değerlerinin bir çakışma
yaratabilmesidir. Yani bizim belirlediğimiz anahtara ilişkin bir mesaj kuyruğu başkaları tarafından yaratılmış
olabilir. Bu tür durumlarda anahtar yerine ``IPC_PRIVATE`` özel değerinin kullanılabileceğini belirtmiştik.
Ancak bu durumda da elde edilen ID değerinin diğer prosese iletilmesi gerekmekteydi. İşte anahtar çakışmasını
azaltmak için ve sayısal anahtar yerine isimsel anahtar kullanımını mümkün hale getirmek için ``ftok`` isimli
bir POSIX fonksiyonundan faydalanılmaktadır. Fonksiyonun prototipi şöyledir:

.. code-block:: c

   #include <sys/ipc.h>

   key_t ftok(const char *path, int id);

Fonksiyonun birinci parametresi bir dosyanın yol ifadesini almaktadır. İkinci parametresi ise kombine edilecek
değeri belirtirtmektedir. İkinci parametrenin yalnızca düşük anlamlı bir byte'ı kombine işleminde kullanılmaktadır. Bu
parametrenin düşük anlamlı byte'ının ``0`` olmaması gerekir. Fonksiyon eğer biz ona aynı yol ifadesini ve aynı id
değerini verirsek bize aynı geri dönüş değerini verir. Eğer biz ona farklı bir yol ifadesi ve/veya farklı bir
id değeri verirsek o bize başka bir geri dönüş değeri verir. Fonksiyonun amacı, Sistem V (XSI) IPC nesneleri için bir
yol ifadesinden hareketle bir anahtar değerin sistem genelinde tek (*unique*) olacak biçimde  oluşturulmasıdır.
Böylece her proses anahtar üretmekte bu ``ftok`` fonksiyonunu kullanırsa ve ``ftok`` fonksiyonuna kendisine
ilişkin bir yol ifadesi ve id değeri verirse sistem genelinde çakışma olmaz.

Her ne kadar ``ftok`` fonksiyonu sistem genelinde bir anahtar çakışmasını engellemek için düşünülmüşse de
maalesef böyle bir garantinin verilmesi mümkün değildir. Dosyanın yol ifadesi ve id değerinden hareketle bir
değerin (``key_t`` değerinin) sistem genelinde tek olacak biçimde üretilmesi mümkün değildir. Standartlar da 
bunu garanti etmemektedir. Yani iki program farklı yol ifadesi ve id değeri verdiğinde
bile aynı anahtar değerini elde edebilir (her ne kadar bu olasılık çok düşükse de). *glibc* kütüphanesindeki
``ftok`` fonksiyonu dosyanın inode numarasını, dosyanın içinde bulunduğu aygıtın numarasını ve bizim
verdiğimiz id değerini kombine ederek bir değer üretmektedir. (Farklı dosya sistemlerindeki dosyaların inode
numaraları aynı olabilmektedir. Bu nedenle *glibc* gerçekleştiriminde dosyanın içinde bulunduğu aygıtın
numarası da işin içine sokulmaktadır.) Ancak bu üretim bile çakışmama olasılığını teorik olarak sıfırlayamamaktadır. 
Ayrıca ``ftok`` fonksiyonunu kullanırken dosya silinip aynı isimle yeniden yaratılırsa dosyanın inode numarası 
değişebileceğinden dolayı aynı değer elde edilemeyebilecektir. Tabii ``ftok`` fonksiyonuna verilen yol ifadesi bir 
dizine de ilişkin olabilir. Programcı haberleşmek amacıyla başkalarının erişemeyeceği bir dosya ya da dizine 
ilişkin yol ifadesini kullanırsa çakışma olasılığını azaltabilir. ``ftok`` fonksiyonunda ikinci parametrenin ``0`` 
geçilmemesi gerektiğini belirtmiştik. POSIX standartları eğer ikinci parametre ``0`` geçilirse *belirsiz (unspecified) bir durumun* 
oluşacağını belirtmektedir. ``IPC_PRIVATE`` sembolik sabiti genellikle ``0`` biçiminde define edilmektedir. Böylesi bir 
durumda teorik çakışma söz konusu olabilmektedir.

``ftok`` fonksiyonu başarı durumunda ürettiği anahtar değerine, başarısızlık durumunda ``-1`` değerine geri
dönmektedir.

Örneğin:

.. code-block:: c

   key_t key;
   int msgid;
   /* ... */

   if ((key = ftok(".", 'x')) == -1)
       exit_sys("ftok");

   if ((msgid = msgget(key, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
       exit_sys("msgget");

Peki ``ftok`` fonksiyonu farklı yol ifadeleri ve/veya id'ler için farklı anahtar değeri üretmeyi garanti
edemiyorsa bu fonksiyonun kullanımının anlamı var mıdır? Aslında bu soruya "yoktur" yanıtını verebiliriz.
Ancak ``ftok`` fonksiyonundan hedeflenen şeylerden biri de anahtarın yazısal hale getirilmesidir. Fakat ne
olursa olsun ``ftok`` fonksiyonunun verdiği değer programcının uyduracağı sayısal anahtar değerinden daha iyi
olma eğilimindedir (tabii herkesin ``ftok`` kullandığını varsayıyoruz).

Aşağıda ``ftok`` kullanımına bir örnek verilmiştir. İki program da aynı yol ifadesi ve aynı ``ftok`` id'si ile
``ftok`` uygulamış ve aynı değeri elde etmiştir.

``msg-prog1.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>
   #include <sys/ipc.h>

   #define KEY_NAME            "/home/kaan"
   #define KEY_ID              123
   #define NORMAL_MSG          1
   #define QUIT_MSG            2

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;
       char *str;
       size_t len;
       key_t key;

       if ((key = ftok(KEY_NAME, KEY_ID)) == -1)
           exit_sys("ftok");

       if ((msgid = msgget(key, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           printf("Message text:");
           fflush(stdout);

           if (fgets(msg.buf, 8192, stdin) == NULL)
               continue;
           if ((str = strchr(msg.buf, '\n')) != NULL)
               *str = '\0';

           if (!strcmp(msg.buf, "quit")) {
               msg.mtype = QUIT_MSG;
               len = 0;
           }
           else {
               msg.mtype = NORMAL_MSG;
               len = strlen(msg.buf) + 1;
           }

           if (msgsnd(msgid, &msg, len, 0) == -1)
               exit_sys("msgsnd");

           if (msg.mtype == QUIT_MSG)
               break;
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

``msg-prog2.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <sys/msg.h>
   #include <sys/ipc.h>

   #define KEY_NAME              "/home/kaan"
   #define KEY_ID                123
   #define NORMAL_MSG            1
   #define QUIT_MSG              2

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;
       key_t key;

       if ((key = ftok(KEY_NAME, KEY_ID)) == -1)
           exit_sys("ftok");

       if ((msgid = msgget(key, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       for (;;) {
           if (msgrcv(msgid, &msg, 8192, 0, 0) == -1)
               exit_sys("msgrcv");

           if (msg.mtype == QUIT_MSG)
               break;

           printf("Message type: %ld Message text: %s\n", msg.mtype, msg.buf);
       }

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

Sistem V (XSI) Mesaj Kuyruklarında Kapasite Limitleri
-----------------------------------------------------

Sistem V (XSI) mesaj kuyrukları üzerinde sisteme özgü bir biçimde kapasite limitleri uygulanabilmektedir. POSIX standartları 
bu kapasite limitleri konusunda bir açıklama yapmamıştır. Ancak Linux çekirdeği mesaj kuyrukları için üç kapasite 
limiti belirlemektedir:

| **1.** ``MSGMAX`` Limiti: Bu limit bir mesaj kuyruğuna yazılabilecek mesajın, tür değeri haricindeki 
   kısmının maksimum byte uzunluğudur. Herhangi bir proses, bu değerden fazla uzunluğa sahip bir mesajı
   kuyruğa yerleştirememektedir. Linux sistemlerinde bu değer varsayılan olarak şimdilik ``8192``'dir. Bu değer
   *proc* dosya sisteminde ``/proc/sys/kernel/msgmax`` dosyasında belirtilmektedir:

   .. code-block:: console

      $ cat /proc/sys/kernel/msgmax
      8192

   Bu değer bu dosya yoluyla değiştirilebilmektedir. Ancak bunu yapabilmek için prosesin uygun önceliğe sahip olması 
   (örneğin proses ID'sinin ``0`` olması) gerekir. Örneğin:

   .. code-block:: console

      $  echo 16384 | sudo tee /proc/sys/kernel/msgmax
      [sudo] kaan için parola:
      16384

| **2.** ``MSGMNI`` (Maximum Number of ID): Bu limit tüm sistemde yaratılacak farklı mesaj kuyruklarının maksimum
   sayısını belirtmektedir. Bu sayı ``/proc/sys/kernel/msgmni`` dosyasından elde edilebilir. Linux
   sistemlerinde bu değer varsayılan durumda şimdilik ``32000``'dir. Bu değer de benzer biçimde değiştirilebilmektedir.

| **3.** ``MSGMNB`` (Maximum Number of Bytes): Bu değer bir mesaj kuyruğundaki tüm mesajların toplam maximum 
   byte sayısını belirtmektedir. Bu byte sayısına mesajların tür değerler dahil değildir. ``msgsnd`` fonksiyonu bu değer 
   aşıldığında blokeli işlemlerde bloke olur. Bu değer ``/proc/sys/kernel/msgmnb`` dosyasından elde edilebilir. Linux 
   sistemlerinde bu değer varsayılan durumda şimdilik ``16384``'tür. Yani ``msgsnd`` fonksiyonu bu değer aşıldığında bloke olur.

Buradaki limit değerler çekirdek parametreleriyle ya da çekirdek derlenirken konfigürasyon parametreleriyle
değiştirilebilmektedir.

ipcs Komutu
-----------

Sistemde yaratılmış olan tüm klasik Sistem V (XSI) IPC nesnelerinin (mesaj kuyruklarının, paylaşılan bellek alanlarının ve
semaphore'ların) komut satırından görüntülenmesi için ``ipcs`` isimli komut kullanılmaktadır. Örneğin:

.. code-block:: console

   $ ipcs

   ------ İleti Kuyrukları --------
   anahtar    iltkiml    sahibi     izinler    kull-bayt    ileti-sayısı
   0x12345678 1          kaan       644        0            0

   ----- Paylaşımlı Bellek Bölütleri -----
   anahtar    shmid      sahibi     izinler    bayt       ekSayısı durum
   0x00000000 65558      kaan       600        524288     2          hedef
   0x00000000 23         kaan       600        1048576    2          hedef
   0x00000000 28         kaan       600        4194304    2          hedef
   0x00000000 34         kaan       600        524288     2          hedef
   0x00000000 37         kaan       600        67108864   2          hedef
   0x00000000 65578      kaan       606        10782720   2          hedef
   0x00000000 65579      kaan       606        10782720   2          hedef

   ------ Semafor Dizileri ------
   anahtar    semkiml    sahibi     izinler    semSayısı

Bu komut anahtarları hex sistemde yazdırmaktadır. Tabii bizim anahtarları hex olarak vermemize gerek yoktur.
``ipcs`` komutu varsayılan durumda tüm IPC nesnelerini görüntüler. Ancak ``-q`` komut satırı argümanıyla yalnızca
mesaj kuyrukları, ``-m`` komutuyla yalnızca paylaşılan bellek alanları ve ``-s`` komutuyla da yalnızca semaphore
nesneleri görüntülenebilir. Örneğin:

.. code-block:: console

   $ ipcs -q

   ------ İleti Kuyrukları --------
   anahtar    iltkiml    sahibi     izinler    kull-bayt    ileti-sayısı
   0x12345678 1          kaan       644        0            0

Aslında Linux çekirdeği IPC nesneleri yaratıldığında onların bilgilerini *proc* dosya sisteminde
``/proc/sysvipc`` dizini içerisinde ``msg``, ``sem``, ``shm`` dosyalarının içerisine yazmaktadır. ``ipcs``
komutu da zaten bu dosyaların içindekilerini görüntülemektedir. Örneğin:

.. code-block:: console

   $ cat /proc/sysvipc/msg
       key      msqid perms  cbytes   qnum lspid lrpid   uid   gid  cuid  cgid      stime      rtime      ctime
   305419896          1   644       0      0     0     0  1000  1000  1000  1000          0          0 1794308050

*proc* dosya sistemi bellekte oluşturulan, çekirdek tarafından bir dosya sistemi gibi sürekli güncellenen ve
çekirdeğin yaptığı önemli işlemleri dış dünyaya bildirmek amacıyla kullanılan özel bir dosya sistemidir.
(Aslında *proc* dosya sistemindeki dosya içerikleri talep edildiğinde oluşturulmaktadır. Kursumuzda *proc* dosya sistemi 
ileride ayrı bir bölümde ele alınacaktır.) *proc* dosya sisteminde bazı dosyalar yazılabilir durumda da olabilmektedir. 
Bu durumda bu dosyalara yazma yapıldığında çekirdeğin bazı ayarları da değiştirilmiş olur.

``msgctl`` Fonksiyonu
---------------------

Klasik Sistem V (XSI) mesaj kuyruklarına ilişkin bazı kontrol işlemleri ``msgctl`` isimli POSIX fonksiyonu ile
yapılmaktadır. Fonksiyonun prototipi şöyledir:

.. code-block:: c

   #include <sys/msg.h>

   int msgctl(int msqid, int cmd, struct msqid_ds *buf);

Fonksiyonun birinci parametresi mesaj kuyruğunun ID değerini almaktadır. İkinci parametresi uygulanacak işlemi
belirtir. Uygulanacak işlem şunlardan biri olabilir:

.. parsed-literal::

   ``IPC_STAT``
   ``IPC_SET``
   ``IPC_RMID``

Fonksiyonun üçüncü parametresi ``msqid_ds`` isimli yapı nesnesinin adresini almaktadır. Bu yapı
``<sys/msg.h>`` içerisinde tanımlanmıştır. POSIX bu yapının yalnızca olması zorunlu elemanlarını belirtmiştir.
Linux sistemlerinde yapı şöyle tanımlanmıştır:

.. code-block:: c

   struct msqid_ds {
       struct ipc_perm msg_perm;       /* Ownership and permissions */
       time_t          msg_stime;      /* Time of last msgsnd(2) */
       time_t          msg_rtime;      /* Time of last msgrcv(2) */
       time_t          msg_ctime;      /* Time of creation or last
                                       modification by msgctl() */
       unsigned long   msg_cbytes;     /* # of bytes in queue */
       msgqnum_t       msg_qnum;       /* # number of messages in queue */
       msglen_t        msg_qbytes;     /* Maximum # of bytes in queue */
       pid_t           msg_lspid;      /* PID of last msgsnd(2) */
       pid_t           msg_lrpid;      /* PID of last msgrcv(2) */
   };

Yapının ``msg_perm`` elemanı ``ipc_perm`` isimli yapı türünden nesnedir. ``ipc_perm`` yapısı da şöyle
tanımlanmıştır:

.. code-block:: c

   struct ipc_perm {
       uid_t uid;                      /* Effective UID of owner */
       gid_t gid;                      /* Effective GID of owner */
       uid_t cuid;                     /* Effective UID of creator */
       gid_t cgid;                     /* Effective GID of creator */
       unsigned short mode;            /* Permissions */
   };

Buradaki ``uid`` ve ``gid`` elemanları mesaj kuyruğunun sahibi olan, ``cuid`` ve ``cgid`` elemanları ise mesaj
kuyruğunu ilk yaratan prosesin etkin kullanıcı ve etkin grup ID'sini belirtmektedir. Normal olarak ``uid`` ve
``gid`` elemanları ``cuid`` ve ``cgid`` elemanlarıyla aynı değerdedir. Ancak daha sonra ``msgctl`` fonksiyonu
ile bu değerler değiştirilebilmektedir. Yapının ``uid`` ve ``gid`` elemanları mesaj kuyruğuna erişim sırasında
çekirdek tarafından sanki dosya erişimlerindeki dosya kullanıcı ID'si ve grup ID'si gibi kontrol test işlemine
sokulmaktadır. Yapının ``mode`` elemanı da mesaj kuyruğunun erişim haklarını belirtmektedir. ``msqid_ds``
yapısının ``msg_stime``, ``msg_rtime`` ve ``msg_ctime`` elemanları mesaj kuyruğuna en son yapılan ``msgsnd``,
``msgrcv`` ve ``msgctl`` işlemlerinin zamanlarını belirtmektedir. Yapının ``msg_cbytes`` elemanı (POSIX
standartlarında bu eleman belirtilmemiştir, ancak Linux sistemlerinde bulunmaktadır) mesaj kuyruğundaki tüm
mesajların tür değeri haricindeki kısımlarının byte uzunluğunu belirtmektedir. Yapının ``msg_qnum`` elemanı
ise mesaj kuyruğundaki o anda bulunan mesaj sayısını belirtir. Yapının ``msg_qbytes`` elemanı mesaj kuyruğunun
tutabileceği mesaj tür değeri haricindeki kısımların toplam byte sayısını belirtmektedir. Bu değer, mesaj
kuyruğu yaratılırken Linux sistemlerinde ``MSGMNB`` değeri olarak yapıya aktarılmaktadır. Yapının
``msg_lspid`` ve ``msg_lrpid`` elemanları sırasıyla kuyruğa son ``msgsnd`` yapan prosesin ID değerini ve
kuyruktan son ``msgrcv`` yapan prosesin ID değerini belirtmektedir. Yapı tanımlamasındaki ``msgqnum_t`` ve
``msglen_t`` tür isimleri ``<sys/msg.h>`` içerisinde işaretsiz bir tamsayı türü olarak (ama en azından
``unsigned short`` uzunlukta) ``typedef`` edilmiş olmak zorundadır.

Bizim mesaj kuyruğuna mesaj yazabilmemiz için mesaj kuyruğuna ``'w'`` hakkına, mesaj kuyruğundan mesaj
okuyabilmemiz için ise ``'r'`` hakkına sahip olmamız gerekir. Buradaki erişim kontrolü tıpkı dosyalarda olduğu
gibi yapılmaktadır. Ancak *owner* kontrolü burada ``msqid_ds`` yapısının ``msg_perm`` yapı elemanının ``uid``
elemanı ile ve *group* kontrolü ise aynı yapının ``gid`` elemanı ile belirlenmektedir. Normal olarak yukarıda
da belirttiğimiz gibi mesaj kuyruğu yaratıldığında ``ipc_perm`` yapısının ``uid`` ve ``gid`` elemanları
``cuid`` ve ``cgid`` elemanlarıyla aynı değerdedir. Ancak daha sonra izleyen paragraflarda ele alacağımız
üzere ``IPC_SET`` işlemi ile bunlar farklılaşabilirler. Tabii mesaj kuyruğunun yaratıcısına ilişkin ``cuid``
ve ``cgid`` değerleri değiştirilememektedir.

Fonksiyon başarı durumunda ``0`` değeri ile başarısızlık durumunda ``-1`` değeri ile geri dönmektedir.

IPC_STAT ile Mesaj Kuyruğu Bilgilerinin Elde Edilmesi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``msgctl`` fonksiyonunun ikinci parametresi ``IPC_STAT`` geçilirse bu durumda mesaj kuyruğu bilgileri elde
edilerek ``msqid_ds`` yapı nesnesinin içine yerleştirilmektedir. Örneğin:

.. code-block:: c

   struct msqid_ds msginfo;
   /* ... */

   if (msgctl(msgid, IPC_STAT, &msginfo) == -1)
       exit_sys("msgctl");

Aşağıda bir mesaj kuyruğu yaratılıp (ya da açılıp) içerisine iki mesaj yerleştirilmiş sonra da ``msgctl``
fonksiyonu ile ``IPC_STAT`` parametresi kullanılarak mesaj kuyruğu bilgileri elde edilmiştir.

Programı çalıştırdığımızda mesaj kuyruğu yeni yaratılmışsa şunları görürüz:

.. code-block:: console

   $ ./msgctl
   Maximum number of bytes: 16384
   Number of bytes in queue: 8
   Maximum number of bytes: 2

Aslında bu bilgileri biz "*ipcs -q*" komutuyla da elde edebilirdik:

.. code-block:: console

   $ ipcs -q

   ------ Message Queues --------
   key        msqid      owner      perms      used-bytes   messages
   0x41020002 3          kaan       644        8            2

``msgctl.c``

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <stdint.h>
   #include <sys/stat.h>
   #include <sys/msg.h>
   #include <sys/ipc.h>

   #define KEY_NAME              "/home/kaan"
   #define KEY_ID                123

   struct MSG {
       long mtype;
       char buf[8192];
   };

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       struct MSG msg;
       key_t key;
       struct msqid_ds msginfo;

       if ((key = ftok(KEY_NAME, KEY_ID)) == -1)
           exit_sys("ftok");

       if ((msgid = msgget(key, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       msg.mtype = 1;
       strcpy(msg.buf, "test");

       if (msgsnd(msgid, &msg, 4, 0) == -1)
           exit_sys("msgsnd");

       if (msgsnd(msgid, &msg, 4, 0) == -1)
           exit_sys("msgsnd");

       if (msgctl(msgid, IPC_STAT, &msginfo) == -1)
           exit_sys("msgctl");

       printf("Maximum number of bytes: %ju\n", (uintmax_t)msginfo.msg_qbytes);        /* 16384 ama değişebilir */
       printf("Number of bytes in queue: %lu\n", msginfo.msg_cbytes);                  /* 8 */
       printf("Maximum number of bytes: %ju\n", (uintmax_t)msginfo.msg_qnum);          /* 2 */

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

IPC_SET ile Mesaj Kuyruğu Değerlerinin Değiştirilmesi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``msgctl`` fonksiyonunun ikinci parametresi ``IPC_SET`` olarak girilirse bu durumda mesaj kuyruğuna ilişkin
bazı değerler set edilebilmektedir. Ancak bu durumda ``msqid_ds`` yapısının tüm elemanları değil yalnızca
aşağıda belirtilen elemanları değiştirilmektedir:

| ``msg_perm.uid``
| ``msg_perm.gid``
| ``msg_perm.mode``
| ``msg_qbytes``

``IPC_SET`` işleminin yapılabilmesi için fonksiyonu çağıran prosesin etkin kullanıcı ID'sinin mesaj kuyruğunda
belirtilen ``msg_perm.uid`` ya da ``msg_perm.cuid`` değerine eşit olması ya da prosesin uygun önceliğe sahip
olması (örneğin *root* olması) gerekmektedir. ``IPC_SET`` işlemi yapılırken ``msqid_ds`` yapısının diğer elemanları
zaten dikkate alınmamaktadır. Yani diğer elemanlarda geçersiz değerlerin olması önemli değildir. Tabii
programcı yalnızca belli bir değeri değiştirecekse önce ``IPC_STAT`` yapıp ondan sonra ``IPC_SET``
uygulamalıdır. Çünkü ``IPC_SET`` yukarıdaki elemanların hepsini değiştirmektedir. ``msqid_ds`` yapısının
``msg_qbytes`` elemanının değiştirilmesi yalnızca uygun önceliğe sahip (örneğin root) prosesler tarafından
yapılabilmektedir.

Aşağıdaki örnekte mesaj kuyruğuna ilişkin durum bilgisi ``IPC_STAT`` parametresiyle elde edilip ``IPC_SET``
parametresiyle kuyruğun ``msg_qbytes`` elemanı değiştirilmiştir. Ancak bunun yapılabilmesi için programın
*sudo* ile çalıştırılması gerekir.

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <stdint.h>
   #include <sys/stat.h>
   #include <sys/msg.h>
   #include <sys/ipc.h>

   #define KEY_NAME              "/home/kaan"
   #define KEY_ID                123

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       key_t key;
       struct msqid_ds msginfo;

       if ((key = ftok(KEY_NAME, KEY_ID)) == -1)
           exit_sys("ftok");

       if ((msgid = msgget(key, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       if (msgctl(msgid, IPC_STAT, &msginfo) == -1)
           exit_sys("msgctl");

       printf("Maximum number of bytes: %ju\n", (uintmax_t)msginfo.msg_qbytes);    /* muhtemelen 16384 */

       msginfo.msg_qbytes = 30000;

       if (msgctl(msgid, IPC_SET, &msginfo) == -1)
           exit_sys("msgctl");

       if (msgctl(msgid, IPC_STAT, &msginfo) == -1)
           exit_sys("msgctl");

       printf("Maximum number of bytes: %ju\n", (uintmax_t)msginfo.msg_qbytes);    /* 30000 */

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

IPC_RMID ile Mesaj Kuyruğunun Silinmesi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Mesaj kuyruğunu silmek için ``msgctl`` fonksiyonu ``IPC_RMID`` değeriyle çağrılmalıdır. Ancak mesaj kuyruğunun
bu biçimde silinebilmesi için prosesin uygun önceliğe sahip olması (örneğin *root* olması) ya da prosesin etkin
kullanıcı ID'sinin ``msqid_ds`` yapısındaki ``ipc_perm.uid`` ya da ``ipc_perm.cuid`` değerine eşit olması
gerekir. Yani özetle biz *root* değilsek başkasının mesaj kuyruğunu silemeyiz. Tabii mesaj kuyrukları bu
biçimde silinmezse zaten reboot işlemi sırasında otomatik olarak silinmektedir. Mesaj kuyrukları silindiğinde artık o
anda mesaj kuyruğunu kullanmakta olan prosesler hemen hata ile geri dönerler. (Yani dosya sisteminde olduğu
gibi, gerçek silme dosyayı kullanan tüm proseslerin dosyayı kapatmasıyla değil ``IPC_RMID`` işlemi sırasında
yapılmaktadır.) ``IPC_RMID`` kullanılırken artık üçüncü parametreye gereksinim duyulmamaktadır. Bu
parametre ``NULL`` olarak geçilebilir. Örneğin:

.. code-block:: c

   if (msgctl(msgid, IPC_RMID, NULL) == -1)
       exit_sys("msgctl");

Aşağıda mesaj kuyruğunun ``msgctl`` fonksiyonu ile ``IPC_RMID`` kullanılarak silinmesine bir örnek verişmiştir.

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <stdint.h>
   #include <sys/stat.h>
   #include <sys/msg.h>
   #include <sys/ipc.h>

   #define KEY_NAME              "/home/kaan"
   #define KEY_ID                123

   void exit_sys(const char *msg);

   int main(void)
   {
       int msgid;
       key_t key;

       if ((key = ftok(KEY_NAME, KEY_ID)) == -1)
           exit_sys("ftok");

       if ((msgid = msgget(key, IPC_CREAT|S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH)) == -1)
           exit_sys("msgget");

       if (msgctl(msgid, IPC_RMID, NULL) == -1)
           exit_sys("msgctl");

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

``msgctl`` fonksiyonunda Linux'a özgü bir biçimde ikinci parametrede bazı özel komut değerleri de
kullanılabilmektedir. Bu özel değerler şunlardır:

- ``IPC_INFO``

- ``MSG_INFO``

- ``MSG_STAT``

- ``MSG_STAT_ANY``

Biz kursumuzda standart olmayan bu komut değerleri üzerinde durmayacağız. Ancak ilgili man sayfalarından ya da
başka dokümanlardan bu parametrelerin işlevleri konusunda bilgi edinebilirsiniz.

ipcrm Komutu
------------

Klasik Sistem V (XSI) IPC mekanizması için iki önemli kabuk komutu vardır: *ipcs* ve *ipcrm*. Biz daha önce
*ipcs* komutunu görmüştük. Bu komutun ``/proc/sysvipc`` dizinindeki ``msg``, ``sem`` ve ``shm`` dosyalarını
okuyarak işlem yaptığını belirtmiştik. İşte *ipcrm* komutu ise belli bir ipc nesnesini silmek için
kullanılmaktadır. *ipcrm* silme işlemini anahtara göre (büyük harfli seçenekler) ya da ID'lere göre (küçük
harfli seçenekler) yapabilmektedir. Örneğin mesaj kuyruklarının *ipcrm* ile silinmesi anahtar belirtilerek
``-Q`` seçeneği ile ID belirtilerek ``-q`` seçeneği ile yapılabilmektedir. Tabii bu komut aslında ``msgctl``
fonksiyonunu kullanarak yazılmıştır. Örneğin:

.. code-block:: console

   $ ipcrm -Q 0x7b050002

ya da örneğin:

.. code-block:: console

   $ ipcrm -q 3

POSIX Mesaj Kuyrukları 
======================

Daha önceden de belirttiğimiz gibi klasik Sistem V (XSI) IPC nesnelerinin 1990'lı yıllarda alternatif yeni
biçimleri oluşturulmuştur. Bunlara halk arasında *POSIX IPC nesneleri* denilmektedir. Bu nesneler sonradan
UNIX/Linux dünyasına katıldığı için belli bir süre taşınabilirlik problemlerine sahipti. POSIX IPC
fonksiyonları Linux sistemlerine geç bir biçimde 2.4 ve 2.6'lı versiyonlarda eklenmiştir. Aşağıda POSIX IPC
nesnelerinin Linux çekirdeğine ve *glibc* kütüphanesine eklendikleri versiyon numaralarını veriyoruz:

.. list-table:: POSIX IPC nesnelerinin Linux çekirdeğine ve glibc kütüphanesine eklendiği versiyonlar
   :header-rows: 1
   :widths: 40 30 30
   :align: center

   * - Mekanizma
     - Kernel
     - glibc
   * - Shared memory
     - 2.4
     - 2.2
   * - Semaphore
     - 2.6
     - 2.3.2
   * - Message queue
     - 2.6.6
     - 2.3.4

Ancak artık bu nesneler de yaygın tüm UNIX/Linux sistemlerinde bulunmaktadır.

POSIX IPC mekanizmasının klasik Sistem V (XSI) IPC mekanizmasından en önemli farklılıklarından biri IPC
nesnesinin belirlenmesi için bir anahtarın değil doğrudan bir dosya isminin kullanılmasıdır. Yani adeta isimli
borularda olduğu gibi iki proses bir dosya isminde anlaşmaktadır. POSIX IPC nesneleri birer dosya ismiyle
temsil edilmiş olsa da bu isimler bir dizin girişi biçiminde bulundurulmamaktadır. POSIX standartlarına göre
POSIX IPC nesnelerine ilişkin dosya isimleri *kök dizinde bir isim* belirtmelidir. Örneğin
``/my_message_queue`` gibi. Ancak POSIX standartları eğer işletim sistemi izin verirse giriş isimlerinin kök
dizin yerine herhangi bir dizinde de oluşturulabileceğini belirtmektedir. Yani programcı eğer ilgili işletim
sistemi kabul ediyorsa buradaki giriş ismini kök dizin yerine bir dizinde bir giriş ismi gibi de verebilir.
Ancak taşınabilir programların bu isimleri kök dizinde belirtmesi gerekmektedir. Linux'ta POSIX IPC
nesnelerinin isimleri kök dizinde belirtilmek zorundadır. Her ne kadar isimlerin bile çakışması mümkün olsa da
bu olasılık sayısal anahtarların çakışmasından çok daha düşüktür.

POSIX IPC mekanizmasının Sistem V (XSI) IPC mekanizmasından diğer önemli farklılığı POSIX IPC mekanizmasının
*dosya işlemlerine* benzetilmesidir. Yani bu işlemler adeta dosya işlemleri gibi ele alınmaktadır. Örneğin
klasik Sistem V (XSI) mesaj kuyruğunu birisi ``msgctl`` fonksiyonu ile sildiğinde o anda bu kuyruk üzerinde
işlem yapan fonksiyonlar başarısızlıkla geri dönerler. Ancak POSIX mesaj kuyruklarında birisi dışarıdan bu
mesaj kuyruğunu silse bile, son proses bu mesaj kuyruğunu kapatmadan gerçek silme yapılmamaktadır. Bu durum
adeta dosya silmedeki ``unlink``/``remove`` fonksiyonlarına benzemektedir.

Hem klasik Sistem V (XSI) hem de POSIX IPC nesneleri silinene kadar ya da reboot işlemine kadar hayatta
kalmaktadır (kernel persistent). Bu bakımdan bu iki nesne grubu birbirine benzemektedir.

Klasik Sistem V (XSI) ve POSIX IPC mekanizmasını yöneten fonksiyonlarda da arayüz bakımından bazı farklılıklar
vardır. POSIX IPC fonksiyonlarının isimlendirme tarzları da farklıdır. Örneğin mesaj kuyruklarını yaratmak
için klasik Sistem V (XSI) mesaj kuyruklarında ``msgget`` fonksiyonu kullanılırken POSIX mesaj kuyruklarında
``mq_open`` fonksiyonu kullanılmaktadır. Tabii isimlendirme ve genel kullanım POSIX IPC nesnelerinin arasında
tutarlı bir biçimde oluşturulmuştur.

POSIX IPC nesneleri, POSIX'in *Realtime Extension* ekleriyle standartlara dahil edilmiştir. Eskiden POSIX IPC
fonksiyonları *librt* isimli ayrı bir kütüphane içerisinde buluyordu ve onları kullanan programların ``-lrt``
seçeneği ile derlenmesi gerekiyordu. *glibc* 2.34 versiyonu ile birlikte bu *librt* kütüphanesi ana *libc*
kütüphanesinin içerisine taşındı. Yani artık bu fonksiyonları kullanan programların derlenmesinde ``-lrt``
seçeneğinin kullanılmasına gerek kalmamaktadır. Aynı durum thread kütüphanesinde ve diğer bazı kütüphanelerde
de söz konusudur.

POSIX Mesaj Kuyruklarının Kullanımı
-----------------------------------

POSIX mesaj kuyrukları aşağıdaki adımlardan geçilerek kullanılmaktadır:

1) İki proses de (daha fazla proses de olabilir) mesaj kuyruğunu ``mq_open`` fonksiyonuyla ortak bir isim
   altında anlaşarak açar. ``mq_open`` fonksiyonunun prototipi şöyledir:

   .. code-block:: c

      #include <mqueue.h>

      mqd_t mq_open(const char *name, int oflag, ...);

   Fonksiyon ya iki argümanla ya da dört argümanla çağrılmaktadır. Eğer mesaj kuyruğu zaten varsa fonksiyon
   iki argümanla çağrılır. Ancak mesaj kuyruğunun yaratılması gibi bir durum söz konusu ise fonksiyon dört
   argümanla çağrılmalıdır. Eğer mesaj kuyruğunun yaratılması söz konusu ise son iki parametreye sırasıyla IPC
   nesnesinin *erişim hakları* ve *özellikleri (attribute)* girilmelidir. Yani mesaj kuyruğunun yaratılması
   söz konusuysa adeta fonksiyonun parametrik yapısının aşağıdaki gibi olduğu varsayılmalıdır:

   .. code-block:: c

      mqd_t mq_open(const char *name, int oflag, mode_t mode, const struct mq_attr *attr);

   Fonksiyonun birinci parametresi IPC nesnesinin kök dizindeki ismini belirtir. İkinci parametre açış
   bayraklarını belirtmektedir. Burada ``open`` fonksiyonundaki bayrakların yalnızca bazıları
   kullanılmaktadır. Açış bayrakları aşağıdakilerden yalnızca birini içermek zorundadır:

   - ``O_RDONLY``

   - ``O_WRONLY``

   - ``O_RDWR``

   Açış bayraklarına aşağıdaki değerlerin bir ya da birden fazlası da bit OR işlemiyle eklenebilir:

   - ``O_CREAT``

   - ``O_EXCL``

   - ``O_NONBLOCK``

   ``O_CREAT`` bayrağı yine *varsa olanı aç, yoksa yarat* anlamına gelmektedir. ``O_EXCL`` yine ``O_CREAT``
   ile birlikte kullanılabilir. Eğer nesne zaten varsa bu durumda fonksiyonun başarısız olmasını sağlar.
   ``O_NONBLOCK`` blokesiz okuma-yazma yapmak için kullanılmaktadır.

   Eğer açış bayrağında ``O_CREAT`` belirtilmişse bu durumda programcının fonksiyona iki argüman daha girmesi
   gerekir. Tabii eğer nesne zaten varsa bu iki argüman kullanılmayacaktır. Yani bu argüman IPC nesnesi
   yaratılacaksa (yoksa) fonksiyon tarafından kullanılmaktadır. Mesaj kuyruğu yaratılırken erişim haklarını
   tıpkı dosyalarda olduğu gibi kuyruğu yaratan kişi ``S_IXXX`` sembolik sabitleriyle (ya da POSIX 2008
   sonrasında doğrudan sayısal biçimde) vermelidir. Eğer mesaj kuyruğu yaratılacaksa son parametre ``mq_attr``
   isimli yapı türünden bir nesnenin adresi biçiminde girilmelidir. ``mq_attr`` yapısı şöyle bildirilmiştir:

   .. code-block:: c

      struct mq_attr {
          long mq_flags;       /* Flags: 0 or O_NONBLOCK */
          long mq_maxmsg;      /* Max. # of messages on queue */
          long mq_msgsize;     /* Max. message size (bytes) */
          long mq_curmsgs;     /* # of messages currently in queue */
      };

   Yapının ``mq_flags`` parametresi yalnızca ``O_NONBLOCK`` içerebilir. Bu eleman mesaj kuyruğu yaratılırken
   programcı tarafından oluşturulmaz. Yapının ``mq_maxmsg`` elemanı kuyrukta tutulacak maksimum mesaj sayısını
   belirtmektedir. Yapının ``mq_msgsize`` elemanı ise bir mesajın maksimum uzunluğunu belirtmektedir.
   ``mq_curmsgs`` elemanı da o anda kuyrukta bulunan mesaj sayısını belirtmektedir. Programcı mesaj kuyruğunu
   yaratırken yapının ``mq_maxmsg`` ve ``mq_msgsize`` elemanlarına uygun değerler girip mesaj kuyruğunun
   istediği gibi yaratılmasını sağlayabilir. Yani mesaj kuyruğu yaratılırken programcı ``mq_attr`` yapısının
   yalnızca ``mq_maxmsg`` ve ``mq_msgsize`` elemanlarını doldurur. Yapının diğer elemanları ``mq_open``
   tarafından dikkate alınmamaktadır. ``mq_open`` fonksiyonunun bu özellik parametresi ``NULL`` adres
   biçiminde de geçilebilir. Bu durumda mesaj kuyruğu default değerlerle yaratılır. Bu default değerler
   değişik sistemlerde değişik biçimlerde olabilir. Linux sistemlerinde genel olarak default durumda
   ``mq_maxmsg`` değeri 10, ``mq_msgsize`` değeri ise 8192 alınmaktadır. ``mq_open`` fonksiyonunda kuyruk
   özelliklerini girerken ``mq_maxmsg`` ve ``mq_msgsize`` elemanlarına girilecek değerler için işletim
   sistemleri alt ve üst limit belirlemiş olabilirler. Eğer yapının bu elemanları bu limitleri aşarsa
   ``mq_open`` fonksiyonu başarısız olur ve ``errno`` değişkeni ``EINVAL`` olarak set edilir. Örneğin Linux
   sistemlerinde uygun önceliğe sahip olmayan prosesler (*root* olmayan prosesler) ``mq_maxmsg`` değerini
   10'un yukarısına çıkartamamaktadır. Ancak uygun önceliğe sahip prosesler bu değeri 10'un yukarısında
   belirleyebilmektedir. POSIX standartları bu default limitler hakkında bir şey söylememiştir. Linux
   sistemlerinde sonraki paragraflarda açıklanacağı gibi bu limitler *proc* dosya sisteminden elde
   edilebilmektedir.

   ``mq_open`` fonksiyonu başarı durumunda yaratılan mesaj kuyruğunu temsil eden ``mqd_t`` türünden
   betimleyici değeriyle, başarısızlık durumunda -1 değeriyle geri dönmektedir. Fonksiyonun geri döndürdüğü
   *mesaj kuyruğu betimleyicisi (message queue descriptor)* diğer fonksiyonlarda bir handle değeri gibi
   kullanılmaktadır. Linux çekirdeği aslında mesaj kuyruklarını tamamen birer dosya gibi ele almaktadır. Yani
   ``mq_open`` fonksiyonu Linux sistemlerinde dosya betimleyici tablosunda bir betimleyici tahsis edip ona
   geri dönmektedir. Ancak POSIX standartları fonksiyonun geri dönüş değerini ``mqd_t`` türüyle temsil
   etmiştir. Bu durum değişik çekirdeklerde mesaj kuyruklarının dosya sisteminin dışında başka biçimlerde de
   gerçekleştirilebileceği anlamına gelmektedir. POSIX standartlarına göre ``mqd_t`` herhangi bir tür olarak
   (yapı da dahil olmak üzere) ``<mqueue.h>`` dosyasında typedef edilebilir.

   Örneğin:

   .. code-block:: c

      mqd_t mqdes;
      struct mq_attr attr;

      attr.mq_maxmsg = 10;
      attr.mq_msgsize = 32;

      if ((mqdes = mq_open(MSGQUEUE_NAME, O_WRONLY|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH, &attr)) == -1)
          exit_sys("mq_open");

   Örneğin:

   .. code-block:: c

      mqd_t mqdes;

      if ((mqdes = mq_open(MSGQUEUE_NAME, O_WRONLY|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH, NULL)) == -1)
          exit_sys("mq_open");

2) POSIX mesaj kuyruğuna mesaj yollamak için ``mq_send`` fonksiyonu kullanılmaktadır. Fonksiyonun prototipi şöyledir:

   .. code-block:: c

      #include <mqueue.h>

      int mq_send(mqd_t mqdes, const char *msg_ptr, size_t msg_len, unsigned msg_prio);

   Fonksiyonun birinci parametresi mesaj kuyruğunun betimleyicisini belirtir. Fonksiyonun ikinci parametresi
   mesajın bilgilerinin adresini almaktadır. Ancak bu parametrenin ``void`` bir adres olmadığına dikkat
   ediniz. Eğer mesaj başka türlere ilişkinse tür dönüştürmesinin yapılması gerekmektedir. Üçüncü parametre
   gönderilecek mesajın uzunluğunu, dördüncü parametre ise mesajın öncelik derecesini belirtmektedir. Bu
   öncelik derecesi ``>= 0`` bir değer olarak girilmelidir. POSIX mesaj kuyruklarında öncelik derecesi yüksek 
   olan mesajlar FIFO sırasına göre önce alınmaktadır. Bu mesaj kuyruklarının klasik Sistem V mesaj kuyruklarında
   olduğu gibi belli bir öncelik derecesine sahip mesajları alabilme yeteneği yoktur. Buradaki öncelik
   derecesinin ``<limits.h>`` içerisindeki ``MQ_PRIO_MAX`` değerinden küçük olması gerekmektedir.
   ``MQ_PRIO_MAX`` değeri ise işletim sistemlerini yazanlar tarafından belirlenmektedir. Ancak bu değer
   ``_POSIX_MQ_PRIO_MAX`` (32) değerinden düşük olamaz. Yani başka bir deyişle buradaki desteklenen değer
   32'den küçük olamamaktadır. (Mevcut Linux sistemlerinde bu değer 32768 biçimindedir.)

   Fonksiyon başarı durumunda ``0`` değerine, başarısızlık durumunda ``-1`` değerine geri döner ve ``errno`` 
   değişkeni uygun biçimde set edilir.

   ``mq_send`` fonksiyonu ile 0 uzunlukta mesaj gönderilebilmektedir. Ancak bu durumda fonksiyonun ikinci
   parametresine geçerli bir adresin geçilmesi gerekmektedir.

   POSIX mesaj kuyruklarının yukarıda da belirttiğimiz gibi belli limitleri vardır. Eğer mesaj kuyruğu dolarsa
   ``mq_send`` fonksiyonu blokeye yol açmaktadır. Ancak açış sırasında ``O_NONBLOCK`` bayrağı belirtilmişse
   ``mq_send`` fonksiyonu kuyruk doluysa blokeye yol açmaz, kuyruğa hiçbir şey yazmadan başarısızlıkla (``-1``
   değeriyle) geri döner ve ``errno`` ``EAGAIN`` değeri ile set edilir.

   Örneğin:

   .. code-block:: c

      for (int i = 0; i < 100; ++i) {
          if (mq_send(mqdes, (const char *)&i, sizeof(int), 0) == -1)
              exit_sys("mq_send");
      }

   Burada 0'dan 100'e kadar 100 tane ``int`` değer mesaj kuyruğuna mesaj olarak yazılmıştır.

   Mesaj kuyruklarının kendi içerisinde bir senkronizasyon da içerdiğine dikkat ediniz. Kuyruğa yazan taraf
   kuyruk dolarsa (Linux'taki default değerin 10 olduğunu anımsayınız) blokede beklemektedir. Ta ki diğer
   taraf kuyruktan mesajı alıp kuyrukta yer açana kadar.

3) POSIX mesaj kuyruklarından mesaj almak için ``mq_receive`` fonksiyonu kullanılmaktadır. Fonksiyonun
   prototipi şöyledir:

   .. code-block:: c

      #include <mqueue.h>

      ssize_t mq_receive(mqd_t mqdes, char *msg_ptr, size_t msg_len, unsigned *msg_prio);

   Fonksiyonun birinci parametresi ``mq_open`` fonksiyonundan elde edilen mesaj kuyruğu betimleyicisidir.
   İkinci parametre mesajın yerleştirileceği adresi belirtmektedir. Yine bu parametrenin ``void`` bir
   gösterici olmadığına ``char`` türden bir gösterici olduğuna dikkat ediniz. Yani ``char`` türünden farklı
   bir adres buraya geçilecekse tür dönüştürmesi uygulanmalıdır. Üçüncü parametre, ikinci parametredeki
   mesajın yerleştirileceği alanın uzunluğunu belirtir. Ancak dikkat edilmesi gereken nokta buradaki uzunluk
   değerinin mesaj kuyruğundaki ``mq_msgsize`` değerinden küçük olmaması gerektiğidir. Eğer bu parametreye
   girilen değer mesaj kuyruğuna ilişkin ``mq_msgsize`` değerinden küçük ise fonksiyon hemen başarısız
   olmaktadır. Bu durumda ``errno`` değişkeni ``EMSGSIZE`` değeri ile set edilmektedir. Peki bu değeri
   ``mq_receive`` fonksiyonunu uygulayacak programcı nasıl bilecektir? Eğer kuyruğu kendisi yaratmışsa ve
   yaratım sırasında ``mq_attr`` parametresiyle özellik belirtmişse programcı zaten bunu biliyor durumdadır.
   Ancak genellikle ``mq_receive`` fonksiyonunu kullanan programcılar bunu bilmezler. Çünkü genellikle kuyruk
   ``mq_receive`` yapan programcı tarafından yaratılmamıştır ya da kuyruk default özelliklerle yaratılmıştır.
   Bu durumda mecburen programcı ``mq_getattr`` fonksiyonu ile bu bilgiyi elde etmek zorunda kalır. Tabii bu
   işlem programın çalışma zamanında yapıldığına göre programcının mesajın yerleştirileceği alanı da
   ``malloc`` fonksiyonu ile dinamik bir biçimde tahsis etmesi gerekir. ``mq_receive`` fonksiyonunun son
   parametresi kuyruktan alınan mesajın öncelik derecesinin yerleştirileceği ``unsigned int`` türden nesnenin
   adresini almaktadır. Ancak bu parametre ``NULL`` adres biçiminde geçilebilir. Bu durumda fonksiyon mesajın
   öncelik derecesini yerleştirmez.

   Fonksiyon başarı durumunda kuyruktaki mesajın uzunluğu ile, başarısızlık durumunda ``-1`` ile geri dönmektedir
   ve ``errno`` değişkeni uygun biçimde set edilmektedir. Karşı taraf kuyruğa 0 uzunluklu mesaj bırakmışsa
   ``mq_receive`` fonksiyonu ``0`` ile geri dönebilmektedir. Ancak bu durumda yine tamponun yukarıda belirttiğimiz
   uzunlukta yaratılmış olması gerekmektedir.

   Örneğin:

   .. code-block:: c

      char buf[MAX_MSG_SIZE];
      ...
      if (mq_receive(mqdes, buf, MAX_MSG_SIZE, NULL) == -1)
              exit_sys("mq_receive");

   Burada biz mesajın önceliğini almak istemedik. Bu nedenle son parametreye ``NULL`` adres geçtik. Tampon
   uzunluğunu ``MAX_MSG_SIZE`` değeri ile temsil ettik. Aslında yukarıda da belirttiğimiz gibi ``mq_receive``
   uyguladığımız noktada bizim tampon uzunluğunu biliyor durumda olmamız gerekir.

   ``mq_receive`` fonksiyonu kuyrukta hiç mesaj yoksa blokesiz modda çalışılmıyorsa blokeye yol açmaktadır.
   Bloke mesaj kuyruğuna diğer tarafın (ya da tarafların) mesaj bırakmasıyla sonlanmaktadır.

4) Peki POSIX mesaj kuyruklarında mesaj haberleşmesi nasıl sonlandırılacaktır? Burada karşı taraf
   betimleyiciyi kapattığında diğer taraf bunu anlayamamaktadır. O halde haberleşmenin sonlanması için
   gönderen tarafın özel bir mesajı göndermesi ya da 0 uzunlukta bir mesajı göndermesi gerekir. Eğer 0
   uzunluklu mesaj gönderilirse alan tarafta ``mq_receive`` fonksiyonu 0 ile geri dönecek ve alan taraf
   haberleşmenin bittiğini anlayabilecektir.

5) POSIX mesaj kuyruğu ile işlemler bitince programcı mesaj kuyruğunu ``mq_close`` fonksiyonu ile
   kapatmalıdır. Fonksiyonun prototipi şöyledir:

   .. code-block:: c

      #include <mqueue.h>

      int mq_close(mqd_t mqdes);

   Fonksiyon parametre olarak mesaj kuyruğu betimleyicisini alır. Başarı durumunda 0 değerine, başarısızlık
   durumunda -1 değerine geri döner. Her şeyin doğru yapıldığına inanılıyorsa başarının kontrol edilmesine
   gerek yoktur.

   Tabii eğer programcı ``mq_close`` fonksiyonunu hiç kullanmazsa proses bittiğinde otomatik olarak kapatma
   işlemi yapılmaktadır.

6) POSIX mesaj kuyrukları ``mq_unlink`` fonksiyonu ile silinmektedir. Tabii yukarıda da belirttiğimiz gibi
   mesaj kuyruğu açıkça silinmezse reboot edilene kadar (kernel persistent) yaşamaya ve içerisindeki mesajları
   tutmaya devam etmektedir. Bir POSIX mesaj kuyruğu ``mq_unlink`` fonksiyonu ile silindiğinde halen mesaj
   kuyruğunu kullanan programlar varsa onlar kullanmaya devam ederler. Mesaj kuyruğu gerçek anlamda son mesaj
   kuyruğu betimleyicisi kapatıldığında yok edilmektedir. ``mq_unlink`` fonksiyonunun prototipi şöyledir:

   .. code-block:: c

      #include <mqueue.h>

      int mq_unlink(const char *name);

   Fonksiyon mesaj kuyruğunun ismini alır. Başarı durumunda 0 değerine, başarısızlık durumunda -1 değerine geri döner.

   Mesaj kuyruğunu, kuyruğu yaratan tarafın silmesi en normal durumdur. Ancak kuyruğu kimin yarattığı
   bilinmiyorsa taraflardan biri kuyruğu silebilir. Gönderen taraf az mesaj gönderip kuyruğu silerse
   gönderilenleri karşı taraf alamayabilir. Bu durumda alan tarafın kuyruğu silmesi daha uygun olur.

.. code-block:: c
   :caption: posix-msg-prog1.c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <mqueue.h>

   #define MSGQUEUE_NAME        "/test_queue"

   void exit_sys(const char *msg);

   int main(void)
   {
       mqd_t mqdes;
       struct mq_attr attr;

       attr.mq_maxmsg = 10;
       attr.mq_msgsize = sizeof(int);

       if ((mqdes = mq_open(MSGQUEUE_NAME, O_WRONLY|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH, &attr)) == -1)
           exit_sys("mq_open");

       for (int i = 0; i < 100; ++i) {
           if (mq_send(mqdes, (const char *)&i, sizeof(int), 0) == -1)
               exit_sys("mq_send");
       }

       mq_close(mqdes);

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

.. code-block:: c
   :caption: posix-msg-prog2.c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <mqueue.h>

   #define MSGQUEUE_NAME        "/test_queue"

   void exit_sys(const char *msg);

   int main(void)
   {
       mqd_t mqdes;
       char buf[32];
       int val;

       if ((mqdes = mq_open(MSGQUEUE_NAME, O_RDONLY)) == -1)
           exit_sys("mq_open");

       for (;;) {
           if (mq_receive(mqdes, buf, 32, NULL) == -1)
               exit_sys("mq_receive");
           val = *(const int *)buf;
           printf("%d ", val);
           fflush(stdout);
           if (val == 99)
               break;
       }
       printf("\n");

       mq_close(mqdes);

       if (mq_unlink(MSGQUEUE_NAME) == -1)
           exit_sys("mq_unlink");

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

0 Uzunluklu Mesajla Haberleşmenin Sonlandırılması
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Yukarıdaki programı 0 uzunluklu mesaj ile iletişimi sonlandıracak biçimde yeniden yazalım.

.. code-block:: c
   :caption: posix-msg-prog1.c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <mqueue.h>

   #define MSGQUEUE_NAME        "/test_queue"

   void exit_sys(const char *msg);

   int main(void)
   {
       mqd_t mqdes;
       struct mq_attr attr;

       attr.mq_maxmsg = 10;
       attr.mq_msgsize = sizeof(int);

       if ((mqdes = mq_open(MSGQUEUE_NAME, O_WRONLY|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH, &attr)) == -1)
           exit_sys("mq_open");

       for (int i = 0; i < 100; ++i) {
           if (mq_send(mqdes, (const char *)&i, sizeof(int), 0) == -1)
               exit_sys("mq_send");
       }

       if (mq_send(mqdes, "", 0, 0) == -1)
           exit_sys("mq_send");

       mq_close(mqdes);

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

.. code-block:: c
   :caption: posix-msg-prog2.c

   #include <stdio.h>
   #include <stdlib.h>
   #include <sys/stat.h>
   #include <mqueue.h>

   #define MSGQUEUE_NAME        "/test_queue"

   void exit_sys(const char *msg);

   int main(void)
   {
       mqd_t mqdes;
       int val;
       struct mq_attr attr;
       ssize_t result;

       attr.mq_maxmsg = 10;
       attr.mq_msgsize = sizeof(int);

       if ((mqdes = mq_open(MSGQUEUE_NAME, O_RDONLY|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH, &attr)) == -1)
           exit_sys("mq_open");

       for (;;) {
           if ((result = mq_receive(mqdes, (char *)&val, sizeof(int), NULL)) == -1)
               exit_sys("mq_receive");
           if (result == 0)
               break;
           printf("%d ", val);
       }
       printf("\n");

       mq_close(mqdes);

       if (mq_unlink(MSGQUEUE_NAME) == -1)
           exit_sys("mq_unlink");

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

mq_getattr Fonksiyonu
---------------------

Peki mesajı alan taraf tutacağı tamponun büyüklüğünü nasıl anlayacaktır? Çünkü oluşturulması gereken tampon
mesaj kuyruğu yaratılırken kullanılan ``struct mq_attr`` yapısının içerisinde belirtilmektedir. Anımsanacağı
gibi mesaj kuyruğu yaratılırken ``mq_open`` fonksiyonunda ``mq_attr`` parametresi ``NULL`` geçilirse mesaj
kuyruğundaki mesaj uzunlukları için default değer alınmaktadır. Her ne kadar Linux sistemlerinde şu anda bu
default değer 8192 ise de başka sistemlerde ve Linux'ta ileride bunun böyle olacağının bir garantisi yoktur.
Yukarıdaki örnekte olduğu gibi mesaj kuyruğu yaratılırken bu değer programcı tarafından belirleniyorsa zaten
bu değer bilinmektedir. Ancak ``mq_open`` fonksiyonunda özellik parametresi ``NULL`` geçilebilir. Ya da mesajı
okuyacak taraf bunu bilmeyebilir. Bu durumda ``mq_getattr`` fonksiyonu ile mesaj kuyruğunun özelliklerinin
alınması ve tamponun dinamik bir biçimde orada belirtilen ``mq_msgsize`` değeri kadar oluşturulması gerekir.

``mq_getattr`` fonksiyonu mesaj kuyruğunun özellik bilgisini almak için kullanılır. Fonksiyonun prototipi şöyledir:

.. code-block:: c

   #include <mqueue.h>

   int mq_getattr(mqd_t mqdes, struct mq_attr *attr);

Fonksiyonun birinci parametresi ``mq_open`` fonksiyonu ile elde edilen mesaj kuyruğu betimleyicisidir. İkinci
parametresi ise mesaj kuyruğu özelliklerinin yerleştirileceği ``mq_attr`` yapısının adresini almaktadır.

Fonksiyon başarı durumunda ``0``, başarısızlık durumunda ``-1`` değerine geri dönmektedir.

Örneğin:

.. code-block:: c

   struct mq_attr attr;
   ssize_t result;

   if ((mqdes = mq_open(MSGQUEUE_NAME, O_RDONLY)) == -1)
       exit_sys("mq_open");

   if (mq_getattr(mqdes, &attr) == -1)
       exit_sys("mq_getattr");

   printf("Flags: %ld\n", attr.mq_flags);
   printf("Max msg in  queue: %ld\n", attr.mq_maxmsg);
   printf("Max message size: %ld\n", attr.mq_msgsize);
   printf("Current number of messages: %ld\n", attr.mq_curmsgs);

POSIX Mesaj Kuyrukları (Devam) ve Sistem V Paylaşılan Bellek Alanları
=====================================================================

mq_setattr Fonksiyonu
---------------------

Mesaj kuyruğu yaratıldıktan sonra mesaj kuyruğunun özellikleri ``mq_setattr`` fonksiyonu ile değiştirilebilir.
Fonksiyonun prototipi şöyledir:

.. code-block:: c

   #include <mqueue.h>

   int mq_setattr(mqd_t mqdes, struct mq_attr *newattr, struct mq_attr *oldattr);

Fonksiyonun birinci parametresi mesaj kuyruğu betimleyicisini belirtir. İkinci parametre yeni özelliklerin
bulunduğu ``mq_attr`` yapı nesnesinin adresini, üçüncü parametre ise değiştirilmeden önceki mesaj kuyruğu
özelliklerinin yerleştirileceği yapı nesnesinin adresini almaktadır. Bu parametre ``NULL`` adres olarak
geçilebilir. Fonksiyon başarı durumunda 0 değerine, başarısızlık durumunda -1 değerine geri dönmektedir.
``mq_setattr`` fonksiyonu ile ``mq_attr`` yapısının yalnızca ``flags`` parametresi dikkate alınmaktadır.
Dolayısıyla değiştirilebilecek tek özellik aslında ``O_NONBLOCK`` bayrağıdır. Yapının diğer elemanları,
fonksiyon tarafından dikkate alınmamaktadır. (Mesaj kuyruğu yaratıldıktan sonra maksimum mesaj sayısının ya da
mesaj uzunluklarının değiştirilmesi sorunlu bir işlemdir.)

Öncelikli Mesaj Örneği
~~~~~~~~~~~~~~~~~~~~~~

Aşağıdaki örnekte *posix-msg-prio-prog1* programı ``stdin`` dosyasından mesajı ve mesajın öncelik değerini
alarak mesaj kuyruğuna yazmaktadır. *posix-msg-prio-prog2* programı da mesaj kuyruğundan bu bilgileri alarak
``stdout`` dosyasına yazdırmaktadır. Burada öncelikteki yüksek değerlerin yüksek öncelik belirttiğine dikkat
ediniz. Halbuki klasik Sistem V mesaj kuyruklarında yüksek değerler düşük öncelik belirtmektedir. Bu
programları çalıştırırken öncelik testini yapabilmek için önce *posix-msg-prio-prog1* programını çalıştırıp
kuyruğa çeşitli önceliklerde mesajlar gönderiniz. Sonra *posix-msg-prio-prog2* programını çalıştırıp durumu
gözleyiniz. Örneğimizde programlarda mesaj kuyruğu default değerlerle yaratılmıştır. Maksimum mesaj uzunluğu
iki programda da ``mq_getattr`` fonksiyonu ile elde edilmiştir.

.. code-block:: c
   :caption: posix-msg-prio-prog1.c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <mqueue.h>

   #define MSGQUEUE_NAME        "/my_message_queue"

   void clear_stdin(void);
   void exit_sys(const char *msg);

   int main(void)
   {
       mqd_t mqdes;
       struct mq_attr attr;
       char *buf;
       char *str;
       int prio;

       if ((mqdes = mq_open(MSGQUEUE_NAME, O_WRONLY|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH, NULL)) == -1)
           exit_sys("mq_open");

       if (mq_getattr(mqdes, &attr) == -1)
           exit_sys("mq_getattr");

       if ((buf = malloc(attr.mq_msgsize)) == NULL) {
           fprintf(stderr, "cannot allocate memory!...\n");
           exit(EXIT_FAILURE);
       }

       for (;;) {
           printf("Message text:");
           fflush(stdout);

           if (fgets(buf, attr.mq_msgsize, stdin) == NULL)
               continue;
           if ((str = strchr(buf, '\n')) != NULL)
               *str = '\0';

           printf("Priority:");
           fflush(stdout);
           scanf("%d", &prio);
           clear_stdin();

           if (mq_send(mqdes, buf, strlen(buf), prio) == -1)
               exit_sys("mq_send");

           if (!strcmp(buf, "quit"))
               break;
       }

       mq_close(mqdes);
       free(buf);

       return 0;
   }

   void clear_stdin(void)
   {
       int ch;
       while ((ch = getchar() != '\n') && ch != EOF)
           ;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

.. code-block:: c
   :caption: posix-msg-prio-prog.c

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>
   #include <sys/stat.h>
   #include <mqueue.h>

   #define MSGQUEUE_NAME        "/my_message_queue"

   void exit_sys(const char *msg);

   int main(void)
   {
       mqd_t mqdes;
       struct mq_attr attr;
       char *buf;
       unsigned  prio;
       ssize_t result;

       if ((mqdes = mq_open(MSGQUEUE_NAME, O_RDONLY)) == -1)
           exit_sys("mq_open");

       if (mq_getattr(mqdes, &attr) == -1)
           exit_sys("mq_getattr");

       if ((buf = malloc(attr.mq_msgsize + 1)) == NULL) {
           fprintf(stderr, "cannot allocate memory!...\n");
           exit(EXIT_FAILURE);
       }

       for (;;) {
           if ((result = mq_receive(mqdes, buf, attr.mq_msgsize, &prio)) == -1)
               exit_sys("mq_receive");
           buf[result] = '\0';

           if (!strcmp(buf, "quit"))
               break;

           printf("Message: %s, Priority: %u\n", buf, prio);
       }
       printf("\n");

       free(buf);
       mq_close(mqdes);

       if (mq_unlink(MSGQUEUE_NAME) == -1)
           exit_sys("mq_unlink");

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

Zaman Aşımlı Gönderme ve Alma
-----------------------------

``mq_send`` ve ``mq_receive`` fonksiyonlarının *zaman aşımlı (timeout)* versiyonları da vardır. Bu zaman
aşımlı versiyonları kuyruk doluyken ya da boşken blokeyi belirlenen zaman çerçevesinde oluşturur. Eğer bloke
daha uzun sürerse zaman aşımından dolayı bu fonksiyonlar başarısızlıkla geri döner ve ``errno`` değişkeni
``ETIMEDOUT`` ile set edilir. Fonksiyonların prototipleri şöyledir:

.. code-block:: c

   #include <time.h>
   #include <mqueue.h>

   int mq_timedsend(mqd_t mqdes, const char *msg_ptr, size_t msg_len,
           unsigned int msg_prio, const struct timespec *abs_timeout);

   ssize_t mq_timedreceive(mqd_t mqdes, char *restrict msg_ptr, size_t msg_len,
               unsigned int *msg_prio, const struct timespec *abs_timeout);

Bu fonksiyonların ``mq_send`` ve ``mq_receive`` fonksiyonlarından tek farkı zaman aşımına ilişkin bir
parametreye sahip olmasıdır. Zaman aşımı ``<time.h>`` içerisinde tanımlanmış olan ``timespec`` yapısıyla ifade
edilmektedir:

.. code-block:: c

   struct timespec {
       time_t tv_sec;          /* seconds */
       long tv_nsec;           /* nanoseconds */
   };

Bu yapının amacı *01/01/1970'ten geçen saniye sayısını nanosaniye mertebesinde detaylandırmaktır*. Ancak
fonksiyonlardaki zaman aşımı değerleri göreli değil mutlaktır. Örneğin biz zaman aşımını 10 saniye tutacaksak
buraya şimdiden 10 saniye sonraki ``timespec`` değerini girmeliyiz. Bunun için önce ``clock_gettime``
fonksiyonu ile şimdiki zamana ilişkin ``timespec`` değeri elde edilip, sonra o değere belli bir değer toplanıp
zaman aşımı göreli biçimde oluşturulabilir. ``clock_gettime`` fonksiyonu aynı zamanda standart bir C
fonksiyonudur. Bu fonksiyondaki saat türünün ``CLOCK_REALTIME`` alınması uygun olur. ``clock_gettime``
fonksiyonunun prototipi şöyledir:

.. code-block:: c

   #include <time.h>

   int clock_gettime(clockid_t clock_id, struct timespec *tp);

Fonksiyonun birinci parametresi saatin türünü, ikinci parametresi zaman bilgisinin yerleştirileceği yapı
nesnesinin adresini almaktadır. Örneğin:

.. code-block:: c

   if (clock_gettime(CLOCK_REALTIME, &ts) == -1)
       exit_sys("clock_gettime");

   ts.tv_sec += 10;

   if (mq_timedreceive(mqdes, buf, 8192, NULL, &ts) == -1)
       if (errno == ETIMEDOUT) {
           /* timeout oluştu başka şeyler yap */
       }

Burada ``mq_timedreceive`` fonksiyonu ile 10 saniye kadar blokede beklenebilir. Ancak zaman aşımı dolduğunda
bloke ortadan kalkacaktır. Fonksiyon, başarısızlıkla geri dönecek ve ``errno`` ``ETIMEDOUT`` özel değeri ile
set edilecektir. Böylece programcı arka planda başka şeyler yapabilecektir. Bu zaman aşımlı işlemleri,
blokesiz işlemlerle karıştırmayınız. Blokesiz işlemlerde bloke hiç oluşmamaktadır. Halbuki zaman aşımlı
işlemlerde bloke oluşur ancak en fazla belirlenen zaman aşımı kadar bloke sürer. Zaman aşımlı işlemlerde zaten
zaman aşımı geçmişse ve kuyruk dolu ya da boşsa fonksiyon hemen başarısız olmaktadır. Fonksiyonlar zaman
aşımına kuyruk doluysa ya da boşsa bakmaktadır. Eğer kuyruk blokesiz modda açılmışsa zaman aşımlı
fonksiyonların zaman aşımlı olmayanlardan davranış olarak bir farkı kalmaz.

Aşağıdaki örnekte bir mesaj kuyruğu okuma amaçlı yaratılmış sonra ``mq_timedreceive`` fonksiyonu ile şimdiki
zamandan 10 saniye kadar blokeli beklenmiştir. Bu programı çalıştırdığınızda 10 saniye sonra *timeout*
yazısının basıldığını göreceksiniz.

.. code-block:: c

   #include <stdio.h>
   #include <stdlib.h>
   #include <errno.h>
   #include <sys/stat.h>
   #include <time.h>
   #include <mqueue.h>

   #define MSGQUEUE_NAME        "/test_queue"

   void exit_sys(const char *msg);

   int main(void)
   {
       mqd_t mqdes;
       struct mq_attr attr;
       struct timespec ts;
       char buf[8192];

       if ((mqdes = mq_open(MSGQUEUE_NAME, O_RDONLY|O_CREAT, S_IRUSR|S_IWUSR|S_IRGRP|S_IROTH, NULL)) == -1)
           exit_sys("mq_open");

       if (clock_gettime(CLOCK_REALTIME, &ts) == -1)
           exit_sys("clock_gettime");

       ts.tv_sec += 10;

       if (mq_timedreceive(mqdes, buf, 8192, NULL, &ts) == -1)
           if (errno == ETIMEDOUT)
               printf("timedout\n");
           else
               exit_sys("mq_timedreceive");

       mq_close(mqdes);

       if (mq_unlink(MSGQUEUE_NAME) == -1)
           exit_sys("mq_unlink");

       return 0;
   }

   void exit_sys(const char *msg)
   {
       perror(msg);
       exit(EXIT_FAILURE);
   }

POSIX Mesaj Kuyruklarının Dosya Sistemi Olarak Mount Edilmesi
-------------------------------------------------------------

Bazı UNIX türevi sistemlerde POSIX mesaj kuyrukları özel bir dosya sistemi biçiminde mount edilebilmektedir.
Örneğin Linux sistemlerinde mesaj kuyruklarına ilişkin dosya sistemi ``/dev/mqueue`` dizini üzerinde mount
edilmiştir. Yani biz ``/dev/mqueue`` dizinine geçtiğimizde *ls* komutuyla o anda yaşamakta olan tüm POSIX
mesaj kuyruklarını görüntüleyebiliriz. İstersek *rm* komutuyla onları silebiliriz. Örneğin:

.. code-block:: console

   $ /dev/mqueue$ ls -l
   toplam 0
   -rw-r--r-- 1 kaan kaan 80 Nis  8 11:25 my_message_queue

Linux dağıtımları genellikle açılış sırasında bu dosya sistemini otomatik mount etmektedir. Ancak sistem
yöneticisi isterse ``/dev/mqueue`` dizinini unmount edebilir. Örneğin:

.. code-block:: console

   $ sudo unmount /dev/mqueue

Ya da sistem yöneticisi isterse bu dosya sistemini başka bir yere de mount edebilir. Örneğin:

.. code-block:: console

   $ mkdir posix-mqueue
   $ sudo mount -t mqueue somename posix-mqueue

Burada *somename* mount noktalarını görüntülerken kullanılacak bir isimdir. Mesaj kuyrukları bu biçimde mount
edilirken dizinin *sticky* biti set edilmektedir. Böylece anımsayacağınız gibi bu dizinin birisi sahibi olsa
da ancak oradaki dosyaları silebilmek için kişinin dosyanın sahibi olması ya da uygun önceliğe sahip olması
gerekmektedir. Buradaki dizini şöyle unmount edebilirsiniz:

.. code-block:: console

   $ sudo umount posix-mqueue

POSIX Mesaj Kuyruğu Limitleri
-----------------------------

Anımsanacağı gibi mesaj kuyrukları için iki önemli limit vardı: Bir mesaj kuyruğuna yazılabilecek maksimum
mesajların sayısı (Linux'ta default 10 demiştik) ve mesaj kuyruğundaki bir mesajın maksimum uzunluğu (Linux'ta
default 8192 demiştik). Peki bunların default değerleri nereden gelmektedir? POSIX standartları bu konuda bir
şey söylememektedir. Ancak Linux sistemlerinde bu değerler ``/proc/sys/fs/mqueue`` dizini içerisinde çeşitli
dosyalar tarafından temsil edilmiştir. Buradaki dosyaların ve içerisindeki değerlerin anlamları şöyledir:

``msg_default``: Bu değer, ``mq_open`` ile mesaj kuyruğu yaratılırken fonksiyonun özellik parametresi ``NULL``
geçildiğinde yaratılacak kuyruğa en fazla yerleştirilecek mesaj sayısını belirtmektedir. Bu dosyanın içini
*cat* komutu ile yazdırırsak güncel Linux sistemlerinde 10 değerini görürüz.

``msg_max``: Bu dosya, ``mq_open`` ile özellik girilerek mesaj kuyruğu yaratıldığında ``mq_attr`` yapısının
``mq_maxmsg`` elemanına yerleştirilecek maksimum değeri belirtmektedir. Linux sistemlerinde şimdilik bu
dosyanın içerisinde 10 yazmaktadır. Yani biz mesaj kuyruğunu yaratırken 10'dan daha fazla mesajı tutabilecek
biçimde yaratamayız.

``msgsize_default``: Bu dosya, ``mq_open`` ile mesaj kuyruğu yaratılırken özellik parametresine ``NULL``
geçildiğinde kuyruğa yazılabilecek maksimum mesaj uzunluğunu belirtmektedir. Bu değerin zaten daha önce 8192
olduğunu belirtmiştik. O halde, bu dosyanın içeriğini yazdırırsak 8192 değerini görürüz.

``msgsize_max``: Bu dosyada da mesaj kuyruğunu yaratırken özellik bilgisinde ``mq_attr`` yapısının
``mq_msgsize`` elemanına yerleştirilebilecek maksimum değer bulunmaktadır. Bu dosya yazdırılırsa 8192 değeri
görülmektedir. Yani biz kuyruktaki mesajların uzunluğunu bu değerin yukarısına çekemeyiz.

``queues_max``: Bu değer, sistem genelinde yaratılabilecek mesaj kuyruklarının toplam sayısını belirtmektedir.

Uygun önceliğe sahip prosesler yukarıdaki limitlerden etkilenmezler. Ayrıca, buradaki değerler *proc* dosya
sisteminden bu dosyalara yazma yapılarak değiştirilebilmektedir. Örneğin:

.. code-block:: console

   $ sudo echo 20 | sudo tee /proc/sys/fs/mqueue/msg_max

Buradaki değerlerin ayrı bir tavan limiti de vardır. Örneğin ``msg_max`` değerinin tavan değeri çekirdeğin 3.5
ve sonrasındaki versiyonlarında 65536 (64K = 2^16)'dır. Yine örneğin ``msgsize_max`` değerinin de tavan değeri
çekirdeğin 3.5 ve sonrasındaki versiyonlarında 16,777,216 (16 MB = 2^24) biçimindedir. Uygun önceliğe sahip
prosesler ``/proc/sys/fs/mqueue`` içerisindeki limitlere takılmasalar da bu tavan limitlerine takılabilirler.
Ayrıca belli bir kullanıcının maksimum kullanacağı mesaj kuyrukları için byte düzeyinde bir limit de vardır.
Güncel çekirdeklerde bu limit 819200 byte'tır. Yani belli bir kullanıcı *toplam mesaj kuyruklarının sayısı \*
bir mesajdaki maksimum byte sayısını* bu değerin yukarısında set edemez. Bu konudaki detaylar için
``mq_overview(7)`` *man sayfasına* başvurabilirsiniz. Aşağıda güncel Linux çekirdeklerindeki POSIX mesaj
kuyruğu limitlerini bir tablo halinde veriyoruz:

.. list-table:: POSIX mesaj kuyruğu limitleri
   :header-rows: 1
   :widths: 30 20 20 30
   :align: center

   * - Parametre
     - Default
     - Alt sınır
     - Üst sınır
   * - ``queues_max``
     - 256
     - 0
     - ``INT_MAX``
   * - ``msg_max``
     - 10
     - 1
     - 65536
   * - ``msgsize_max``
     - 8192
     - 128
     - 16 MB = 16777216
   * - ``msg_default``
     - 10
     - 1
     - 64K = 65536
   * - ``msgsize_default``
     - 8192
     - 128
     - 16 MB = 16777216
   * - ``RLIMIT_MSGQUEUE``
     - 819200
     - 0
     - ``RLIM_INFINITY``
   * - ``_SC_MQ_PRIO_MAX``
     - 32768
     - \-
     - \-

Uygun önceliğe sahip prosesler (örneğin *root* prosesler) için sınır kontrolleri şöyledir:

.. list-table:: Uygun önceliğe sahip prosesler için sınır kontrolleri
   :header-rows: 1
   :widths: 24 24 32 20
   :align: center

   * - Limit
     - Uygun Önceliğe Sahip Prosesler
     - Tavan
     - Hata
   * - ``queues_max``
     - atlanır
     - yok
     - ``ENOSPC``
   * - ``msg_max``
     - atlanır
     - ``HARD_MSGMAX`` (64K = 65536)
     - ``EINVAL``
   * - ``msgsize_max``
     - atlanır
     - ``HARD_MSGSIZEMAX`` (16 MB = 16777216)
     - ``EINVAL``
   * - ``RLIMIT_MSGQUEUE``
     - atlanmaz
     - soft limit
     - ``EMFILE``
   * - ``MQ_PRIO_MAX``
     - atlanmaz
     - 32767
     - ``EINVAL``

Sistem V ve POSIX Mesaj Kuyruklarının Karşılaştırılması
-------------------------------------------------------

Klasik Sistem V mesaj kuyrukları ile POSIX mesaj kuyruklarını avantaj/dezavantaj bakımından şöyle karşılaştırabiliriz:

- POSIX mesaj kuyrukları isimlendirme bakımından daha kullanışlı bir arayüz sunmaktadır.

- Klasik Sistem V (XSI) mesaj kuyrukları daha taşınabilirdir. Ancak POSIX mesaj kuyrukları da artık büyük
  ölçüde taşınabilir hale gelmiştir.

- POSIX mesaj kuyrukları dosyalara daha çok benzemektedir.

- Klasik Sistem V (XSI) mesaj kuyruklarında belli bir önceliğe ilişkin mesajlar alınabilmektedir. POSIX mesaj
  kuyruklarında bu yapılamamaktadır.

- POSIX mesaj kuyrukları silindiğinde onu kullanan prosesler mesaj kuyruğunu kullanmaya devam ederler. Ancak
  klasik Sistem V (XSI) mesaj kuyruklarında mesaj kuyruğu silindiğinde onu kullanan prosesler artık mesaj
  kuyruğunu kullanamaz hale gelirler.

- Linux sistemlerinde POSIX mesaj kuyrukları dosya sistemi gibi mount edilebilmektedir. Dolayısıyla silme
  işlemi komut satırında dosya siler gibi yapılabilmektedir.

- Her iki mesaj kuyruğu da silinene kadar ya da sistem reboot edilene kadar yaşamaktadır.