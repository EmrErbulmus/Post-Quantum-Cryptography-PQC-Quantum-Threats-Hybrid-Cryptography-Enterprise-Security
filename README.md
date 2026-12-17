# Post-Quantum Cryptography (PQC)

![Post-Quantum Cryptography: Enterprise Readiness & Migration](assets/pqc-architecture.png)

> **Kuantum Çağında Dijital Güvenliğin Yeniden İnşası**  
> Kurumsal riskler, uçtan uca saldırı senaryoları, NIST standartları ve uygulanabilir geçiş yaklaşımı.

## İçindekiler

1. [Giriş](#1-giriş)
2. [Kuantum tehdidinin teknik temeli](#2-kuantum-tehdidinin-teknik-temeli)
3. [Harvest Now, Decrypt Later saldırısı](#3-harvest-now-decrypt-later-saldırısı)
4. [PQC nasıl çalışır?](#4-pqc-nasıl-çalışır)
5. [NIST standartları](#5-nist-standartları)
6. [Hibrit anahtar kurma](#6-hibrit-anahtar-kurma)
7. [Firmware imzalama saldırı senaryosu](#7-firmware-imzalama-saldırı-senaryosu)
8. [Kurumsal kullanım alanları](#8-kurumsal-kullanım-alanları)
9. [PQC Readiness Assessment](#9-pqc-readiness-assessment)
10. [Teknik uygulama ve testler](#10-teknik-uygulama-ve-testler)
11. [Zero Trust ve Microsoft ekosistemi](#11-zero-trust-ve-microsoft-ekosistemi)
12. [Geçiş yol haritası](#12-geçiş-yol-haritası)
13. [Sınırlamalar](#13-sınırlamalar)
14. [Sonuç](#14-sonuç)
15. [Kaynaklar](#15-kaynaklar)

## 1. Giriş

Dijital güvenlik; internet bankacılığından VPN bağlantılarına, dijital sertifikalardan yazılım güncellemelerine kadar çok sayıda kriptografik mekanizmaya dayanır. Bu mekanizmaların önemli bir bölümü, belirli matematiksel problemlerin klasik bilgisayarlarda çözülmesinin pratik olarak zor olduğu varsayımıyla tasarlanmıştır.

Yeterince güçlü, hata düzeltmeli kuantum bilgisayarlar bu varsayımı değiştirebilir. **Post-Quantum Cryptography (PQC)**, klasik bilgisayarlarda çalışabilen ancak bilinen kuantum saldırılarına dayanıklı olması hedeflenen algoritmalarla anahtar kurma ve dijital imza altyapısını güçlendirmeyi amaçlar. PQC, kuantum bilgisayar gerektirmez; mevcut yazılım ve donanım ekosistemlerine entegre edilmesi hedeflenen bir kriptografik dönüşümdür.

## 2. Kuantum tehdidinin teknik temeli

RSA, büyük tam sayıların çarpanlara ayrılması; Diffie-Hellman ve eliptik eğri kriptografisi ise ayrık logaritma problemlerinin zorluğundan yararlanır. Yeterli kapasitedeki kuantum bilgisayarda **Shor algoritması**, bu problemlerin çözümünü ciddi biçimde hızlandırabilir. Günümüzdeki kuantum cihazlarının yaygın RSA/ECC uygulamalarını pratik ölçekte kırabildiği sonucu çıkarılmamalıdır.

| Algoritma | Kullanım | Kuantum etkisi |
|---|---|---|
| RSA | İmza, eski anahtar taşıma | Shor karşısında savunmasız |
| ECDSA | Dijital imza | Shor karşısında savunmasız |
| ECDH / ECDHE | Anahtar anlaşması | Shor karşısında savunmasız |
| AES-128 | Simetrik şifreleme | Grover nedeniyle güvenlik marjı azalabilir |
| AES-256 | Simetrik şifreleme | Uygun uygulamada görece dayanıklı |
| SHA-256 | Hash / bütünlük | Etki kullanım senaryosuna bağlı |
| ML-KEM | Anahtar kapsülleme | Kuantuma dayanıklı tasarım |
| ML-DSA | Dijital imza | Kuantuma dayanıklı tasarım |

Öncelikli geçiş ihtiyacı açık anahtarlı kriptografidedir. AES-256'nın otomatik olarak değiştirilmesi gerekmez.

## 3. Harvest Now, Decrypt Later saldırısı

**Harvest Now, Decrypt Later (HNDL)** modelinde saldırgan, bugün çözümleyemediği şifreli trafiği gelecekte çözmek üzere saklar.

### Örnek: Finans kuruluşunun TLS trafiği

Bir finans kuruluşunun iki sistemi arasında TLS 1.3, ECDHE ve AES-256-GCM kullanıldığı varsayılsın.

1. **Ele geçirme:** Saldırgan şifreli trafikle birlikte TLS el sıkışması verilerini kaydeder.
2. **Saklama:** Kayıtlar yıllarca tutulur; saldırganın bugün çözüm yapması gerekmez.
3. **Kuantum kapasitesi:** Gelecekte yeterince güçlü bir kuantum bilgisayar ortaya çıkarsa, kaydedilen ECDHE açık anahtar materyalinden geçmiş oturum sırları elde edilmeye çalışılır.
4. **Çözme:** Gerekli trafik ve anahtar materyali mevcutsa geçmiş oturum anahtarları türetilerek uygulama verileri çözülebilir.

Burada **AES-256'nın kırılması değil, ECDHE anahtar anlaşmasının zayıflaması** söz konusudur. Uzun süre gizli kalması gereken sağlık verileri, ticari sırlar, Ar-Ge ve kritik altyapı iletişimleri bu nedenle öncelikli değerlendirilmelidir.

## 4. PQC nasıl çalışır?

PQC; kafes tabanlı, hash tabanlı ve kod tabanlı gibi farklı matematiksel yaklaşımlar kullanır. **ML-KEM**, iki tarafın ortak bir gizli değeri güvenli şekilde elde etmesine yarayan anahtar kapsülleme mekanizmasıdır:

1. Sunucu ML-KEM açık/gizli anahtar çiftini oluşturur.
2. Açık anahtar istemciye iletilir.
3. İstemci açık anahtarla paylaşılan gizli değer ve kapsüllenmiş materyal üretir.
4. Sunucu gizli anahtarıyla aynı değeri elde eder.
5. Protokol, bu değerden oturum anahtarları türetir; veri aktarımı AES-256-GCM gibi simetrik algoritmalarla korunabilir.

**ML-KEM tek başına kimlik doğrulamaz.** TLS gibi protokollerde sertifika ve dijital imza doğrulaması ayrıca gereklidir.

## 5. NIST standartları

NIST, Ağustos 2024'te üç temel PQC standardı yayımladı:

| Standart | Algoritma | Amaç |
|---|---|---|
| [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) | ML-KEM | Anahtar kapsülleme |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | ML-DSA | Kafes tabanlı dijital imza |
| [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) | SLH-DSA | Stateless hash tabanlı dijital imza |

ML-KEM, güvenli bağlantı anahtarlarının kurulmasında; ML-DSA ve SLH-DSA ise yazılım, belge ve diğer imzalı nesnelerin doğrulanmasında kullanılabilir. SLH-DSA'nın boyut ve performans maliyetleri kullanım senaryosuna göre değerlendirilmelidir. NIST, HQC algoritmasını da ML-KEM'e alternatif bir KEM standardı için seçmiştir; seçim, yayımlanmış nihai standartla karıştırılmamalıdır.

## 6. Hibrit anahtar kurma

Kurumsal dönüşümde klasik ve kuantuma dayanıklı mekanizmalar birlikte kullanılabilir. Örneğin **X25519 + ML-KEM** yaklaşımında her iki mekanizmadan elde edilen sırlar, protokolün belirlediği güvenli anahtar türetme sürecinde birleştirilir.

```text
Client                         Server
  |------ TLS negotiation ------>|
  |<----- key-share data --------|
  |   X25519 + ML-KEM secrets    |
  |---- protocol key schedule -->|
  |===== symmetric AEAD data ====|
```

Bu şema kavramsaldır; gerçek TLS mesaj sıralamasını birebir göstermez. Hibrit anahtar kurma, sertifika imzalarının da PQC'ye geçirildiği anlamına gelmez. Kimlik doğrulama ayrı değerlendirilmelidir.

## 7. Firmware imzalama saldırı senaryosu

Bir üretim tesisinde cihaz güncellemeleri ECDSA imzasıyla doğrulanıyor olsun:

1. Üretici firmware paketini özel anahtarıyla imzalar.
2. Cihaz güvenilir açık anahtarla imzayı kontrol eder.
3. Gelecekte güçlü bir kuantum saldırganı, ECDSA açık anahtarından özel anahtarı elde edebilirse sahte bir güncelleme imzalayabilir.
4. Saldırgan ayrıca dağıtım kanalına erişebilirse ve diğer kontrolleri aşarsa cihaz sahte paketi kabul edebilir.

PQC destekli dijital imzalar bu riski azaltmayı hedefler. Ancak **Secure Boot, HSM ile anahtar koruma, anti-rollback, güvenilir dağıtım ve cihaz yaşam döngüsü kontrolleri** de gereklidir.

## 8. Kurumsal kullanım alanları

| Alan | İncelenecek bileşen | PQC hedefi |
|---|---|---|
| HTTPS | TLS anahtar grupları, sertifikalar | Kuantuma dayanıklı bağlantı |
| VPN | IKE/TLS, anahtar anlaşması | Hibrit/PQC desteği |
| PKI | CA, sertifika zinciri, HSM | Yeni imza algoritmalarına hazırlık |
| Active Directory | AD CS, LDAPS, protokol bağımlılıkları | Envanter ve uyumluluk |
| Entra ID | Kimlik protokolleri, sertifikalar | Ürün bazlı destek analizi |
| Microsoft 365 | Hizmet ve veri koruma bağımlılıkları | Servis bazlı hazırlık |
| Azure | Uygulama TLS uç noktaları, anahtar yönetimi | PQC uyumlu mimari |
| IoT / OT | Firmware, cihaz kimliği | Uzun ömürlü cihaz güvenliği |

**Kapsama girmek, ilgili üründe PQC'nin bugün etkinleştirilebildiği anlamına gelmez.** Ürün sürümü, protokol ve üretici dokümantasyonu doğrulanmalıdır.

## 9. PQC Readiness Assessment

Kurumsal başlangıç noktası **Cryptographic Discovery** çalışmasıdır. Envanterde en az şu alanlar tutulmalıdır:

- Varlık sahibi, sistem, uygulama ve ortam
- Algoritma, anahtar boyutu, protokol ve kütüphane sürümü
- Sertifika geçerlilik süresi, CA ve HSM bağımlılığı
- Veri sınıflandırması ve gerekli gizlilik süresi
- Üretici PQC desteği, geçiş engeli ve hedef tarih

| Örnek sistem | Mevcut kullanım | Öncelikli aksiyon |
|---|---|---|
| Web sunucusu | ECDHE | Hibrit TLS pilotu |
| Internal CA | RSA-2048 | PKI geçiş tasarımı |
| VPN Gateway | ECDH | Üretici desteğini doğrulama |
| Code Signing | RSA | PQC imza uyumluluğunu inceleme |
| Veri şifreleme | AES-256-GCM | Anahtar yönetimini doğrulama |

Öncelik, yalnızca algoritmanın zayıflığına göre değil; verinin hassasiyeti, saklama süresi, sistemin yaşam ömrü ve geçiş karmaşıklığına göre belirlenmelidir.

## 10. Teknik uygulama ve testler

### TLS keşfi

```bash
openssl s_client -connect example.com:443 -tls1_3
```

Bu komut TLS bağlantısı hakkında bilgi sağlar; **tek başına PQC desteğini kanıtlamaz**. PQC testinde destekleyen istemci/sunucu sürümleriyle müzakere edilen anahtar kurma grubu ayrıca doğrulanmalıdır. `testssl.sh` ve `Nmap` mevcut TLS yüzeyinin envanterinde yardımcı olabilir.

### PKI analizi

AD CS kullanılan ortamlarda CA sertifikaları, şablonlar, imza algoritmaları, HSM, sertifika zinciri ve uygulama uyumluluğu birlikte incelenmelidir. Yalnızca CA sertifikasının değiştirilmesi yeterli değildir.

### Hibrit TLS pilot ölçümleri

- TLS handshake süresi ve başarısızlık oranı
- CPU, bellek ve aktarılan handshake verisi
- Eski istemci ve ara güvenlik cihazı uyumluluğu
- TLS inspection ve bağlantı sonlandırma etkisi
- Sertifika doğrulama ve geri dönüş senaryoları

### Crypto-Agility

Algoritmalar uygulama koduna sabitlenmemeli; desteklenen kriptografik kütüphaneler, merkezi anahtar yaşam döngüsü ve düzenli uyumluluk testleriyle değiştirilebilir olmalıdır.

## 11. Zero Trust ve Microsoft ekosistemi

Zero Trust, erişim güveninin sürekli doğrulanmasını hedefleyen mimari yaklaşımdır; PQC ise kriptografik dayanıklılığı güçlendirir. Birbirinin alternatifi değildir.

Microsoft Entra ID, Conditional Access, Microsoft Defender ve Microsoft Purview gibi kontroller kimlik, cihaz ve veri güvenliğinde farklı roller üstlenir. Purview ile sınıflandırılmış uzun ömürlü hassas veriler PQC risk önceliklendirmesine girdi sağlayabilir. **DLP kuralı veya sensitivity label kullanımı, otomatik olarak PQC şifrelemesi sağlamaz.**

## 12. Geçiş yol haritası

| Faz | Çalışma | Çıktı |
|---|---|---|
| 1 | Cryptographic Discovery | Kriptografik envanter |
| 2 | Quantum Risk Assessment | Öncelik matrisi |
| 3 | Vendor Compatibility | Ürün destek raporu |
| 4 | Crypto-Agility Assessment | Mimari ihtiyaçlar |
| 5 | Hybrid PQC Pilot | Performans ve uyumluluk sonuçları |
| 6 | PKI Migration Planning | Sertifika geçiş tasarımı |
| 7 | Production Migration | Kontrollü geçiş |
| 8 | Continuous Monitoring | Sürekli izleme |

Fazlar, kurumun veri saklama yükümlülükleri, kritik sistemleri ve üretici desteğine göre uyarlanmalıdır.

## 13. Sınırlamalar

PQC; kimlik avını, çalınmış hesapları, hatalı erişim izinlerini veya güvensiz uygulama kodunu kendiliğinden önlemez. Yan kanal saldırıları, kötü rastgele sayı üretimi, anahtar sızıntıları ve protokol uygulama hataları devam eden risklerdir. PQC algoritmalarının yeni kriptanaliz bulguları karşısında izlenmesi ve gerektiğinde değiştirilebilmesi gerekir.

## 14. Sonuç

Kuantum tehdidi, mevcut güvenlik yatırımlarını geçersiz kılan ani bir olaydan çok, uzun vadeli kriptografik güven varsayımlarını değiştiren bir dönüşümdür. Sağlıklı bir PQC stratejisi; algoritma seçiminin ötesinde envanter, veri ömrü, sertifika yönetimi, hibrit pilot, uygulama uyumluluğu ve crypto-agility gerektirir.

**Kuantum güvenliği, tehdidin gerçekleşeceği günü tahmin etmekten çok, bugünün sistemlerini geleceğin koşullarına hazırlama yeteneğidir.**

## 15. Kaynaklar

- [NIST Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST FIPS 203 — ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205 — SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST HQC Selection](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption)

---

*Visual in this file was generated with Microsoft Copilot.*
