#################################
**UNIX/Linux Sistem Programlama**
#################################

.. meta::
   :description: UNIX/Linux sistem programlama: dosya sistemi, prosesler, proseslerarası haberleşme, POSIX fonksiyonları ve Linux sistem çağrıları üzerine Türkçe kitap.
   :keywords: Linux programlama, UNIX programlama, sistem programlama, işletim sistemleri, POSIX, Linux çekirdeği, Linux sistem çağrıları, dosya sistemi, proseslerarası haberleşme, boru haberleşmesi, paylaşılan bellek alanları, mesaj kuyrukları

.. rst-class:: lead

   Bu kitap **Kaan ASLAN** tarafından onun *C ve Sistem Programcıları Derneği*'nde verdiği **UNIX/Linux Sistem Programlama** 
   kursundaki kurs notları temel alınarak oluşturulmuştur. 
   
   Kitaptaki içerik belli bir kaynak referans alınarak oluşturulmamıştır ve içeriğin oluşturulmasında yapay zeka araçlarından 
   faydalanılmamıştır. Bu bakımdan içerik tamamen özgündür. 

   Kurs notlarının kitap haline getirilmesinde önemli katkılarda bulunan **Ahmet CEFAKAR**'a ve **Oğuzhan KARA**'ya teşekkür 
   ederiz.

   Kitabımızın konusu ile ilgili en önemli kaynaklar *Kaynaklar* bölümünde listelenmiştir. **W. Stevens**'in (sonradan **Stephen 
   Rago** da eklemeler yapmıştır) **Advanced Programming in the UNIX Envirionment** literatürün en önemli yabancı kitabı
   durumundadır ve güncelliğini halen büyük ölçüde devam ettirmektedir. 
   
   Kitabımızı diğer yabancı kaynaklardan ayıran en önemli farklılıkları şunlardır:

   - Daha kapsamlı ve ayrıntılı olması
   - Daha pedagojik olması
   - Örnek kodlarla desteklenmiş olması

   Bu kitap oluşturulma aşamasındadır, içerik sürekli güncellenmektedir. Dokümanın kurs formatındaki saf metin haline 
   aşağıdaki bağlantıdan erişebilirsiniz: 

   https://github.com/CSD-1993/KursNotlari

----

.. rubric:: Ön Gereksinimler

Okuyucunun C programlama diline hâkim olduğu varsayılmaktadır. 

----

.. toctree::
   :maxdepth: 2
   :caption: Contents:
   :numbered:

   introduction
   commandlinearguments
   basics
   filedirectoryoperations
   protectionmechanism
   stdiobuffering
   processcreation
   environment
   exec
   fileaccessdetails
   timesharing
   pagingvirtualmemory
   ipc
   pipe
   messagequeue
   sharedmemory
   memorymappedfiles
   threads
   
   