# cURL — Kapsamlı Parametre ve Kullanım Rehberi

> [!summary] Amaç  
> Bu not, `curl` komutunu yalnızca ezberlemek yerine parametrelerin ne yaptığını, HTTP isteklerinin nasıl oluşturulduğunu, günlük kullanımda ve yetkili siber güvenlik çalışmalarında nerede işe yaradığını öğrenmek için hazırlanmıştır.

---

# 1. cURL Nedir?

`curl`, farklı protokoller üzerinden veri göndermek ve almak için kullanılan komut satırı aracıdır.

En yaygın kullanım alanı HTTP/HTTPS istekleridir.

Temel yapı:

```bash
curl [parametreler] URL
```

Örneğin:

```bash
curl https://example.com
```

Burada:

```text
curl
│
└── https://example.com
```

`curl`, belirtilen adrese HTTP isteği gönderir ve sunucudan gelen cevabı terminale yazdırır.

---

# 2. cURL'ün Mantığını Anlamak

Bir web sitesine tarayıcıyla girdiğinde aslında arka planda HTTP istekleri yapılır.

Örneğin:

```text
Tarayıcı
   |
   | HTTP Request
   v
Web Server
   |
   | HTTP Response
   v
Tarayıcı
```

cURL ile bunu doğrudan kendimiz yapabiliriz.

Örneğin:

```bash
curl https://example.com
```

Kabaca:

```text
GET / HTTP/1.1
Host: example.com
```

gibi bir istek oluşturulur.

Sunucu da:

```text
HTTP/1.1 200 OK
Content-Type: text/html
...
```

gibi bir cevap gönderir.

Bu nedenle `curl`, HTTP öğrenmek için de çok değerlidir.

---

# 3. En Temel Parametreler

---

## `-i, --show-headers`

### Kısa özet

HTTP response header'larını response body ile birlikte gösterir.

### Ne yapar?

Normalde:

```bash
curl https://example.com
```

yalnızca response body'yi gösterir.

`-i` eklediğinde HTTP response header'ları da görünür.

```bash
curl -i https://example.com
```

Örneğin:

```text
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256
Server: example

<html>
...
</html>
```

### Neden önemlidir?

HTTP response yalnızca web sayfasından oluşmaz.

Bir HTTP response iki temel bölümden oluşur:

```text
HTTP Response
│
├── Headers
│
└── Body
```

`-i`, ikisini beraber görmeni sağlar.

### Günlük hayatta kullanım

Bir web sitesinin:

- hangi HTTP durum kodunu döndürdüğünü
    
- hangi Content-Type'ı kullandığını
    
- cache header'larını
    
- cookie gönderip göndermediğini
    
- redirect yapıp yapmadığını
    

hızlıca görmek için kullanılabilir.

### Siber güvenlikte kullanım

Yetkili testlerde:

- güvenlik header'larını incelemek
    
- cookie özelliklerini kontrol etmek
    
- redirect davranışını görmek
    
- API response'larını incelemek
    
- HTTP durum kodlarını analiz etmek
    

için kullanılır.

### Örnek

```bash
curl -i https://example.com
```

### Örneğin açıklaması

```text
-i
```

response header'larını gösterir.

```text
https://example.com
```

isteğin gönderileceği adrestir.

### `-i` ile `-I` arasındaki fark

```bash
curl -i URL
```

Response header + body gösterir.

```bash
curl -I URL
```

HEAD isteği göndererek yalnızca header'ları ister.

Yani:

```text
-i
→ Normal isteğin cevabına header ekle

-I
→ HEAD isteği gönder
```

Bu ikisini karıştırmamak önemlidir.

---

# 4. `-I, --head`

### Kısa özet

Sunucudan yalnızca HTTP header'larını ister.

### Örnek

```bash
curl -I https://example.com
```

Örneğin:

```text
HTTP/2 200
content-type: text/html
content-length: 1256
server: nginx
```

### Günlük kullanım

Bir dosyanın veya web kaynağının özelliklerini indirmeden kontrol etmek için kullanılabilir.

Örneğin:

```bash
curl -I https://example.com/file.zip
```

Dosyanın:

- mevcut olup olmadığını
    
- içerik türünü
    
- boyutunu
    
- cache bilgisini
    

kontrol edebilirsin.

### Siber güvenlikte kullanım

Yetkili sistemlerde HTTP davranışını hızlıca incelemek için kullanılır.

Örneğin:

```bash
curl -I https://example.com
```

ile:

```text
HTTP/2 200
server: nginx
content-type: text/html
```

gibi bilgiler görülebilir.

### Dikkat

`-I`, `-i` değildir.

```bash
-i
```

normal isteği yapar ve response header'larını gösterir.

```bash
-I
```

HEAD isteği yapar.

---

# 5. `-v, --verbose`

### Kısa özet

cURL bağlantısının ayrıntılarını gösterir.

### Ne yapar?

cURL'ün:

- DNS çözümlemesini
    
- bağlantısını
    
- TLS işlemlerini
    
- gönderdiği request header'larını
    
- aldığı response header'larını
    

anlamana yardımcı olur.

### Örnek

```bash
curl -v https://example.com
```

Çıktıda yaklaşık olarak:

