---
name: photorealistic-3d
description: >-
  Apply Burak’s 3D quality standard automatically to scenes, models, materials,
  lighting, rendering, performance and non-human rigging and animation.
  Leave human rigging, motion and interactions to the human animation skill.
  3D sahneleri ve modelleri gerçek referanslarla karşılaştırarak geliştir.
  Yetersiz modelleri gerektiğinde yeniden oluştur. İnsan modellerinde yalnızca
  görünümle ilgilen. İnsan hareketlerini ve iskelet sistemini kapsam dışında tut.
  Aynı kadrajda önce ve sonra karşılaştırması yap, gerçek zamanlı sahnelerde
  kare hızını ölç. Mevcut sahneyle ilgili kısa takip isteklerinde de kullan.
  Projedeki 3D ile ilgisiz işlere uygulama.
---

# Fotogerçekçi 3D

Burak başka bir üslup istemedikçe sahnenin gerçek bir kamerayla çekilmiş gibi görünmesini hedefle. Dönemi, mekânı, hava koşullarını ve ürünün tasarımını koru. Stilize bir işte ölçek, temas, ışık ve hareket kurallarını seçilen üsluba uyarla.

İstek yalnızca araştırma, plan veya incelemeyse bu ölçütlerle değerlendir ve bulgularını aktar. Tek bir kusur için çalışırken değişikliği o kusurla ve doğrudan etkilediği parçalarla sınırla. Kısa takip isteklerinde son konuşulan nesneyi veya sorunu esas al.

İnsan modellerinde anatomiyi, yüz ve vücut geometrisini, cildi, saçı ve kıyafetleri görsel açıdan geliştir. Mevcut iskeleti, kemik ağırlıklarını, pozları ve animasyonları koru. İnsan hareketlerini, mimikleri, bakışları ve insanların nesnelerle etkileşimini insan animasyonu için ayrılmış skill’e bırak. Görsel bir düzeltme bu sistemleri değiştirmeyi gerektiriyorsa ilgili kısmı olduğu gibi bırak ve nedenini belirt.

## Sahneyi ve hedefi belirle

- Projenin araçlarını, onaylı örnekleri, hedef cihazı ve izleyicinin nesnelere ne kadar yaklaşabildiğini incele.
- 3D işlerinde önce Melas Farm’daki yaklaşımı kısaca öner. Geometriyi TypeScript ile üret, WebGL 2 ve özel GLSL gölgelendiricilerle çiz. Hareket için GSAP, sayfa kaydırmasına bağlı animasyon için ScrollTrigger kullan. Hedef cihaz veya çıktı için başka bir araç daha uygunsa nedenini kısaca açıkla. Burak’ın araç seçimine uy, mevcut projede çalışan motoru ve üretim sürecini koru.
- Değişiklikten önce sahnenin ilk hâlini kaydet. Büyük denemeleri ayrı bir sahnede veya kapatılabilen katmanlarla yap. Orijinal modellere geri dönebilmeyi sağla. Kullanıcı değişikliklerini, kamera kontrollerini, oynanışı ve etkileşimleri koru. Yeni sahnede ilk karşılaştırma için temel geometriyi ve kamerayı kur.
- Knidos’taki kaliteyi değerlendirmen gerektiğinde [ilk hâli](references/knidos-once.jpg) ve [son hâli](references/knidos-sonra.jpg) birlikte incele. Kandilin ışığını halat, amfora ve su üzerinde takip et. Başka sahnelere bu tutarlılığı taşı. Hava durumunu ve renkleri o sahnenin koşullarına göre seç.

## Modelleri değerlendir ve geliştir

Sahnenin genelini iyileştirmen istendiğinde görünür modelleri incele. Önceliği kadrajda geniş yer kaplayan, yakından görülebilen veya sahnenin karakterini belirleyen nesnelere ver. Başarılı modelleri ve mevcut görüntünün güçlü yanlarını koru.

- **Referans.** Gerçek nesnenin farklı açılardan çekilmiş fotoğraflarını incele. Oranlarını, siluetini, nasıl üretildiğini, hangi parçalardan oluştuğunu ve bu parçaların nasıl birleştiğini belirle. Tarihî nesnelerde döneme uygun örnekleri kullan.
- **Modelin kaynağı.** Sahnede görünen modeli hangi dosyanın veya kodun ürettiğini bul. Doğru modeli ve ayrıntı düzeyini düzenlediğini çalışan sahnede doğrula.
- **Yeniden modelleme.** Mevcut modelin temel biçimi, oranları veya yapısı yetersizse gerekli parçaları yeniden oluştur. Küçük düzeltmelerle gerçekçi bir sonuca ulaşılamıyorsa modeli baştan kur. Başarılı bölümleri, özgün tasarımı ve işlevleri koru.
- **Geometri kontrolü.** Biçim kusurlarını geometri üzerinde düzelt. Işık, doku ve gölgelendirici değişiklikleriyle gizleme. Gerektiğinde modeli mat gri malzemeyle, farklı açılardan veya kesit alarak incele. Parçaların birbirine nasıl bağlandığını ve yüzeylere nasıl oturduğunu kontrol et.
- **Organik yüzeyler.** Gerçek örneklerde kasların, derinin ve diğer yumuşak dokuların eklem çevresinde nasıl birleştiğini incele. Anatomik olarak birbirinin devamı olan bölgeleri kesintisiz modelle. Uzuvların gövdeye sonradan takılmış gibi görünmemesi için gerektiğinde ortak köşe noktalarıyla sürekli bir yüzey ağı oluştur. Doğal olarak ayrı olan parçaları koru.

