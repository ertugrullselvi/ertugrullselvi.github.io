---
title: "Kodo Devlog #01: Fikir, Tasarım ve İlk Montaj"
date: 2026-11-08
summary: "Kodo projesinin ortaya çıkışı, tasarım ve üretim süreçleri."
tags: ["Kodo", "CAD", "Step-Motor", "Devlog", "Robotik"]
---

{{< devlog-video id="vPleEh5sHBk" title="Kodo Devlog #01: Fikir, Tasarım ve İlk Montaj" >}}

---

## Bu Bölümde Neler Var?
Bu bölümde Kodo projesinin nasıl ortaya çıktığından, tasarım ve üretim süreçlerinin nasıl ilerlediğinden bahsedeceğim.

---

## Kodo Fikri Nasıl Ortaya Çıktı?
Kodo projesinin ortaya çıkış amacı, kullanıcının robotik ve yazılım alanında kendisini geliştirmesini sağlamaktır. Kodo; büyük ve sabit bir platformun aksine, taşınabilir ve kompakt yapısıyla kullanıcının istediği her yerde robotik yazılım üzerine çalışmasına olanak tanımak amacıyla doğdu.

Kodo projesinin ilk tasarım fikri, şu anki kompakt yapısının aksine daha büyük bir robot kol tasarlamaktan yanaydı. Fakat büyük bir robot kol ile çalıştığınızda çalışma ortamınızın buna elverişli olması gerekmektedir. İşin zor kısmı ise bu imkanı belirli atölyeler haricinde her an sağlayamamaktı. Kodo projesi tam olarak bu sorunu çözüyor: Kompakt ve kapaklı yapısı sayesinde istenilen her yere kolayca götürülüp çalışabilme imkanı sunuyor. Ek olarak düşük maliyeti sayesinde projenin geliştirilebilirliğini ve erişilebilirliğini artırıyor.

--- 

## Tasarım Süreci ve Tasarım Kararları
Proje sanal ortama aktarılmadan önce kağıt üzerinde tasarlandığında, bazı mekanik sınırlamalardan dolayı daha büyük boyutlara sahipti. İlk tasarım aşamasına geçmeden önce bu engelleri çözmem gerekiyordu. Bu engellerden en önemlisi kontrol devresinin tasarım süreciydi. 

PCB üretimi maliyetli ve zaman alan bir süreç olduğu için kontrol devresini delikli pertinaks üzerine kurma kararı aldım. Pertinaks üzerindeki zorluk; özel PCB tasarımlarının aksine çok katmanlı yapı oluşturulamadığı için bağlantı yollarının elle çok verimli dizilmesi gerekliliğidir.

<div class="img-grid">

{{< figure src="/images/devloglar/kodo1/devre-tasarımı.png" alt="Kodo Devre Tasarımı ve Yolları" >}}

{{< figure src="/images/devloglar/kodo1/devre-model.png" alt="Kodo Devre 3D Modeli" >}}

</div>

Görsellerde yer aldığı üzere bağlantı yollarını olabilecek en verimli şekilde dizdikten sonra devrenin 3D modellemesini gerçekleştirdim.

{{< figure src="/images/devloglar/kodo1/robot-ilk-tasarım.png" alt="Kodo İlk Tasarım Konsepti" >}}

Ardından devreyi referans alarak robotun ilk versiyonunu tasarladım. İlk versiyonda robotun kaba hatları belirlenmiş oldu. Fakat bu tasarım pek çok sorunu da beraberinde getirdi; bazı unsurlar üretim aşamasında, bazıları ise kullanım sürecinde problem çıkarabilecek yapıdaydı. En büyük sorunumuz ise kol uzunluklarından dolayı robotun esas amacı olan "taşınabilirlik" özelliğini sağlayacak kapaklı tasarımın yapılamamasıydı.

Robot kola verdiğim kol uzunluklarını motorların kaldırıp kaldıramayacağını doğrulamak adına modellere ağırlık bilgisi ekleyerek robot kolu en zor konumunda tork testine tabi tuttum. 

{{< figure src="/images/devloglar/kodo1/tork-test.jpg" alt="Kodo Tork ve Boyut Analizi" >}}

Tork testi sonucunda motorların gereken tutma torkunu karşılayabilmesi için kolların kısaltılması gerektiğine karar verdim. Böylece kollar alt gövdenin yüzey alanı içerisinde kalacak ve hayal ettiğim kapak tasarımı mümkün hale gelecekti.

Kol boyutları ile birlikte diğer tasarım unsurlarını da revize ederek robotun son tasarımını gerçekleştirdim.

{{< figure src="/images/devloglar/kodo1/robot-son-tasarım.png" alt="Kodo Son CAD Tasarımı" >}}

Kodo'nun tasarım aşamasındaki tüm detayları tamamlandıktan sonra üretim aşamasına geçtim.

---

## Üretim Süreci ve Montaj
İlk olarak parçaları STL formatına çevirip dilimleyici üzerinde baskıya hazırladım. Ardından sırasıyla 3D yazıcıdan parçaları basmaya başladım. Parçalar basılırken bir yandan tasarladığım devreyi breadboard üzerinde test edip düzgün çalıştığını doğruladım ve delikli pertinaks üzerine lehimleyerek üretimini gerçekleştirdim.

<div class="img-grid">

{{< figure src="/images/devloglar/kodo1/devre-alt-site.png" alt="Pertinaks Devre Alt Yüzey" >}}

{{< figure src="/images/devloglar/kodo1/devre-üst-site.png" alt="Pertinaks Devre Üst Yüzey" >}}

</div>

Parçaların basım sürecinde bazı bölgelere montaj toleransı vermeyi unuttuğum (veya yetersiz tolerans verdiğim) için birkaç parça yerlerine oturmadı. Bu parçaları CAD üzerinde revize edip gereken toleransları vererek tekrar bastım. Bütün parçaların üretimi bittikten sonra son aşamada robotun mekanik montajını tamamladım.

{{< figure src="/images/devloglar/kodo1/robot-son-hal.png" alt="Kodo Mekanik Montajı Tamamlanmış Son Hali" >}}

---

## Son Söz
Bu devlog ile birlikte robotun tasarım ve üretim aşamalarını tamamlamış oldum. İlerleyen devloglarda Kodo'nun eksen hareketleri, motor sürücü ayarları ve yazılım altyapısıyla uğraşacağım. 

Proje ile ilgili tüm teknik detaylara **Projeler** sekmesindeki **Kodo Projesi** sayfası üzerinden erişebilirsiniz.