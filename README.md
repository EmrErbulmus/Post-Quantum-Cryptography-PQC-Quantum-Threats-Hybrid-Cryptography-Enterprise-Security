# Post-Quantum Cryptography (PQC): Kuantum Çağında Siber Güvenliğin Geleceği

> **Kuantum bilgisayarların mevcut kriptografiye etkisi, saldırı senaryoları, NIST standartları ve kurumlar için uygulanabilir geçiş yaklaşımı.**

![PQC](https://img.shields.io/badge/Topic-Post--Quantum%20Cryptography-0b7285) ![NIST](https://img.shields.io/badge/Standards-FIPS%20203%20%7C%20204%20%7C%20205-1f6feb) ![Language](https://img.shields.io/badge/Language-T%C3%BCrk%C3%A7e-blue)

<!-- Görseli assets/pqc-architecture.png konumuna eklediğinizde aşağıdaki satırın başındaki ve sonundaki yorum işaretlerini kaldırın.
![Post-Quantum Cryptography: Enterprise Readiness & Migration](assets/pqc-architecture.png)
-->

## İçindekiler

1. [PQC nedir?](#1-pqc-nedir)
2. [Kuantum bilgisayarlar neden tehdit oluşturuyor?](#2-kuantum-bilgisayarlar-neden-tehdit-oluşturuyor)
3. [Harvest Now, Decrypt Later saldırısı](#3-harvest-now-decrypt-later-hndl-saldırısı)
4. [ML-KEM nedir?](#4-ml-kem-nedir)
5. [ML-DSA nedir?](#5-ml-dsa-nedir)
6. [SLH-DSA nedir?](#6-slh-dsa-nedir)
7. [Hibrit kriptografi](#7-hibrit-kriptografi)
8. [Kurumsal kullanım alanları](#8-kurumsal-kullanım-alanları)
9. [PQC hazırlık değerlendirmesi](#9-pqc-hazırlık-değerlendirmesi)
10. [Microsoft güvenlik çözümleriyle ilişkisi](#10-microsoft-güvenlik-çözümleriyle-ilişkisi)
11. [Geçiş riskleri ve öneriler](#11-geçiş-riskleri-ve-öneriler)
12. [Sonuç](#12-sonuç)
13. [Terimler sözlüğü](#terimler-sözlüğü)
14. [Kaynaklar](#kaynaklar)

---

## 1. PQC nedir?

**Post-Quantum Cryptography (PQC)**, Türkçesiyle **Kuantum Sonrası Kriptografi**, gelecekte yeterince güçlü kuantum bilgisayarların saldırılarına karşı dayanıklı olması amacıyla geliştirilen kriptografik algoritmaların genel adıdır. PQC algoritmalarını kullanmak için kuantum bilgisayar gerekmez; bunlar klasik bilgisayarlarda çalışır.

Bir çalışan internet bankacılığına veya şirket uygulamasına bağlandığında, istemci ve sunucu birbirini doğrulamak, ortak iletişim anahtarları oluşturmak ve veriyi şifrelemek için farklı mekanizmalardan yararlanır. PQC özellikle **açık anahtarlı anahtar kurma** ve **dijital imza** bileşenlerinin gelecekteki güvenliğini hedefler.

> **Kısa özet:** PQC, bütün şifreleme yöntemlerinin yerine geçen tek bir ürün değildir. Mevcut altyapıdaki kuantuma karşı savunmasız kriptografik parçaların güvenli alternatiflerle değiştirilmesini sağlayan bir algoritma ailesidir.

<img width="1536" height="1024" alt="Post-Quantum Cryptography (PQC)" src="https://github.com/user-attachments/assets/be406521-14f2-4128-ba0e-1f62ad36faf6" />

## 2. Kuantum bilgisayarlar neden tehdit oluşturuyor?

Günümüzün bazı açık anahtarlı algoritmaları, klasik bilgisayarlar için çözülmesi çok zor matematiksel problemlere dayanır:

| Terim | Açılımı ve anlamı | Ne işe yarar? | Kuantum açısından durum |
|---|---|---|---|
| **RSA** | Rivest–Shamir–Adleman; geliştiricilerin soyadları | Dijital imza ve bazı şifreleme/anahtar taşıma uygulamaları | Yeterince güçlü kuantum bilgisayara karşı savunmasız |
| **ECC** | Elliptic Curve Cryptography; Eliptik Eğri Kriptografisi | Açık anahtarlı işlemler için matematiksel yaklaşım | Savunmasız |
| **ECDHE** | Elliptic Curve Diffie-Hellman Ephemeral; Geçici Eliptik Eğri Diffie-Hellman | İki uç arasında ortak gizli değer oluşturur | Savunmasız |
| **AES-256** | Advanced Encryption Standard, 256-bit anahtar | Simetrik veri şifreleme | Uygun kullanımda kuantum tehdidine karşı güçlü seçenek |

**Shor algoritması**, yeterince güçlü bir kuantum bilgisayarın RSA ve eliptik eğri sistemlerinin dayandığı matematiksel problemleri etkili biçimde çözebilmesine imkân verebilir. Bu, günümüz kuantum bilgisayarlarının bütün gerçek dünya RSA veya ECC sistemlerini kırabildiği anlamına gelmez.

## 3. Harvest Now, Decrypt Later (HNDL) saldırısı

**Harvest Now, Decrypt Later (HNDL)**, Türkçesiyle **Şimdi Topla, Daha Sonra Şifresini Çöz**, şifreli trafiğin bugün kaydedilip gelecekte çözülmeye çalışıldığı saldırı yaklaşımıdır.

### Örnek: Banka ve veri merkezi bağlantısı

Bir banka ile veri merkezi arasında **TLS (Transport Layer Security)**, yani ağ iletişimini koruyan güvenlik protokolü, kullanıldığını düşünelim. Bağlantı anahtarları ECDHE ile kuruluyor; uygulama verileri ise **AES-256-GCM (Advanced Encryption Standard, 256-bit, Galois/Counter Mode)** ile şifreleniyor olsun. GCM, gizlilik yanında bütünlük doğrulaması da sağlar.

1. Saldırgan şifreli TLS trafiğini ve anahtar anlaşması mesajlarını kaydeder.
2. Trafiği uzun süre saklar; içeriği bugün okuyamaz.
3. Gelecekte yeterince güçlü kuantum bilgisayar elde edilirse, kaydedilen ECDHE bilgileri üzerinden geçmiş oturumun gizli değerini hesaplamayı dener.
4. Gerekli anahtarlar türetilebilirse, kaydedilmiş uygulama verileri çözülebilir.

**Burada doğrudan AES-256 kırılmaz.** Risk, oturum anahtarlarının oluşturulmasında kullanılan ECDHE'nin kuantuma karşı savunmasız olmasıdır. Bu nedenle yıllarca gizli kalması gereken finans, sağlık veya Ar-Ge verilerinde risk bugünden değerlendirilmelidir.

## 4. ML-KEM nedir?

**ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism)**, Türkçesiyle **Modül Kafes Tabanlı Anahtar Kapsülleme Mekanizması**, iki tarafın ortak bir gizli değer elde etmesine yardımcı olan kuantuma dayanıklı algoritmadır. NIST tarafından **FIPS 203** olarak standartlaştırılmıştır.

### Basit örnek

Bir çalışan kurumsal uygulamaya bağlanırken:

1. Sunucu ML-KEM açık ve gizli anahtar çiftini oluşturur.
2. Açık anahtar istemciye iletilir.
3. İstemci açık anahtarı kullanarak ortak gizli değer ve kapsüllenmiş bilgi üretir.
4. Sunucu, kapsüllenmiş bilgiyi gizli anahtarıyla işleyerek aynı ortak değeri elde eder.
5. Protokol, bu değerden AES gibi simetrik şifrelemede kullanılacak anahtarları türetir.

**ML-KEM, tek başına sunucunun kimliğini doğrulamaz.** Kimlik doğrulama için ayrıca sertifika ve dijital imza mekanizmaları gerekir.

## 5. ML-DSA nedir?

**ML-DSA (Module-Lattice-Based Digital Signature Algorithm)**, Türkçesiyle **Modül Kafes Tabanlı Dijital İmza Algoritması**, kuantuma dayanıklı dijital imza oluşturma ve doğrulama yöntemidir. NIST standardı **FIPS 204**'tür.

**Örnek:** Bir yazılım üreticisi güncelleme paketini özel anahtarıyla imzalar. Cihaz, üreticinin güvenilir açık anahtarıyla imzayı doğrular. Böylece paketin imzalandıktan sonra değiştirilmediği ve beklenen imzalama anahtarıyla ilişkilendirildiği kontrol edilir.

Geleneksel **ECDSA (Elliptic Curve Digital Signature Algorithm)**, yani Eliptik Eğri Dijital İmza Algoritması, gelecekteki güçlü kuantum saldırılarına karşı savunmasızdır. ML-DSA, destekleyen sistemlerde bu işlev için kuantuma dayanıklı bir alternatiftir. Ancak güvenli güncelleme için imzanın yanında güvenilir dağıtım, anahtar koruması ve sürüm kontrolleri de gerekir.

## 6. SLH-DSA nedir?

**SLH-DSA (Stateless Hash-Based Digital Signature Algorithm)**, Türkçesiyle **Durumsuz Hash Tabanlı Dijital İmza Algoritması**, **FIPS 205** standardıyla tanımlanan başka bir kuantuma dayanıklı dijital imza yöntemidir.

**Hash**, bir veriden belirli uzunlukta özet değer üreten işlemdir. SLH-DSA, kafes tabanlı ML-DSA'dan farklı olarak hash tabanlı bir yapıya dayanır. Bu çeşitlilik güvenlik tasarımında değerlidir; ancak daha büyük imza boyutları gibi operasyonel etkileri olabilir.

## 7. Hibrit kriptografi

**Hybrid Cryptography (Hibrit Kriptografi)**, klasik ve kuantuma dayanıklı yöntemlerin birlikte kullanılmasıdır.

Örneğin **X25519** (eliptik eğri tabanlı klasik anahtar anlaşması) ve **ML-KEM** (kuantuma dayanıklı anahtar kapsülleme) uygun bir TLS protokolünde birlikte kullanılabilir. İki yöntemden gelen gizli değerler, protokolün tanımladığı anahtar türetme sürecinde birleştirilir.

**Neden önemli?** Kurumlar mevcut istemci, sunucu ve ağ cihazlarını bir günde değiştiremez. Hibrit yaklaşım kontrollü geçişe yardımcı olabilir. Ancak hibrit **anahtar kurma**, sertifika ve dijital imzaların da otomatik olarak kuantuma dayanıklı olduğu anlamına gelmez.

## 8. Kurumsal kullanım alanları

| Teknoloji | Açılımı / işlevi | PQC değerlendirmesi |
|---|---|---|
| **TLS** | Transport Layer Security; ağ bağlantılarını korur | Anahtar kurma ve kimlik doğrulama |
| **VPN** | Virtual Private Network; özel ağ bağlantısı sağlar | Tünel anahtarlarının kurulması |
| **PKI** | Public Key Infrastructure; Açık Anahtar Altyapısı | Sertifika zincirleri ve dijital imzalar |
| **HSM** | Hardware Security Module; Donanımsal Güvenlik Modülü | Kriptografik anahtar koruması ve algoritma desteği |
| **HTTPS** | Hypertext Transfer Protocol Secure; TLS ile korunan web iletişimi | Web sunucusu ve istemci uyumluluğu |
| **IoT** | Internet of Things; Nesnelerin İnterneti | Cihaz kimliği ve firmware imzaları |
| **AD CS** | Active Directory Certificate Services; Microsoft sertifika hizmetleri | Sertifika algoritmaları ve geçiş bağımlılıkları |

**Örnek:** AD CS kullanan bir kurum, RSA tabanlı sertifikalarını ve bu sertifikaları tüketen VPN, web sunucusu ve cihazları envantere alabilir. Bu, mevcut AD CS ortamında ML-DSA'nın doğrudan etkinleştirilebildiği anlamına gelmez; ürün ve sürüm desteği doğrulanmalıdır.

## 9. PQC hazırlık değerlendirmesi

### 9.1 Cryptographic Inventory: Kriptografik envanter

Hangi algoritmanın, nerede ve hangi amaçla kullanıldığını belirleme çalışmasıdır.

| Örnek sistem | Mevcut mekanizma | İlk aksiyon |
|---|---|---|
| Web sunucusu | ECDHE | Hibrit TLS desteğini incele |
| VPN ağ geçidi | ECDH | Üretici ve protokol uyumluluğunu doğrula |
| İç sertifika otoritesi | RSA-2048 | PKI geçiş planı hazırla |
| Veritabanı | AES-256 | Anahtar yönetimini ve kullanım biçimini doğrula |
| Kod imzalama | ECDSA | PQC imza desteğini değerlendir |

### 9.2 Quantum Risk Assessment: Kuantum risk değerlendirmesi

Verinin **ne kadar süre gizli kalması gerektiği**, kullanılan algoritmalar ve sistemin ne kadar süre kullanılacağı birlikte değerlendirilir. Örneğin 20 yıl korunması gereken sağlık kayıtlarının aktarım yolları, kısa ömürlü ve düşük hassasiyetli bir test verisinden daha öncelikli olabilir.

### 9.3 Crypto-Agility: Kriptografik çeviklik

Bir sistemin kriptografik algoritmalarını büyük mimari değişiklikler olmadan güncelleyebilme yeteneğidir. Uygulamaların algoritmalara sıkı biçimde bağımlı olmaması, desteklenen kütüphaneleri kullanması ve geçiş testlerine uygun tasarlanması bu hedefi destekler.

### Örnek geçiş sırası

1. **Keşif:** TLS, VPN, PKI, HSM, kod imzalama ve uygulama bağımlılıklarını listele.
2. **Önceliklendirme:** Uzun süre gizli kalacak verileri ve kritik imza süreçlerini belirle.
3. **Uyumluluk:** Üretici belgelerinde PQC algoritması, protokol ve sürüm desteğini doğrula.
4. **Pilot:** Test ortamında hibrit TLS ve uygun dijital imza senaryolarını dene.
5. **Ölçüm:** Bağlantı süresi, CPU, bellek, handshake boyutu ve hata oranını izle.
6. **Geçiş:** Geri dönüş planıyla aşamalı üretim geçişi gerçekleştir.

## 10. Microsoft güvenlik çözümleriyle ilişkisi

PQC, kimlik ve veri güvenliği ürünlerinin alternatifi değildir:

- **Microsoft Entra ID**, kimlik ve erişim süreçlerinin yönetilmesini destekler.
- **Microsoft Purview**, hassas verilerin keşfi, sınıflandırılması ve korunmasında kullanılabilir.
- **Microsoft Purview DLP (Data Loss Prevention)**, yani Veri Kaybını Önleme, hassas bilgilerin yetkisiz paylaşımını sınırlamak için politika kontrolleri sağlar.
- **Microsoft Defender**, farklı güvenlik alanlarında tehdit tespiti ve koruma özellikleri sunar.

**Örnek:** Purview ile “Highly Confidential” olarak sınıflandırılan finansal belgeler, PQC risk değerlendirmesinde öncelikli veri kümesi olarak ele alınabilir. Ancak bir sensitivity label veya DLP politikası **tek başına PQC şifrelemesi sağlamaz**. İlgili taşıma, anahtar kurma ve imza bileşenleri ayrıca incelenmelidir.

## 11. Geçiş riskleri ve öneriler

| Risk | Uygulanabilir kontrol |
|---|---|
| Eski istemci ve sunucu uyumsuzluğu | Ürün/sürüm matrisi oluştur, pilotta bağlantı başarısını ölç |
| Daha büyük anahtar veya imza verisi | Handshake boyutu, gecikme ve ağ cihazı davranışını test et |
| PKI bağımlılıkları | Sertifika zincirini ve tüm doğrulayıcı uygulamaları envantere al |
| Yanlış uygulanan kriptografi | Standartlara uygun, desteklenen kütüphaneler kullan |
| Özel anahtar sızıntısı | HSM, erişim kontrolü ve anahtar yaşam döngüsü yönetimini uygula |
| Plansız üretim geçişi | Kontrollü dağıtım, izleme ve geri dönüş planı hazırla |

PQC, kimlik avını, kötü amaçlı yazılımları veya yanlış erişim izinlerini tek başına engellemez. Çok katmanlı güvenlik mimarisinin bir bileşenidir.

## 12. Sonuç

Post-Quantum Cryptography, gelecekte yeterince güçlü kuantum bilgisayarların oluşturabileceği risklere karşı açık anahtarlı kriptografiyi güçlendirmeyi hedefler.

- **ML-KEM:** Kuantuma dayanıklı ortak gizli değer oluşturma.
- **ML-DSA:** Kuantuma dayanıklı dijital imza.
- **SLH-DSA:** Hash tabanlı alternatif dijital imza.

Başarılı bir geçiş için yalnızca algoritma seçmek yeterli değildir. Kurumun kullandığı protokolleri, sertifikaları, anahtarları, uygulamaları ve verinin korunması gereken süreyi birlikte değerlendirmesi gerekir.

> **Kuantum bilgisayarların ne zaman yeterince güçlü hale geleceği kesin bilinmese de kriptografik altyapıyı geleceğe hazırlama çalışması bugünden başlayabilir.**

## Terimler sözlüğü

| Kısaltma | Açılım | Kısa açıklama |
|---|---|---|
| PQC | Post-Quantum Cryptography | Kuantum sonrası kriptografi |
| HNDL | Harvest Now, Decrypt Later | Şifreli veriyi bugün toplayıp gelecekte çözme yaklaşımı |
| ML-KEM | Module-Lattice-Based Key-Encapsulation Mechanism | Kuantuma dayanıklı anahtar kapsülleme |
| ML-DSA | Module-Lattice-Based Digital Signature Algorithm | Kuantuma dayanıklı dijital imza |
| SLH-DSA | Stateless Hash-Based Digital Signature Algorithm | Hash tabanlı kuantuma dayanıklı imza |
| TLS | Transport Layer Security | Güvenli iletişim protokolü |
| ECDHE | Elliptic Curve Diffie-Hellman Ephemeral | Geçici eliptik eğri anahtar anlaşması |
| AES | Advanced Encryption Standard | Simetrik şifreleme standardı |
| PKI | Public Key Infrastructure | Açık anahtar ve sertifika altyapısı |
| HSM | Hardware Security Module | Anahtar koruma donanımı |
| DLP | Data Loss Prevention | Veri kaybını önleme |

## Kaynaklar

- [NIST Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)

---

*Bu içerik teknik bilgilendirme amaçlıdır. Gerçek ortam geçişlerinde ürün desteği, standart uyumu ve operasyonel etkiler ayrıca doğrulanmalıdır.*

*Visual in this file was generated with Microsoft Copilot.*