Ayrıntı düzeyini nesnenin gerçek boyutuna, kamera mesafesine ve hedef cihaza göre belirle. Silueti ve yapıyı etkileyen ayrıntıları geometriyle oluştur. Küçük yüzey ayrıntıları için uygun olduğunda doku ve gölgelendiricilerden yararlan. Görüntüye katkısı olmayan geometriyi çoğaltma.

## Görsel katmanlar

İstenen değişikliğe katkısı olan katmanları seç. Tam sahnede önce ölçeği ve silueti düzelt. Her katmanın sonucunu görüp eksiklerini giderdikten sonra sıradakine geç.

1. **Geometri.** Nesneleri gerçek ölçülerine ve yapısına uygun modelle. Kenar yuvarlamalarını, malzeme kalınlığını, birleşim noktalarını ve taşıyıcı parçaları işle. Esnek parçaların kendi ağırlığıyla nasıl sarktığını, nerede gerildiğini ve temas ettiği yüzeye nasıl oturduğunu göster. Yapay simetriyi ve tekdüze tekrarları düzelt.
2. **Malzeme.** Her yüzeyin ışığa nasıl tepki verdiğini ayrı ayrı belirle. PBR iş akışında temel renk, normal ve pürüzlülük haritalarını gerçek ölçekte eşleştir. Gereken yerlerde metaliklik, ortam gölgelemesi (AO), yükseklik ve yüzey kabartması kullan. Renk dokularını sRGB, sayısal haritaları doğrusal veri olarak işle. Doku yönünü, dikişleri ve tekrarları eğik ışıkta kontrol et.
3. **Kullanım izleri.** Aşınmayı temas, güneş, nem ve malzemenin yaşına göre dağıt. Sık basılan taşın ortası cilalanabilir, derzde kir birikebilir. Yeni bir üründe temiz yüzeyi koru. Aynı çizikleri bütün nesnelere kopyalama.
4. **Çevre ışığı.** Açık havada gökyüzü, kapalı mekânda pencere ve armatürler ışığın yönünü ve rengini belirlesin. Gölgelerin yumuşaklığını, dolaylı ışığı ve temas gölgelerini denetle. Bulutlar hareket ettiğinde yüzeylerin aydınlığı ve yansımalar da değişsin.
5. **Doğa ve fizik.** Suda farklı boy ve yönlerde dalgalar, derinliğe göre renk, yansıma ve kırılma kullan. Köpüğü dalga tepelerine ve temas noktalarına yerleştir. Tekne hareketini aynı dalga hesabına bağla. Bitkilerde tür, yaş, dallanma, yaprak geçirgenliği ve rüzgâra verilen tepkiyi çeşitlendir.
6. **Yerel ışık.** Sahneye uygunsa kandil gibi tek bir sıcak ışıkla başla. Kaynağın etkisini uzaklığa, yüzey açısına ve aradaki engellere göre hesapla. Yakındaki ahşapta, metalde ve ıslak zeminde oluşan farklı yansımaları kontrol et.
7. **Hayvanlar, nesneler ve kamera.** Hayvanların hareketini türlerine ve anatomilerine göre düzenle. Araçların ve nesnelerin hareketinde ağırlığı, ivmeyi ve yüzeyle teması gözet. Kamera hareketini sahnenin ölçeğine uyarla. Hareketi hedef motorda izle ve varsa döngü geçişini kontrol et.
   - **Deformasyon.** Hayvanlarda ve esnek nesnelerde bükülme ve burulma sırasında biçim ve hacmin nasıl değiştiğini incele. Gerektiğinde Linear Blend Skinning (LBS), Dual Quaternion Skinning (DQS) veya sahneye daha uygun bir yöntem kullan. Doğal sıkışma ve gerilmeyi göstermek için poza bağlı biçim düzeltmelerinden yararlanabilirsin. Uç ve ara pozlarda istenmeyen çökmeleri, şişkinlikleri, yüzey kesişmelerini ve doku kaymalarını düzelt. Işığın hareket eden yüzeyi doğal biçimde takip ettiğini doğrula.
8. **Atmosfer.** Sis ve havadaki parçacıkların yoğunluğunu görüş mesafesine göre ayarla. Yağmur varsa damlaları dünya koordinatlarında hareket ettir. Sıçrama ve halkaları çarpma noktasında başlat. Çatı altlarını, ıslak yüzeyleri ve yansımaları birlikte kontrol et.
9. **Son görüntü.** Önce pozlamayı ve beyaz dengesini ayarla. Ardından ton eşleme, hafif ışık halesi (bloom) ve renk düzenlemesi uygula. Alan derinliğini kamera ve odak mesafesine göre seç. Parlak alanlarda doku, gölgelerde ayrıntı kalsın.

