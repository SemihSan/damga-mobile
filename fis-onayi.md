# Fişi onayladım, bağlantı koptu. Damgalarım ne oldu?

Kasadaki ekranda bir filtre kahve ve bir Americano var. Toplam 365 TL. Telefonumdaki kartta iki damga görünüyor. Fişi onayladığım anda internet kesilirse ekranda iki damga mı görmeliyim, dört mü?

*Bu yazı, Damga’nın test kayıtları ve uygulama davranışı temel alınarak yapay zekâ desteğiyle hazırlandı.*

Sorunun cevabı o anda telefonda yok. İstek henüz sunucuya ulaşmadan bağlantı kopmuş olabilir. Satış kaydedilmiş, yalnızca yanıt kaybolmuş da olabilir. Telefonda iki durumda da aynı hatayı görebilirim. “İşlem başarısız” yazıp yeni bir fiş istemek için henüz erken.

## Önce bağlantı açıkken ne olduğuna bakalım

İki Android emülatöründeki denemede biri kasayı, diğeri müşteriyi temsil ediyordu. Kasiyer 175 TL’lik filtre kahveyi ve 190 TL’lik Americano’yu seçti. Kasada müşteri onayı beklenirken kartta hâlâ iki damga vardı. Müşteri fişi onaylayınca kasa iki damganın eklendiğini gösterdi. Müşterinin kartı da 2/7’den 4/7’ye geçti.

Bu deneme normal akışı gösteriyor. Bağlantı koptuğunda uygulamanın ne yapacağını anlamak içinse yanıtların sırasını değiştiren birim testlerine bakmak gerekiyor.

[Kasada onaylanan fişi görüntüle](ekranlar/onay.png) · [Müşterinin kartını görüntüle](ekranlar/sonuc.png)

## Son gelen yanıt en güncel bilgi olmayabilir

Telefonun arka planda fişin durumunu sorduğunu düşün. Sunucu o sırada fişi hâlâ onay beklerken görüyor. Bu sorgunun yanıtı yoldayken müşteri onay düğmesine basıyor ve satış tamamlanıyor.

Şimdi onay yanıtı telefona önce ulaşsın. Müşteri dört damgasını görüyor. Bir an sonra eski sorgunun “onay bekliyor” yanıtı geliyor. Telefon her seferinde son gelen yanıtı gösterirse müşterinin önüne aynı fiş için ikinci kez onay düğmesi çıkacak.

Damga bu noktada iki şeyi kontrol ediyor. Yanıt hangi fişe ait? O fişin sonucu zaten kesinleşti mi? Satış onaylanmışsa eski bir bekleme yanıtı fişi yeniden açamıyor.

## Onay yanıtı hiç gelmezse

Telefon aynı fişin sonucunu yeniden sorguluyor. Kesin sonuç gelene kadar işlemi belirsiz tutuyor. Başka bir fişin onaylanması ilk satışın sonucunu değiştirmiyor. Uygulama kapanırsa da takibe devam etmek için fişin tamamı yerine işlem referansını saklamak yeterli.

Veri tabanında ikinci bir kontrol var. Aynı şubede, aynı iş gününde, aynı fiş numarasıyla ikinci bir satış kaydı açılamıyor. Bu kural, bir işlem iki kez denenirse kaydın çoğalmasını önlüyor. Telefonda doğru sonucu göstermek için yine de ilk fişi takip etmek gerekiyor.

## Testlerde hangi durumlar var?

Fiş onay ekranına ait 14 birim testi geçti. Aralarından üçü, kasada birbirine çok benzeyen durumları ayırıyor.

- Onaydan sonra eski bir bekleme yanıtı gelirse tamamlanan fiş kapalı kalıyor.
- Onay yanıtı kaybolursa aynı fişin kesin sonucu daha sonra alınabiliyor.
- Sonuç sorgusu başarısız olursa uygulama kendiliğinden damga eklenmiş gibi davranmıyor.

Kasada müşterinin asıl sorusu “Tekrar onaylamam gerekiyor mu?” Belirsizlik sürerken ekranda görmeyi tercih edeceğim mesaj şu olurdu.

> Fişinin sonucunu kontrol ediyoruz. Tekrar onaylamana gerek yok.

Böylece telefon, dört damga gösterdiği anda bu sayıyı gerçekten doğrulamış oluyor.

[Damga tanıtımına dön](README.md)