```text
* Connected to example.com
> GET / HTTP/2
> Host: example.com
> User-Agent: curl/...
>
< HTTP/2 200
< content-type: text/html
<
<html>
...
```

gibi bilgiler görebilirsin.

### Günlük kullanım

Bir sitenin neden açılmadığını araştırırken çok faydalıdır.

Örneğin:

```bash
curl -v https://example.com
```

ile bağlantının hangi aşamada başarısız olduğunu anlayabilirsin.

### Siber güvenlikte kullanım

HTTP protokolünü öğrenirken en önemli cURL parametrelerinden biridir.

Çünkü request'in nasıl oluşturulduğunu doğrudan görmeni sağlar.

Örneğin:

```text
> GET /
> Host: example.com
> User-Agent: curl/...
```

`>` ile başlayan satırlar gönderilen veriyi,

```text
< HTTP/2 200
< Content-Type: text/html
```

`<` ile başlayan satırlar gelen cevabı gösterir.

### Örnek

```bash
curl -v https://example.com
```

### Yorum

Burada `-v`, "verbose" yani ayrıntılı moddur.

HTTP öğrenirken `-v` kullanmak, cURL'ün yaptığı işlemleri görünür hale getirir.

---

# 6. `-s, --silent`

### Kısa özet

cURL'ün normal ilerleme ve hata dışı mesajlarını gizler.

### Örnek

```bash
curl -s https://example.com
```

### Neden kullanılır?

Script yazarken özellikle önemlidir.

Örneğin:

```bash
response=$(curl -s https://example.com)
```

Böylece terminale gereksiz ilerleme bilgileri basılmaz.

### Günlük kullanım

Shell scriptlerinde:

```bash
curl -s https://api.example.com/data
```

gibi kullanımlar oldukça yaygındır.

### Siber güvenlikte kullanım

Otomasyon sırasında çıktıların temiz tutulmasını sağlar.

Örneğin bir script HTTP response'u analiz edecekse:

```bash
curl -s URL
```

kullanılabilir.

### Dikkat

`-s` hata mesajlarını da gizleyebilir.

Bu nedenle bazen:

```bash
curl -sS URL
```

kullanmak daha iyidir.

---

# 7. `-S, --show-error`

### Kısa özet

Silent mod açıkken hata mesajlarını göstermeye devam eder.

### Örnek

```bash
curl -sS https://example.com
```

### Mantık

```text
-s
→ gereksiz çıktıları gizle

-S
→ hataları yine göster
```

Bu nedenle scriptlerde:

```bash
curl -sS URL
```

çok kullanışlıdır.

---

# 8. `-L, --location`

### Kısa özet

HTTP redirect'lerini takip eder.

### Redirect nedir?

Bir sunucu:

```text
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new
```

gibi cevap verebilir.

Bu, istemciye:

> Bu kaynak başka bir adreste.

anlamına gelir.

### Örnek

```bash
curl -L http://example.com
```

cURL redirect'i takip eder.

### `-L` olmadan

```bash
curl http://example.com
```

ilk response'u görebilirsin.

### `-L` ile

```bash
curl -L http://example.com
```

redirect sonrası adrese de gider.

### Günlük kullanım

URL kısaltıcıları, HTTP → HTTPS yönlendirmeleri ve taşınmış sayfalarda kullanışlıdır.

### Siber güvenlikte kullanım

Redirect zincirlerini analiz etmek için kullanılabilir.

Örneğin:

```bash
curl -I URL
```

ile:

```text
Location: ...
```

görülebilir.

Sonra:

```bash
curl -L URL
```

ile redirect takip edilebilir.

---

# 9. `-X, --request`

### Kısa özet

HTTP metodunu manuel olarak belirler.

### Örnekler

```bash
curl -X GET URL
curl -X POST URL
curl -X PUT URL
curl -X PATCH URL
curl -X DELETE URL
```

### HTTP metodları

```text
GET
POST
PUT
PATCH
DELETE
HEAD
OPTIONS
```

### GET

Veri almak için:

```bash
curl -X GET https://example.com
```

Aslında normal:

```bash
curl https://example.com
```

zaten GET yapar.

### POST

Veri göndermek için:

```bash
curl -X POST https://example.com/login
```

### PUT

Kaynağı değiştirmek/güncellemek için API'lerde kullanılabilir:

```bash
curl -X PUT URL
```

### PATCH

Kısmi güncelleme:

```bash
curl -X PATCH URL
```

### DELETE

Bir kaynağın silinmesini isteyen API isteği:

```bash
curl -X DELETE URL
```

### Günlük kullanım

REST API'leri test ederken çok kullanılır.

### Siber güvenlikte kullanım

Yetkili API testlerinde farklı HTTP metodlarının nasıl işlendiğini görmek için önemlidir.

### Dikkat

`-X` HTTP metodunu zorlar.

Örneğin `-d` kullandığında cURL zaten çoğu durumda POST davranışına geçer. Bu nedenle gereksiz yere:

```bash
curl -X POST -d "a=b" URL
```

yazmak her zaman gerekli değildir.

---

# 10. `-d, --data`

### Kısa özet

HTTP request body'ye veri gönderir.

