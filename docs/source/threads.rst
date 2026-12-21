================
Thread İşlemleri
================

Kştabımızın bu bölümünde thread'ler konusu ele ala alacağız. Biz daha önce zaman paylaşımlı çalışma modeli
hakkında kavramsal bilgiler vermiştik. Orada thread kavramından bahsetmiştik. Bu bölümde UNIX/Linux
sistemlerinde thread'ler işlemleri üzerinde duracağız.

Daha önce de belirttiğimiz gibi Thread'ler 90'lı yıllarda işletim sistemlerine sokulmuştur. Microsoft'un
thread'li ilk işletim sistemi Windows NT (1993) ve sonra da Windows 95 (1995) sistemleridir. UNIX/Linux
dünyasına da thread'ler ilk kez 90'lı yıllarla sokulmuştur. Yani thread'ler üzerinde denemeler daha önce
yapılmış olsa da 90'lı yılların başlarında işletim sistemlerine sokulmuş durumdadır. Bugün pek çok programlama
dili ve framework kendi içerisinde thread'leri barındıran kütüphanelere sahiptir. Hatta yeni dillerin bazıları
artık thread'leri anahtar sözcüklerle dilin sentaksına bile dahil etmektedir. Örneğin C++ Programlama Dili'ne
2011 versiyonuyla (C++11) bir thread kütüphanesi eklenmiştir. Benzer biçimde .NET ilk sürümlerinde (2002) bile 
framework bir thread kütüphanesine sahipti. Java'da thread'lerle işlem yapan sınıflar da bulunuyordu. Microsoft'un 
MFC Framework'ü gibi, yaygın kullanılan Qt Framework'ü gibi pek çok framework kendi içerisinde bir thread kütüphanesi 
barındırmaktadır. Tabii thread işlemleri bir dilin ya da bir framework'ün kontrolü altında olan işlemler değildir. 
Doğrudan işletim sisteminin kontrolü altında olan işlemlerdir. Dolayısıyla programlama dilleri ya da framework'ler 
işletim sistemlerinin sunduğu taban mekanizmaları kullanmaktadır. Tabii bu diller ve framework'ler thread kullanımını 
*platform bağımsız* hale de getirmektedir. Yani örneğin Windows'un ve Linux'un sağladığı thread mekanizması ve taban 
fonksiyonları farklı olmasına karşın C++'ın standart thread kütüphanesi *platform bağımsız* bir kütüphanedir. 
Örneğin C++'ın standart thread kütüphanesi Windows sistemlerinde *Windows API Fonksiyonları* kullanılarak 
UNIX/Linux sistemlerinde *POSIX fonksiyonları* kullanılarak gerçekleştirilmiştir.

C Programlama Dili'ne de 2011 sürümüyle (C11) birlikte *isteğe bağlı (optional)* mini bir thread kütüphanesi
eklenmiştir. Bu mini thread kütüphanesi Microsoft C derleyicisi tarafından ve gcc derleyicileri tarafından desteklenmiyordu. 
Fakat *glibc* kütüphanesi artık bir süredir bu mini thread kütüphanesini desteklemektedir.

Biz kitabımızda UNIX/Linux sistemlerindeki işletim sistemi çekirdeği ile ilgili olan aşağı seviyeli thread mekanizması 
üzerinde duracağız. Yukarıda da belirttiğimiz gibi programlama dili ya da framework ne olursa olsun UNIX/Linux sistemlerinde 
eninde sonunda işlemler burada anlatacak olduğumuz POSIX thrad fonksiyonlarıyla yapılmaktadır. Linux sistemlerinde bu durumu
aşağıdaki şekille betimleyebiliriz:

.. figure:: _static/thread-api-stack.png
   :align: center
   :width: 65%

Thread Nedir?
=============

İşletim sistemlerinde bir prosesin bağımsız olarak çizelgelenen akışlarına *thread* denilmektedir. (Thread
sözcüğü İngilizce *iplik* anlamına gelmektedir. Akışlar ipliklere benzetilerek bu sözcük uydurulmuştur.)
Proses kavramı çalışmakta olan programın tüm bilgilerini içermektedir. Oysa thread'ler yalnızca akış
belirtmektedir. Bir proses tek bir akışa sahip olmak zorunda değildir. Prosesler birden fazla akışa sahip
olabilmektedir. İşte prosesin bu bağımsız akışlarına *thread* denilmektedir. İşletim sistemlerinin
*çizelgeleyici (scheduler)* alt sistemleri prosesleri değil thread'leri çizelgelemektedir. Yani çizelgeleyici
alt sistem bir thread'i çalıştırıp belli bir quantum süresi dolduğunda ona ara vermekte ve diğer bir thread'i
CPU'ya atamaktadır. Ara verilen thread ile akışın CPU'ya verildiği thread aynı prosesin thread'leri
olabileceği gibi farklı proseslerin thread'leri de olabilmektedir.

.. figure:: _static/cpu-process-thread.png
   :align: center
   :width: 50%

Prosesler çalışmasına tek bir thread'le başlamaktadır. Yani ``fork`` işlemi ile aslında tek bir thread
yaratılmaktadır. Bu thread'e prosesin ana thread'i (*main thread*) denilmektedir. (Yani bir proses birden fazla
thread'e sahipken ``fork`` işlemi yapılsa bile yeni yaratılan alt proses tek bir thread ile yaratılmaktadır.)
O tek thread çalışmaya ``fork`` işleminin yapıldığı thread'in koduyla başlamaktadır. Prosesin diğer thread'leri 
proses yaratıldıktan sonra programcı tarafından yaratılmaktadır. ``exec`` işlemi yapıldığında yine prosesin tüm 
thread'leri yok edilir. ``exec`` yapılan program ``exec`` yapan thread'le çalışmaya başlar. Bu thread yenş programıon ana 
thread'i olur. Örneğin biz ``fork`` ve ``exec`` ile *sample* programını çalıştırdığımızda *sample* programı çalışmasına 
tek bir thread ile başlamaktadır. Bu *sample* programının ana thread'idir. Artık diğer thread'lerin yaratılması *sample* 
programındaki kodlarla yapılmaktadır.

========================================================================
Thread'ler: Gereksinim, Terimler, Özellikler ve POSIX Thread Kütüphanesi
========================================================================

Thread'lere Neden Gereksinim Duyulmaktadır?
===========================================

Peki thread'lere neden gereksinim duyulmaktadır? Bunun birkaç bariz nedenini aşağıda maddeler halinde
veriyoruz:

1) Arka Plan İşlemlerin Yapılması
---------------------------------

Thread'ler arka plan işlemlerin yapılması için iyi bir araç oluşturmaktadır. Bir işi yaparken aynı zamanda
arka planda periyodik başka bir işlem yapmak istediğimizi düşünelim. Bu durumda biz bloke olursak artık o
periyodik işlemi yapamayız. Örneğin:

.. code-block:: c

    for (;;) {
        ch = getchar();
        karakteri_isle(ch);
        saati_bas();
    }

Buradaki temsili kodda klavyeden bir karakter okunmuş ve o karakter işlenmiştir. Ancak arka planda ekrana
canlı bir saat de basılmaktadır. Oysa ``getchar`` gibi bir işlemde bloke oluşacağı için ekrandaki saat
duracaktır. İşte eskiden bu tür işlemler oldukça zor biçimde gerçekleştirilebiliyordu. Ancak thread'ler
kullanılmaya başlandığında bu tür işlemleri gerçekleştirmek çok kolaylaştı. Thread'ler bağımsız çizelgelendiği
için bir thread bloke olduğunda prosesin diğer thread'leri çalışmaya devam etmektedir. Örneğin:

Ana thread:

.. code-block:: c

    for (;;) {
        ch = getchar();
        karakteri_isle(ch);
    }

Diğer thread:

.. code-block:: c

    for (;;) {
        saati_bas();
        sleep(1);
    }

2) Bir İşin Hızlandırılması
---------------------------

Thread'ler bir işi hızlandırmak için sıkça kullanılmaktadır. Bir işin tek bir akışa yaptırılmasıyla birden
fazla akışa yaptırılması arasında hız farkı oluşabilmektedir. Örneğin bir satranç programında thread'lerden
biri mümkün hamleleri tespit ederken diğer bir thread bu hamleleri analiz ediyor olabilir. Peki tek CPU'ya
sahip bir sistemde de thread'ler bir hızlandırma sağlar mı? İşte tek bir CPU'nun bulunduğu durumda da
thread'ler prosesin toplam CPU zamanının artırılmasını sağlayabilmektedir. (Örneğin sistemimizde tek bir CPU
bulunuyor olsun ve bizim dışımızda sistemde 10 thread çalışıyor olsun. Biz prosesimizde tek thread
oluşturursak (varsayılan durum) kabaca 1 / 11 CPU zamanı elde ederiz. İki thread oluştursak 2 / 12 CPU zamanı
elde ederiz. Üç thread oluştursak 3 / 13 CPU zamanı elde ederiz. Bir kesrin pay ve paydasına aynı sayı
eklendiğinde kesrin büyüdüğüne dikkat ediniz.) Ancak bir işi birden fazla thread'e yaptırırken o thread'lerin
koordineli bir biçimde çalışması gerekebilmektedir. Bu da ileride ele alacağımız senkronizasyon
mekanizmalarıyla sağlanmaktadır.

3) Paralel Programlama
----------------------

Bir programın çeşitli parçalarının çok işlemcili ya da çok çekirdekli makinelerde eş zamanlı biçimde
çalıştırılmasına *paralel programlama (parallel programming)* denilmektedir. Paralel programlama yapabilmek
için programcının thread'leri kullanması ve thread'leri farklı işlemcilere ya da çekirdeklere ataması
gerekmektedir. Yani thread'ler paralel programlama etkinlikleri için kullanılmak zorunda olan varlıklardır.

4) Tasarımın Kolaylaştırılması ve Ölçeklenebilirlik
---------------------------------------------------

Thread'ler bazı durumlarda mutlak zorunlu olmasa da tasarımı kolaylaştırmak için ve sistemi ölçeklenebilir
(scalable) hale getirmek için de kullanılabilmektedir. Örneğin bir işi bir thread'e devrederek diğer
thread'in tasarımını kolaylaştırabiliriz.

5) Zorunlu Durumlar
-------------------

Thread'ler bazı durumlarda zorunlu olarak da kullanılabilmektedir. Örneğin GUI programlama modelinde bir
mesajın işlenmesi için uzun bir süre gerekiyorsa bu durumda mecburen thread'ler kullanılmaktadır. Thread'ler
yokken bu tür işlemleri yapmak çok zordu.

Programın Akışına İlişkin Terimler
==================================

Programın akışına ilişkin birkaç terim bazen birbirleriyle karıştırılmaktadır. Bu terimlerin ne anlam ifade
ettiğine kısaca değinelim.

**Concurrent Computing:** Bu terim genel bir şemsiye terimdir. Birden fazla akışın söz konusu olabildiği tüm
durumlar için kullanılabilmektedir.

**Multithreading (ya da Multithreaded) Programming:** Bir işin birden fazla thread ile gerçekleştirilmesine
yönelik uygulamalar için bu terim kullanılmaktadır. Tabii *multithreading programlama* *concurrent
programlama* şemsiyesinin altında bir kavramı ifade etmektedir.

**Reentrancy:** Bu terim de genellikle fonksiyon akışının içi içe geçebilmesini belirtmektedir. Örneğin bir
fonksiyonun *reentrant* olması demek fonksiyon çalışırken yeniden aynı fonksiyonun çalıştırılabilmesi
demektir. Reentrancy *özyineleme (recursion)* demek değildir. Özyinelemede tek bir akış vardır. O akış aynı
kodu defalarca çalıştırabilmektedir. Fakat örneğin iki thread'in aynı fonksiyona girmesi durumunda bir
*reentrancy* durumu oluşur. Reentrancy thread'lerle oluşturulabileceği gibi *kesme (interrupt)*, *sinyal
(signal)* gibi mekanizmalarla da oluşturulabilmektedir. Örneğin bir mikro denetleyici sistemde akış bir
fonksiyon üzerinde ilerlerken bir kesme oluştuğunda kesme kodu (interrupt handler) yeniden aynı fonksiyonu
çağırırsa burada da bir *reentrancy* durumu söz konusu olur. UNIX/Linux sistemlerinde de hiç thread
kullanmamış olsak bile *sinyal (signal)* mekanizması bir *reentrancy* durumu oluşturabilmektedir.

**Parallel Programming:** Aynı makinede bir prosesin çeşitli thread'lerinin farklı CPU ya da çekirdeklerde
eş zamanlı biçimde çalıştırılması anlamına gelmektedir. Buradaki paralellik *programın farklı thread'lerinin
farklı CPU'larda aynı anda çalıştırılmasını* belirtmektedir.

**Distributed Computing:** Bir işin farklı bilgisayarlarda eş zamanlı bir biçimde yaptırılmasına ilişkin bir
terimdir. Paralel programlamaya benzemektedir. Ancak paralel programlama *aynı makinede* yürütülen bir
faaliyetken *dağıtık programlama* işlerin farklı makinelerde koordineli bir biçimde gerçekleştirilmesi
anlamına gelmektedir.

**Coroutine'ler:** Coroutine'ler özellikle son yıllarda pek çok programlama dilinin sentaksına ve temel
kütüphanelerine girmiş olan bir konudur. Bu kavram async/await kalıbı olarak da ifade edilebilmektedir.
Coroutine kavramı temel olarak bir fonksiyonun çalışmasına ara verilip devam ettirilmesini sağlayan
fonksiyona birden fazla yerden girişi ve çıkışı mümkün hale getiren bir mekanizmayı belirtmektedir.
Coroutine'ler tipik olarak *cooperative multitask* bir çalışma sistemi oluşturmaktadır. Bu mekanizmada bir
thread akışı içerisinde bir olay döngüsü (event loop) oluşturularak bir fonksiyon bloke olduğunda akışın başka
bir fonksiyondan devam etmesi sağlanmaktadır. Tipik olarak *asenkron IO* işlemlerinin pratik bir biçimde
gerçekleştirilmesi amacıyla kullanılmaktadır.

POSIX Thread Kütüphanesi (pthread)
==================================

