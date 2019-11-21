# Products: Frame contracts and Goods

- `t_goods_framecontr` - relations FrameContracts RPN and GoodsID InPlat


env | tfr_id | tfr_number | goods_id | Initiation from | SMS to start on 7522 | SMS to stop on 7522 | Comments
-- | -- | -- | -- | -- | -- | -- | --
dev | 359 | MF-ILL-001 | 120 |   |   |   |  
test | 359 | MF-ILL-001 | 123 |   | -start   hcredit1 | -stop   hcredit1 |  
test | 369 | MF-KID-001 | 124 |   | -start   hcredit2 | -stop   hcredit2 |  
test | 488 | MF-KID-003 | 131 |   | -start   hcredit3 | -stop   hcredit3 | Subscription   without SMS confirmation
pre-prod |   |   |   |   |   |   | Not used
prod | 359 | MF-ILL-001 | 307 | SMS | старт   лист | стоп   болетьвыгодно |  
prod | 369 | MF-KID-001 | 310 | SMS | старт   дети | стоп   нашидети |  
prod | 385 | MF-ILL-002 | 319 | page   /list | старт   листик | стоп   болетьвыгодно | Also   used from InPlat landings whis user's MSISDN (HTTP Header Enrichment).     http://list.hcinsurance.ru
prod | 386 | MF-KID-002 | 318 | page   /deti | старт   детки | стоп   нашидети | Also   used from InPlat landings whis user's MSISDN (HTTP Header Enrichment).     http://deti.hcinsurance.ru
prod | 488 | MF-KID-003 | 385 | page /deti-ftm | старт фтмдети | стоп нашидети | Subscription   without SMS confirmation. Used in MegaFon CallCenter
prod | 546 | MF-ILL-004 | 388 | tilda's pages | no info | стоп болетьвыгодно | Subscription with trial period (30 days)
prod | 547 | MF-KID-004 | 387 | tilda's pages | no info | стоп нашидети | Subscription with trial period (30 days)

## Tilda's pages
- Webhook for Tilda's pages - `/backend/rest/mfon/tilda-webhook/{page name}`
- Page names on MW - `t_tilda_product`

Exaples:
- dev - https://test.hcinsurance.ru:10043/backend/rest/mfon/tilda-webhook/mansworld_simple
- prod - https://www.hcinsurance.ru/backend/rest/mfon/tilda-webhook/mansworld_simple

# Access
## Endpoints
- Access to HCI endpoints `/backend/rest/inplat` only from IP 185.20.78.0/24 (InPlat).

env | InPlat Endpoin | HCI Endpoint | comments
-- | -- | -- | --
dev | https://subscribe-demo.inplat.ru/ |  http://82.204.206.158:10043/backend/rest/inplat | not used
test | https://subscribe-demo.inplat.ru/ | https://testprod.hcinsurance.ru/backend/rest/inplat |  
pre-prod |   | https://preprod.hcinsurance.ru/backend/rest/inplat | not used
prod | https://subscribe.inplat.ru/ | https://www.hcinsurance.ru/backend/rest/inplat |  

## Page hcinsurance.ru/deti-ftm
- Page `/deti-ftm` used in CallCenter MegaFon for subsribing users without SMS-confirmation.
- Access to page on prod env only from IP HCI and MegaFon CallCenter 

Name | IP
-- | --
HCI | 82.204.206.158
msk-proxy.megafon.ru | 193.201.228.27
dv-proxy.megafon.ru | 83.149.52.2
vlg-proxy.megafon.ru | 83.149.22.11
vlg-proxy.megafon.ru | 85.26.205.75
vlg-proxy.megafon.ru | 83.149.23.168
kvk-proxy.megafon.ru | 83.149.25.67
nw-proxy.megafon.ru | 83.149.0.106
sib-proxy.megafon.ru | 83.149.51.50
url-proxy.megafon.ru | 83.149.32.254
cnt-proxy.megafon.ru | 83.149.40.91


