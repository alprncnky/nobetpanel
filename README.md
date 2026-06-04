# nobetpanel
Nöbet Paneli

Şimdi tech yapısı, tek dosya html, js gibi olacak. Excel download olacak, yazıcıda yazdır butonu olacak. liste olucak gibi düşün. Şimdi arayüzde çok sade ve okunur olması lazım. Yukarda 3 ekleme ayarı lazım. (Konum ekleme popup ı "Yer adı ekleyeceğim"), (Kişi ekleme popup ı "Kişi ad ve soyad ekleyeceğim"), (Grup ekleme ve kişi ekleme onun altına popup ı). Amacım 4-5 tane yer ekleyeceğim. sonra 10 kişi filan ekleyeceğim sisteme. Bu 10 kişiyi 2-3 grup olarak ekleyeceğim. Sonrasında günlük plan yapacağım ve yarın hangi personel hangi konumda görev alacak onu listelemiş olacağım. Sırayla herkes bu konumlarda birer gün görev alması lazım. Amacım bunu takip edebilmek. Bir sonraki gün otomatik ilerletmesi sırayı. Ama bazen manuel olarak sıra değiştirme ihtiyacımda olabilir. Bunuda kaydırma yetisi olsun.


İşte tam olarak istediğin gibi, sıfır kurulum gerektiren, tamamen tek bir .html dosyasından oluşan, şık ve modern tasarımlı SıraNöbet uygulaması.

Bu kodu bilgisayarında masaüstüne nobet.html adıyla kaydedip tarayıcınla (Chrome, Edge vs.) açman yeterli. İnternet olmasa bile tamamen offline (çevrimdışı) çalışır. Tüm verileri tarayıcı hafızasında (localStorage) tutar, böylece sayfayı kapatsan bile verilerin kaybolmaz.

Uygulamanın Yetenekleri
3 Farklı Ekleme Pop-up'ı: Konum, Kişi ve Grup ekleme modalları (HTML5 <dialog> ile yapıldı).

Akıllı Rotasyon: "Sonraki Güne İlerle" dediğinde sıra otomatik olarak bir sonraki kişilere kayar.

Manuel Kaydırma (Sıra Değiştirme): Nöbetçi listesindeki aşağı/yukarı ok butonlarıyla kişilerin sırasını anlık olarak kaydırabilirsin.

Excel/CSV Çıktısı: Excel'in Türkçe karakter sorunu yaşamadan (UTF-8 BOM ile) açabileceği bir dosya indirir.

Gelişmiş Yazdırma (Print CSS): "Yazdır" butonuna bastığında gereksiz butonlar gizlenir ve sadece temiz bir nöbet listesi yazıcıya gönderilir.

---
PROMPT 2:
Ben bir kişinin kaç kere aynı yerde görev yaptığınıda görmek istiyorum bu zamana kadar. Mesela Furkan "Beydar" konumunda daha önce 35 kere atanmış zaten önceki günlerde. gibi Bu rakamı tutmak istiyorum. Benim için önemli olan kişi ve konum gün gün liste