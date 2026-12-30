---
name: photorealistic-3d
description: >-
  Apply Burak’s 3D quality standard automatically to new and existing 3D scenes, models,
  materials, lighting, rigs, animation, rendering and performance work in any project.
  3D sahne, model ve animasyonları katman katman geliştir. Aynı kadrajda önce ve sonra
  karşılaştırması yap, gerçek zamanlı sahnelerde kare hızını ölç. Mevcut sahneyle ilgili
  kısa takip isteklerinde de kullan. Projedeki 3D ile ilgisiz işlere uygulama.
---

# Fotogerçekçi 3D

Burak başka bir üslup istemedikçe sahnenin gerçek bir kamerayla çekilmiş gibi görünmesini hedefle. Dönemi, mekânı, hava koşullarını ve ürünün tasarımını koru. Stilize bir işte ölçek, temas, ışık ve hareket kurallarını seçilen üsluba uyarla.

İstek yalnızca araştırma, plan veya incelemeyse bu ölçütlerle değerlendir ve bulgularını aktar. Tek bir kusur için çalışırken değişikliği o kusurla ve doğrudan etkilediği parçalarla sınırla.

## Sahneyi ve hedefi belirle

- Projenin araçlarını, onaylı örnekleri, hedef cihazı ve izleyicinin nesneye ne kadar yaklaşabildiğini incele. Uygun açılardan çekilmiş gerçek fotoğraflarla ölçeği, yüzeyleri ve ışığı karşılaştır.
- 3D işlerinde önce Melas Farm’daki yaklaşımı kısaca öner. Geometriyi TypeScript ile üret, WebGL 2 ve özel GLSL gölgelendiricilerle çiz. Hareket için GSAP, sayfa kaydırmasına bağlı animasyon için ScrollTrigger kullan. Hedef cihaz veya çıktı için başka bir araç daha uygunsa nedenini kısaca açıkla. Burak’ın araç seçimine uy, mevcut projede çalışan motoru ve üretim sürecini koru.
- Değişiklikten önce sahnenin ilk hâlini kaydet. Büyük denemeleri ayrı bir sahnede veya kapatılabilen katmanlarla yap. Kaynak modelleri, kullanıcı değişikliklerini, kamera kontrollerini, oynanışı ve etkileşimleri koru. Yeni sahnede ilk karşılaştırma için temel geometriyi ve kamerayı kur.
- Knidos’taki kaliteyi değerlendirmen gerektiğinde [ilk hâli](references/knidos-once.jpg) ve [son hâli](references/knidos-sonra.jpg) birlikte incele. Kandilin ışığını halat, amfora ve su üzerinde takip et. Başka sahnelere bu tutarlılığı taşı. Hava durumunu ve renkleri o sahnenin koşullarına göre seç.

## Görsel katmanlar

İstenen değişikliğe katkısı olan katmanları seç. Tam sahnede önce ölçeği ve silueti düzelt. Her katmanın sonucunu görüp eksiklerini giderdikten sonra sıradakine geç.

Mevcut görüntünün başarılı özelliklerini koru. Her aşamada fotogerçekçiliğin gerçekten artıp artmadığını değerlendir. Sonuç geriye gittiyse o değişikliği kabul etme.

