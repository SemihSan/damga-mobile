# Damga · Kahve Kartın

Farklı kahvecilerden aldığın kahveler tek kartta birikir. Damga, bağımsız kafelerin ortak bir sadakat programına katılmasını sağlar.

[Web sitesi](https://damgacoffe.com) · [App Store](https://apps.apple.com/tr/app/id6835103769) · [Google Play](https://play.google.com/store/apps/details?id=com.semihcankadioglu.damga) · [Medium yazısı](https://medium.com/@semihcankadioglu/fi%C5%9Fi-onaylad%C4%B1m-ba%C4%9Flant%C4%B1-koptu-damgalar%C4%B1m-ne-oldu-bb9e159989c9)

| Önce | Kasada | Onaydan sonra |
|:---:|:---:|:---:|
| [![Müşterinin iki damgası var](ekranlar/kart.png)](ekranlar/kart.png) | [![Kasa iki kahve için müşteri onayını bekliyor](ekranlar/kasa.png)](ekranlar/kasa.png) | [![Kartta artık dört damga var](ekranlar/sonuc.png)](ekranlar/sonuc.png) |
| **2 / 7** | **İki kahve · 365 TL** | **4 / 7** |

*Görüntüler iki Android emülatöründe aynı test satışı sırasında alındı. Kafe ve fiş bilgileri örnektir.*

## Ödül hangi kafede kullanılabilir?

Yedi damga biriktiren müşteri, son ödülünden bu yana en az iki uygun kahve aldığı anlaşmalı bir kafede standart ödül kahvesini alabilir. Bu iki kahve yediye dahildir.

Örneğin beş kahveyi bir kafeden, ikisini başka bir kafeden aldıysan ikisinde de ödülünü kullanabilirsin. Dağılım altıya bir olsaydı yalnızca altı kahve aldığın kafe uygun olurdu.

## Kasada iki farklı yol

- **Kasiyer fişi hazırlar.** Müşteri kodunu gösterir. Kasiyer ürünleri girer. Müşteri telefonunda fişi kontrol edip onaylar. Yukarıdaki ekranlar bu akışı gösterir.
- **Müşteri sepeti hazırlar.** Müşteri şubeyi ve ürünleri seçip sipariş kodu oluşturur. Kasiyer kodu okutur, sepeti kontrol eder ve ödemeyi aldıktan sonra satışı onaylar.

Örneğin sepette 200 TL’den iki latte ve 150 TL’lik bir kurabiye varsa toplam 550 TL tutar. İki latte damga kazandırır, kurabiye yalnızca fiş toplamına dahil olur. Ödeme kasada yapılır.

## Uygulama nasıl çalışıyor?

| Katman | Sorumluluk |
| --- | --- |
| Mobil uygulama · React Native, Expo ve TypeScript | Müşterinin kartını ve fişini gösterir. Kasa personeli satış ve ödül işlemlerini yürütür. |
| Yönetim paneli · Next.js | Damga ekibi, kafelerin hazırladığı kampanyaları inceler ve yayına alır. |
| Kimlik ve veri erişimi · Supabase Auth ve PostgREST | Oturumu doğrular ve yetkili işlemleri veri katmanına iletir. |
| Veri tabanı · PostgreSQL | Fişin benzersizliğini, damga hareketlerini ve ödül koşullarını denetler. |

Kampanya yayımlandığında bildirim yalnızca ilgili kafeyi takip eden ve kampanya bildirimlerine izin veren kullanıcılara yöneltilir.

## Bir bağlantı hatasını nasıl yorumlamalı?

[Fişi onayladım, bağlantı koptu. Damgalarım ne oldu?](https://medium.com/@semihcankadioglu/fi%C5%9Fi-onaylad%C4%B1m-ba%C4%9Flant%C4%B1-koptu-damgalar%C4%B1m-ne-oldu-bb9e159989c9) yazısında geciken bir yanıtın, tamamlanmış bir satışı yeniden onaya açmasını nasıl önlediğimizi test örnekleriyle anlatıyoruz.

[Yazıyı GitHub’da oku](fis-onayi.md)

Bu depo ürün tanıtımı ve teknik inceleme için hazırlanmıştır. Uygulamanın kaynak kodu kapalıdır.