### Örnek

```bash
curl -d "username=ali&password=test" https://example.com/login
```

### Ne olur?

cURL request body'ye:

```text
username=ali&password=test
```

verisini koyar.

Genellikle:

```text
POST
```

isteği oluşturur.

### Form gönderme

HTML formunun:

```html
<input name="username">
<input name="password">
```

gibi olduğunu düşün.

cURL ile:

```bash
curl -d "username=ali&password=test" URL
```

gönderilebilir.

### Günlük kullanım

API ve web form testlerinde kullanılır.

### Siber güvenlik

Yetkili lablarda form request'lerini manuel olarak oluşturmak için önemlidir.

Örneğin:

```bash
curl -d "username=test&password=test" http://lab.local/login
```

### Dikkat

Özel karakterler shell tarafından yorumlanabilir.

Bu nedenle verileri genellikle:

```bash
-d "name=Ali Veli"
```

şeklinde tırnaklamak gerekir.

---

# 11. `--data-raw`

### Kısa özet

Veriyi olduğu gibi request body'ye gönderir.

```bash
curl --data-raw "test=data" URL
```

Özellikle `@` karakterinin dosya olarak yorumlanmasını istemediğin durumlarda kullanışlıdır.

---

# 12. `--data-binary`

### Kısa özet

Veriyi binary olarak değiştirmeden gönderir.

### Örnek

```bash
curl --data-binary @data.json URL
```

### Kullanım

Dosyanın içeriğini olduğu gibi göndermek gerektiğinde kullanışlıdır.

Özellikle API request'lerinde önemlidir.

---

# 13. `--data-urlencode`

### Kısa özet

Veriyi URL encoding uygulayarak gönderir.

### Örnek

```bash
curl --data-urlencode "name=Ali Veli" URL
```

Boşluk gibi karakterler uygun şekilde encode edilir.

### Neden önemli?

URL encoding:

```text
Ali Veli
```

gibi verilerin HTTP üzerinde güvenli şekilde aktarılmasını sağlar.

---

# 14. `-G, --get`

### Kısa özet

`-d` ile verilen veriyi request body yerine URL query parametresi olarak gönderir.

### Örnek

```bash
curl -G -d "search=linux" https://example.com/search
```

Sonuç mantıksal olarak:

```text
https://example.com/search?search=linux
```

olur.

### Karşılaştırma

```bash
curl -d "search=linux" URL
```

→ body

```bash
curl -G -d "search=linux" URL
```

→ query parameter

Bu ayrım HTTP öğrenirken çok önemlidir.

---

# 15. `-H, --header`

### Kısa özet

Manuel HTTP request header ekler.

### Örnek

```bash
curl -H "Content-Type: application/json" URL
```

### Authorization

```bash
curl -H "Authorization: Bearer TOKEN" URL
```

### User-Agent

```bash
curl -H "User-Agent: Mozilla/5.0" URL
```

### Birden fazla header

```bash
curl \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  URL
```

### Günlük kullanım

API'lerde header'lar çok önemlidir.

Örneğin API:

```text
Content-Type: application/json
Authorization: Bearer ...
```

bekleyebilir.

### Siber güvenlik

Yetkili testlerde:

- authentication
    
- authorization
    
- content negotiation
    
- custom header davranışları
    
- API request'leri
    

incelenebilir.

---

# 16. `-A, --user-agent`

### Kısa özet

User-Agent header'ını belirler.

### Örnek

```bash
curl -A "Mozilla/5.0" https://example.com
```

Bu:

```text
User-Agent: Mozilla/5.0
```

gönderilmesini sağlar.

### Neden önemli?

Sunucu istemcinin ne olduğunu User-Agent üzerinden anlayabilir.

Örneğin:

```text
curl
Firefox
Chrome
Safari
Googlebot
```

gibi değerler kullanılabilir.

### Dikkat

User-Agent güvenilir bir kimlik doğrulama mekanizması değildir.

İstemci tarafından değiştirilebilir.

---

# 17. `-e, --referer`

### Kısa özet

HTTP Referer header'ını belirler.

### Örnek

```bash
curl -e "https://example.com/page1" https://example.com/page2
```

Sunucuya:

```text
Referer: https://example.com/page1
```

gönderilir.

### Kullanım alanı

Web uygulamalarında request'in hangi sayfadan geldiğini simüle etmek veya test etmek için kullanılabilir.

---

# 18. `-b, --cookie`

### Kısa özet

HTTP cookie gönderir.

### Örnek

```bash
curl -b "session=abc123" https://example.com
```

Sunucuya:

```text
Cookie: session=abc123
```

gönderilir.

### Birden fazla cookie

```bash
curl -b "session=abc123; theme=dark" URL
```

### Siber güvenlik
 
Web uygulamalarını yetkili şekilde test ederken session tabanlı request'leri yeniden oluşturmak için çok önemlidir.

---

# 19. `-c, --cookie-jar`

### Kısa özet

Sunucudan gelen cookie'leri dosyaya kaydeder.

### Örnek

```bash
curl -c cookies.txt https://example.com
```

Cookie'ler:

```text
cookies.txt
```

dosyasına yazılır.

### Sonraki request