Thread işlemleri işletim sistemlerinde aslında birtakım sistem fonksiyonlarıyla gerçekleştirilmektedir.
Örneğin Linux sistemlerinde thread yaratan ``sys_clone`` isimli bir sistem fonksiyonu bulunmaktadır. Ancak
daha önce de ifade ettiğimiz gibi sistem fonksiyonları taşınabilir değildir ve sistem fonksiyonları alçak
seviyeli fonksiyonlardır. Yani bunların kullanımları zordur. Thread'ler UNIX/Linux sistemlerine ilk
sokulduğunda yüksek seviyeli farklı thread kütüphaneleri oluşturulmuştu. Programcılar bu kütüphanelerden
birini seçip kullanıyordu. Ancak 90'lı yılların ortalarında thread kütüphanesi *Realtime Extensions* başlığı
altında POSIX standartlarına eklendi. POSIX tarafından desteklenen bu thread kütüphanesine *POSIX Thread
Kütüphanesi* ya da kısaca *pthread* kütüphanesi denilmektedir.

POSIX thread kütüphanesinin içerisindeki bütün fonksiyonların isimleri ``pthread_xxx`` biçiminde *pthread_*
öneki ile başlatılmış durumdadır. Bir süre önceye kadar Linux sistemlerinde POSIX thread kütüphanesi
*libpthread.so* ve *libpthread.a* isimli dosyaları içerisinde bulunuyordu. Bu kütüphaneleri kullanırken
derleme sırasında *-lpthread* seçeneğinin bulundurulması gerekiyordu. Ancak *glibc* kütüphanesinin 2.34
versiyonuyla birlikte artık thread kütüphanesi ana *libc* kütüphanesi içerisine taşınmıştır. Dolayısıyla
derleme işleminde artık *-lpthread* seçeneğinin kullanılmasına gerek yoktur.

Diğer programlama dillerindeki thread kütüphaneleri de UNIX/Linux sistemlerinde pthread kütüphanesi
kullanılarak gerçekleştirilmiştir. Yani bu anlamda pthread kütüphanesi *taban (base)* bir kütüphanedir.
(Örneğin C++11 ile birlikte C++'a bir thread kütüphanesi eklenmiştir. Bu kütüphanenin UNIX/Linux
sistemlerindeki gerçekleştirimi pthread kütüphanesi kullanılarak yapılmıştır. Tabii C++'ın thread
kütüphanesi C++'ın standart kütüphanesinin bir parçasını oluşturmaktadır. Dolayısıyla *cross-platform*
özelliğine sahiptir. Yani örneğin aynı kütüphane Windows sistemlerinde Windows API fonksiyonları
kullanılarak gerçekleştirilmiş durumdadır.) Benzer biçimde C11 ile birlikte C'ye de isteğe bağlı (optional)
minimalist bir thread kütüphanesi eklenmiştir. Mevcut C derleyicileri artık yavaş yavaş bu thread
kütüphanesini de desteklemeye başlamıştır. Aynı durum C#, Java ve Rust gibi programlama dillerinin temel
kütüphanelerinde de benzerdir. Bu dillerin kütüphanelerindeki thread işlemleri UNIX/Linux sistemlerinde
pthread kütüphanesi kullanılarak gerçekleştirilmiştir.

.. code-block:: text

    ┌────────┐   ┌────────┐   ┌────────┐
    │   C    │   │  C++   │   │  Rust  │
    └───┬────┘   └───┬────┘   └───┬────┘
        │            │            │
        └────────────┼────────────┘
                     ▼
            ┌─────────────────┐
            │     pthread     │
            └────────┬────────┘
                     │              Kullanıcı modu
    ─────────────────┼──────────────────────────────
                     │              Çekirdek modu
                     ▼
            ┌─────────────────┐
            │    sys_clone    │
            └─────────────────┘

Tabii biz kursumuzda UNIX/Linux sistemleri için taban kütüphane olan pthread kütüphanesini kullanacağız.

Thread'ler ile Proseslerin Farkları
===================================

Thread'ler aynı prosesin bağımsız çizelgelenen farklı akışlarıdır. Bir işi iki thread'e yaptırmakla ``fork``
ile iki prosese yaptırmak arasında şu önemli farklılıklar vardır:

- Prosesin thread'leri aynı sanal bellek alanını kullanmaktadır. Yani örneğin bir thread bir global değişkene
  bir şey yazsa diğer thread bunu görür. Oysa proseslerin bellek alanları tamamen izole edilmiştir. Prosesler
  arasındaki haberleşme maliyeti yüksektir ve proseslerarası haberleşme, kodu daha karmaşık hale
  getirmektedir. Halbuki thread'ler global değişkenler yoluyla ya da heap yoluyla çok daha az maliyetle
  haberleşebilmektedir.

- Thread'lerin yaratılması ve yok edilmesi proseslere göre daha hızlıdır. Çünkü bir proses yaratılırken arka
  planda prosese özgü pek çok yaratım işlemleri de yapılmaktadır.

- Thread'ler proseslere göre daha az sistem kaynağı harcama eğilimindedir. Yani bir prosesin yaratılması
  sırasında harcanan sistem kaynağı bir thread'in yaratılması sırasında harcanan sistem kaynağından daha
  yüksektir.

Proses kavramı çalışmakta olan programın tüm bilgilerini içermektedir. Thread ise yalnızca bir akış
belirtmektedir. Örneğin:

- Thread'lerin gerçek ve etkin kullanıcı ID'leri ve grup ID'leri yoktur, proseslerin vardır. Yani bir
  prosesin tüm thread'leri aynı kullanıcı ve grup ID'sine sahiptir.

- Thread'lerin çalışma dizinleri, çevre değişkenleri yoktur, proseslerin vardır. Örneğin biz bir proseste
  ``chdir`` POSIX fonksiyonu ile çalışma dizinini (current working directory) değiştirdiğimizde tüm
  thread'ler bundan etkilenmektedir.

- Dosya betimleyici tablosu prosese özgüdür. Dolayısıyla tüm thread'ler aynı dosya betimleyici tablosunu
  kullanmaktadır. Yani prosesin bir thread'i bir dosya açarsa diğer thread'ler de bu dosyayı açık olarak
  görmektedir.

- Prosesin thread'lerinin proses ID'leri aynıdır. Yani ``getpid`` fonksiyonunu prosesin hangi thread'inde
  çağırırsak çağıralım aynı değeri elde ederiz.

UNIX/Linux dünyasında thread'ler arasında bir altlık-üstlük (parent-child) ilişkisi yoktur. Yani bir
thread'in hangi thread tarafından yaratıldığının (istisna bazı durumlar dışında) bir önemi yoktur.
Dolayısıyla UNIX/Linux dünyasında *üst thread (parent thread)* ve *alt thread (child thread)* biçiminde
kavramlar da yoktur. Bir thread prosesin ana thread'i tarafından yaratılmak zorunda değildir. Prosesin
herhangi bir thread'i başka bir thread'i yaratabilir.

Thread Akışının Başlatılması
============================

Yukarıda da belirttiğimiz gibi proses çalışmaya tek bir thread ile başlamaktadır. Diğer thread'ler programcı
tarafından yaratılmaktadır. Bir thread yaratılırken thread akışının başlatılacağı bir fonksiyon da
belirtilmektedir. Nasıl programın ana thread'i yani ana akışı ``main`` fonksiyonundan başlıyorsa, bizim
yarattığımız thread'in akışı da bizim belirlediğimiz bir fonksiyondan başlatılmaktadır. Yani thread'ler
yaratılırken *thread akışı şu fonksiyondan başlatılsın* biçiminde bir fonksiyon da belirtilmektedir. Örneğin
biz bir thread yaratmış olalım ve thread'imizin akışı da ``foo`` fonksiyonundan başlatılmış olsun:

.. code-block:: c

    int main(void)
    {
        <yeni bir thread yaratılıyor ve thread akışı foo fonksiyonundan başlatılıyor>
        ...
    }
    ...
    void *foo(void *param)
    {
        ...
    }
    ...

Burada bir akış ``main`` fonksiyonundan ilerlerken diğer akış bağımsız olarak ``foo`` fonksiyonundan itibaren
ilerleyecektir. Bu iki akış aynı programın içerisindedir. Dolayısıyla bu akışlardan biri bir global değişkeni
değiştirdiğinde diğeri de onu değişmiş görecektir. Şimdi bu durumu aşağıdaki durum ile kıyaslayınız:

.. code-block:: c

    int main(void)
    {
        ...
        if ((pid = fork()) == -1)
            exit_sys("fork");
        if (pid == 0)
            foo();
        ...
    }

    void foo(void)
    {
        ...
    }

Biz burada benzer işlemi ``fork`` ile yapmaya çalıştık. Ancak ``fork`` yaptığımızda biz daha maliyetli bir
biçimde yeni bir proses yarattık. Bu prosesin bilgileri üst prosesten alınmaktadır. Ayrıca yarattığımız alt
proses ayrı bir bellek alanına sahiptir. Dolayısıyla örneğin aynı global değişkenleri kendi aralarında
paylaşmamaktadır. Örneğin biz alt proseste dosya açsak üst proses bunu görmeyecektir. Halbuki thread'ler aynı
prosesin akışlarıdır. Prosesin bir thread'i bir dosya açsa diğer thread'i onu açık olarak görmektedir.
Proseslerle thread'ler yalnızca akış bakımından birbirine benzemektedir. Her iki durumda da farklı akış
oluşturulmaktadır. Thread'lere ilk zamanlar özellikle Linux sistemlerinde bu benzerlikten hareketle
*lightweight (hafif siklet) proses* de deniliyordu. Artık bu kavram kullanılmamaktadır.

Thread'lerin Stack'leri ve Bellek Alanları
==========================================

Her ne kadar prosesin thread'leri aynı bellek alanını kullanıyorsa da *stack* konusunda bu durum geçerli
değildir. Thread'lerin stack'leri birbirinden ayrılmıştır. Başka bir deyişle bir thread yaratıldığında o
thread için ayrı bir stack yaratılmaktadır. Yerel değişkenlerin ve parametre değişkenlerinin stack'te
yaratıldığını anımsayınız. Thread'lerin stack'leri birbirinden ayrıldığı için farklı thread akışları aynı
fonksiyon üzerinde ilerlese bile aynı yerel değişkenleri görmemektedir. Yerel değişkenlerin her thread için
ayrı bir kopyası oluşturulmaktadır. Örneğin:

.. code-block:: c

    int g_x;

    void *thread_proc1(void *param)
    {
        ...
        foo();
        ...
    }

    void *thread_proc2(void *param)
    {
        ...
        foo();
        ...
    }

    void foo(void)
    {
        int a = 10;
        static int b = 10;
        ...
        ++a;
        ...
        ++a;
        ...
        ++b;
        ...
        ++g_x;
        ...
    }

Burada iki thread ``foo`` üzerinde ilerlerken aslında yerel değişken olan ``a``'nın o thread'e özgü kopyaları
üzerinde işlem yapmaktadır. Yani bir thread buradaki yerel ``a`` değişkenini değiştirdiğinde diğer thread bu
değişikliği görmez. Başka bir deyişle her thread'in kendine özgü farklı bir ``a`` değişkeni vardır. Bu
durumun teknik açıklaması şöyledir: Yerel değişkenler stack'te yaratılmaktadır. Thread'lerin de stack'leri
birbirinden ayrıldığı için bu ``a`` değişkeni hangi thread akışı o fonksiyonu çağırmışsa onun stack'inde
yaratılmaktadır. Dolayısıyla her thread yerel değişkenlerin kendine özgü bir kopyasını kullanmaktadır.

Ancak prosesin bütün thread'leri aynı *.data* ve *.bss* ve aynı *heap* alanını kullanmaktadır. Bu nedenle
thread'lerden biri yukarıdaki örnekte *++g_x* global değişkenini artırdığında diğeri onu artırılmış olarak
görecektir. Anımsanacağı gibi fonksiyonların static yerel değişkenleri stack'te yaratılmamaktadır. Static
yerel değişkenlere eğer ilk değer verilmişse bunlar *.data* alanında, ilk değer verilmemişse *.bss* alanında
yaratılmaktadır. Dolayısıyla örneğin bir thread static yerel bir değişkeni değiştirirse diğer thread onu
değişmiş olarak görmektedir. Yani static yerel değişkenlerin tıpkı global değişkenler gibi tek bir kopyası
vardır, thread başına farklı kopyaları yoktur.

Fonksiyonların parametre değişkenlerini de thread'e özgü kopyaları oluşturulmaktadır. Fonksiyonların
parametre değişkenleri kullanılan ABI'ye (Application Binary Interface) bağlı olarak stack'ye ya da doğrudan
yazmaçlarda oluşturulmaktadır. Her iki durumda da tıpkı yerel değişkenler gibi parametre değişkenlerinin de
her thread için ayrı bir kopyası oluşturulmaktadır.

İşletim sistemlerinde yaratılan bir thread'in default stack büyüklüğü sistemden sisteme değişebilmektedir.
Örneğin Linux sistemlerinde thread'ler varsayılan durumda 8 MB stack ile yaratılmaktadır. Ancak ileride de
göreceğimiz gibi thread'ler yaratılırken programcı isterse stack büyüklüğünü kendisi de belirleyebilmektedir.

Heap alanı prosese özgü bir alandır. Dolayısıyla tıpkı *.data* ve *.bss* alanlarında olduğu gibi heap alanı da
thread'ler tarafından ortak kullanılmaktadır. Yani örneğin biz bir prosesin farklı thread'lerinde ``malloc``
ile tahsisat yapmış olsak aynı heap'ten tahsisat yapmış oluruz. Thread'lerin ayrı heap'leri yoktur. Prosesin
heap alanı bir tanedir ve prosese özgüdür.

errno Değişkeni ve Thread'ler
=============================

UNIX/Linux sistemlerinde thread'lerin ``errno`` değişkenleri birbirinden farklıdır. Yani her thread'in ayrı
bir ``errno`` değişkeni vardır. Örneğin biz bir thread'te bir POSIX fonksiyonu çağırsak ve o POSIX fonksiyonu
başarısız olsa o thread'in ``errno`` değişkeni set edilir, diğer thread'lerin ``errno`` değişkenleri bundan
etkilenmez. ``perror`` fonksiyonu da kendi thread'inin ``errno`` değişkenini kullanmaktadır. Yani biz
``perror`` fonksiyonu ile hata mesajını ``stderr`` dosyasına yazdırmak istersek ``perror`` o thread'in
``errno`` değişkeninin değerine başvurarak yazıyı oluşturacaktır. Eğer böyle olmasaydı çok thread'li
programlarda hata kontrolleri çok zor yapılabilirdi.

POSIX Thread Kütüphanesinin Ortak Özellikleri
=============================================

POSIX thread kütüphanesini incelemeden önce kütüphanedeki bazı ortak özelliklerin üzerinde durmak istiyoruz:

