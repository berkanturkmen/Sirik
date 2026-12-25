# Sırık

![Sırık, açık ve koyu görünüm](ekran/kapak.png)

Diski dolmak üzere olan müşterileri bulan ve onlara üst paket önermenizi kolaylaştıran WISECP modülü.

## Ne Yapar?

<table>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-1.png" width="100%" alt="Yeri azalan hizmetler">
            <h3>Dolanları Bulur</h3>
            <p>Yeri azalan hizmetleri en dolusundan başlayarak sıralar.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-2.png" width="100%" alt="Teklif ekranı">
            <h3>Uygun Paketi Gösterir</h3>
            <p>WISECP’de geçebileceği daha büyük paketleri fiyatlarıyla getirir.</p>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-3.png" width="100%" alt="Teklif metni">
            <h3>Teklifi Hazırlar</h3>
            <p>Hazır metni düzenler, tek düğmeyle gönderirsiniz.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-4.png" width="100%" alt="Teklif gidenler">
            <h3>Sonucu İzler</h3>
            <p>Teklif gidenleri ve paketini büyütenleri ayrı tutar.</p>
        </td>
    </tr>
</table>

Görüntülerdeki kişiler ve kayıtlar uydurmadır.

## Kurulum

1. Sağdaki **Releases** (sürümler) bölümünden `Sirik-0.2.0.zip` dosyasını indirin.
2. WISECP’de **Araçlar → Eklentiler** sayfasını açın, **Yeni Eklenti Yükle** ile bu dosyayı seçin.
3. Modülü etkinleştirin. Sol menüde **Domatesli** başlığının altında açılır.
4. WISECP’de **Ayarlar → Otomasyon** sayfasını açın ve zamanlanmış görevlerin çalıştığını denetleyin. Modül bilgilerini bu görevlerle yeniler.

## Güncelleme

Yeni sürüm çıkınca modülün ekranında yazar. Yeni dosyayı aynı yerden, **Yeni Eklenti Yükle** ile yükleyin. Kayıtlarınız ve ayarlarınız yerinde kalır.

## Başlarken

1. **Ayarlar**’dan yüzde kaç dolunca haber verileceğini ve teklif metnini belirleyin.
2. Hizmetler günde bir kez ölçülür. Disk kullanımı WISECP’de hizmetin sayfasında görünüyorsa ek bir ayar gerekmez.
3. Kullanımı okunamayan hizmetlere **Ölçülemeyenler**’den bakın. Sınırı bilinmeyen paketin sınırını **Paketler**’den elle yazın.
4. **Sığmayanlar**’dan bir müşteriye basın, paketi seçip **Teklifi Gönder**’e basın.

## Güvenlik

- Siz **Teklifi Gönder**’e basmadan hiçbir müşteriye yazmaz.
- Paketi kendisi değiştirmez, geçişi siz yaparsınız.
- Ayrıntılar: [Gizlilik](PRIVACY.md)

Sorular için: merhaba@domatesli.com

WISECP, sahibinin tescilli markasıdır. Sırık bağımsız bir üründür, WISECP ile bağlantılı değildir.
