=============================
**Proseslerarası Haberleşme**
=============================

İşletim sistemleri dünyasında bir prosesin başka bir prosese bilgi göndermesi ve başka bir prosesten bilgi almasına
*proseslerarası haberleşme (interprocess communication (IPC))* denilmektedir. Burada bilgi gönderip almadan
kastettiğimiz şey bir grup byte'ın gönderilip alınmasıdır.

Proseslerarası haberleşmenin en bariz örneği *istemci-sunucu (client-server)* modelidir. Bu modelde istemci program
sunucu programa bir istek gönderir. Sunucu program da bu isteği yerine getirip sonuçları istemci programa iletir.
Benzer biçimde *dağıtık sistemlerde (de distributed systems)* esas olarak proseslerarası haberleşme mekanizmaları
kullanılmaktadır.

Proseslerarası haberleşme mekanizmaları iki bölümde ele alınıp incelenmektedir:

| **1.** Aynı makinenin prosesleri arasında haberleşme
| **2.** Farklı makinelerin prosesleri arasında haberleşme

Aynı makinenin prosesleri arasında haberleşme işletim sisteminin sağladığı özel yöntemlerle gerçekleştirilmektedir.
Farklı makinelerin prosesleri arasında haberleşme için ortak uyulması gereken bazı kuralların belirlenmiş olması
gerekir. Bu ortak kurallara *protokol (protocol)* denilmektedir. Farklı makinelerin prosesleri arasında haberleşme
için çeşitli protokol aileleri oluşturulmuştur. Ancak bunlardan en yaygın kullanılanı *IP (Internet Protocol)*
protokol ailesidir. Biz kitabımızda sıra bakımından önce aynı makinenin prosesleri arasındaki haberleşme yöntemlerini inceleyeceğiz,
daha sonra başka bir bölümde farklı makinelerin prosesleri arasındaki haberleşme yöntemleri üzerinde duracağız. O
bölümde IP protokol ailesini ve TCP/UDP haberleşmelerini ayrıntılı bir biçimde ele alacağız.

Proseslerarası haberleşme sürecinin iki temel unsuru vardır. Birincisi iki prosesin haberleşeceği bir ortamın
oluşturulmasıdır. İkincisi ise bu ortamın senkronize bir biçimde kullanılmasıdır. Yani proseslerarası
haberleşme bir senkronizasyon sağlanarak gerçekleştirilmelidir. Ancak biz izleyen bölümlerde bu sürecin 
senkronizasyon kısmı üzerinde durmayacağız. Senkronizasyon işlemlerini thread'lerin anlatıldığı bölümde ele alacağız.

Aynı Makinenin Prosesleri Arasındaki Haberleşmeler
==================================================

Aynı makinenin prosesleri arasındaki haberleşmeler işletim sistemine bağlı bir biçimde, yani işletim sistemine
özgü bir biçimde yürütülmektedir. Ancak aynı makinenin prosesleri arasındaki haberleşmeler için işletim
sistemlerinde birbirine benzer yöntemler kullanılmaktadır. Örneğin *boru (pipe)* haberleşmesi UNIX/Linux 
sistemleriyle Windows sistemleri arasında benzer biçimde yürütülmektedir. *Paylaşılan bellek
alanları (shared memory)* denilen haberleşme yöntemi de yine UNIX/Linux sistemleriyle Windows sistemlerinde
benzer biçimde uygulanmaktadır. Ancak bazı işletim sistemlerinde o sisteme özgü özel yöntemler de
bulunabilmektedir. Tabii biz kitabımızda UNIX/Linux sistemlerindeki proseslerarası haberleşme yöntemleri
üzerinde duracağız.

Proseslerarası haberleşme için İngilizce yaygın biçimde *IPC* kısaltması kullanılmaktadır. Biz de kitabımızda 
bazen bu kısaltmayı kullanacağız. 

UNIX/Linux dünyasında aynı makinenin prosesleri arasında haberleşmeler için dört temel IPC mekanizması kullanılmaktadır:

- **Borular (Pipes)**
- **Mesaj Kuyrukları (Message Queues)**
- **Paylaşılan Bellek Alanları (Mhared Memory)**
- **Semaphore'lar (Semaphores)**

Kitabımızın bu bölümü izleyen bölümlerinde UNIX/Linux sistemlerinde aynı makinenin prosesleri arasındaki haberleşme yöntemlrini 
tek tek ele açıklayacağız. Önce boruları, sonra mesaj kutruklarını, sonra da paylaşılan bellek alanlarını inceleyeceğiz. 

Sisten V (XSI) ve POSIX IPC Fonksiyonları
-----------------------------------------

UNIX/Linux dünyasında *IPC fonksiyonları* denildiğinde geleneksel olarak *mesaj kuyrukları*, *paylaşılan bellek alanları*,  
ve *semaphore'lar* anlaşılmaktadır. *IPC fonksiyonları* yerine *IPC nesneleri* terimi de kullanılabilmektedir. Borular 
IPC mekanizması oluşturdukları halde UNIX/Linux dünyasında IPC fonksiyonları denildiğinde borular anlaşılmamaktadır. 
Semaphore'lar senkronizasyon konusu ile ilgilidir. Ancak bir anlamda IPC mekanizması ile de ilişkilidir. Biz semaphore'ları 
thread'lerin anlatıldığı bölümde ele alacağız.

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

Stream Tabanlı ve Paket Tabanlı Haberleşme Modelleri
====================================================

Haberleşmeler biçimsel olarak *stream tabanlı* ve *paket tabanlı* olmak üzere ikiye ayrılmaktadır. Stream 
tabanlı haberleşme hakkında açıklamalar yapmıştık. Stream tabanlı haberleşme denildiğinde yazan tarafın tek bir hamlede 
(örneğin tek bir ``write`` ile) yazdığını okuyan tarafın tek hamlede (tek bir read ile) okumasının zorunlu olmadığı kastediliyordu. 
Örneğin bir proses tek hamlede haberleşme kanalına ``100`` byte göndermiş olabilir. Stream tabanlı haberleşmede okuma yapan 
taraf bu ``100`` byte'ı tek hamlede değil birden fazla okuma yaparak elde edebilir. Yani stream tabanlı haberleşmede okuyan 
taraf haberleşme kanalından istediği kadar byte okuyabilmektedir. 

Paket tabanlı haberleşmelerde ise gönderen taraf bir grup byte'ı paket adı altında tek hamlede gönderir. Okuyan 
taraf bunu tek hamlede okumak zorundadır. Örneğin yazan taraf paket adı altında haberleşme kanalına ``100`` byte göndermiş 
olabilir. Bu ``100`` byte'lık paketi diğer taraf parça parça okuyamaz. Tek hamlede okumak zorundadır. Yani okuyan taraf 
bu paketi ya okumaz ya da okursa hepsini okur. Paket tabanlı haberleşmedeki byte topluluklarını anlatan paket terimi 
yerine bağlama göre *datagram* ya da *mesaj* terimleri de kullanılabilmektedir.

Boru haberleşmesi stream tabanlı haberleşmeye tipik bir örnektir. Biz boruya ``100`` byte yazdığımızda okuyan taraf bu 
``100`` byte'ı tek hamlede okumak zorunda değildir. Örneğin bunu ``10``'ar byte ``10``'ar byte okuyabilir. Oysa mesaj 
kuyruklarında kuyruğa yazan taraf *mesaj* adı altında bir grup byte'ı bir paket olarak yazar. Okuyan taraf da bunu 
paket olarak tek hamlede okur. Mesaj kuyrukları paket tabanlı bir proseslerarası haberleşme yöntemidir. Mesaj kuyrukları 
adeta boru haberleşmesinin paket tabanlı bir biçimi gibidir. 

IP protokol ailesinde TCP denilen aktarım (transport) katmanı protokolü stream tabanlıdır. Yani TCP
haberleşmesi boru haberleşmesine benzemektedir. Bu protokol ailesindeki UDP protokolü ise paket tabanlıdır.
IP Protokol ailesinde *paket* terimi yerine *datagram* terimi kullanılmaktadır. 