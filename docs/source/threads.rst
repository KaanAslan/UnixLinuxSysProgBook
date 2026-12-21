================
Thread İşlemleri
================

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