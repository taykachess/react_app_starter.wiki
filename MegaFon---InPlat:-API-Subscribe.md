# Products: Frame contracts and Goods

- t_goods_framecontr - relations FrameContracts RPN and GoodsID InPlat

env | FrameContract -   ID | FrameContract -   name | Goods_id | Comments
-- | -- | -- | -- | --
dev | 359 | MF-ILL-001 | 120 |  
test | 359 | MF-ILL-001 | 123 |  
test | 369 | MF-KID-001 | 124 |  
pre-prod |   |   |   | not used
prod | 359 | MF-ILL-001 | 307 | SMS initiation
prod | 369 | MF-KID-001 | 310 | SMS initiation
prod | 385 | MF-ILL-002 | 319 | initiation from the   page /list
prod | 386 | MF-KID-002 | 318  | initiation from the   page /deti

# Access
## Endpoints
- Access to HCI endpoints only from IP 185.20.78.0/24 (InPlat).

env | InPlat Endpoin | HCI Endpoint | comments
-- | -- | -- | --
dev |   |   | not used
test | https://subscribe-demo.inplat.ru/ | https://www.testprod.hcinsurance.ru/backend/rest/inplat |  
pre-prod |   | https://www.preprod.hcinsurance.ru/backend/rest/inplat | not used
prod | https://subscribe.inplat.ru/ | https://www.hcinsurance.ru/backend/rest/inplat |  

## Page hcinsurance.ru/deti-ftm
- Page /deti-ftm used in CallCenter MegaFon for subsribing users whisout SMS-confirmation.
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