- Yukarıda da belirttiğimiz gibi kütüphanedeki bütün fonksiyonların isimleri *pthread_* öneki ile
  başlatılmıştır. Örneğin ``pthread_create``, ``pthread_join``, ``pthread_cancel`` gibi.

- Kütüphanedeki fonksiyonların büyük bölümünün geri dönüş değeri ``int`` türdendir. Bu fonksiyonlar başarı
  durumunda 0 değerine, başarısızlık durumunda bizzat ``errno`` değerinin kendisine geri dönmektedir. Bu
  fonksiyonlar ``errno`` değişkenini set etmemektedir. Başarısızlık durumunda ``errno`` değerinin kendisine
  geri dönmektedir. Bu durumda başarı kontrolünün yapılması ve hata mesajlarının yazdırılması tipik olarak
  şöyle yapılmaktadır:

  .. code-block:: c

      int result;
      /* ... */

      if ((result = pthread_xxx(...)) != 0) {
          fprintf(stderr, "pthread_xxx: %s\n", strerror(result));
          exit(EXIT_FAILURE);
      }

  Görüldüğü gibi burada ``perror`` fonksiyonu kullanılmamıştır. Çünkü ``perror`` fonksiyonu ``errno``
  değişkeninin değerinin yazısını yazdırmaktadır. Halbuki pthread fonksiyonları thread'in ``errno``
  değişkenini set etmemekte, bizzat ``errno`` değerinin kendisiyle geri dönmektedir. ``strerror``
  fonksiyonunun bir ``errno`` numarası için hata yazısını verdiğini anımsayınız. Tabii biz bu işlem için bir
  sarma fonksiyon kullanabiliriz:

  .. code-block:: c

      void exit_errno(const char *msg, int eno)
      {
          fprintf(stderr, "%s: %s\n", msg, strerror(eno));
          exit(EXIT_FAILURE);
      }

  Bu durumda biz thread fonksiyonlarını bu sarma fonksiyon yoluyla şöyle çağırabiliriz:

  .. code-block:: c

      int result;
      ...
      if ((result = pthread_xxx(...)) != 0)
          exit_errno("pthread_xxx", result);

  ``errno`` ismi bazı sistemlerde bir değişken değil makro olduğu için ``errno`` isminde bir değişken
  tanımlamayınız. Bu yüzden yukarıdaki ``exit_errno`` fonksiyonunun parametre değişkenine ``errno`` ismini
  vermediğimize dikkat ediniz.

- Bütün POSIX thread fonksiyonlarının prototipleri ``<pthread.h>`` dosyası içerisindedir. Dolayısıyla thread
  işlemleri yapacaksak bu dosyayı include etmeliyiz:

  .. code-block:: c

      #include <pthread.h>

- Eski sistemlerde (*glibc* 2.34 öncesi sistemlerde) thread kullanan programları derlerken bağlama aşaması
  için *-lpthread* komut satırı argümanının kullanılması gerekmektedir.

  .. code-block:: text

      $ gcc -o sample sample.c -lpthread

  Daha önceden de belirttiğimiz gibi yeni sistemlerde artık bu gereklilik ortadan kalkmıştır.

Thread Yaratımı: pthread_create
===============================

Thread'ler ``pthread_create`` isimli POSIX fonksiyonu ile yaratılmaktadır. Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_create(pthread_t *restrict thread,  const pthread_attr_t *restrict attr,
            void *(*start_routine)(void*), void *restrict arg);

Fonksiyonun birinci parametresi thread'in ID değerinin yerleştirileceği ``pthread_t`` türünden nesnenin
adresini almaktadır. Nasıl proseslerin ID değerleri varsa thread'lerin de ID değerleri vardır. Proseslerin ID
değerleri o anda sistem genelinde tek olan (unique) değerlerdir. Ancak thread'lerin ID değerleri sistem
genelinde tek olmak zorunda değildir. Fakat proses içerisinde tektir. Yani farklı proseslerin yarattığı
thread'lerin ID değerleri aynı olabilir, ancak aynı prosesin thread'lerinin ID değerleri farklı olmak
zorundadır. ``pthread_t`` türü ``<pthread.h>`` ve ``<sys/types.h>`` dosyaları içerisinde typedef edilmiştir.
POSIX standartlarına göre ``pthread_t`` türü *aritmetik bir tür (yani tamsayı türü ya da gerçek sayı türü)*
belirtmek zorunda değildir. Yani bir yapı türü de belirtiyor olabilir. Dolayısıyla ``pthread_t`` türünden iki
nesneyi kendi aralarında karşılaştırmaya çalışmayınız. Linux'ta ``pthread_t`` türü *unsigned long int* olarak
typedef edilmiştir. Linux sistemlerinde thread'lerin ID değerleri pthread kütüphanesi tarafından her thread
için tahsis edilen ``pthread`` isimli yapı nesnesinin adresini belirtmektedir.

``pthread_create`` fonksiyonunun ikinci parametresi yaratılacak thread'in bazı özelliklerini belirten
``pthread_attr_t`` türünden bir nesnenin adresini almaktadır. Thread özellikleri konusu ileride ele
alınacaktır. Ancak bu parametre ``NULL`` adres geçilirse bu durumda thread varsayılan özelliklerle
yaratılmaktadır. Fonksiyonun üçüncü parametresi thread akışının başlatılacağı fonksiyonun adresini
belirtmektedir. Thread fonksiyonlarının geri dönüş değerleri ve parametresi ``void *`` türünden olmak
zorundadır. Fonksiyonun son parametresi thread fonksiyonuna geçirilecek parametreyi belirtmektedir. Böylece
aynı thread fonksiyonu farklı bilgilerle başlatılabilmektedir. Thread fonksiyonuna geçirilecek parametrenin
``void *`` türünden olduğuna dikkat ediniz. Çünkü adres bilgisi en genel parametrik bilgi durumundadır. Tabii
programcı bu parametreye bir adres geçirmeyip bir değer de geçirmek isteyebilir. Bu durumda değeri ``void *``
türüne dönüştürmelidir. Fonksiyonun üçüncü parametresiyle belirtilen thread fonksiyonunun geri dönüş değerinin
de ``void *`` türünden olduğuna dikkat ediniz. Thread'ler de sonlandığında tıpkı prosesler gibi bir çıkış
kodu oluşturmaktadır. Ancak bu çıkış kodu ``int`` türden değil ``void *`` türündendir. Bu çıkış kodunun nasıl
elde edileceği izleyen paragraflarda ele alınmaktadır.

``pthread_create`` fonksiyonu başarı durumunda 0 değerine, başarısızlık durumunda ``errno`` değerine geri
dönmektedir. Tipik bir yaratım şöyle yapılabilir:

.. code-block:: c

    pthread_t tid;
    int result;
    /* ... */

    if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
        exit_errno("pthread_create", result);

Burada ``pthread_create`` 0 değerine geri dönmemişse başarısız olmuştur, ``exit_errno`` fonksiyonu ile geri
dönüş değerine ilişkin ``errno`` değeri ``stderr`` dosyasına yazdırılıp proses sonlandırılmıştır.
``exit_errno`` fonksiyonunu yukarıda vermiştik:

.. code-block:: c

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Bir thread yaratıldığında hemen çalışmaya başlamaktadır. (Örneğin bazı thread kütüphanelerinde önce thread
yaratılmakta, sonra *start* gibi bir fonksiyonla thread çalıştırılmaktadır. Halbuki POSIX kütüphanesinde
thread'ler zaten yaratıldığında hemen çalıştırılırlar.) ``pthread_create`` fonksiyonu ile thread
yaratıldığında yaratan thread'in mi yoksa yeni yaratılan thread'in mi ilk olarak CPU'ya atanacağı işletim
sisteminin çizelgeleme algoritmasına bağlı olarak değişebilmektedir. POSIX bu konuda herhangi bir garanti
vermemektedir.

Aşağıda thread yaratımına bir örnek verilmiştir. Bir thread'te ``sleep`` fonksiyonu kullanıldığında ``sleep``
fonksiyonu kendisini çağıran thread'i belirtilen saniye kadar bloke etmektedir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Thread Fonksiyonuna Parametre Geçirilmesi
-----------------------------------------

Thread fonksiyonuna parametre geçebiliriz. Geçirdiğimiz parametreye ilişkin adresi thread fonksiyonu
içerisinde kullanabiliriz. Örneğin:

.. code-block:: c

    if ((result = pthread_create(&tid, NULL, thread_proc, "other thread")) != 0)
        exit_errno("pthread_create", result);

Burada yaratılan thread'e *other thread* yazısının başlangıç adresi geçirilmiştir.

POSIX standartlarına göre prosesin thread'leri aynı sanal adres alanı içerisinde çalıştığı için bir thread'e
onu yaratan thread'in stack'indeki bir nesnenin adresi geçirilebilir. Ancak dikkatli olmak gerekir. Thread'e
adresi geçirilen nesnenin o thread çalışmaya devam ettiği sürece yaşıyor olması gerekir. Bunu sağlamak
programcının sorumluluğundadır. ``pthread_create`` fonksiyonunun ilgili son parametresinin ``const`` olmayan
bir gösterici olduğuna göstericinin ``restrict`` olduğuna dikkat ediniz. Her iki thread de aynı anda aynı
nesneye erişirse ve thread'lerden biri bu nesneye yazma yapıyorsa bir *veri yarışı (data race)* söz konusu
olabilir bu da tanımsız davranışa yol açabilir. Nesnelere farklı thread'lerden eşzamanlı erişimin nasıl
senkronize edileceği *thread senkronizasyonu* bölümünde ele alınmaktadır.

Aşağıdaki örnekte thread'e statik ömürlü bir yazının adresi parametre olarak geçirilmiştir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, "other thread")) != 0)
            exit_errno("pthread_create", result);

        printf("%lu\n", tid);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    void *thread_proc(void *param)
    {
        char *name = (char *)param;

        for (int i = 0; i < 10; ++i) {
            printf("%s: %d\n", name, i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Aynı Fonksiyondan Birden Fazla Thread Başlatılması
--------------------------------------------------

Birden fazla thread aynı fonksiyondan başlatılabilir. Bunun hiçbir sakıncası yoktur. Örneğin:

.. code-block:: c

    pthread_t tids[NTHREADS];
    int result;
    /* ... */

    for (int i = 0; i < NTHREADS; ++i)
        if ((result = pthread_create(&tids[i], NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

Burada ``NTHREADS`` kadar farklı thread yaratılmıştır, ancak bu thread'lerin hepsinde akış aynı fonksiyondan
başlatılmıştır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    #define NTHREADS        10

    int main(void)
    {
        pthread_t tid[NTHREADS];
        int result;
        char *buf;

        for (int i = 0; i < NTHREADS; ++i) {
            if ((buf = (char *)malloc(1024)) == NULL) {
                fprintf(stderr, "cannot allocate memory!...\n");
                exit(EXIT_FAILURE);
            }
            snprintf(buf, 1024, "Thread-%d", i);

            if ((result = pthread_create(&tid[i], NULL, thread_proc, buf)) != 0)
                exit_errno("pthread_create", result);
        }

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    void *thread_proc(void *param)
    {
        char *str = (char *)param;

        for (int i = 0; i < 10; ++i) {
            printf("%s: %d\n", str, i);
            sleep(1);
        }

        free(str);

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Her Thread İçin Ayrı Parametre Alanı Tahsis Edilmesi
----------------------------------------------------

Aynı thread fonksiyonu ile birden fazla thread yaratırken her thread parametresi için ayrı adres geçirmek
isteyebiliriz. Bu tür durumlarda thread'e geçirilecek adres tipik olarak ``malloc`` fonksiyonuyla heap'te
yaratılır, bunun boşaltılmasını thread'in kendisi yapabilir. Örneğin:

.. code-block:: c

    pthread_t tids[NTHREADS];
    int result;
    char *name;

    for (int i = 0; i < NTHREADS; ++i) {
        if ((name = (char *)malloc(32)) == NULL) {
            fprintf(stderr, "cannot allocate memory!..\n");
            exit(EXIT_FAILURE);
        }
        sprintf(name, "other thread-%d", i);

        if ((result = pthread_create(&tids[i], NULL, thread_proc, name)) != 0)
            exit_errno("pthread_create", result);
    }

Burada yaratılacak her thread için heap'te ayrı bir tahsisat yapılıp, tahsis edilen alanın adresi thread'e
parametre olarak geçirilmiştir. Tahsis edilen bu alan thread fonksiyonunun sonunda ``free`` edilebilir:

.. code-block:: c

    void *thread_proc(void *param)
    {
        char *name = (char *)param;

        /* ... */

        free(name);

        return NULL;
    }

Aşağıda böyle bir kullanıma örnek verilmiştir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    #define NTHREADS        10

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tids[NTHREADS];
        int result;
        char *name;

        for (int i = 0; i < NTHREADS; ++i) {
            if ((name = (char *)malloc(32)) == NULL) {
                fprintf(stderr, "cannot allocate memory!..\n");
                exit(EXIT_FAILURE);
            }
            sprintf(name, "other thread-%d", i);

            if ((result = pthread_create(&tids[i], NULL, thread_proc, name)) != 0)
                exit_errno("pthread_create", result);
        }

        getchar();

        return 0;
    }

    void *thread_proc(void *param)
    {
        char *name = (char *)param;

        for (int i = 0; i < 10; ++i) {
            printf("%s: %d\n", name, i);
            sleep(1);
        }

        free(name);

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

================================================================
Thread'lerin Sonlandırılması, Join, Cancel ve Thread Özellikleri
================================================================

Thread Fonksiyonuna Birden Fazla Parametre Geçirilmesi
======================================================

Thread fonksiyonuna geçirilecek parametre birden fazla ise tipik olarak programcı bu parametreleri bir yapı
biçiminde oluşturur. İlgili yapı türünden bir dinamik nesne tahsis eder ve o nesnenin adresini thread
fonksiyonuna geçirir. Bu dinamik alan thread fonksiyonu tarafından ``free`` hale getirilebilir. Aşağıda buna
ilişkin bir örnek verilmiştir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    #define NTHREADS        10

    struct PARAM_INFO {
        char name[32];
        int count;
    };

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tids[NTHREADS];
        int result;
        struct PARAM_INFO *pi;

        for (int i = 0; i < NTHREADS; ++i) {
            if ((pi = (struct PARAM_INFO *)malloc(sizeof(struct PARAM_INFO))) == NULL) {
                fprintf(stderr, "cannot allocate memory!..\n");
                exit(EXIT_FAILURE);
            }
            sprintf(pi->name, "other thread-%d", i);
            pi->count = i;

            if ((result = pthread_create(&tids[i], NULL, thread_proc, pi)) != 0)
                exit_errno("pthread_create", result);
        }

        getchar();

        return 0;
    }

    void *thread_proc(void *param)
    {
        struct PARAM_INFO *pi = (struct PARAM_INFO *)param;

        for (int i = 0; i < pi->count; ++i) {
            printf("%s: %d\n", pi->name, i);
            sleep(1);
        }

        free(pi);

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Thread'lerin Sonlandırılması
============================

Bir thread çeşitli biçimlerde sonlanabilmektedir:

1) Thread Fonksiyonunun Bitmesi
-------------------------------

Thread fonksiyonu bittiğinde thread'ler otomatik olarak sonlanırlar. Bu en çok karşılaşılan doğal sonlanma
biçimidir.

2) pthread_exit Fonksiyonu
--------------------------

Thread'ler ``pthread_exit`` fonksiyonuyla thread fonksiyonunun sonuna gelinmeden de sonlandırılabilmektedir.
``pthread_exit`` fonksiyonu *kendi thread'ini* sonlandırmaktadır. Başka bir thread'i sonlandırmamaktadır. Yani
hangi thread akışı ``pthread_exit`` fonksiyonunu görürse o thread sonlandırılmaktadır. ``pthread_exit``
fonksiyonunun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    void pthread_exit(void *value_ptr);

Nasıl ``exit`` fonksiyonu prosesi sonlandırırken bir çıkış kodunu argüman olarak alıyorsa ``pthread_exit``
fonksiyonu da thread'i sonlandırırken ``void *`` türünden bir çıkış kodunu argüman olarak almaktadır.
(``main`` fonksiyonunun geri dönüş değeri ``int`` türdendir. ``exit`` fonksiyonunun parametresi de ``int``
türdendir. İşte thread fonksiyonunun geri dönüş değeri ``void *`` türünden olduğu için ``pthread_exit``
fonksiyonunun parametresi de ``void *`` türündendir.)

3) exit, _exit ve main Fonksiyonunun Bitmesi
--------------------------------------------

Bir programda ``exit`` standart C fonksiyonu ya da ``_exit`` POSIX fonksiyonu çağrılırsa proses sonlandırılır.
Thread kavramı proses kavramının içerisindedir. Dolayısıyla proses sonlandığında prosesin tüm thread'leri de
otomatik olarak sonlandırılmaktadır. Tabii ``exit`` ya da ``_exit`` fonksiyonu herhangi bir thread tarafından
da çağrılabilir. Burada önemli bir nokta ``main`` fonksiyonu bittiğinde ``exit`` çağrısının yapılıyor
olmasıdır. Dolayısıyla ``main`` fonksiyonu biterse proses sonlanır; proses sonlanırsa da tüm thread'ler
sonlanacaktır. Örneğin aşağıdaki gibi hataları POSIX thread kütüphanesini yeni kullananlar sıkça
yapmaktadır:

.. code-block:: c

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        /* Dikkat! main bittiğinde proses sonlanacak ve bütün thread'ler de yok edilecektir */

        return 0;
    }

Burada thread yaratılmıştır ancak proses sonlandığı için yaratılan thread de hemen sonlanacaktır.

Aslında prosesin ana thread'inin diğer thread'lerden bir farkı yoktur. Yani prosesin ana thread'i diğer
thread'lerden önce de sonlanabilir. Peki o zaman proses nasıl sonlanacaktır? Çünkü akış ``main`` fonksiyonunu
bitirmeyecektir. Dolayısıyla akış ``exit`` fonksiyonunu görmeyecektir. İşte bir prosesin son thread'i
sonlandığında programın akışı ``exit`` ya da ``_exit`` fonksiyonunu görmese bile proses işletim sistemi
tarafından sonlandırılmaktadır. Başka bir deyişle bir prosesin çalışan son thread'i sonlandığında proses de
işletim sistemi tarafından sonlandırılmaktadır. (Yani işletim sistemi bir thread sonlanırken *bu thread
prosesin son thread'i mi?* kontrolünü de yapmaktadır. Eğer sonlanan thread prosesin son thread'i ise prosesi
de sonlandırmaktadır.)

4) Sinyal Yoluyla Sonlandırma
-----------------------------

Prosesler sinyal yoluyla sonlandırılabilmektedir. Bu durumda prosese bir sinyal gönderilirse ve proses de bu
sinyali ele almamışsa (handle etmemişse) bu sinyaller prosesin sonlanmasına yol açabilmektedir. Dolayısıyla bu
tür durumlarda da prosesin tüm thread'leri sinyal yüzünden sonlandırılacaktır.

5) pthread_cancel Fonksiyonu
----------------------------

Bir thread başka bir thread'i ``pthread_cancel`` fonksiyonu ile sonlandırabilmektedir. Fonksiyonun prototipi
şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_cancel(pthread_t thread);

Fonksiyon parametre olarak sonlandırılacak thread'in ID değerini alır. Başarı durumunda 0 değerine,
başarısızlık durumunda ``errno`` değerine geri döner. ``pthread_cancel`` fonksiyonu geri döndüğünde thread'in
sonlanmış olması gibi garanti verilmemektedir. Yani sonlanma işlemi asenkron biçimde yapılmaktadır.
``pthread_cancel`` fonksiyonu ile thread'leri sonlandırmanın bazı ayrıntıları vardır. Bu ayrıntıları izleyen
paragraflarda ele alacağız.

Sonlandırma Örnekleri
---------------------

Aşağıdaki örnekte bir thread yaratılmış ve thread erken bir biçimde ``pthread_exit`` fonksiyonu ile
sonlandırılmıştır. ``pthread_exit`` fonksiyonu kendisini çağıran thread'i sonlandırmaktadır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void foo(void);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    void *thread_proc(void *param)
    {
        foo();

        return NULL;
    }

    void foo(void)
    {
        for (int i = 0; i < 10; ++i) {
            if (i == 5)
                pthread_exit(NULL);
            printf("other thread: %d\n", i);
            sleep(1);
        }
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Aşağıdaki örnekte proses ``exit`` fonksiyonuyla sonlandırılmıştır. Dolayısıyla prosesin tüm thread'leri de
``exit`` işlemiyle sonlandırılmış olmaktadır. Proses herhangi bir thread tarafından sonlandırılabilmektedir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            if (i == 5)
                exit(EXIT_SUCCESS);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Aşağıdaki örnekte ``main`` fonksiyonunda thread yaratılmış ancak hemen ``main`` fonksiyonu sonlanmıştır.
``main`` fonksiyonu sonlandığında ``exit`` fonksiyonu çağrılarak proses sonlandırılacağı için yaratılmış olan
thread'ler de sonlandırılmış olacaktır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        /* Dikkat! main bittiğinde proses sonlanacak ve dolayısıyla prosesin tüm thread'leri de sonlandırılacaktır. */

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Aşağıdaki örnekte programın ana thread'i sonlandırılmıştır. Bu durumda prosesin son thread'i sonlandığında hiç
``exit`` ya da ``_exit`` fonksiyonu çağrılmasa bile proses otomatik olarak sonlandırılacaktır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            if (i == 5)
                pthread_exit(NULL);
            printf("main thread: %d\n", i);
            sleep(1);
        }

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Thread'ler Arasında Altlık-Üstlük İlişkisi Yoktur
=================================================

UNIX/Linux sistemlerinde (aslında Windows sistemlerinde de böyle) thread'ler arasında *altlık-üstlük
(parent-child)* ilişkisi yoktur. Bu nedenle bir thread'in hangi thread tarafından yaratıldığının da bir önemi
yoktur. Bir thread'in ana thread tarafından yaratılması zorunlu değildir. Bir thread herhangi bir thread akışı
tarafından yaratılabilir. Benzer biçimde örneğin thread'lerin çıkış kodları da herhangi bir thread tarafından
elde edilebilmektedir.

Thread'in Çıkış Kodunun Alınması: pthread_join
==============================================

Bir thread'in çıkış kodu ``pthread_join`` fonksiyonu ile elde edilmektedir. ``pthread_join`` fonksiyonunun
davranışı alt prosesin çıkış kodunu elde eden ``wait`` fonksiyonlarına benzemektedir. Ancak ``pthread_join``
fonksiyonu herhangi bir thread akışı tarafından çağrılabilmektedir. ``pthread_join`` fonksiyonu çıkış kodu
alınacak thread henüz sonlanmamışsa onun sonlanmasını da beklemektedir. Eğer söz konusu thread zaten
sonlanmışsa ``pthread_join`` blokeye yol açmaz. Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_join(pthread_t thread, void **value_ptr);

Fonksiyonun birinci parametresi çıkış kodu alınacak thread'in ID değerini, ikinci parametresi çıkış kodunun
yerleştirileceği ``void *`` türünden göstericinin adresini almaktadır. Bu parametreye ``NULL`` adres
geçilebilir. Bu durumda thread'in çıkış kodu programcıya verilmez. Fonksiyon başarı durumunda 0 değerine,
başarısızlık durumunda ``errno`` değerine geri dönmektedir.

Aşağıdaki örnekte bir thread yaratılmış thread bir çıkış koduyla geri döndürülmüştür. Sonra da bu thread'in
sonlanması beklenmiş ve çıkış kodu alınmıştır. Thread'lerin çıkış kodları birer adres biçiminde olsa da biz
aşağıdaki örnekte olduğu gibi tamsayı değerleri sanki birer adresmiş gibi çıkış kodu olarak
oluşturabiliriz.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;
        void *valptr;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        printf("waiting for the thread to finish...\n");

        if ((result = pthread_join(tid, &valptr)) != 0)
            exit_errno("pthread_join", result);

        printf("%d\n", (int)valptr);

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return (void *)100;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Hortlak Thread'ler
==================

Peki bir thread'i yaratıp onu ``pthread_join`` fonksiyonu ile beklemezsek *hortlak proses* benzeri bir durum
oluşur mu? Yani hortlak thread (zombie thread) diye bir kavram da var mıdır? İşte gerçekten de tıpkı hortlak
proseslerde olduğu gibi işletim sistemleri sonlanan thread'e ilişkin bazı kaynakları *onların çıkış kodları
her an programcı tarafından alınabilir* diye bekletebilmektedir. Bu durum da sistem kaynakları bakımından
hortlak proses gibi olumsuzluklar doğurabilmektedir. Gerçi hortlak thread'ler hortlak prosesler kadar
sorunlara yol açmıyorsa da programcıların yarattıkları thread'i ``pthread_join`` fonksiyonu ile beklemesi iyi
bir tekniktir. Ancak bazen programlar çok sayıda thread yaratıp onların bekleneceği bir nokta
oluşturamayabilir. Bu durumda thread'lerin *detached* modda yaratılmaları ya da yaratıldıktan sonra
*detached* moda sokulmaları gerekir. *Detached* thread'ler sonlandığında kaynaklarını otomatik boşaltan
dolayısıyla join yapılamayan thread'lerdir. Thread'lerin nasıl detached moda sokulacağı izleyen paragraflarda
ele alınmaktadır.

Bu bağlamda Linux'a özgü bir nokta üzerinde durmak istiyoruz. Linux çekirdeği her thread için bir
``task_struct`` nesnesi oluşturmaktadır. Thread sonlandığında bu ``task_struct`` nesnesini yok etmektedir.
Linux'ta thread'in çıkış kodu bu ``task_struct`` nesnesinden değil kullanıcı alanında oluşturulmuş olan thread
kütüphanesinin içerisinde alınmaktadır. Dolayısıyla Linux'ta aslında hortlak bir thread herhangi bir sistem
kaynağı harcamamaktadır. Yalnızca kullanıcı alanında bir kaynak harcamaktadır. Ancak Linux çekirdeğinde
proses söz konusu olduğunda prosesin ana thread'ine ilişkin ``task_struct`` nesnesi üst proses çıkış kodunu
alana kadar tahsis edilmiş biçimde bekletilmektedir. Yani prosesler için hortlaklık durumu Linux'ta gerçekten
bir sistem kaynağı tüketmektedir.

Thread'lerin İptal Edilmesi: pthread_cancel
===========================================

Yukarıda da belirttiğimiz gibi bir thread prosesin herhangi bir thread'i tarafından sonlandırılmak
istenebilir. Buna POSIX terminolojisinde *thread'in iptal (cancel) edilmesi* denilmektedir. Bu işlem yukarıda
da açıkladığımız gibi ``pthread_cancel`` POSIX fonksiyonuyla yapılmaktadır. ``pthread_cancel`` fonksiyonunun
prototipini anımsatmak istiyoruz:

.. code-block:: c

    #include <pthread.h>

    int pthread_cancel(pthread_t thread);

``pthread_cancel`` fonksiyonu sonlandırılacak thread'in ID değerini parametre olarak almaktadır. Thread'lerin
ID değerleri prosese özgü olduğu için biz ``pthread_cancel`` fonksiyonuyla başka bir prosesin thread'ini
sonlandıramayız. Bir thread, ``pthread_cancel`` fonksiyonu ile sonlandırıldığında ``pthread_join``
fonksiyonundan thread'in çıkış kodu olarak ``PTHREAD_CANCELED`` özel değeri elde edilmektedir. Bu değer pek
çok sistemde aşağıdaki gibi define edilmiştir:

.. code-block:: c

    #define PTHREAD_CANCELED    ((void *)-1)

Aşağıdaki örnekte ana thread ``pthread_cancel`` fonksiyonu ile diğer thread'i sonlandırmaktadır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;
        void *ecode;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
            if (i == 5)
                if ((result = pthread_cancel(tid)) != 0)
                    exit_errno("pthread_cancel", result);
        }

        if ((result = pthread_join(tid, &ecode)) != 0)
            exit_errno("pthread_join", result);

        if (ecode == PTHREAD_CANCELED)
            printf("Thread cancelled...\n");
        else
            printf("Thread exit code: %d\n", (int)ecode);

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return (void *)100;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));

        exit(EXIT_FAILURE);
    }

İptal Noktaları (Cancellation Points)
=====================================

Bir thread'in başka bir thread tarafından ``pthread_cancel`` POSIX fonksiyonu ile sonlandırılmasının bazı
ayrıntıları vardır. Örneğin aslında varsayılan durumda sonlandırma ani bir biçimde yapılmamaktadır.
Sonlandırma isteği thread'e gönderilmekte thread bazı POSIX fonksiyonlarının içerisine girerse sonlandırma o
POSIX fonksiyonlarının içerisinde yapılmaktadır. Bu POSIX fonksiyonlarına POSIX standartlarında *iptal
noktaları (cancellation points)* denilmektedir. İptal noktası belirten POSIX fonksiyonları standartlarda
aşağıdaki bağlantıda listelenmiştir:

https://pubs.opengroup.org/onlinepubs/9799919799/

Aşağıda bu listeyi veriyoruz:

.. code-block:: text

    accept(), accept4(), aio_suspend(), clock_nanosleep(), close(),
    cnd_timedwait(), cnd_wait(), connect(), creat(), fcntl()†,
    fdatasync(), fsync(), lockf()††, mq_receive(), mq_send(),
    mq_timedreceive(), mq_timedsend(), msgrcv(), msgsnd(), msync(),
    nanosleep(), open(), openat(), pause(), poll(),
    posix_close(), ppoll(), pread(), pselect(), pthread_cond_clockwait(),
    pthread_cond_timedwait(), pthread_cond_wait(), pthread_join(), pthread_testcancel(), pwrite(),
    read(), readv(), recv(), recvfrom(), recvmsg(),
    select(), send(), sendmsg(), sendto(), sigsuspend(),
    sigtimedwait(), sigwait(), sigwaitinfo(), sleep(), tcdrain(),
    thrd_join(), thrd_sleep(), wait(), waitid(), waitpid(),
    write(), writev()

Burada bizim gördüğümüz pek çok fonksiyonun zaten bir iptal noktası belirttiğine dikkat ediniz. Örneğin
``open``, ``read``, ``write``, ``close``, ``sleep`` birer iptal noktası belirtmektedir.

Bir thread yukarıda belirtilen POSIX fonksiyonlarına girmezse ``pthread_cancel`` ile sonlandırma isteği
thread'e gönderilse bile bu istek *askıda (pending durumda)* kalmaktadır. Dolayısıyla thread
sonlandırılamayacaktır. Örneğin aşağıdaki gibi bir thread ``pthread_cancel`` ile sonlandırılamaz:

.. code-block:: c

    void *thread_proc(void *param)
    {
        for (;;) {
            /* bir cancellation point yok */
        }

        return NULL;
    }

Aşağıdaki örnekte ``pthread_cancel`` kullanıldığı halde thread bir cancellation point içerisine girmediği
için sonlanmayacaktır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);

            if (i == 5)
                if ((result = pthread_cancel(tid)) != 0)
                    exit_errno("pthread_cancel", result);
        }

        printf("waiting for the thread to finish...\n");

        if ((result = pthread_join(tid, NULL)) != 0)
            exit_errno("pthread_join", result);

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (;;) {
            /* bir cancellation point yok */
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

pthread_testcancel Fonksiyonu
-----------------------------

Peki bir thread'in akışı bu iptal noktalarına girmiyorsa onu dışarıdan nasıl sonlandırabiliriz? İşte bunun
için yalnızca bu işlevi yerine getirecek ``pthread_testcancel`` isimli bir fonksiyon bulundurulmuştur:

.. code-block:: c

    void pthread_testcancel(void);

Fonksiyonun parametresi yoktur. Fonksiyon bir şey yapmamakta yalnızca iptal noktası oluşturmaktadır.
Dolayısıyla bizim bu tür durumlarda bu fonksiyonu sürekli çağırmamız gerekir. Örneğin:

.. code-block:: c

     for (;;) {
        /* ... */
        pthread_testcancel();
    }

Aşağıda ``pthread_testcancel`` fonksiyonuna ilişkin bir örnek verilmiştir.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);

            if (i == 5)
                if ((result = pthread_cancel(tid)) != 0)
                    exit_errno("pthread_cancel", result);
        }

        printf("waiting for the thread to finish...\n");

        if ((result = pthread_join(tid, NULL)) != 0)
            exit_errno("pthread_join", result);

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (;;) {
            pthread_testcancel();
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Sonlandırma Biçiminin Değiştirilmesi: pthread_setcanceltype
===========================================================

Aslında bir thread'in ``pthread_cancel`` fonksiyonu karşısındaki davranışı değiştirilebilmektedir. Bunun için
iki POSIX fonksiyonu kullanılmaktadır.

``pthread_setcanceltype`` isimli fonksiyon thread'in sonlandırma biçimini belirlemekte kullanılmaktadır.
Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <thread.h>

    int pthread_setcanceltype(int type, int *oldtype);

Fonksiyonun birinci parametresi için sonlandırma biçimini belirten aşağıdaki iki değerden biri girilebilir:

- ``PTHREAD_CANCEL_DEFERRED``
- ``PTHREAD_CANCEL_ASYNCHRONOUS``

Burada ``PTHREAD_CANCEL_DEFERRED`` yukarıda açıkladığımız *iptal noktası fonksiyonlarına girildiğinde
sonlandırma* anlamına gelmektedir. Thread yaratıldığında thread'in varsayılan sonlandırma biçimi zaten
böyledir. ``PTHREAD_CANCEL_ASYNCHRONOUS`` değeri ise thread'in o anda iptal noktası olmadan doğrudan
sonlandırılacağı anlamına gelmektedir. Thread'in iptal noktası olmadan sonlandırılması durumuna dikkat
edilmelidir. Bir thread'in kritik bir işlem yaparken aniden sonlandırılmasının tasarıma da bağlı olarak
sorunlara yol açabilme potansiyeli vardır.

``pthread_setcanceltype`` fonksiyonunun ikinci parametresi önceki sonlandırma biçiminin yerleştirileceği
``int`` nesnenin adresini almaktadır. Linux sistemlerinde bu parametre ``NULL`` adres geçilebilir. Ancak POSIX
standartlarında böyle bir durum belirtilmemiştir. Fonksiyon başarı durumunda 0 değerine, başarısızlık
durumunda ``errno`` değerine geri dönmektedir.

Fonksiyonda bir thread ID belirtilmediğine dikkat ediniz. Yani biz başka bir thread'in sonlanma biçimini
değiştiremeyiz. Bu fonksiyonu hangi thread akışı çağırırsa o thread'in sonlanma biçimi değiştirilmektedir.

Aşağıdaki örnekte thread'in sonlandırma biçimi ``PTHREAD_CANCEL_ASYNCHRONOUS`` biçiminde değiştirilmiştir.
Dolayısıyla artık thread'e ``pthread_cancel`` uygulandığında thread cancellation point'e girmeden o anda ani
bir biçimde sonlandırılacaktır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        int result;
        int oldtype;

        if ((result = pthread_setcanceltype(PTHREAD_CANCEL_ASYNCHRONOUS, &oldtype)) != 0)
            exit_errno("pthread_setcancelstate", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);
            if (i == 5)
                if ((result = pthread_cancel(tid)) != 0)
                    exit_errno("pthread_cancel", result);
        }

        printf("waiting for the thread to finish...\n");

        if ((result = pthread_join(tid, NULL)) != 0)
            exit_errno("pthread_join", result);

        return 0;
    }

    void *thread_proc(void *param)
    {
        int oldtype;
        int result;

        if ((result = pthread_setcanceltype(PTHREAD_CANCEL_ASYNCHRONOUS, &oldtype)) != 0)
            exit_errno("pthread_setcanceltype", result)

        for (;;) {
            /* ... */
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Sonlandırma Durumunun Değiştirilmesi: pthread_setcancelstate
============================================================

Thread'in ``pthread_cancel`` fonksiyonu bağlamındaki sonlandırma durumunun değiştirilmesi için ise
``pthread_setcancelstate`` fonksiyonu kullanılmaktadır. Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_setcancelstate(int state, int *oldstate);

Fonksiyonun birinci parametresi aşağıdaki iki değerden biri olabilir:

- ``PTHREAD_CANCEL_ENABLE``
- ``PTHREAD_CANCEL_DISABLE``

``PTHREAD_CANCEL_ENABLE`` değeri thread'in ``pthread_cancel`` fonksiyonu ile sonlandırılabileceğini
belirtmektedir. ``PTHREAD_CANCEL_DISABLE`` değeri ise thread'in ``pthread_cancel`` fonksiyonu ile
sonlandırılamayacağını belirtmektedir. Thread'ler yaratıldığında sonlandırılabilir yani
``PTHREAD_CANCEL_ENABLE`` durumdadır. Thread eğer ``PTHREAD_CANCEL_DISABLE`` duruma sokulursa
``pthread_cancel`` fonksiyonu uygulandığında thread artık sonlandırılmaz. Ancak istek *askıda (pending)*
durumda kalır. Thread'in durumu daha sonra eğer ``PTHREAD_CANCEL_ENABLE`` hale getirilirse askıda olan
sonlandırma eylemi sonlandırma biçimine göre işleme alınır. Fonksiyonun ikinci parametresi eski sonlandırma
durumunun yerleştirileceği ``int`` nesnenin adresini almaktadır. Linux'ta bu değer ``NULL`` geçilebilirse de
POSIX standartlarında böyle bir davranış tanımlanmamıştır. Fonksiyon yine başarı durumunda 0 değerine,
başarısızlık durumunda ``errno`` değerine geri dönmektedir.

Aşağıdaki örnekte thread'in durumu ``PTHREAD_CANCEL_DISABLE`` yapılmıştır. Ana thread ``pthread_cancel``
uyguladığı halde thread sonlandırılmayacaktır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        for (int i = 0; i < 10; ++i) {
            printf("main thread: %d\n", i);
            sleep(1);

            if (i == 5)
                if ((result = pthread_cancel(tid)) != 0)
                    exit_errno("pthread_cancel", result);
        }

        printf("waiting for the thread to finish...\n");

        if ((result = pthread_join(tid, NULL)) != 0)
            exit_errno("pthread_join", result);

        return 0;
    }

    void *thread_proc(void *param)
    {
        int oldstat;
        int result;

        if ((result = pthread_setcancelstate(PTHREAD_CANCEL_DISABLE, &oldstat)) != 0)
            exit_errno("pthread_setcancelstate", result);

        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Thread'in Kendi ID Değerinin Elde Edilmesi: pthread_self
========================================================

Biz belli bir anda hangi thread akışının ilerlemekte olduğunu anlamak isteyebiliriz. Bunun için
``pthread_self`` isimli POSIX fonksiyonu kullanılmaktadır. ``pthread_self`` fonksiyonu, bu fonksiyonu çağıran
thread'in ID değerini vermektedir. Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    pthread_t pthread_self(void);

Fonksiyon başarısız olamamaktadır.

Programcı kendi thread'i ile ilgili birtakım işlemler yapmak istediğinde de bu fonksiyonu kullanabilmektedir.

Thread Özellikleri (Attributes)
===============================

Biz şimdiye kadar yarattığımız thread'lere özellik (attribute) bilgisi vermedik. ``pthread_create``
fonksiyonunun özellik parametresine ``NULL`` adres geçtik. Bu ``NULL`` adres thread'in default özelliklerle
yaratılacağını belirtiyordu. Şimdi thread özellikleri üzerinde duracağız. Ancak ``pthread_create``
fonksiyonunun prototipini yeniden anımsatmak istiyoruz:

.. code-block:: c

    #include <pthread.h>

    int pthread_create(pthread_t *restrict thread, const pthread_attr_t *restrict attr,
        void *(*start_routine)(void*), void *restrict arg);

Fonksiyonun ikinci parametresi yaratılacak thread'in özellik bilgilerini belirtmektedir.

Thread özellikleri ``pthread_attr_t`` türü ile temsil edilmektedir. ``pthread_attr_t`` türü ``<pthread.h>`` ve
``<sys/types.h>`` dosyalarında typedef edilmiştir. Tipik olarak bu ``pthread_attr_t`` türü bir yapı
belirtmektedir. Ancak POSIX standartları bu yapının elemanlarını açıklamamıştır. Yani bu yapının elemanları
sistemden sisteme, o sistemin özelliklerine göre değişebilmektedir. Thread'in özellik bilgileri bu yapının
içerisine ``pthread_attr_setxxx`` fonksiyonlarıyla set edilmekte ve ``pthread_attr_getxxx`` fonksiyonlarıyla
da get edilebilmektedir. (Bu durumu nesne yönelimli programlamadaki sınıflara benzetebilirsiniz. Nasıl
sınıfın veri elemanları sınıfın *private* bölümünde tutulup onlara getter/setter fonksiyonlarla erişiliyorsa
burada da aynı mantık izlenmiştir.)

Bir thread yaratılırken ona özellik girmek için şu adımlardan geçilmelidir:

1) Özellik Nesnesinin Yaratılması
---------------------------------

Önce ``pthread_attr_t`` türünden bir nesne yaratılır. Örneğin:

.. code-block:: c

    pthread_attr_t tattr;

2) Özellik Nesnesine İlk Değer Verilmesi: pthread_attr_init
-----------------------------------------------------------

Yaratılan bu nesneye ``pthread_attr_init`` fonksiyonuyla varsayılan değerler verilir. Fonksiyonun prototipi
şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_attr_init(pthread_attr_t *attr);

Fonksiyon ``pthread_attr_t`` türünden nesnenin adresini alarak nesneye ilk değer verir, başarı durumunda 0,
başarısızlık durumunda ``errno`` değeri ile geri dönmektedir. Fonksiyon, Linux'ta her zaman başarılı
olmaktadır. Ancak bazı sistemlerde bu ``pthread_attr_t`` yapısı içerisinde bazı göstericiler için alan tahsis
ediliyor olabilir ve bu tahsisat başarısızlıkla sonuçlanabilir. Bu durumda ``pthread_attr_init`` fonksiyonu
``ENOMEM`` değeri ile geri döner. ``ENOMEM`` ``errno`` değeri ``malloc``, ``calloc``, ``realloc`` gibi
fonksiyonlarda da kullanılan *not enough memory* durumunu anlatmaktadır. Örneğin:

.. code-block:: c

    if ((result = pthread_attr_init(&tattr)) != 0)
        exit_errno("pthread_attr_init", result);

3) Özelliklerin Set Edilmesi
----------------------------

``pthread_attr_t`` nesnesine ilk değer verildikten sonra artık thread özellikleri ``pthread_attr_setxxx``
fonksiyonlarıyla set edilebilir, ``pthread_attr_getxxx`` fonksiyonlarıyla da get edilebilir. Bazı thread
özellikleri bazı özel konulara ilişkindir. Dolayısıyla biz o özellikleri o konunun anlatıldığı yerde ele
alacağız. Örneğin ``pthread_attr_setstacksize`` fonksiyonu ile biz özellik nesnesine yaratılacak thread'in
stack uzunluğunu set edebiliriz:

.. code-block:: c

    if ((result = pthread_attr_setstacksize(&tattr, 65536)) != 0)
        exit_errno("pthread_attr_setstacksize", result);

4) Thread'in Yaratılması
------------------------

Artık set işlemleri de yapıldıktan sonra ``pthread_create`` fonksiyonu ile thread bu ``pthread_attr_t``
türünden nesnenin adresi verilerek yaratılabilir. Örneğin:

.. code-block:: c

    if ((result = pthread_create(&tid, &tattr, thread_proc, NULL)) != 0)
        exit_errno("pthread_create", result);

5) Özellik Nesnesinin Yok Edilmesi: pthread_attr_destroy
--------------------------------------------------------

Thread yaratıldıktan sonra ``pthread_attr_init`` fonksiyonuyla yapılan işlemler ``pthread_attr_destroy``
fonksiyonu ile geri alınabilir. Bu fonksiyon thread yaratıldıktan sonra hemen çağrılabilir. Yani
``pthread_create`` fonksiyonu bizim verdiğimiz ``pthread_attr_t`` nesnesinin adresini saklayıp kullanmak
yerine onun içerisindekileri ilgili yere kopyalamaktadır. ``pthread_attr_destroy`` fonksiyonunun prototipi
şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_attr_destroy(pthread_attr_t *attr);

Her ne kadar fonksiyonun geri dönüş değeri benzer biçimde başarı-başarısızlık belirtiyorsa da fonksiyonun
başarısız olması için bir neden yoktur. Linux sistemlerinde fonksiyon her zaman başarılı olmaktadır. Örneğin:

.. code-block:: c

    if ((result = pthread_attr_destroy(&tattr)) != 0)
        exit_errno("pthread_attr_destroy", result);

*glibc* ve diğer kütüphanelerdeki ``pthread_attr_destroy`` fonksiyonunun içi boştur. Yani bu fonksiyon şöyle
yazılmıştır:

.. code-block:: c

    int pthread_attr_destroy(pthread_attr_t *tattr)
    {
        return 0;
    }

O halde thread özelliklerini oluşturup thread'in bu özelliklerle yaratılması aşağıdaki gibi
yapılabilmektedir:

.. code-block:: c

    pthread_attr_t tattr;
    /* ... */

    if ((result = pthread_attr_init(&tattr)) != 0)
        exit_errno("pthread_attr_init", result);

    if ((result = pthread_attr_setxxx(&tattr, ...)) != 0)
        exit_errno("pthread_attr_setxxx", result);

    if ((result = pthread_create(&tid, &tattr, thread_proc, NULL)) != 0)
        exit_errno("pthread_create", result);

    if ((result = pthread_attr_destroy(&tattr)) != 0)
        exit_errno("pthread_attr_destroy", result);

Thread'in Stack Büyüklüğünün Belirlenmesi
=========================================

Bir thread'in kullanacağı stack büyüklüğü thread yaratılırken thread'in özellik bilgileriyle set
edilebilmektedir. Bunun için ``pthread_attr_setstacksize`` fonksiyonu kullanılmaktadır. Fonksiyonun prototipi
şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_attr_setstacksize(pthread_attr_t *attr, size_t stacksize);

Fonksiyonun birinci parametresi thread özelliklerine ilişkin ``pthread_attr_t`` türünden nesnenin adresini
almaktadır. İkinci parametresi ise stack uzunluğunu belirtmektedir. Eğer bu set işlemi yapılmazsa Linux
sistemlerinde *glibc* kütüphanesi default stack uzunluğunu x86 32 bit sistemlerinde 2 MB, x86 64 bit
sistemlerde 8 MB almaktadır.

``pthread_attr_init`` fonksiyonundan sonra biz bu özellik nesnesinden default stack uzunluğunu
``pthread_attr_getstacksize`` fonksiyonu ile elde edebiliriz:

.. code-block:: c

    #include <pthread.h>

    int pthread_attr_getstacksize(const pthread_attr_t *attr, size_t *stacksize);

Fonksiyonun birinci parametresi özellik nesnesini, ikinci parametresi stack uzunluğunun yerleştirileceği
``size_t`` türünden nesnenin adresini belirtmektedir. Fonksiyon başarı durumunda 0 değerine, başarısızlık
durumunda ``errno`` değerine geri dönmektedir.

