Kinect sensör ile araba kontrolü uygulamasında kinect 1.8 sdk kullanılmıştır. Kullanıcının hareketleri ile arabanın kontrolü sağlanmıştır.Bu bölümde kinect sensör karşısına geçen kullanıcının hareketleri modellenmesi anlatılacaktır. Arabanın hareketleri 4 temel altında toplanmıştır. Bu hareketler ileri, geri, sağa doğru hareket ve sola doğru harekettir. Arabaya ileri hareketi komutu için kullanıcının iki kolunun havaya kaldırılması olarak modellenmiştir. Programda elimizi temsil eden noktanın omzumuzu temsil eden noktaya y eksenine göre büyüklüğü kontrol edilmiştir. Şekil 1.1 ile ileri komutu modeli gösterilmiştir.

![](https://i.hizliresim.com/kWYY0D.jpg) 

Şekil 1.1 İleri Komutu Modeli

Arabanın sağa doğru yönelimi ise sadece sağ elin sağ omuzu belirten noktadan y eksenine göre yüksek olmasında çalışacaktır ve 1 komutunu arabaya iletecektir. Şekil 1.2 ile kullanıcının sağ komutu modeli gösterilmektedir.

![](https://i.hizliresim.com/MvllBg.jpg)

Şekil 1.2 Sağa Yönelim Komutu Modeli

Sola doğru yönelim için kullanıcı aynı sağ tarafta yaptığı modeli sol tarafa uygular. Sol eli sol omzundan y eksenine göre fazla olmasına bağlı olarak komut çalışır. 2 sayısı ile bu model ilişkilendirilmiştir. Arabaya 2 komutunu gönderir. Şekil 1.3 ile gösterilmiştir.

![](https://i.hizliresim.com/29QQoA.jpg)

Şekil 1.3 Sola Yönelim Komutu Modeli

Tüm motorları durdurularak aracın durmasını ise iki elinde kalça seviyesine y eksenine göre az olması durumu modellenmiştir. 3 sayısı ile ilişkilendirilmiştir ve araca 3 komutunu göndermektedir. Şekil 1.4 ile gösterilmiştir.

![](https://i.hizliresim.com/vpooA4.jpg)

Şekil 1.4 Durdurma Komutu Modeli