```bash
curl -b cookies.txt https://example.com/account
```

Böylece önceki cookie'ler tekrar kullanılabilir.

### Gerçek kullanım

Login → session cookie → authenticated request şeklindeki işlemlerde çok kullanışlıdır.

---

# 20. `-u, --user`

### Kısa özet

HTTP Basic Authentication için kullanıcı adı ve parola sağlar.

### Örnek

```bash
curl -u username:password https://example.com
```

### Daha güvenli kullanım

Parolayı komut satırına doğrudan yazmak shell history'de kalabileceği için hassas ortamlarda dikkat edilmelidir.

```bash
curl -u username https://example.com
```

şeklinde kullanıldığında cURL parolayı istemeyi tercih edebilir.

### Kullanım alanı

- Basic Auth
    
- bazı API'ler
    
- test servisleri
    
- dahili sistemler
    

---

# 21. `-F, --form`

### Kısa özet

`multipart/form-data` form verisi gönderir.

### Normal form

```bash
curl -F "username=ali" URL
```

### Dosya gönderme

```bash
curl -F "file=@document.txt" URL
```

### Birden fazla alan

```bash
curl \
  -F "username=ali" \
  -F "file=@document.txt" \
  URL
```

### Neden `-d` yerine `-F`?

Dosya yükleme gibi `multipart/form-data` gerektiren formlarda `-F` kullanılır.

---

# 22. `-o, --output`

### Kısa özet

Response'u belirtilen dosyaya kaydeder.

### Örnek

```bash
curl -o page.html https://example.com
```

Sonuç:

```text
page.html
```

dosyası oluşturulur.

### Günlük kullanım

Web sayfası, API çıktısı veya indirilen dosyayı belirli bir isimle kaydetmek için kullanılır.

---

# 23. `-O, --remote-name`

### Kısa özet

URL'deki dosya adını kullanarak kaydeder.

### Örnek

```bash
curl -O https://example.com/file.zip
```

Dosya:

```text
file.zip
```

olarak kaydedilir.

### `-o` ve `-O`

```bash
-o benimdosyam.zip
```

→ kendi dosya adını seçersin.

```bash
-O
```

→ URL'deki dosya adını kullanırsın.

---

# 24. `-C, --continue-at`

### Kısa özet

Yarım kalmış indirmeye devam eder.

### Örnek

```bash
curl -C - -O https://example.com/bigfile.zip
```

### Kullanım

Büyük dosya indirilirken bağlantı kesilirse indirmeye devam etmek için kullanılabilir.

---

# 25. `-r, --range`

### Kısa özet

Kaynağın belirli byte aralığını ister.

### Örnek

```bash
curl -r 0-999 https://example.com/file
```

İlk 1000 byte'ı istemeye çalışır.

### Kullanım

- büyük dosyaların belirli bölümlerini almak
    
- HTTP Range davranışını test etmek
    
- desteklenen sunucularda kısmi indirme yapmak
    

için kullanılabilir.

---

# 26. `-k, --insecure`

### Kısa özet

TLS sertifika doğrulamasını atlar.

### Örnek

```bash
curl -k https://localhost
```

### Ne zaman işe yarar?

Yerel geliştirme ortamlarında self-signed sertifikalar bulunabilir.

Örneğin:

```text
https://localhost
```

sertifikası tarayıcı tarafından güvenilir olmayabilir.

### Siber güvenlik

CTF/lab gibi kontrollü ortamlarda self-signed HTTPS servislerini test ederken kullanılabilir.

### ÖNEMLİ

`-k` gerçek üretim sistemlerinde güvenlik kontrolünü kapattığı için rastgele kullanılmamalıdır.

---

# 27. `--cacert`

### Kısa özet

Özel CA sertifikası belirtir.

### Örnek

```bash
curl --cacert ca.pem https://example.com
```

cURL belirtilen CA sertifikasını güven zincirinde kullanır.

### Kullanım

Kurumsal ağlar, geliştirme ortamları ve özel PKI sistemlerinde kullanılabilir.

---

# 28. `--cert`

### Kısa özet

İstemci sertifikası belirtir.

### Örnek

```bash
curl --cert client.pem https://example.com
```

mTLS gibi istemci sertifikası gerektiren sistemlerde kullanılabilir.

---

# 29. `--key`

### Kısa özet

İstemci sertifikasına ait private key'i belirtir.

### Örnek

```bash
curl --cert client.pem --key client.key https://example.com
```

### Dikkat

Private key dosyaları gizli tutulmalıdır.

---

# 30. `-x, --proxy`

### Kısa özet

İsteği proxy üzerinden gönderir.

### Örnek

```bash
curl -x http://127.0.0.1:8080 https://example.com
```

### Kullanım

- kurumsal proxy
    
- debugging
    
- HTTP trafiği inceleme
    
- kontrollü güvenlik laboratuvarları
    

### Burp Suite gibi proxy'lerle

```bash
curl -x http://127.0.0.1:8080 https://example.com
```

isteğin yerel proxy üzerinden geçmesini sağlayabilir.

---

# 31. SOCKS Proxy

```bash
curl --proxy socks5://127.0.0.1:9050 https://example.com
```

SOCKS proxy üzerinden bağlantı kurar.