Aşağıdaki örnekte önce varsayılan stack uzunluğu yazdırılmış, sonra yeni yaratılan thread'in 64K stack
kullanması sağlanmıştır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;
        pthread_attr_t tattr;
        size_t size;

        if ((result = pthread_attr_init(&tattr)) != 0)
            exit_errno("pthread_attr_init", result);

        if ((result = pthread_attr_getstacksize(&tattr, &size)) != 0)
            exit_errno("pthread_attr_getstacksize", result);

        printf("Default stack size: %zd\n", size);

        if ((result = pthread_attr_setstacksize(&tattr, 65536)) != 0)
            exit_errno("pthread_attr_getstacksize", result);

        if ((result = pthread_create(&tid, &tattr, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        if ((result = pthread_attr_destroy(&tattr)) != 0)
            exit_errno("pthread_attr_destroy", result);

        if ((result = pthread_join(tid, NULL)) != 0)
            exit_errno("pthread_join", result);

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

=============================================================
Thread Özellikleri, Thread Senkronizasyonu ve Mutex Nesneleri
=============================================================

Thread'lerin Detached Duruma Sokulması
======================================

Şimdi thread özellikleri kullanılarak thread'lerin nasıl *detached* duruma sokulacağı üzerinde duralım. (*detach*
sözcüğü İngilizce *attach* sözcüğünün ters anlamlısıdır. Bu bağlamda *koparılmış, ilişkisi kesilmiş* gibi anlamlara
gelmektedir.) Anımsanacağı gibi bir thread sonlandığında onun çıkış kodu ``pthread_join`` fonksiyonu ile elde edilip
thread hortlak olmaktan kurtarılıyordu. ``pthread_join`` fonksiyonu thread sonlanana kadar akışı bloke ediyordu. İşte
biz bir thread'i *detached* moda sokarsak artık thread sonlandığında otomatik olarak thread nesnesinin tuttuğu
kaynaklar boşaltılır. Dolayısıyla hortlak thread durumu ortadan kaldırılmış olur. Eğer biz çok sayıda thread yaratıp
bunları ``pthread_join`` ile beklemek istemiyorsak thread'leri *detached* moda sokmalıyız. Thread'ler yaratıldığında
varsayılan durumda *detached* değildir. Bu varsayılan duruma İngilizce *joinable* durum da denilmektedir.

*Detached* durumda bir thread ``pthread_join`` fonksiyonu ile beklenemez. POSIX standartları bu durumu
*tanımsız davranış (undefined behavior)* olarak nitelendirmiştir. Linux sistemlerinde detached bir thread
``pthread_join`` ile beklenmeye çalışılırsa ``pthread_join`` fonksiyonu ``EINVAL`` errno değeri ile başarısız
olmaktadır.

Thread Özellikleri ile Detached Thread Yaratmak
-----------------------------------------------

Bir thread'i *detached* moda sokmanın iki yolu vardır. Birincisi thread yaratılırken thread özellikleri ile bu
sağlanabilir. Bunun için ``pthread_attr_setdetachstate`` fonksiyonu kullanılmaktadır:

.. code-block:: c

    #include <pthread.h>

    int pthread_attr_setdetachstate(pthread_attr_t *attr, int detachstate);

Fonksiyonun birinci parametresi özellik nesnesini almaktadır. İkinci parametre şunlardan biri olabilir:

- ``PTHREAD_CREATE_DETACHED``
- ``PTHREAD_CREATE_JOINABLE``

``pthread_attr_init`` fonksiyonu default olarak zaten bu detached durumunu ``PTHREAD_CREATE_JOINABLE`` olarak set
etmektedir. Thread özellik parametresi ``NULL`` geçilerek yaratıldığında da *joinable* olur. Fonksiyon başarı
durumunda 0 değerine, başarısızlık durumunda errno değerine geri dönmektedir.

Aşağıdaki örnekte thread özellik bilgisi ile detached moda sokulmuştur.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;
        pthread_attr_t tattr;

        if ((result = pthread_attr_init(&tattr)) != 0)
            exit_errno("pthread_attr_init", result);

        if ((result = pthread_attr_setdetachstate(&tattr, PTHREAD_CREATE_DETACHED)) != 0)
            exit_errno("pthread_attr_setdetachstate", result);

        if ((result = pthread_create(&tid, &tattr, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        if ((result = pthread_attr_destroy(&tattr)) != 0)
            exit_errno("pthread_attr_destroy", result);

        printf("press ENTER to exit...\n");
        getchar();

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

pthread_detach Fonksiyonu
-------------------------

Thread'i *detached* moda sokmanın diğer bir yolu thread yaratıldıktan sonra ``pthread_detach`` fonksiyonunu
çağırmaktır. Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_detach(pthread_t thread);

Fonksiyon *detached* duruma sokulacak thread'in ID değerini parametre olarak almaktadır. Başarı durumunda 0 değerine,
başarısızlık durumunda errno değerine geri dönmektedir. Zaten detached durumda olan bir thread için bu çağrının
yapılması POSIX standartlarına göre *tanımsız davranışa* yol açmaktadır. Linux sistemlerinde *joinable* olmayan
thread'lerde bu fonksiyon başarısız olmakta ve ``EINVAL`` errno değeri ile geri dönmektedir. Thread fonksiyon
çağrıldığında zaten sonlanmışsa thread'in kaynakları yine otomatik olarak yok edilmektedir.

Aşağıdaki örnekte thread ``pthread_detach`` fonksiyonu ile detached duruma sokulmuştur.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc(void *param);
    void exit_errno(const char *msg, int eno);

    int main(void)
    {
        pthread_t tid;
        int result;

        if ((result = pthread_create(&tid, NULL, thread_proc, NULL)) != 0)
            exit_errno("pthread_create", result);

        if ((result = pthread_detach(tid)) != 0)
            exit_errno("pthread_detach", result);

        printf("press ENTER to exit...\n");
        getchar();

        return 0;
    }

    void *thread_proc(void *param)
    {
        for (int i = 0; i < 10; ++i) {
            printf("other thread: %d\n", i);
            sleep(1);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Thread Senkronizasyonu
======================

Thread'ler konusunun önemli bir bölümünü *thread senkronizasyonu* oluşturmaktadır. Thread'lerin belli bir amacı
birlikte gerçekleştirirken uyum içinde çalışması gerekebilmektedir. Özellikle ortak kaynaklara erişen thread'lerin bu
kaynakları bozmadan ya da kararsız durumda bırakmadan işleme sokması kritik önemdedir. Thread senkronizasyonunun
önemini anlatmak için basit bir örnek verebiliriz. İki thread aynı global değişkeni aşağıdaki gibi artırıyor olsun:

.. code-block:: c

    int g_count = 0;

    void *thread_proc1(void *param)
    {
        for (int i = 0; i < 1000000; ++i)
            ++g_count;

        return NULL;
    }

    void *thread_proc2(void *param)
    {
        for (int i = 0; i < 1000000; ++i)
            ++g_count;

        return NULL;
    }

Bu thread'lerin çalışması bittikten sonra bu global değişkenin 2000000 değerinde olması beklenir. Ancak gerçekte bu
durum muhtemelen sağlanamayacaktır. Çünkü artırım tek bir ++ operatörü ile yapılmış olsa bile aslında bu artırım
birden fazla makine komutuyla yapılabilmektedir. Örneğin:

.. code-block:: text

    MOV reg, g_count
    INC reg
    MOV g_count, reg

Burada thread'lerden birinin aşağıdaki noktada quantum süresini bitirdiğini düşünelim. Bu durumda işletim sistemi tam
o noktada thread'in çalışmasına ara verip CPU'ya başka bir thread'i atayacaktır:

.. code-block:: text

    MOV reg, g_count
    ---> Bu noktada preemptive olarak çalışmaya ara verilmiş olsun
    INC reg
    MOV g_count, reg

Burada görüldüğü gibi global değişkenin değeri CPU içerisinde bir yazmaca çekilmiştir. Ancak tam o sırada bağlamsal
geçiş (context switch) oluşmuştur. Bu sırada diğer bir thread bu CPU'ya ya da başka bir CPU'ya atanıp çalıştırılmış
olabilir. Böylece diğer thread global değişkeni artırmış olacaktır. Sonra yeniden bu thread CPU'ya atandığında kalınan
yerden çalışmaya devam edecektir:

.. code-block:: text

    INC reg
    MOV g_count, reg

.. figure:: _static/yaris-durumu.png
   :alt: İki thread'in aynı global değişkeni artırırken bir artırımın kaybolması
   :align: center

   Bağlamsal geçiş nedeniyle bir artırımın kaybolması (g_count başlangıçta 0)

Görüldüğü gibi çalışma devam ettiğinde global değişkenin o anki değeri yazmaçtaki önceki bir değerdir. Thread'ler
arası geçiş oluştuğunda işletim sisteminin o andaki thread'e ilişkin CPU yazmaçlarının değerlerini de saklayıp geri
yüklediğini anımsayınız. Buradaki problem ise bir işlemin bitirilmeden arada bir yerde kesintiye uğramasıyla
ilgilidir. Bu tür işlemlerde volatile anahtar sözcüğü bize bir fayda sağlamaz. Örneğin:

.. code-block:: c

    volatile int g_count;

volatile anahtar sözcüğü işlemin atomik yapılmasını garanti etmemektedir. volatile anahtar sözcüğü yalnızca
*ilgili nesne kullanıldığında o nesnenin güncel değeri için yeniden belleğe başvurunun yapılacağı* anlamına
gelmektedir. Yani burada nesne volatile yapılsa bile üretilen makine kodlarında bir farklılık oluşmayacaktır.

Atomik İşlemler ve Bekletme
---------------------------

Peki yukarıdaki problemin kaynağı nedir? İşte problemin asıl kaynağı *thread'lerin ansızın belli bir makine komutunda
preemptive biçimde quantum süresini doldurduklarında kesilebilmesi yani çalışmasına ara verilebilmesidir*. Peki bu
problem nasıl çözülebilir? İşte bu problem iki biçimde çözülebilir:

1) Söz konusu işlemlerin atomik bir biçimde yapılmasıyla: İşlemlerin atomik yapılması demek *o işlemler yapılırken
   hiç kesilme olmaması yani tek hamlede yapılması* demektir. Genellikle böyle bir durumu sağlamak mümkün olmaz. Tabii
   yukarıdaki örnekte artırma işlemi tek bir makine komutu ile yapılıyor olsaydı işlem atomik olurdu. Dolayısıyla
   yukarıdaki örnekte bir sorun oluşmazdı. Thread'ler arası geçiş makine komutları çalıştırılırken
   gerçekleşmemektedir. Bir makine komutunun çalışması bittikten sonra ancak diğeri henüz çalıştırılmadan
   gerçekleşebilmektedir. Yani makine komutları atomiktir. Ancak bu konunun ileride göreceğimiz gibi birden fazla
   işlemci ya da çekirdek söz konusu olduğunda bazı ayrıntıları vardır.

2) Söz konusu işlemler sırasında kesilme (bağlamsal geçiş) olsa da başka bir akışın bu işlemler bitene kadar
   bekletilmesiyle: Bu yöntem genellikle en çok başvurulan yöntemdir. Bu yöntemde işlemler sırasında ters bir noktada
   kesilme (bağlamsal geçiş) olabilir. Ancak geçilen thread eğer aynı ortak kaynağa erişiyorsa
   *thread, kesilen thread bu işlemi bitirene kadar* bekletilir.

Yukarıdaki gibi durumlar thread'lerle çalışmada çok sık karşımıza çıkmaktadır. Örneğin bir thread bir makineyi önce
reset edip bir konuma soksun:

.. code-block:: text

    - makine reset ediliyor
    - reset edilen makine belli bir konuma sokuluyor

Bu konuma sokma işlemi mutlaka reset'ten sonra yapılmak zorunda olsun. Şimdi makineye birden fazla thread'ten
eriştiğimizi düşünelim. Thread akışlarından biri aşağıdaki noktada kesilmiş olsun:

.. code-block:: text

    - makine reset ediliyor
        ---> thread akışı bu noktada kesilmiş olsun
    - reset edilen makine belli bir konuma sokuluyor

Bu thread kesilmişken başka bir thread bu makine üzerinde yukarıdaki iki işlemi kesilmeden yapmış olabilir. Bu durumda
bu thread çalışmasına devam ettiğinde reset edilmemiş makine üzerinde çalışıyor durumda olacaktır.

Thread senkronizasyonu genellikle *ortak kaynaklara* erişimde gerekmektedir. İki thread birbirinden bağımsız işlemler
yapıyorsa yani bunlar hiçbir ortak kaynağa erişmiyorsa bunların senkronize edilmesi için bir gerekçe yoktur.

Kritik Kod Blokları
===================

Başından sonuna kadar tek bir akış tarafından çalıştırılması gereken kodlara *kritik kod blokları (critical sections)*
denilmektedir. Kritik kod bloklarına bir thread girdiğinde orada thread akışı kesilebilir. Yani bağlamsal geçiş
oluşabilir. Ancak başka bir thread önceki thread o bloktan çıkana kadar o ortak kaynakla ilgili işlem yapmamalıdır.
Örneğin:

.. code-block:: text

    MOV reg, g_count
    INC reg
    MOV g_count, reg

Burası bir kritik kod bloğudur. Çünkü bu kod bloğu başından sonuna kadar tek bir thread tarafından çalıştırılmalıdır.
Bir thread bu kritik kod bloğunda kesilse bile önceki thread bu bloktan çıkana kadar, başka bir thread bu bloğa
girmemelidir.

Manuel Kritik Kod Oluşturma Çabası
----------------------------------

Kritik kod blokları manuel biçimde oluşturulamamaktadır. Örneğin aşağıdaki gibi bir çaba sonuçsuz kalacaktır:

.. code-block:: c

    int g_flag = 0;
    ...

    while (g_flag == 1)
        ;
    g_flag = 1;
    ...
    ...        KRİTİK KOD BLOĞU
    ...
    g_flag = 0;

Burada programcı g_flag değişkeni 1 olduğu sürece *başka bir thread kritik kodda olduğu için* beklemektedir. g_flag
değişkeni 0'a çekildiğinde akış döngüden çıkmakta ve g_flag yeniden 1 yapılmaktadır. Bu kodun iki önemli problemi
vardır. Birincisi kesilme döngüden çıkıldığında ancak henüz g_flag değişkenine 1 atanmadan gerçekleşebilir:

.. code-block:: c

    while (g_flag == 1)
        ;
    ---> DİKKAT BU NOKTADA KESİLME OLABİLİR
    g_flag = 1;
    ...
    ...        KRİTİK KOD BLOĞU
    ...
    g_flag = 0;

Bu durumda hem bu thread kritik koda girmiş olur, hem de henüz g_flag değişkeni 1 yapılmadığı için başka bir thread de
kritik koda girebilir. Yani burada kesilme ok ile gösterilen yerde gerçekleşirse birden fazla thread kritik koda
girebilmektedir.

.. figure:: _static/bayrak-problemi.png
   :alt: g_flag kullanıldığında iki thread'in birlikte kritik koda girmesi
   :align: center

   g_flag ile iki thread'in aynı anda kritik koda girmesi

Bu kodun ikinci problemi beklemenin *meşgul bir döngüde (busy loop)* yapılmasıdır. Yani burada bekleme bir döngü
içerisinde CPU zamanı harcanarak yapılmaktadır. Halbuki beklemenin CPU zamanı harcanmadan thread bloke edilerek yani
çalışma kuyruğundan çıkartılarak yapılması arzu edilir.

Senkronizasyon Nesneleri
========================

Peki kritik kod blokları nasıl oluşturulmaktadır? İşte kritik kod blokları
*çoğu zaman işletim sisteminin de işe karıştığı* birtakım *senkronizasyon nesneleriyle* oluşturulmaktadır. Bu
senkronizasyon nesneleri çekirdek moduna geçiş yapabilmektedir. Artık pek çok modern masaüstü ve mobil işlemci
*kullanıcı modunda* bazı senkronizasyon problemleri için *atomik bir biçimde çalışan* özel komutlar barındırmaktadır.
Linux sistemlerinde senkronizasyon nesneleri ismine *futex (fast user space mutex)* denilen bir sistem fonksiyonu
yoluyla gerçekleştirilmiştir. Burada ele alacağımız senkronizasyon nesneleri Linux'ta bu *futex* denilen sistem
fonksiyonu kullanılarak gerçekleştirilmiştir.

Mutex Nesneleri
===============

Kritik kod oluşturmak için en çok kullanılan senkronizasyon nesnelerinden biri *mutex* denilen nesnelerdir. Mutex
sözcüğü *mutual exclusion* sözcüklerinden kısaltma yapılarak uydurulmuştur. Mutex nesneleri pek çok farklı işletim
sisteminde benzer biçimlerde bulunmaktadır.

UNIX/Linux sistemlerinde mutex nesneleri tipik olarak şu aşamalardan geçilerek kullanılmaktadır:

Mutex Nesnesinin Yaratılması ve Yok Edilmesi
--------------------------------------------

1) Mutex nesneleri pthread_mutex_t türü ile temsil edilmiştir. Bu tür ismi <pthread.h> ve <sys/types.h> dosyaları
   içerisinde typedef edilmiş durumdadır. POSIX standartlarına göre pthread_mutex_t türü herhangi bir tür olarak
   typedef edilmiş olabilir. Örneğin Linux'ta bu tür bir yapı (birliğin içerisinde bir yapı) biçiminde typedef
   edilmiştir. Programcı pthread_mutex_t türünden global bir nesne tanımlamalıdır. Örneğin:

.. code-block:: c

    pthread_mutex_t g_mutex;

Bu nesneye ilkdeğer vermenin iki yolu vardır. İlk değer doğrudan ``PTHREAD_MUTEX_INITIALIZER`` isimli makro
kullanılarak verilebilir. Bu makro tipik olarak küme parantezleri içerisinde yapıya ilkdeğer verme biçiminde
açılmaktadır. Örneğin:

.. code-block:: c

    pthread_mutex_t g_mutex = PTHREAD_MUTEX_INITIALIZER;

Mutex nesnesine ilkdeğer vermenin ikinci yolu ``pthread_mutex_init`` fonksiyonunu kullanmaktır. Fonksiyonun prototipi
şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_mutex_init(pthread_mutex_t *restrict mutex, const pthread_mutexattr_t *restrict attr);

Fonksiyonun birinci parametresi ilk değer verilecek mutex nesnesinin adresini, ikinci parametresi ise mutex nesnesinin
bazı özelliklerini belirten *özellik nesnesinin* adresini almaktadır. Mutex özellikleri daha sonra ele alınacaktır. Bu
ikinci parametreye ``NULL`` adres geçilirse mutex varsayılan özelliklerle yaratılır. Fonksiyon başarı durumunda 0
değerine, başarısızlık durumunda errno değerine geri dönmektedir. Örneğin:

.. code-block:: c

    if ((result = pthread_mutex_init(&g_mutex, NULL)) != 0)
        exit_errno("pthread_mutex_init", result);

Mutex nesnesi ``PTHREAD_MUTEX_INITIALIZER`` makrosuyla yaratıldığında mutex nesnesinin özellik bilgisi de varsayılan
değerlerle oluşturulmaktadır. Yani aşağıdaki iki ilkdeğer verme biçimi eşdeğerdir:

.. code-block:: c

    pthread_mutex_t g_mutex = PTHREAD_MUTEX_INITIALIZER;
    pthread_mutex_init(&g_mutex, NULL);

Tabii bir mutex nesnesine yalnızca bir kez ilkdeğer vermeliyiz. POSIX standartlarına göre nesneye birden fazla kez
ilkdeğer vermek tanımsız davranışa yol açmaktadır.

Programcı mutex nesnesinin kullanımı bittikten sonra ``pthread_mutex_destroy`` fonksiyonu ile onu boşaltmalıdır.
Aslında bazı sistemlerde bu ``pthread_mutex_destroy`` fonksiyonu boşaltım için bir şey yapmamaktadır. Yani bazı
sistemlerde bu aslında içi boş bir fonksiyondur. Ancak POSIX standartlarına göre mutex nesnesi yaratılırken birtakım
tahsisatlar yapılmış olabilir ve bu tahsisatların geri alınması ``pthread_mutex_destroy`` fonksiyonuyla
sağlanmaktadır. Yine bazı sistemlerde mutex nesnesine ``PTHREAD_MUTEX_INITIALIZER`` makrosuyla ilk değer verilmişse
onun boşaltımının yapılması gerekmeyebilmektedir. Ancak POSIX standartlarına göre nesneye makro ile ilkdeğer verilmiş
olsa bile nesnenin boşaltımı yine yapılmalıdır.

.. code-block:: c

    #include <pthread.h>

    int pthread_mutex_destroy(pthread_mutex_t *mutex);

Fonksiyon, mutex nesnesinin adresini parametre olarak alır. Başarı durumunda 0 değerine, başarısızlık durumunda errno
değerine geri döner. *glibc* kütüphanesinde bu fonksiyon bir şey yapmamaktadır. Ancak POSIX standartlarına göre bu
fonksiyonun çağrılması gerekir. Çünkü yukarıda da belirttiğimiz gibi ``pthread_mutex_init`` fonksiyonu içerisinde
dinamik tahsisatlar yapılmış olabilir ve bu tahsisatların geri alınması gerekebilir. Örneğin:

.. code-block:: c

    if ((result = pthread_mutex_destroy(&g_mutex)) != 0)
        exit_errno("pthread_mutex_destroy", result);

Burada bir noktayı yeniden vurgulamak istiyoruz: POSIX standartlarına göre mutex nesnesine
``PTHREAD_MUTEX_INITIALIZER`` makrosuyla ilkdeğer verilmiş olsa bile destroy işleminin yapılması gerekmektedir. Ancak
pek çok programcı bu tür durumlarda destroy işlemini yapmamaktadır. *glibc* kütüphanesinde ve diğer POSIX
kütüphanelerinde bu durumda destroy işleminin yapılmaması bir soruna yol açmamaktadır.

Peki mademki ``PTHREAD_MUTEX_INITIALIZER`` makrosu daha pratik bir kullanım sunmaktadır, o halde neden
``pthread_mutex_init`` fonksiyonuna gereksinim duyulmuştur? İşte bazen mutex nesneleri dinamik bir biçimde de tahsis
edilebilmektedir. Örneğin bir yapı nesnesini senkronize etmek için bir mutex kullanılacaksa, mutex o yapının
içerisinde yapı elemanı olarak bildirilir. Bu durumda ona statik biçimde makroyla ilk değer vermek mümkün olmaz. Çünkü
Klasik C'de bir yapı nesnesine küme parantezleri ile atama yapamayız. (C99 ile birlikte ismine *compound literals*
denilen bir sentaks ile bu durum mümkün hale getirilmiştir.)

Örneğin (kontroller ihmal edilmiştir):

.. code-block:: c

    struct INFO {
        int a;
        int b;
        int c;
        pthread_mutex_t mutex;
    };
    /* ... */

    struct INFO *info;

    info = (struct INFO *)malloc(sizeof(struct INFO));

    pthread_mutex_init(&info->mutex, NULL);

Ayrıca ``pthread_mutex_init`` fonksiyonu aynı zamanda mutex özelliklerinin de belirtilmesine olanak sağlamaktadır.
Bu konuyu izleyen paragraflarda ele alacağız.

Mutex ile Kritik Kod Oluşturulması
----------------------------------

2) Mutex nesneleriyle kritik kod bloğu aşağıdaki gibi oluşturulmaktadır:

.. code-block:: c

    if ((result = pthread_mutex_lock(&g_mutex)) != 0)
        exit_errno("pthread_mutex_lock", result);
    ...
    ...        <KRİTİK KOD>
    ...
    if ((result = pthread_mutex_unlock(&g_mutex)) != 0)
        exit_errno("pthread_mutex_unlock", result);

Görüldüğü gibi kritik kodun başında ``pthread_mutex_lock`` fonksiyonu, sonunda da ``pthread_mutex_unlock`` fonksiyonu
çağrılmıştır. Mutex nesneleri, işletim sistemlerinde *thread temelinde sahipliği (ownership) alınan* nesnelerdir. Bir
thread, ``pthread_mutex_lock`` fonksiyonuna girdiğinde mutex nesnesinin sahipliğinin başka bir thread tarafından
alınıp alınmadığı fonksiyonda kontrol edilmektedir. Eğer mutex nesnesinin sahipliği başka bir thread tarafından
alınmışsa yani mutex nesnesi zaten *kilitlenmişse (lock edilmişse)* bu durumda ``pthread_mutex_lock`` fonksiyonu
thread'i bloke eder, ta ki mutex'in sahipliğini alan thread ``pthread_mutex_unlock`` fonksiyonu ile mutex'in
sahipliğini bırakana kadar. Eğer mutex'in sahipliği herhangi bir thread tarafından alınmamışsa yani mutex kilitli
değilse, bu durumda ``pthread_mutex_lock`` fonksiyonu mutex'in sahipliğini alır (yani onu kilitler) ve akış kritik
koda girer. Mutex kilitliyken diğer thread akışlarının ``pthread_mutex_lock`` fonksiyonunda bloke edilerek (yani CPU
zamanı harcamadan) bekletildiğine dikkat ediniz. Mutex nesnesinin kilidi onu kilitleyen thread tarafından açıldığında
``pthread_mutex_lock`` fonksiyonunda bloke olmuş olan thread'lerden biri mutex'in sahipliğini alarak (yani onu
kilitleyerek) kritik koda girecektir. Böylece kritik kod içerisinde başından sonuna kadar tek bir thread akışı
bulunuyor olacaktır. Ancak ``pthread_mutex_lock`` fonksiyonunda birden fazla thread'in bloke olması durumunda mutex'in
kilidi açıldığı zaman hangi thread'in mutex'in sahipliğini alacağı konusunda işletim sistemleri bir garanti
vermemektedir. Yani burada bir FIFO sisteminin uygulanacağının bir garantisi yoktur. ``pthread_mutex_lock`` ve
``pthread_mutex_unlock`` fonksiyonlarının prototipleri şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_mutex_lock(pthread_mutex_t *mutex);
    int pthread_mutex_unlock(pthread_mutex_t *mutex);

.. figure:: _static/mutex-akisi.png
   :alt: İki thread'in mutex ile kritik koda sırayla girmesi
   :align: center

   Mutex ile kritik koda girişin sıraya sokulması

Fonksiyonlar parametre olarak mutex nesnesinin adresini alırlar. Başarı durumunda 0 değerine, başarısızlık durumunda
errno değerine geri dönerler.

Tabii kritik kodun tek bir yerde bulunması gerekmemektedir. Önemli olan aynı mutex nesnesinin kullanılıyor olmasıdır.
Örneğin thread'lerden biri bir fonksiyonda aşağıdaki gibi bir kritik kod bloğu ile karşılaşmış olabilir:

.. code-block:: c

    if ((result = pthread_mutex_lock(&g_mutex)) != 0)
        exit_errno("pthread_mutex_lock", result);
    ...
    ...        <KRİTİK KOD>
    ...
    if ((result = pthread_mutex_unlock(&g_mutex)) != 0)
        exit_errno("pthread_mutex_unlock", result);

Başka bir thread de başka bir fonksiyonda aşağıdaki gibi bir kritik kod bloğuyla karşılaşmış olabilir:

.. code-block:: c

    if ((result = pthread_mutex_lock(&g_mutex)) != 0)
        exit_errno("pthread_mutex_lock", result);
    ...
    ...        <KRİTİK KOD>
    ...
    if ((result = pthread_mutex_unlock(&g_mutex)) != 0)
        exit_errno("pthread_mutex_unlock", result);

Burada kullanılan mutex nesneleri aynı nesnedir. Dolayısıyla iki thread de aynı mutex nesnesini kilitlemeye
çalışmaktadır. O halde thread'lerden biri o fonksiyonda kritik koda girerse, diğer bir thread başka bir fonksiyonda
diğer kritik koda giremez.

Normal olarak programcının her paylaşılan kaynak için ayrı bir mutex nesnesini bulundurması gerekir. Örneğin global
bir bağlı liste söz konusu olsun. Bu bağlı liste üzerinde eleman ekleme, eleman silme ve arama işlemlerini yapan üç
fonksiyon bulunuyor olsun:

.. code-block:: c

    add_item(...)
    {
        ...
    }

    remove_item(...)
    {
        ...
    }

    search_item(...)
    {
        ...
    }

Burada bir thread eleman eklerken diğer thread'lerin bu iş bitene kadar eleman silmeye çalışmaması ya da bağlı listede
arama yapmaması gerekir. Ya da bir thread eleman silerken diğer thread'lerin diğer işleri yapmaması gerekir. O halde
bu üç fonksiyonda aynı mutex kullanılarak kritik kod oluşturulmalıdır. Örneğin (sembolik kodlar kullanıyoruz):

.. code-block:: c

    pthread_mutex_t g_llmutex = PTHREAD_MUTEX_INITIALIZER;

    add_item(...)
    {
        pthread_mutex_lock(&g_llmutex);
        <eleman ekleniyor>
        pthread_mutex_unlock(&g_llmutex);
    }

    remove_item(...)
    {
        pthread_mutex_lock(&g_llmutex);
        <eleman siliniyor>
        pthread_mutex_unlock(&g_llmutex);
    }

    search_item(...)
    {
        pthread_mutex_lock(&g_llmutex);
        <eleman aranıyor>
        pthread_mutex_unlock(&g_llmutex);
    }

Yukarıda da belirttiğimiz gibi mutex nesnelerinin thread temelinde sahipliği söz konusudur. Yani mutex nesnesinin
sahipliği ``pthread_mutex_lock`` fonksiyonu ile alındığında, ancak alan thread nesnenin sahipliğini
``pthread_mutex_unlock`` fonksiyonuyla bırakabilir. Yani biz başka bir thread'in kilitlediği mutex nesnesinin kilidini
açamayız. POSIX standartlarına göre sahipliği alınmamış olan bir mutex nesnesini unlock etmeye çalışmak mutex
özelliklerine bağlı olarak *tanımsız davranışa* yol açabileceği gibi ``pthread_mutex_unlock`` fonksiyonunun başarısız
olmasına da yol açabilmektedir. Normal mutex nesneleri (yani varsayılan özellikle yaratılmış mutex nesneleri) için
POSIX standartları sahipliğini almayan thread'in mutex nesnesinin kilidini açmaya çalışmasının *tanımsız davranışa*
yol açacağını belirtmektedir.

Yardımcı Mutex Fonksiyonları
----------------------------

3) Mutex nesneleri için bazı yardımcı fonksiyonlar da bulunmaktadır. Örneğin, biz bir mutex nesnesi kilitliyken bloke
   olmayı istemeyip *madem nesne kilitli o zaman ben de başka şeyler yapayım* diyebiliriz. Bu işlem
   ``pthread_mutex_trylock`` fonksiyonuyla sağlanabilmektedir. Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_mutex_trylock(pthread_mutex_t *mutex);

Fonksiyon parametre olarak mutex nesnesinin adresini almaktadır. Başarı durumunda 0 değerine, başarısızlık durumunda
errno değerine geri dönmektedir. Eğer mutex nesnesi zaten başka bir thread tarafından kilitlenmişse fonksiyon bloke
olmaz ve ``EBUSY`` errno değeri ile geri döner. Örneğin:

.. code-block:: c

    result = pthread_mutex_trylock(&g_mutex);
    if (result != 0)
        if (result == EBUSY) {
            <başka bir şeyler yap>
        }
        else
            exit_errno("pthread_mutex_trylock", result);

Bu örnekte ``pthread_mutex_trylock`` fonksiyonu başarısız olduğunda errno değeri ``EBUSY`` ise başka birtakım işlemler
yapılmaktadır.

``pthread_mutex_timedlock`` isimli fonksiyon, ``pthread_mutex_lock`` fonksiyonunun *zaman aşımlı (timeout)*
biçimidir. Fonksiyonun prototipi şöyledir:

.. code-block:: c

    #include <pthread.h>

    int pthread_mutex_timedlock(pthread_mutex_t *mutex, const struct timespec *abstime);

Fonksiyonun birinci parametresi mutex nesnesinin adresini, ikinci parametresi de mutlak zamana ilişkin timespec yapı
nesnesinin adresini almaktadır. Burada zaman aşımı mutlak zamana ilişkindir. Yani biz örneğin 5 saniyelik bir zaman
aşımı vereceksek önce 01/01/1970'ten geçen saniye sayısını elde edip onun üzerine 5 saniye katarak bu fonksiyona
vermeliyiz. Örneğin:

.. code-block:: c

    struct timespec ts;
    /*... */

    if (clock_gettime(CLOCK_REALTIME, &ts) == -1)
        exit_sys("clock_gettime");
    ts.tv_sec += 5;

    result = pthread_mutex_timedlock(&g_mutex, &ts);
    if (result != 0) {
        if (result == ETIMEDOUT) {
            <fonksiyon zaman aşımından dolayı sonlandı>
        }
        else
            exit_errno("pthread_mutex_timedlock", result);
    }

``pthread_mutex_timedlock`` fonksiyonunun blokesi eğer zaman aşımının dolması nedeniyle çözülmüşse bu durumda
fonksiyon ``ETIMEDOUT`` errno değeriyle geri dönmektedir. Yani fonksiyon 0 ile geri dönerse mutex nesnesinin
sahipliği alınmıştır, ``ETIMEDOUT`` değeri ile geri dönerse zaman aşımından dolayı bloke çözülmüştür ve diğer errno
değerlerinden biriyle geri dönerse çağrı başarısız olmuştur.

Bazı algoritmalarda *kilitlenme (deadlock)* problemlerinin çözümü zor olabilmektedir. Bu tür durumlarda son çare
olarak bu fonksiyon kullanılabilmektedir. Bazen makul bir süre aşıldığında arka planda belirli işlemlerin yapılması da
gerekebilmektedir. Bu tür seyrek durumlarda da ``pthread_mutex_timedlock`` fonksiyonu kullanılabilmektedir. Ancak bu
fonksiyona toplamda çok seyrek gereksinim duyulmaktadır.

Mutex Örnekleri
===============

Ortak Global Değişkenin Artırılması
-----------------------------------

Aşağıdaki örnekte iki thread kritik kod bloğu içerisinde aynı global değişkeni 1000000 kez artırmıştır. Bu durumda
global değişken olması gerektiği değerde (2000000) olacaktır.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <pthread.h>

    void *thread_proc1(void *param);
    void *thread_proc2(void *param);
    void exit_errno(const char *msg, int eno);

    pthread_mutex_t g_mutex;

    int g_count = 0;

    int main(void)
    {
        pthread_t tid1, tid2;
        int result;

        if ((result = pthread_mutex_init(&g_mutex, NULL)) != 0)
            exit_errno("pthread_mutex_init", result);

        if ((result = pthread_create(&tid1, NULL, thread_proc1, NULL)) != 0)
            exit_errno("pthread_create", result);

        if ((result = pthread_create(&tid2, NULL, thread_proc2, NULL)) != 0)
            exit_errno("pthread_create", result);

        if ((result = pthread_join(tid1, NULL)) != 0)
            exit_errno("pthread_join", result);

        if ((result = pthread_join(tid2, NULL)) != 0)
            exit_errno("pthread_join", result);

        printf("%d\n", g_count);

        if ((result = pthread_mutex_destroy(&g_mutex)) != 0)
            exit_errno("pthread_mutex_destroy", result);

        return 0;
    }

    void *thread_proc1(void *param)
    {
        int result;

        for (int i = 0; i < 1000000; ++i) {
            if ((result = pthread_mutex_lock(&g_mutex)) != 0)
                exit_errno("pthread_mutex_lock", result);

            ++g_count;

            if ((result = pthread_mutex_unlock(&g_mutex)) != 0)
                exit_errno("pthread_mutex_unlock", result);
        }

        return NULL;
    }

    void *thread_proc2(void *param)
    {
        int result;

        for (int i = 0; i < 1000000; ++i) {
            if ((result = pthread_mutex_lock(&g_mutex)) != 0)
                exit_errno("pthread_mutex_lock", result);

            ++g_count;

            if ((result = pthread_mutex_unlock(&g_mutex)) != 0)
                exit_errno("pthread_mutex_unlock", result);
        }

        return NULL;
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }

Makinenin Konuma Sokulması
--------------------------

Aşağıdaki örnekte iki thread de bir makineyi 1'den 5'e kadar konuma sokmaktadır. Ancak bu işlemlerin iç içe geçmesi
istenmemektedir. Çünkü thread'lerden biri örneğin makineyi 1, 2 ve 3 konumuna sokup bağlamsal geçiş oluşursa ve diğer
bir thread aynı makineyi yeniden konumlandırırsa akış yeniden ilk thread'e geldiğinde bu thread makinenin 3 numaralı
konumda olduğu varsayımıyla işlemlerine devam edecektir. Halbuki makinenin konumu bozulmuştur. İşte bu durumda bir
thread makine ile işlem yaparken o işlemin tüm adımlarını bitirene kadar diğer thread'ler onu beklemelidir.

Örnekte rastgele beklemeler de uygulanmıştır. Burada thread'lerin sırasıyla kritik koda girmesinin zorunlu olmadığına
dikkat ediniz. Bu örneği mutex kontrolünü mutex kodlarını devre dışı bırakarak da deneyiniz.

.. code-block:: c

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>
    #include <unistd.h>
    #include <pthread.h>

    void *thread_proc1(void *param);
    void *thread_proc2(void *param);
    void do_something(const char *name);
    void exit_errno(const char *msg, int eno);

    pthread_mutex_t g_mutex = PTHREAD_MUTEX_INITIALIZER;

    int main(void)
    {
        pthread_t tid1, tid2;
        int result;

        if ((result = pthread_create(&tid1, NULL, thread_proc1, "thread1")) != 0)
            exit_errno("pthread_create", result);

        if ((result = pthread_create(&tid2, NULL, thread_proc2, "thread2")) != 0)
            exit_errno("pthread_create", result);

        if ((result = pthread_join(tid1, NULL)) != 0)
            exit_errno("pthread_join", result);

        if ((result = pthread_join(tid2, NULL)) != 0)
            exit_errno("pthread_join", result);

        if ((result = pthread_mutex_destroy(&g_mutex)) != 0)
            exit_errno("pthread_mutex_destroy", result);

        return 0;
    }

    void *thread_proc1(void *param)
    {
        const char *name = (const char *)param;

        for (int i = 0; i < 10; ++i)
            do_something(name);

        return NULL;
    }

    void *thread_proc2(void *param)
    {
        const char *name = (const char *)param;

        for (int i = 0; i < 10; ++i)
            do_something(name);

        return NULL;
    }

    void do_something(const char *name)
    {
        int result;

        if ((result = pthread_mutex_lock(&g_mutex)) != 0)
            exit_errno("pthread_mutex_lock", result);

        printf("%s: 1. Step\n", name);
        usleep(rand() % 300000);
        printf("%s: 2. Step\n", name);
        usleep(rand() % 300000);
        printf("%s: 3. Step\n", name);
        usleep(rand() % 300000);
        printf("%s: 4. Step\n", name);
        usleep(rand() % 300000);
        printf("%s: 5. Step\n", name);
        usleep(rand() % 300000);
        printf("-----------------------\n");

        if ((result = pthread_mutex_unlock(&g_mutex)) != 0)
            exit_errno("pthread_mutex_unlock", result);
    }

    void exit_errno(const char *msg, int eno)
    {
        fprintf(stderr, "%s: %s\n", msg, strerror(eno));
        exit(EXIT_FAILURE);
    }
