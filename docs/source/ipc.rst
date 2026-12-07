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
protokol ailesidir. Biz kitabımızda önce aynı makinenin prosesleri arasındaki haberleşme yöntemlerini inceleyeceğiz,
daha sonra başka bir bölümde farklı makinelerin prosesleri arasındaki haberleşme yöntemleri üzerinde duracağız. O
bölümde IP protokol ailesini ve TCP/UDP haberleşmelerini ayrıntılı bir biçimde ele alacağız.

Aynı makinenin prosesleri arasındaki haberleşmeler işletim sistemine bağlı bir biçimde yani işletim sistemine
özgü bir biçimde yürütülmektedir. Ancak aynı makinenin prosesleri arasındaki haberleşmeler için işletim
sistemlerinde birbirine benzer yöntemler kullanılmaktadır. Örneğin *boru (pipe)* haberleşmesi UNIX/Linux 
sistemleriyle Windows sistemleri arasında benzer biçimde yürütülmektedir. *Paylaşılan bellek
alanları (shared memory)* denilen haberleşme yöntemi de yine UNIX/Linux sistemleriyle Windows sistemlerinde
benzer biçimde uygulanmaktadır. Ancak bazı işletim sistemlerinde o sisteme özgü özel yöntemler de
bulunabilmektedir. Tabii biz kitabımızda UNIX/Linux sistemlerindeki proseslerarası haberleşme yöntemleri
üzerinde duracağız.

Proseslerarası haberleşme mekanizmasının iki yönü vardır. Birincisi iki prosesin haberleşeceği bir ortamın
oluşturulmasıdır. İkincisi ise bu ortamın senkronize bir biçimde kullanılmasıdır. Yani proseslerarası
haberleşme bir senkronizasyon sağlanarak gerçekleştirilmelidir. Biz bu bölümde sürecin senkronizasyon kısmı
üzerinde durmayacağız. Thread senkronizasyonu thread'lerin anlatıldığı kısımda ele alınacaktır.

Proseslerarası haberleşme için İngilizce yaygın biçimde *IPC* kısaltması kullanılmaktadır. Biz de kitabımızda 
bazen bu kısaltmayı kullanacağız. 

İzleyen bölümlerde UNIX/Linux sistemlerinde aynı makinenin prosesleri arasındaki haberleşme yöntemlri tek tek ele alınıp
açıklanmaktadır. 