---

# 32. `-4`

### Kısa özet

IPv4 kullanmaya zorlar.

```bash
curl -4 https://example.com
```

### Ne zaman kullanılır?

IPv6 bağlantısında problem olduğunda veya ağ davranışını karşılaştırırken kullanışlıdır.

---

# 33. `-6`

### Kısa özet

IPv6 kullanmaya zorlar.

```bash
curl -6 https://example.com
```

---

# 34. `--resolve`

### Kısa özet

Belirli hostname + port kombinasyonunu belirli IP adresine yönlendirir.

### Örnek

```bash
curl --resolve example.com:443:192.168.1.10 https://example.com
```

### Mantığı

Normalde:

```text
example.com
     |
     v
   DNS
     |
     v
  IP adresi
```

`--resolve` ile:

```text
example.com:443
       |
       v
192.168.1.10
```

şeklinde özel eşleştirme yapılır.

### Neden önemlidir?

Hostname'i değiştirmeden belirli bir sunucuyu test etmek gerektiğinde çok kullanışlıdır.

Örneğin test ortamlarında aynı domain adı farklı sunuculara yönlendirilebilir.

---

# 35. `--connect-timeout`

### Kısa özet

Bağlantı kurulması için maksimum süre belirler.

### Örnek

```bash
curl --connect-timeout 5 https://example.com
```

Bağlantı kurulamazsa 5 saniye sonrasında timeout olabilir.

---

# 36. `--max-time`

### Kısa özet

Tüm curl işlemi için maksimum süre belirler.

### Örnek

```bash
curl --max-time 10 https://example.com
```

### Fark

```text
--connect-timeout
→ bağlantı kurulma süresi

--max-time
→ bütün işlemin maksimum süresi
```

---

# 37. `--retry`

### Kısa özet

Başarısız bağlantılarda tekrar deneme yapılmasını sağlar.

### Örnek

```bash
curl --retry 3 https://example.com
```

Başarısızlık durumunda tekrar deneyebilir.

### Kullanım

- scriptler
    
- otomatik indirmeler
    
- geçici ağ problemleri
    
- CI/CD işlemleri
    

---

# 38. `--retry-delay`

### Kısa özet

Retry işlemleri arasındaki bekleme süresini belirler.

```bash
curl --retry 3 --retry-delay 2 URL
```

---

# 39. `--retry-all-errors`

### Kısa özet

Uygun durumlarda daha geniş hata kategorilerinde retry yapılmasına izin verir.

Script ve otomasyonlarda dikkatli kullanılmalıdır; her hata tekrar denenmeye uygun değildir.

---

# 40. `-w, --write-out`

### Kısa özet

cURL işlemi bittikten sonra özel bilgiler yazdırır.

Bu parametre otomasyon için çok önemlidir.

### HTTP durum kodu

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

Örneğin:

```text
200
```

### Neden kullanışlı?

Response body'yi istemiyorsan:

```bash
-o /dev/null
```

ile atıp sadece:

```text
200
```

gibi bilgileri alabilirsin.

### Kullanılabilecek bilgiler

Örneğin:

```text
%{http_code}
%{time_total}
%{size_download}
%{url_effective}
```

### Örnek

```bash
curl -s -o /dev/null \
  -w "HTTP: %{http_code}\nSüre: %{time_total}s\n" \
  https://example.com
```

### Açıklama

```text
-s
→ gereksiz çıktıları gizle

-o /dev/null
→ response body'yi çöpe gönder

-w
→ istediğimiz bilgileri yazdır

%{http_code}
→ HTTP status code

%{time_total}
→ toplam işlem süresi
```

---

# 41. `--fail`

### Kısa özet

HTTP hata durumlarında cURL'ün başarısızlık olarak davranmasına yardımcı olur.

### Örnek

```bash
curl --fail https://example.com
```

Özellikle scriptlerde önemlidir.

Örneğin:

```bash
if curl --fail -s URL > /dev/null; then
    echo "Başarılı"
else
    echo "Başarısız"
fi
```

---

# 42. `--fail-with-body`

### Kısa özet

HTTP hatasını başarısızlık olarak değerlendirirken response body'yi de korur.

API debugging sırasında faydalı olabilir.

```bash
curl --fail-with-body https://example.com/api
```

---

# 43. `--compressed`

### Kısa özet

Sunucunun desteklediği sıkıştırılmış response'ları otomatik olarak işleyebilir.

```bash
curl --compressed https://example.com
```

Örneğin sunucu gzip veya başka bir desteklenen sıkıştırma yöntemi kullanıyorsa cURL bunu yönetebilir.

---

# 44. `--http1.1`

### Kısa özet

HTTP/1.1 kullanır.

```bash
curl --http1.1 https://example.com
```

### Neden öğrenmelisin?

HTTP/1.1, web güvenliği ve HTTP protokolünü anlamak açısından hâlâ önemlidir.

---

# 45. `--http2`

### Kısa özet

HTTP/2 kullanmayı ister.

```bash
curl --http2 https://example.com
```

---

# 46. `--http3`

### Kısa özet

HTTP/3 kullanmayı ister.

```bash
curl --http3 https://example.com
```

