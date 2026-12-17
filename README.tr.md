# Anonymous Windows Turkey

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078D6.svg)](#)
[![Version](https://img.shields.io/badge/Version-5.2-blue.svg)](#)
[![GitHub release](https://img.shields.io/github/v/release/4n0nym0us-tr/anonymous-win-turkey)](https://github.com/4n0nym0us-tr/anonymous-win-turkey/releases)

**Yayıncı:** Anonymous — `4n0nym0us-tr`
**Depo:** https://github.com/4n0nym0us-tr/anonymous-win-turkey
**Ayna:** https://git.anonsec.tr/anonsec/anonymous-win-turkey

> 🇬🇧 English version: [README.md](README.md)

---

## İçindekiler

- [Genel Bakış](#genel-bakış)
- [Özellikler](#özellikler)
- [Önemli Not: OOB ve Syndata Stratejileri](#önemli-not-oob-ve-syndata-stratejileri)
- [Gereksinimler](#gereksinimler)
- [Kurulum](#kurulum)
- [Kullanım](#kullanım)
- [Motorlar](#motorlar)
- [DNS Yönetimi](#dns-yönetimi)
- [Blockcheck](#blockcheck)
- [Hostlist & Excludelist](#hostlist--excludelist)
- [Yerel Ağ Paylaşımı (Konsol / Diğer Cihazlar)](#yerel-ağ-paylaşımı-konsol--diğer-cihazlar)
- [Çakışma Önleme](#çakışma-önleme)
- [Sorun Giderme](#sorun-giderme)
- [Teşekkürler](#teşekkürler)
- [Lisans](#lisans)
- [Star History](#star-history)

---

## Genel Bakış

**Anonymous Windows Turkey**, [zapret-win-bundle](https://github.com/bol-van/zapret-win-bundle) projesi
üzerine inşa edilmiş bir Windows GUI sarmalayıcı ve yönetim aracıdır. Amacı, Türk kullanıcıların ISS'leri
tarafından uygulanan DPI (Deep Packet Inspection / Derin Paket İncelemesi) tabanlı internet sansürlerini ve
kısıtlamalarını atlatmasını kolaylaştırmaktır.

Komut satırı araçlarını elle çalıştırmak yerine kullanıcılar; DNS müdahale tespiti, blockcheck, hazır
stratejiler, Windows servisi olarak çalışma, hostlist/excludelist ile filtreleme ve yerel ağdaki diğer
cihazlarla (PlayStation, Xbox, Nintendo Switch, Akıllı TV vb.) tünel paylaşımı gibi özellikleri tek bir
koyu temalı uygulamada bulur.

## Özellikler

- **DNS Kontrolü:** ISS'niz tarafından DNS'inize müdahale ediliyorsa tespiti yapılır. DNS'i sağlama almak
  için YogaDNS kurmanız ve Google DoH ayarlamanız önerilir.
- **Dnscrypt-proxy servisi:** YogaDNS kullanımı daha çok tavsiye edilse de Dnscrypt-proxy kullanarak da
  şifreli DNS servisi kullanabilirsiniz. Her şey tek programda olsun diyenler tercih edebilir.
- **Blockcheck:** ISS'niz için çalışan stratejiyi bulmak için blockcheck yapabilirsiniz.
- **Hazır Stratejiler:** Bulabildiğim bazı hazır stratejileri programa ekledim, blockcheck yapmaya gerek
  kalmadan deneyebilirsiniz.
- **Çoklu Motor Desteği (Multi-Engine):** Hem eski klasik Anonymous motorunu hem de yeni nesil LUA tabanlı
  gelişmiş Anonymous2 motorunu entegre olarak barındırır.
- **Manuel Kullanım:** "Anonymous'i Başlat" seçeneği ile program içinden anlık kullanım sağlar. Program
  kapatıldığında tüm süreçler temizlenir.
- **Servis Desteği:** "Servis Olarak Yükle" butonu ile Windows Servisi olarak kurma imkanı sunar.
  Bilgisayar her açıldığında otomatik başlar. Bu programın açılmasına gerek kalmaz.
- **Hostlist Desteği:** Sadece sansürlü siteleri listeye ekleyerek (otomatik veya manuel) filtreleme yapar;
  normal internet trafiğinizi kesinlikle yormaz.
- **Excludelist Desteği:** Anonymous'in aktif olmasını istemediğiniz domain'leri excludelist.txt dosyasına
  yazabilirsiniz. Varsayılan olarak com.tr ve gov.tr uzantılı siteler eklenmiştir.
- **Ağdaki Cihazlarla Paylaş:** `go-pcap2socks` entegrasyonu sayesinde, bilgisayarınızda çalışan
  Anonymous motorunu yerel ağdaki diğer cihazlarınızla (PlayStation, Xbox, Nintendo Switch, Akıllı TV vb.)
  paylaşmanızı sağlar. Konsollarda Discord ve Roblox gibi erişim engellerini aşmanın en kararlı yoludur.
- **Çakışma Önleme:** Arka planda çalışabilecek diğer DPI atlatma araçlarını (GoodbyeDPI vb.) veya eski
  WinDivert sürücü kalıntılarını otomatik olarak tespit eder, temizler ve güvenli bir açılış sağlar.
- **Güncelleme Kontrolü:** Uygulama GitHub üzerinden yeni sürümleri kontrol eder ve kullanıcıyı bilgilendirir.

## Önemli Not: OOB ve Syndata Stratejileri

OOB ve Syndata stratejileri, uygulama tarafından da belirtildiği üzere hostname tabanlı filtreleme
seçenekleriyle uyumlu çalışmamaktadır.

Aşağıdaki parametreler bu stratejilerle birlikte kullanıldığında stratejiler maalesef çalışmaz:

- `--hostlist`
- `--hostlist-auto`
- `--hostlist-domains`
- `--hostlist-exclude`
- `--hostlist-exclude-domains`

### Bu stratejileri filtre kullanarak çalıştırmak istiyorsanız

Hostname (alan adı) yerine IP adresi üzerinden filtreleme yapmanız gerekir.

Örneğin Discord ve Roblox için:

1. İlgili strateji dosyasını (`strategy2.txt`) açın.
2. Dosyanın sonuna aşağıdaki parametreyi ekleyin:

   ```text
   --ipset-ip=128.116.0.0/16,2.20.245.0/24,23.194.190.0/24,65.9.130.0/24,104.18.2.0/23,162.159.128.0/20,34.126.226.51/32
   ```

### Önemli uyarılar

- Bu IP aralıkları Discord ve Roblox dışında başka servisler tarafından da kullanılıyor olabilir. Dolayısıyla
  bu filtreleme, yalnızca söz konusu iki servisi etkilemekle sınırlı kalmayabilir.
- IP adresleri ve IP aralıkları zaman içerisinde değişebilir. Kullandığınız IP listesini güncel tutmak sizin
  sorumluluğunuzdadır.

## Gereksinimler

- **İşletim Sistemi:** Windows 10 / 11 (x64).
- **Yetki:** Yönetici hakları (uygulama otomatik olarak yükseltme ister).
- **Ağ paylaşımı (go-pcap2socks) için:** [Npcap](https://npcap.com/) sürücüsü kurulu olmalıdır.
- **Disk alanı:** ~100 MB (paketlenmiş araçlar dahil).
- Programı ZIP arşivinin içinden doğrudan çalıştırmayın — önce tüm dosyaları normal bir klasöre çıkarın.

## Kurulum

1. En son sürümü [Releases sayfasından](https://github.com/4n0nym0us-tr/anonymous-win-turkey/releases)
   indirin.
2. Arşivi normal bir klasöre çıkarın (örn. `C:\AnonymousTurkey`).
3. `anonymous-win-turkey.exe` (veya lite sürüm için `anonymous-win-turkey-lite.exe`) çalıştırın.
4. UAC (yönetici) istemini onaylayın.
5. (İsteğe bağlı) go-pcap2socks ile ağ paylaşımı kullanacaksanız [Npcap](https://npcap.com/) kurun.

> ⚠️ ZIP dosyasının içinden doğrudan çalıştırma uygulama tarafından tespit edilir ve engellenir.

## Kullanım

1. Uygulamayı yönetici haklarıyla başlatın.
2. Motor seçin: **Anonymous** (klasik) veya **Anonymous2** (LUA tabanlı).
3. Hazır stratejilerden birini seçin veya ISS'niz için **Blockcheck** çalıştırın.
4. Filtre modunu ayarlayın (Hostlist / Excludelist / kapalı).
5. Anlık kullanım için **Anonymous'i Başlat**, otomatik başlatma için **Servis Olarak Yükle** tıklayın.
6. Yerel ağdaki diğer cihazlarla paylaşmak için **Ağdaki Cihazlarla Paylaş**'ı açın ve bir yöntem seçin
   (aşağıya bakın).
7. İşiniz bitince motoru durdurun — tüm süreçler otomatik temizlenir.

## Motorlar

| Motor | Açıklama |
|---|---|
| **Anonymous** | `winws` / WinDivert tabanlı klasik motor. |
| **Anonymous2** | Daha esnek ve genişletilebilir yeni nesil LUA tabanlı motor (`winws2`). |

Her iki motor da paketlenmiş olarak gelir ve GUI üzerinden seçilebilir.

## DNS Yönetimi

- **DNS Müdahale Tespiti:** Uygulama ISS'nizin DNS yanıtlarına müdahale edip etmediğini tespit edebilir.
- **YogaDNS + Google DoH:** DNS'i güvenli hale getirmek için önerilen yaklaşım.
- **dnscrypt-proxy:** Paketlenmiş olarak gelir; şifreli DNS servisi olarak uygulama içinden kullanılabilir.

## Blockcheck

Blockcheck, ISS'niz için çalışan bir bypass stratejisi bulmak amacıyla sondaj yapar. İki varyant paketlenmiş
olarak gelir:

- `blockcheck.cmd` — klasik motor blockcheck.
- `blockcheck2.cmd` — Anonymous2 motor blockcheck.

Bunları `bin\zapret\blockcheck\` klasöründen çalıştırabilir veya blockcheck'i GUI üzerinden başlatabilirsiniz.

## Hostlist & Excludelist

- **Hostlist** (`config\hostlist.txt`, `config\autohostlist.txt`): sadece sansürlü siteler filtrelenir;
  normal trafik dokunulmadan geçer.
- **Excludelist** (`config\excludelist.txt`): Anonymous'in aktif olmasını istemediğiniz domain'ler.
  Varsayılan olarak `.com.tr` ve `.gov.tr` listelenmiştir.

## Yerel Ağ Paylaşımı (Konsol / Diğer Cihazlar)

**Ağdaki Cihazlarla Paylaş** özelliği, bilgisayarınızda çalışan Anonymous yapılandırmasını PlayStation,
Xbox, Akıllı TV ve benzeri cihazlarda kullanmanızı sağlar. İki yöntem sunulur: **go-pcap2socks** ve
**V2Ray + MaraDNS**. En iyi seçim, bilgisayarın ağa nasıl bağlandığına ve hangi uygulamaların
kullanılacağına göre değişir.

> [!CAUTION]
> Wi-Fi üzerinden paylaşım yapıldığında özellikle go-pcap2socks yönteminde belirgin hız düşüşü yaşanabilir.
> Performans sorunu yaşıyorsanız bilgisayarı modem/router'a Ethernet kablosuyla bağlamanız önerilir.

### Yöntem 1: go-pcap2socks

Bu yöntem, ağdaki cihazların trafiğini go-pcap2socks aracılığıyla bilgisayar üzerinden aktarır.

#### Gereksinimler ve kurulum

- Bilgisayarda **[Npcap](https://npcap.com/)** sürücüsünün kurulu olması gerekir.
- Bilgisayar ve paylaşım yapılacak cihaz aynı yerel ağa bağlı olmalıdır.
- Program içerisinden **Ağdaki Cihazlarla Paylaş** özelliğini açıp go-pcap2socks yöntemini seçin.
- Gerekli izinleri onaylayın ve paylaşımın başlamasını bekleyin.

Paylaşım için ağdaki diğer cihazın ağ ayarlarını manuel olarak yapılandırın:

- **IP Adresi:** `172.24.2.10` ile `172.24.2.255` arasında kullanılmayan bir adres. Örnek: `172.24.2.50`
- **Alt Ağ Maskesi:** `255.255.0.0`
- **Varsayılan Ağ Geçidi:** `172.24.2.1`
- **Birincil DNS:** `1.1.1.1`
- **İkincil DNS:** `8.8.8.8`

Bu IP ayarları go-pcap2socks yöntemine aittir. Aynı IP adresini başka bir cihazda kullanmayın.

#### Avantajları

- Discord gibi ek uygulamaları oyunla birlikte kullanmak isteyenler için uygun bir seçenektir.
- NAT ve trafik aktarımı uyumluluğu açısından V2Ray + MaraDNS yöntemine göre avantaj sağlayabilir.
- Ağ trafiğinin daha kapsamlı aktarılmasının gerektiği durumlarda tercih edilebilir.

#### Dezavantajları

- **Npcap** kurulumu gerektirir.
- Wi-Fi üzerinden kullanıldığında belirgin hız kaybı yaşanabilir.

### Yöntem 2: V2Ray + MaraDNS

Bu yöntem, V2Ray ve MaraDNS bileşenlerini kullanarak DNS yönlendirmesi üzerinden çalışır. Gerekli
yapılandırma program tarafından gerçekleştirilir.

#### Kurulum ve yapılandırma

1. Program içerisinden **Ağdaki Cihazlarla Paylaş** özelliğini açıp V2Ray + MaraDNS yöntemini seçin.
2. Gerekli bileşenlerin başlatılmasını bekleyin.
3. Windows Güvenlik Duvarı izin isteği gösterirse gerekli izni onaylayın.
4. Programın gösterdiği mesaj kutusundaki IP adresini not alın.
5. Ağdaki diğer cihazın DNS ayarlarında, programın gösterdiği IP adresini kullanın.

#### Avantajları

- **Npcap gerektirmez.**
- Wi-Fi üzerinden kullanım için pratik bir alternatiftir.
- Yalnızca belirli bir oyunu veya hizmeti kullanıp işiniz bittiğinde paylaşımı kapatmak istiyorsanız
  uygundur.
- Ağ yapılandırmasını elle düzenleme ihtiyacını azaltır.

#### Dezavantajları

- Bazı uygulamalar ve çevrim içi hizmetler düzgün çalışmayabilir.
- NAT davranışı olumsuz etkilenebilir. Bu durum çevrim içi oyunlarda bağlantı veya eşleştirme sorunlarına
  neden olabilir.

### Hangi yöntemi seçmeliyim?

**Senaryo 1 — Oyun oynarken Discord da kullanmak istiyorum.**

Bilgisayarınızı Ethernet kablosuyla modem/router'a bağlayabiliyorsanız **go-pcap2socks** yöntemini tercih
edin. Oyun ve Discord gibi ek uygulamaları birlikte kullanmak için daha uygun bir seçenek olabilir.

**Senaryo 2 — Yalnızca Roblox oynayacağım, işim bitince paylaşımı kapatacağım ve bilgisayarımı Wi-Fi
üzerinden kullanıyorum.**

Bu durumda **V2Ray + MaraDNS** yöntemini tercih edebilirsiniz. Npcap gerektirmez ve Wi-Fi üzerinden
kullanım için pratik bir alternatiftir.

### Yöntemlerin karşılaştırması

| Özellik | go-pcap2socks | V2Ray + MaraDNS |
|---|---|---|
| Npcap gereksinimi | Gerekli | Gerekli değil |
| Wi-Fi performansı | Hız düşüşü yaşanabilir | Hız düşüşü beklenmez |
| Discord ve oyun birlikte | Tercih edilebilir | Bazı hizmetlerde sorun yaşanabilir |
| NAT uyumluluğu | NAT sorunu beklenmez | NAT sorunları yaşanabilir |
| Ek yapılandırma | Manuel IP ve DNS girişi | Manuel DNS girişi |

**Not:** Her iki yöntemde de paylaşım bilgisayar üzerinden yapıldığı için bilgisayar açık kalmalıdır.
Performans ve uyumluluk, ağ yapılandırmasına ve kullanılan hizmetlere göre değişebilir.

## Çakışma Önleme

Program, arka planda çalışabilecek diğer DPI atlatma araçlarıyla (`GoodbyeDPI` vb.) veya eski `WinDivert`
sürücü kalıntılarıyla çakışmaları otomatik olarak tespit eder, temizler ve güvenli bir açılış sağlar.

## Sorun Giderme

- **"Arşivden çalıştırma tespit edildi" hatası:** ZIP'i önce normal bir klasöre çıkarın.
- **Servis başlamıyor:** Başka bir DPI atlatma aracının (GoodbyeDPI vb.) çalışmadığından emin olun;
  kapatıp tekrar deneyin. Windows Olay Görüntüleyicisi'nde servis hatalarını kontrol edin.
- **Wi-Fi üzerinden paylaşım yavaş:** Bilgisayarı Ethernet ile bağlayın veya V2Ray + MaraDNS'e geçin.
- **Strateji blockcheck'te çalışıyor ama normalde çalışmıyor:** Strateji `--hostlist` filtrelemesiyle
  uyumsuz olabilir — [OOB ve Syndata notuna](#önemli-not-oob-ve-syndata-stratejileri) bakın.
- **DNS hâlâ müdahale görüyor:** YogaDNS kurup Google DoH ayarlayın veya dnscrypt-proxy'yi etkinleştirin.

## Teşekkürler

- **Anonymous** projesinin ana motoru için [@bol-van](https://github.com/bol-van)'a,
- Otomatik blockcheck mantığı ve ilhamı için [splitwire-turkey](https://github.com/cagritaskn/splitwire-turkey)
  geliştiricisi [@cagritaskn](https://github.com/cagritaskn)'a,
- [go-pcap2socks](https://github.com/DaniilSokolyuk/go-pcap2socks) projesinin geliştiricisi
  [@DaniilSokolyuk](https://github.com/DaniilSokolyuk)'a,
- [dnscrypt-proxy](https://github.com/dnscrypt/dnscrypt-proxy) projesinin geliştiricisi
  [@jedisct1](https://github.com/jedisct1)'e,
- [V2Ray + MaraDNS yöntemi](https://ntc.party/t/%D0%BE%D0%B1%D1%85%D0%BE%D0%B4-%D0%B1%D0%BB%D0%BE%D0%BA%D0%B8%D1%80%D0%BE%D0%B2%D0%BA%D0%B8-youtube-%D0%B4%D0%BB%D1%8F-%D0%BB%D1%8E%D0%B1%D1%8B%D1%85-smart-tv-%D1%81-goodbyedpi-v2ray-maradns/9415)
  için [@valdikss](https://github.com/valdikss)'e teşekkürler.

Tam liste için [CREDITS.md](CREDITS.md) dosyasına bakın.

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında yayınlanmıştır.

> Not: Bu depodaki AutoIt GUI sarmalayıcı, alimali54 tarafından geliştirilen "zapret-win-turkey" projesinden
> türetilmiştir. Bu proje yeniden kullanım sırasında açık bir lisans içermiyordu; yeniden dağıtım için
> orijinal yazardan izin gerekebilir. Bu depo eğitim/araştırma amaçlı sağlanmaktadır.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=4n0nym0us-tr/anonymous-win-turkey&type=date&legend=top-left)](https://www.star-history.com/#4n0nym0us-tr/anonymous-win-turkey&Date)
