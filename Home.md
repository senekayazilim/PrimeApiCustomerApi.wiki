# ONAYLARIM PrimeApi Entegrasyon Dokümantasyonu - Sunucu Katmanı

Bu dokümanda PrimeApi ile entegre olarak web uygulamanıza e-imza atma özelliğinin eklenmesi için gerekli adımlar anlatılır.

### Bilgisayarda Onaylarım e-İmza aracı kontrolü

Ping fonksiyonu e-İmza aracı kontrolü yapar. Sertifikaları almaya çalışmadığından, bilgisayarda e-imza aracının çalışır durumda olup olmadığını anlamak için kullanılacak en hızlı yöntemdir. HTTPGET şeklinde belirtilen adrese istek atılır. İstek hazırlanırken HTTPS , HTTP ya da localhost:8099 olarak oluşturulmalıdır.

Request  

```
Request URL:  https://localsigner.onaylarim.com:8099/ping
Request Method:  GET

```

Response

```
{
    "signerAppStatus": 0, // 0 = Idle , 1 = GettingSmartCards , 2 = SmartCardFound , 3 = NoSmartCard
    "signerAppStatusString": "Beklemede",  // İmza Aracı durumunu belirtir.
    "signerAppDllVersion": 24042501,  // Uygulama versiyon bilgisidir.
    "error": null,  // Hata mesajı bilgisidir.
    "signerAppPlatform": "windows"  // E-İmza aracı uygulama platform bilgisidir.
}

```

### Bilgisayarda takılı e-İmzaları sorgulama

Reset fonksiyonu ile bilgisayarlarda takılı elektronik imza sertifika kontrolü yapılmaktadır. Varsa takılı sertifikalar alınır. HTTPGet olarak istek oluşturulmalıdır.

Request  

```
Request URL:  https://localsigner.onaylarim.com:8099/reset
Request Method:  GET

```

Response

```
{
    "error": null, // Hata mesajıdır.
    "certificates": [
        {
            "serialNumber": "******", // Sertifika seri numarası bilgisidir.
            "id": "*****", // 
            "personFullname": "******", // Sertifika sahibi
            "validFrom": "24 Eyl\u00FCl 2024", // Sertifika veriliş tarihi
            "validTo": "22 Ekim 2027",  // Sertifika son kullanım tarihi
            "citizenshipNo": "********", // Sertifika sahibinin T.C Kimlik Numarası.
            "data": "*****", // Sertifika datası
            "pkcsLibrary": "C:\\Windows\\system32\\akisp11.dll", // Sertifikaların okunmasına yardımcı kütüphane yolu
            "slot": 0, // Sertifikanın takılı olduğu slot
            "isFinancialSeal": false  // Kurumsal sertifika olup olmadığına dair verilen bilgi.
        }
    ],
    "signerAppStatus": 2, // 0 = Idle , 1 = GettingSmartCards , 2 = SmartCardFound , 3 = NoSmartCard
    "signerAppStatusString": "Ak\u0131ll\u0131 Kart Bulundu", // İmza Aracı durumunu belirtir.
    "signerAppDllVersion": 24042501, // Uygulama versiyon bilgisi.
    "signerAppPlatform": "windows" // E-İmza aracı uygulama platform bilgisidir.
}

```
### Cades ya da Pades İmza İşlemi İlk Adımı

İmzalama işlemine başlanacak ilk adımdır. Cades ya da Pades formatta imzalama yapılabilmek için gerekli parametreler ve metot isimleri aşağıdaki gibidir. 





