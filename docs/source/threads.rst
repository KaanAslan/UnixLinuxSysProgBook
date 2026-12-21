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
yaratılmaktadır. Bu thread'e prosesin ana thread'i (*main thread*) denilmektedir. (Yani bir proses birden fazla
thread'e sahipken ``fork`` işlemi yapılsa bile yeni yaratılan alt proses tek bir thread ile yaratılmaktadır.)
O tek thread çalışmaya ``fork`` işleminin yapıldığı thread'in koduyla başlamaktadır. Prosesin diğer thread'leri 
proses yaratıldıktan sonra programcı tarafından yaratılmaktadır. ``exec`` işlemi yapıldığında yine prosesin tüm 
thread'leri yok edilir. ``exec`` yapılan program ``exec`` yapan thread'le çalışmaya başlar. Bu thread yenş programıon ana 
thread'i olur. Örneğin biz ``fork`` ve ``exec`` ile *sample* programını çalıştırdığımızda *sample* programı çalışmasına 
tek bir thread ile başlamaktadır. Bu *sample* programının ana thread'idir. Artık diğer thread'lerin yaratılması *sample* 
programındaki kodlarla yapılmaktadır.