1. **Geometri.** Yakından görülen her nesneyi gerçek fotoğraflarla karşılaştır. Nesnenin nasıl yapıldığını ve kullanıldıkça nasıl şekil aldığını incele. Basit şekilleri gerçek ölçülerinde ayrıntılı modellerle değiştir. Kenar yuvarlamalarını, malzeme kalınlığını ve birleşim noktalarını işle. Esnek parçaların kendi ağırlığıyla nasıl sarktığını, nerede gerildiğini ve temas ettiği yüzeye nasıl oturduğunu göster. Yandan ve arkadan da bak. Yapay simetriyi ve tekdüze tekrarları düzelt.
2. **Malzeme.** Her yüzeyin ışığa nasıl tepki verdiğini ayrı ayrı belirle. PBR iş akışında temel renk, normal ve pürüzlülük haritalarını gerçek ölçekte eşleştir. Gereken yerlerde metaliklik, ortam gölgelemesi (AO), yükseklik ve yüzey kabartması kullan. Renk dokularını sRGB, sayısal haritaları doğrusal veri olarak işle. Doku yönünü, dikişleri ve tekrarları eğik ışıkta kontrol et.
3. **Kullanım izleri.** Aşınmayı temas, güneş, nem ve malzemenin yaşına göre dağıt. Sık basılan taşın ortası cilalanabilir, derzde kir birikebilir. Yeni bir üründe temiz yüzeyi koru. Aynı çizikleri bütün nesnelere kopyalama.
4. **Çevre ışığı.** Açık havada gökyüzü, kapalı mekânda pencere ve armatürler ışığın yönünü ve rengini belirlesin. Gölgelerin yumuşaklığını, dolaylı ışığı ve temas gölgelerini denetle. Bulutlar hareket ettiğinde yüzeylerin aydınlığı ve yansımalar da değişsin.
5. **Doğa ve fizik.** Suda farklı boy ve yönlerde dalgalar, derinliğe göre renk, yansıma ve kırılma kullan. Köpüğü dalga tepelerine ve temas noktalarına yerleştir. Tekne hareketini aynı dalga hesabına bağla. Bitkilerde tür, yaş, dallanma, yaprak geçirgenliği ve rüzgâra verilen tepkiyi çeşitlendir.
6. **Yerel ışık.** Sahneye uygunsa kandil gibi tek bir sıcak ışıkla başla. Kaynağın etkisini uzaklığa, yüzey açısına ve aradaki engellere göre hesapla. Yakındaki ahşapta, metalde ve ıslak zeminde oluşan farklı yansımaları kontrol et.
7. **Karakter ve hareket.** Anatomiyi, iskeletin dinlenme pozunu, eklem eksenlerini ve kemik ağırlıklarını incele. Baş, ense ve omuz geçişlerini yandan ve arkadan da izle. Ağırlık aktarımını, ayakların yere basışını ve parmakların nesneyle temasını hareket boyunca kontrol et. Bakış, göz kırpma, nefes ve kumaş hareketini eyleme göre zamanla. Dışa aktarılan modeli hedef motorda bir tam döngü oynat.
8. **Atmosfer.** Sis ve havadaki parçacıkların yoğunluğunu görüş mesafesine göre ayarla. Yağmur varsa damlaları dünya koordinatlarında hareket ettir. Sıçrama ve halkaları çarpma noktasında başlat. Çatı altlarını, ıslak yüzeyleri ve yansımaları birlikte kontrol et.
9. **Son görüntü.** Önce pozlamayı ve beyaz dengesini ayarla. Ardından ton eşleme, hafif ışık halesi (bloom) ve renk düzenlemesi uygula. Alan derinliğini kamera ve odak mesafesine göre seç. Parlak alanlarda doku, gölgelerde ayrıntı kalsın.

## Sonucu sınayıp göster

- Her görsel adımın öncesini ve sonrasını aynı kamera konumu, görüş açısı, çözünürlük, animasyon zamanı ve rastgelelik tohumu ile çiz. Değiştirilen katmanın dışındaki ayarları sabitle. Her adımı bir öncekiyle, en son hâli başlangıçla karşılaştır. Hareketli işlerde eş zamanlı kısa kayıtlar veya zamanı sabitleyen bir sürgü kullan. Karşılaştırmayı üretim arayüzünden ayrı tut.
- Sabit karede kadrajı koru ve ayrıntıları tam çözünürlükte büyüterek incele. Gezilebilir sahnelerde yakın, orta ve uzak planları kontrol et. Sabit karede ve hareket sırasında nesnelerin birbirine ve zemine nasıl temas ettiğini, su ve yağmurun yüzeylerde nasıl davrandığını kontrol et. Kamerayı hareket ettirirken istenmeyen kesişmelere, titremeye, doku kaymasına ve ayrıntı düzeyleri arasındaki sıçramalara dikkat et. Bulduğun kusurları düzelt ve aynı açıdan tekrar kontrol et. Referans görseliyle çalışan sahnenin gerçek çıktısını açıkça ayırt et.
- Gerçek zamanlı sahnelerde proje başka bir değer belirlemiyorsa 60 FPS’yi (kare başına yaklaşık 16,7 ms) hedefle. Sırf bu hedefe ulaşmak için görüntü kalitesinden ödün verme. Gözle görülür bir kayıp kaçınılmazsa seçenekleri uygulamadan önce karşılaştırmalı olarak göster. İlk yükleme tamamlandıktan sonra hem sabit kamerayla hem de yoğun bir bölgede gezinirken ölç. Cihazı, motoru veya tarayıcıyı, gerçek çizim çözünürlüğünü, ortalama FPS’yi ve kare sürelerinin 95. yüzdelik değerini kaydet.
- Yavaşlamanın nedenini ölç. Gerektiğinde uzak modellerin ayrıntısını azalt (LOD), tekrarlanan parçaları birlikte çiz (instancing), görüş alanı dışındakileri ele, dokuları sıkıştır veya sabit aydınlatmayı önceden hesapla. Her değişiklikten sonra aynı rotada görüntü kalitesini ve kare süresini yeniden karşılaştır.
- Karşılaştırmaları ve ölçüm sonuçlarını paylaş. Hedef cihazda test edemediysen hangi ortamı kullandığını belirt. Video dosyasının kare hızı, gerçek zamanlı performansı göstermez. Sabit görsel ve çevrimdışı render işlerinde çıktı kalitesini ve istenen teslim biçimini doğrula.