Sistemindeki cURL'ün HTTP/3 desteğiyle derlenmiş olması gerekir.

---

# 47. `-N, --no-buffer`

### Kısa özet

Output buffering davranışını azaltır.

Streaming response'larda faydalı olabilir.

```bash
curl -N https://example.com/stream
```

---

# 48. `-D, --dump-header`

### Kısa özet

Response header'larını dosyaya kaydeder.

### Örnek

```bash
curl -D headers.txt https://example.com
```

Header'lar:

```text
headers.txt
```

dosyasına yazılır.

### `-i` ile farkı

```bash
-i
→ header + body terminalde

-D headers.txt
→ header dosyaya
```

---

# 49. `-sS` Neden Çok Kullanılır?

Bu kombinasyon özellikle scriptlerde önemlidir.

```bash
curl -sS URL
```

Mantığı:

```text
-s
→ gereksiz çıktı yok

-S
→ hata varsa göster
```

Bu nedenle:

```bash
curl -sS URL
```

çok kullanışlı bir temel kalıptır.

---

# 50. JSON API İçin Temel cURL Kalıbı

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"name":"Ali","age":20}'
```

### Açıklama

```text
-X POST
→ POST request

-H Content-Type
→ body'nin JSON olduğunu söylüyor

-H Authorization
→ authentication token gönderiyor

-d
→ JSON body gönderiyor
```

Bu kalıp API testlerinin temelidir.

---

# 51. GET Query Parameter

```bash
curl "https://example.com/search?q=linux"
```

Burada:

```text
?
```

query string'in başladığını gösterir.

```text
q=linux
```

ise query parameter'dır.

Birden fazla:

```bash
curl "https://example.com/search?q=linux&page=2"
```

---

# 52. `-G` ile Query Parameter

```bash
curl -G \
  -d "q=linux" \
  -d "page=2" \
  https://example.com/search
```

Mantıksal olarak:

```text
/search?q=linux&page=2
```

oluşur.

---

# 53. POST Form Örneği

```bash
curl -X POST \
  -d "username=ali" \
  -d "password=test" \
  https://example.com/login
```

Burada:

```text
username=ali
password=test
```

POST body'ye gider.

---

# 54. Cookie ile Oturum

Örneğin bir cookie:

```text
session=abc123
```

ise:

```bash
curl -b "session=abc123" https://example.com/account
```

Sunucuya cookie gönderilir.

Dosya ile:

```bash
curl -b cookies.txt https://example.com/account
```

---

# 55. Login Sonrası Cookie Saklama

```bash
curl -c cookies.txt \
  -d "username=ali&password=test" \
  https://example.com/login
```

Daha sonra:

```bash
curl -b cookies.txt https://example.com/account
```

### Mantık

```text
1. Login request
       |
       v
2. Server session cookie gönderir
       |
       v
3. -c cookies.txt
       |
       v
4. Cookie dosyaya kaydedilir
       |
       v
5. -b cookies.txt
       |
       v
6. Sonraki request'te cookie gönderilir
```

---

# 56. Header + Body + Cookie Birlikte

```bash
curl \
  -X POST \
  -H "Content-Type: application/json" \
  -b "session=abc123" \
  -d '{"action":"test"}' \
  https://example.com/api
```

Bu tarz komutları anlayabilmek gerçek HTTP request'lerini okumayı kolaylaştırır.

---

# 57. Debug İçin En Faydalı Komut

```bash
curl -v https://example.com
```

Daha okunabilir bir HTTP incelemesi için:

```bash
curl -i https://example.com
```

Sadece status code için:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

---

# 58. cURL + Proxy

```bash
curl -x http://127.0.0.1:8080 https://example.com
```

Mantık:

```text
cURL
  |
  v
127.0.0.1:8080
  |
  v
Proxy
  |
  v