## Sonucu sınayıp göster

- Her görsel adımın öncesini ve sonrasını aynı kamera konumu, görüş açısı, çözünürlük, animasyon zamanı ve rastgelelik tohumu ile çiz. Değiştirilen katmanın dışındaki ayarları sabitle. Her adımı bir öncekiyle, en son hâli başlangıçla karşılaştır. Hareketli işlerde eş zamanlı kısa kayıtlar veya zamanı sabitleyen bir sürgü kullan. Karşılaştırmayı üretim arayüzünden ayrı tut.
- Sabit karede ayrıntıları tam çözünürlükte incele. Gezilebilir sahnelerde yakın, orta ve uzak planları kontrol et. Kamerayı hareket ettirirken istenmeyen kesişmelere, titremeye, doku kaymasına ve ayrıntı düzeyleri arasındaki sıçramalara dikkat et. Bulduğun kusurları düzelt ve aynı açıdan tekrar kontrol et.
- Her aşamada fotogerçekçiliğin gerçekten artıp artmadığını değerlendir. Sonuç geriye gittiyse o değişikliği geri al. Hedeflenen kusur hâlâ görünüyorsa nedenini yeniden incele ve farklı bir yöntem dene. İyileştiremediğin noktaları açıkça belirt.
- Gerçek zamanlı sahnelerde performansı en baştan gözet. Projede başka bir hedef yoksa görüntü kalitesinden ödün vermeden 60 FPS’yi (kare başına yaklaşık 16,7 ms) hedefle. Yöntemleri sahneye, hedef cihaza ve ölçümlere göre seç.
- Sahne tamamen yüklendiğinde ilk değişiklikten önce performansı ölç. Hem sabit kamerayla hem de yoğun bir bölgede gezinirken ölçüm al. Masaüstü ve mobil sonuçlarını ayrı değerlendir. Cihazı, motoru veya tarayıcıyı, ekran çözünürlüğünü, gerçek çizim çözünürlüğünü, ortalama FPS’yi ve kare sürelerinin 95. yüzdelik değerini kaydet.
- Sahne yavaşlarsa her çizim geçişinin kare süresine etkisini ayrı ölç. CPU ve GPU arasındaki iş bölümünü ölçümlere göre ayarla. Önce gereksiz işlemleri ayıkla. Örneğin bir nesnenin tüm köşelerinde veya piksellerinde aynı sonucu veren hesabı bir kez yap. Gerektiğinde tekrarlanan parçaları birlikte çiz (instancing), uzak modellerde ayrıntı düzeyini (LOD) ayarla, dokuları sıkıştır veya sabit aydınlatmayı önceden hesapla.
- Ana görüntü, gölgeler ve yansımalar için görünürlüğü ayrı ayrı hesapla. Bir geçişte görüş alanının dışında kalan veya tamamen örtülen geometriyi yalnızca o geçişte çizimden çıkar. Kamera hareket ederken nesnelerin, gölgelerin ve yansımaların aniden kaybolmadığını doğrula.
- Maliyetli geçişlerin sonuçlarını geçerli oldukları sürece yeniden kullan. Kamera, ışık, hava koşulları veya sahne değiştiğinde etkilenen sonuçları güncelle. Hareketli nesnelerde gecikme, kayma ve hayalet görüntü olup olmadığını kontrol et.
- Hareket sırasında keskinliği, kenar yumuşatmayı, ince dokulardaki parıldamayı ve kare sürelerinin tutarlılığını birlikte değerlendir. Gerektiğinde filtreleri ve görüntü profillerini aynı kadrajda karşılaştır. Dinamik çözünürlük kullanıyorsan geçişlerin fark edilmediğini doğrula. Gezilebilir mobil, AR ve VR sahnelerinde yürüyüş ve dönüşleri gerçek cihazda sına.
- Her önemli model veya görsel katman değişikliğinden ve her optimizasyondan sonra aynı cihazda, aynı çizim çözünürlüğünde ve aynı kamera rotasında ölçümü tekrarla. Görüntüyü ve kare sürelerini karşılaştır. Sabit karede veya hareket sırasında görüntüyü bozan optimizasyonu geri al. Hedefe ulaşamadıysan görüntü kalitesini koru ve seçenekleri ölçüm sonuçlarıyla birlikte göster.
- Çalışan sahnenin gerçek çıktısını, karşılaştırmaları ve ölçüm sonuçlarını paylaş. Referans görsellerini açıkça ayırt et. Hedef cihazda test edemediysen hangi ortamı kullandığını belirt. Video dosyasının kare hızı, gerçek zamanlı performansı göstermez. Sabit görsel ve çevrimdışı render işlerinde çıktı kalitesini ve istenen teslim biçimini doğrula.
