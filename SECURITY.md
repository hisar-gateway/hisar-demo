# Security policy

[Türkçe](#güvenlik-politikası)

## Reporting a vulnerability

Report security vulnerabilities in Hisar API Gateway by e-mail to
**security@hisar-gateway.com**. Do not open a public issue, pull request or
discussion for them.

Please include:

- the Hisar version (`HISAR_VERSION`, or the version shown in the console's footer);
- what an attacker can do, and what they need first (network position, an account, a role);
- the steps, request or configuration that reproduce it;
- your name or handle as you would like it credited, if at all.

Send only what is needed to show the problem: no personal data of others,
and no data taken from a system you are not allowed to test.

## What happens next

| Step | Time |
|---|---|
| Acknowledgement of receipt | within 2 business days |
| Initial assessment (confirmed or not, severity) | within 5 business days |
| Fix released — critical | within 7 days of confirmation |
| Fix released — high | within 30 days |
| Fix released — medium | within 90 days |
| Fix released — low | in the next regular release |

Severity follows CVSS (v3.1 or v4.0) together with how Hisar is deployed.
We keep you informed while the fix is prepared and agree with you on when the
details are made public. A fix is shipped as a new release; its release notes
say what was fixed, and customers under a support agreement are told
directly, together with what to do until they upgrade. Where it applies, a CVE
identifier is requested. You are credited in the advisory unless you ask us
not to.

## Supported versions

Security fixes are made on the newest release. Upgrade with
`./deploy.sh vX.Y.Z` (or by setting `HISAR_VERSION` in `.env`); see the
release notes. Every release also carries a software bill of materials
(`hisar-vX.Y.Z-*.cdx.json`, CycloneDX).

## Scope

In scope: the gateway (`apigateway-backend` image), the admin console
(`apigateway-frontend` image) and the files of this repository.

Out of scope: findings that need an administrator account to misuse
administrator features, volumetric denial of service, missing hardening that
the documentation leaves to the operator (TLS termination, network
exposure), social engineering, and third-party services a deployment
connects to.

---

# Güvenlik politikası

## Zafiyet bildirimi

Hisar API Gateway'deki güvenlik açıklarını **security@hisar-gateway.com**
adresine e-postayla bildirin. Bunlar için herkese açık issue, pull request ya
da tartışma açmayın.

Lütfen şunları ekleyin:

- Hisar sürümü (`HISAR_VERSION` ya da konsolun alt bilgisinde görünen sürüm);
- saldırganın neler yapabildiği ve bunun için önce neye ihtiyaç duyduğu (ağ konumu, hesap, rol);
- açığı yeniden üreten adımlar, istek ya da yapılandırma;
- anılmak istiyorsanız adınız ya da takma adınız.

Yalnızca sorunu göstermeye yetecek kadarını gönderin: başkalarına ait kişisel
veri ve test etme izniniz olmayan bir sistemden alınmış veri göndermeyin.

## Sonrasında

| Adım | Süre |
|---|---|
| Alındı bildirimi | 2 iş günü içinde |
| İlk değerlendirme (doğrulandı mı, önem derecesi) | 5 iş günü içinde |
| Düzeltmenin yayımlanması — kritik | doğrulamadan sonra 7 gün içinde |
| Düzeltmenin yayımlanması — yüksek | 30 gün içinde |
| Düzeltmenin yayımlanması — orta | 90 gün içinde |
| Düzeltmenin yayımlanması — düşük | bir sonraki olağan sürümde |

Önem derecesi CVSS'e (v3.1 ya da v4.0) ve Hisar'ın nasıl kurulduğuna göre
belirlenir. Düzeltme hazırlanırken sizi bilgilendiririz ve ayrıntıların ne
zaman açıklanacağını sizinle birlikte belirleriz. Düzeltme yeni bir sürümle
yayımlanır; sürüm notları neyin düzeltildiğini söyler, destek sözleşmesi olan
müşterilere ise yükseltene kadar ne yapmaları gerektiğiyle birlikte doğrudan
bildirilir (SGB Siber Dayanıklılık Yönetmeliği m. 69/2). Uygun olduğunda bir
CVE numarası istenir. İstemediğinizi belirtmedikçe duyuruda adınız anılır.

## Desteklenen sürümler

Güvenlik düzeltmeleri en yeni sürüm üzerinde yapılır. `./deploy.sh vX.Y.Z`
ile (ya da `.env` içinde `HISAR_VERSION`'ı ayarlayarak) yükseltin; sürüm
notlarına bakın. Her sürüm bir yazılım bileşen listesi de taşır
(`hisar-vX.Y.Z-*.cdx.json`, CycloneDX).

## Kapsam

Kapsamda: gateway (`apigateway-backend` imajı), yönetim konsolu
(`apigateway-frontend` imajı) ve bu deponun dosyaları.

Kapsam dışında: yönetici özelliklerini kötüye kullanmak için yönetici hesabı
gerektiren bulgular, hacimsel hizmet engelleme, belgelerin işletmeciye
bıraktığı sertleştirme eksikleri (TLS sonlandırma, ağa açılma), sosyal
mühendislik ve bir kurulumun bağlandığı üçüncü taraf hizmetler.