Target
```

Yetkili lablarda HTTP request'lerini incelemek için kullanılabilir.

---

# 59. cURL ile HTTP Request Okuma

Şu komutu çalıştır:

```bash
curl -v https://example.com
```

Çıktıda:

```text
> GET / HTTP/2
> Host: example.com
> User-Agent: curl/...
> Accept: */*
```

gibi satırlar görebilirsin.

Bunlar request tarafıdır.

Sonrasında:

```text
< HTTP/2 200
< content-type: text/html
< content-length: ...
```

gibi satırlar gelir.

Bunlar response tarafıdır.

### Ezberlenecek temel mantık

```text
>
→ Ben sunucuya gönderiyorum

<
→ Sunucu bana gönderiyor
```

---

# 60. HTTP Status Code'ları

cURL kullanırken bunları bilmek çok önemlidir.

|Kod|Anlam|
|---|---|
|200|OK|
|201|Created|
|204|No Content|
|301|Moved Permanently|
|302|Found / Redirect|
|304|Not Modified|
|400|Bad Request|
|401|Unauthorized|
|403|Forbidden|
|404|Not Found|
|405|Method Not Allowed|
|408|Request Timeout|
|409|Conflict|
|429|Too Many Requests|
|500|Internal Server Error|
|502|Bad Gateway|
|503|Service Unavailable|
|504|Gateway Timeout|

---

# 61. Çok Önemli Parametre Grupları

## HTTP request oluşturmak

```bash
-X
-d
-G
-H
-F
```

## Authentication

```bash
-u
-H "Authorization: ..."
```

## Cookie

```bash
-b
-c
```

## Debug

```bash
-v
-i
-I
-D
```

## Dosya

```bash
-o
-O
-C
-r
```

## Network

```bash
-x
-4
-6
--resolve
--connect-timeout
--max-time
```

## TLS

```bash
-k
--cacert
--cert
--key
```

## HTTP version

```bash
--http1.1
--http2
--http3
```

## Script / otomasyon

```bash
-s
-S
-w
--fail
--fail-with-body
--retry
```

---

# 62. Öğrenme Sırası

cURL'ü öğrenirken bütün parametreleri aynı anda ezberlemeye çalışma.

Önce:

```bash
curl URL
```

Sonra:

```bash
-i
-I
-v
```

Sonra:

```bash
-X
-d
-H
-G
```

Sonra:

```bash
-b
-c
-u
```

Sonra:

```bash
-o
-O
-C
```

Sonra:

```bash
-L
-k
-x
--resolve
```

Son olarak:

```bash
-w
--fail
--retry
--max-time
```

öğrenmek daha mantıklıdır.

---

# 63. Günlük Kullanım İçin Mini Cheat Sheet

```bash
# Basit GET
curl https://example.com

# Header + body
curl -i https://example.com

# Ayrıntılı debug
curl -v https://example.com

# Sadece header
curl -I https://example.com

# Redirect takip
curl -L https://example.com

# POST
curl -X POST URL

# Form verisi
curl -d "name=Ali" URL

# JSON
curl -H "Content-Type: application/json" \
     -d '{"name":"Ali"}' URL

# Cookie gönder
curl -b "session=abc123" URL

# Cookie kaydet
curl -c cookies.txt URL

# Cookie dosyasını kullan
curl -b cookies.txt URL

# Basic Auth
curl -u username:password URL

# Dosyaya kaydet
curl -o output.html URL

# URL'deki isimle kaydet
curl -O URL

# Proxy
curl -x http://127.0.0.1:8080 URL

# IPv4
curl -4 URL

# IPv6
curl -6 URL

# HTTP status code
curl -s -o /dev/null -w "%{http_code}\n" URL

# Timeout
curl --max-time 10 URL

# Retry
curl --retry 3 URL
```

---

# 64. cURL'ün Sistemindeki TÜM Parametrelerini Görmek

cURL'ün seçenekleri sürüme göre değişebilir.

Bu nedenle Arch Linux'ta en doğru yöntem:

```bash
curl --help all
```

Bu komut sisteminde kurulu olan cURL sürümünün desteklediği seçenekleri listeler.

Sürümü görmek için:

```bash
curl --version
```

Detaylı manuel:

```bash
man curl
```

Belirli bir kelimeyi aramak:

```bash
curl --help all | grep header
```

Örneğin:

```bash
curl --help all | grep cookie
```

ve:

```bash
curl --help all | grep proxy
```

---

# 65. cURL Öğrenirken En Önemli Mantık

cURL parametrelerini ezberlemek yerine bir HTTP request'i parçalara ayır.

Bir request'i şu şekilde düşün:

```text
REQUEST
│
├── Method
│   └── GET / POST / PUT / PATCH / DELETE
│
├── URL
│   └── https://example.com/api
│
├── Query Parameters
│   └── ?page=2
│
├── Headers
│   ├── Content-Type
│   ├── Authorization
│   └── User-Agent
│
├── Cookies
│   └── session=...
│
└── Body
    └── JSON / form / binary
```

cURL parametreleri de bunların komut satırındaki karşılıklarıdır.

```text
HTTP METHOD
     ↓
    -X

HEADER
     ↓
    -H

BODY
     ↓
    -d

COOKIE
     ↓
    -b

COOKIE SAVE
     ↓
    -c

QUERY
     ↓
    -G

USER AGENT
     ↓
    -A

PROXY
     ↓
    -x
```

Bu mantığı kavradığında yüzlerce cURL parametresini ezberlemek zorunda kalmazsın.

---

# 66. En Önemli 15 Parametre

Öncelik sırasıyla:

1. `-i` — response header göster
    
2. `-I` — HEAD request
    
3. `-v` — ayrıntılı HTTP/TLS debug
    
4. `-X` — HTTP method
    
5. `-H` — header ekle
    
6. `-d` — request body/veri gönder
    
7. `-G` — veriyi GET parametresine dönüştür
    
8. `-b` — cookie gönder
    
9. `-c` — cookie kaydet
    
10. `-L` — redirect takip et
    
11. `-o` — dosyaya kaydet
    
12. `-u` — Basic Auth
    
13. `-x` — proxy
    
14. `-w` — response bilgilerini özel formatta yazdır
    
15. `-k` — TLS sertifika doğrulamasını devre dışı bırak
    

---

# 67. Gerçek HTTP Request'ini cURL'e Dönüştürme Mantığı

Örneğin mantıksal olarak şöyle bir request düşün:

```text
POST /api/login HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer TOKEN

{"username":"ali","password":"test"}
```

Bunu cURL ile:

```bash
curl -X POST https://example.com/api/login \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"username":"ali","password":"test"}'
```

şeklinde ifade edebilirsin.

Burada:

```text
POST
↓
-X POST

Content-Type
↓
-H "Content-Type: ..."

Authorization
↓
-H "Authorization: ..."

Body
↓
-d '...'
```

Bu dönüşümü öğrenmek, web güvenliği açısından cURL öğrenmenin en önemli noktalarından biridir.

---

# 68. Son Kontrol Listesi

Bir cURL komutu gördüğünde şu soruları sor:

-  HTTP method ne?
    
-  URL ne?
    
-  Query parameter var mı?
    
-  Header var mı?
    
-  Authentication var mı?
    
-  Cookie var mı?
    
-  Request body var mı?
    
-  Body'nin formatı ne?
    
-  Redirect takip ediliyor mu?
    
-  Proxy kullanılıyor mu?
    
-  TLS doğrulaması nasıl?
    
-  Response nereye yazılıyor?
    
-  HTTP status code nasıl kontrol ediliyor?
    
-  Timeout var mı?
    
-  Retry var mı?
    

Bunları okuyabiliyorsan cURL komutlarının büyük bölümünü anlayabilirsin.

---

# 69. Hızlı Referans Tablosu

|Parametre|Görevi|
|---|---|
|`-i`|Response header + body|
|`-I`|HEAD request|
|`-v`|Ayrıntılı debug|
|`-s`|Sessiz mod|
|`-S`|Hataları göster|
|`-L`|Redirect takip|
|`-X`|HTTP method|
|`-d`|Veri/body gönder|
|`-G`|GET query parametresi|
|`-H`|Header ekle|
|`-A`|User-Agent|
|`-e`|Referer|
|`-b`|Cookie gönder|
|`-c`|Cookie kaydet|
|`-u`|Basic Auth|
|`-F`|multipart form|
|`-o`|Dosyaya kaydet|
|`-O`|URL'deki dosya adı|
|`-C`|İndirmeye devam|
|`-r`|Byte range|
|`-D`|Header'ı dosyaya yaz|
|`-k`|TLS doğrulamasını kapat|
|`--cacert`|CA sertifikası|
|`--cert`|Client certificate|
|`--key`|Client private key|
|`-x`|Proxy|
|`-4`|IPv4|
|`-6`|IPv6|
|`--resolve`|Hostname → özel IP|
|`--connect-timeout`|Bağlantı timeout|
|`--max-time`|Toplam timeout|
|`--retry`|Yeniden deneme|
|`-w`|Özel response bilgileri|
|`--fail`|HTTP hatalarında başarısızlık|
|`--compressed`|Sıkıştırılmış response|
|`--http1.1`|HTTP/1.1|
|`--http2`|HTTP/2|
|`--http3`|HTTP/3|
|`-N`|Buffering'i azalt|

---

# 70. Güvenli Çalışma Notu

cURL tek başına "saldırı aracı" değildir.

HTTP istemcisi olduğu için:

```text
GET
POST
PUT
PATCH
DELETE
```

gibi işlemleri gerçekleştirebilir.

Bu yüzden yetkin olmayan sistemlerde veri değiştiren veya silen istekler göndermek yerine:

- kendi sistemlerin
    
- CTF'ler
    
- TryHackMe gibi yetkili lablar
    
- yerel test ortamları
    
- izin verilen API'ler
    

üzerinde kullan.

Özellikle:

```bash
-X DELETE
```

gibi komutların gerçek sistemlerde sonuç doğurabileceğini unutma.

---

# 71. Kendi cURL Laboratuvarını Kurma

Öğrenmek için en iyi yöntem gerçek bir request'i gözlemlemektir.

Önce:

```bash
curl -v https://example.com
```

çalıştır.

Sonra:

```bash
curl -i https://example.com
```

Sonra:

```bash
curl -I https://example.com
```

Sonra bir API üzerinde:

```bash
curl -X POST URL \
  -H "Content-Type: application/json" \
  -d '{"test":"value"}'
```

gibi kontrollü istekler dene.

Amaç komutları ezberlemek değil:

```text
HTTP Request
      ↓
cURL parametreleri
      ↓
Sunucu
      ↓
HTTP Response
      ↓
cURL çıktısı
```

ilişkisini anlamaktır.

---

# 72. Sonuç

cURL öğrenirken en önemli şey:

```text
curl -X POST -H "..." -d "..."
```

komutunu ezberlemek değildir.

Asıl önemli olan bunun HTTP'de:

```text
POST
Header
Body
```

anlamına geldiğini bilmektir.

Aynı şekilde:

```text
-i  → Response'u header'larıyla gör
-v  → İletişimin ayrıntılarını gör
-H  → Header ekle
-d  → Body gönder
-b  → Cookie gönder
-c  → Cookie kaydet
-G  → Query parameter oluştur
-L  → Redirect takip et
-x  → Proxy kullan
-w  → Response bilgilerini otomatik çıkar
```

mantığını kavramaktır.

Bu mantık oturduğunda cURL yalnızca bir Linux komutu olmaktan çıkar ve HTTP/API analizinde kullandığın temel araçlardan biri haline gelir.
