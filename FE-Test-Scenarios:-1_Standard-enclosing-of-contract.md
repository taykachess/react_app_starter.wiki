## 1.	Standardní uzavření pojistky

- **Testovací scénář 1:** Úspěšné uzavření pojistky přes /insurance/flat  /home /flat  /ourkidz  /cards /covid /goods
[[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/01-flat-successful-payment.spec.js "Flat") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/ourKidz/01-ourKidz-successful-payment.spec.js "OurKidz") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/home/01-home-successful-payment.spec.js "Home") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/family/01-family-successful-payment.spec.js "Family") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/cards/01-cards-successful-payment.spec.js "Cards")
    - Pro produkt flat se již realizuje v [#188](https://github.com/HCInsuranceServices/RU_ONLINE/issues/188)
    - Pro ostatní produkty v [#193](https://github.com/HCInsuranceServices/RU_ONLINE/issues/193)
    - ~~okno typu checking a použití edit (редактировать), po kterém proběhne návrat na checkout. Po přechodu na checkout následně nasimulovat zbytek procesu úspěšného uzavření viz TS1. [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/cards/01-cards-successful-payment.spec.js#L31)~~

- **Testovací scénář 2:** chybně zadané údaje platební karty: [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/cards/02-cards-failed-payment.spec.js "Cards") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/family/02-family-failed-payment.spec.js "Family") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/home/02-home-failed-payment.spec.js "Home") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/ourKidz/02-ourKidz-failed-payment.spec.js "OurKidz") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/02-flat-failed-payment.spec.js "Flat")
    - 1, až do přesměrování na stránku platební brány je proces shodný TS 1, pouze na stránce platební brány dojde k zadání neplatného CVC kódu. Např. 111	
    - 2, klient musí být přesměrován na stránku typu final/fail
    - 3, zde klikne na «Оплата»
    - 4, je přesměrován na okno typu checkout

- <del>**Testovací scénář 3:**~~ okno typu SMS - prověřit opakované odeslání SMS kódu tlačítkem „Повторить“ [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/family/03-family-checking-request-new-sms.spec.js)
    - 1, klient dojde až do okna SMS analogicky TS1 
    - 2, klikne na tlačítko „Повторить“. Testovací EP by měl vygenerovat novou SMS s kódem spolu s vytvořením nového záznamu v DB ve stavu 3
    - 3, SMS kód vyplní a následně by mělo dojít k přesměrování na platební bránu. Možné podle potřeby doplnit do TS1</del>

- <del>**Testovací scénář 4:** okno typu SMS - prověřit kliknutí na “отменить“ [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/01-flat-successful-payment.spec.js#L58)
    - 1, klient dojde až do okna SMS analogicky TS1
    - 2, klikne na tlačítko “отменить“
    - 3, dojde k návratu na ckecking
    - 4, od tohoto kroku nasimulovat část procesu úspěšného zaplacení z TS1</del>

- **Testovací scénář 5:** 
V závislosti na frekvenci placení v okně s popisem produktu prověřit v „checkout“ správné zobrazení textu s délkou pojištění a text checkboxu 
  - Stačí pouze na jednom z produktů, např. „flat“


## 2. Validace:
Možné podle potřeby doplnit do TS1
- testovat funkčnost validací:
   - první sekce "Личные данные страхователя":  
      - u polí se jménem a příjmením lze psát pouze v azbuce, hlášení: Используйте кириллицу [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L11) [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L18)
      - pole s věkem osoby:
         - musí být starší než 18 let, hlášení: Допустимый возраст не менее 18 лет [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L25)
         - nesmí být starší než 100 let, hlášení: Не заполнена дата рождения [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L34)
   - sekce "Контактные данные страхователя":
      - správný formát čísla telefonu, chybně např. vyplnit 1993888777, hlášení: Некорректный формат номера телефона [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L47)
      - správný formát emailu, hlášení: Некорректный формат e-mail [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L61)
   - sekce "Паспортные данные страхователя":
      - první pole s číslem dokladu osoby:
           - nesmí obsahovat 10 stejných cifer, hlášení: Серия и номер паспорта не могут состоять из 10 одинаковых цифр [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L68)
           - délka přesně 10 cifer, hlášení: Серия и номер паспорта должны состоять из 10 цифр [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L75)
   - sekce "Адрес страхователя" А "Информация об объекте страхования":
       - vyplněnost adresy až po číslo domu: např. chybně "г Москва, ул Правды", hlášení : Адрес должен быть заполнен с точностью до дома [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L84)
- prověření aktivnosti příznaku na shodnost adres pojistníka a pojištěného objektu    [screenshot](https://drive.google.com/open?id=1JVNgUC6G3jSYoQaCbFNlc7ESsmj8DHDt):
   - pro flat: pokud není v první adrese vyplněno číslo bytu, nesmí být příznak u druhé adresy aktivní [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/flat/03-flat-form-validations.spec.js#L93)
   - pro home: přesně naopak. příznak je aktivní pokud je pole s číslem bytu prázdné [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/home/03-home-form-validations.spec.js#L10)
- zakázaná oblast pojištění:
  - realizovat na produktu „home“
  - po zadání adresy „630088, Новосибирская обл, г Новосибирск, ул Громова, д 1“ se musí zobrazit hláška „Мы сожалеем, но заключение договора страхования по указанному адресу на данный момент невозможно“
- na checkout u flatu prověřit blok pojištěného: 
  - že není-li v bloku pojištěného nic vyplněno (acellphone, abirthdate, inputaname), je nekativní submit button
  - jsou-li vyplněna, že po kliku na submit vše projde

## 3.	Nastavení duration

[[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/insurance/01-insurance-duration.spec.js)

1. duration v URL pri produkte, kt. ma len 12-mes. variantu:<br />
http://10.20.1.140/insurance/covid/checkout/?promocode=promohcfb1&duration=1<br />
http://10.20.1.140/insurance/covid/checkout/?promocode=promohcfb1&duration=12<br />
&ndash; vždy otevře 12-mes variantu, nespadne na variante co není nastavena

2. prechod z fail URL na checkout pri ordri s 12-mes. duration a promokodom:<br />
http://10.20.1.140/insurance/family/final/fail/8120011705?code=invalid_cvc&promocode=kaksvoim25<br />
&ndash; na checkoutu bude v červeném rámečku ta varianta kterou klient chtěl zaplatit v order

3. nastavenie duration na produktovej stranke z URL:<br />
http://10.20.1.140/insurance/family?duration=12<br />
http://10.20.1.140/insurance/flat?duration=1<br />
&ndash; zobrazí stránku s duration dle url, parametr smaže z url

4. nastavenie duration na checkout stranke z URL:<br />
http://10.20.1.140/insurance/family/checkout?promocode=promohcfb1&duration=12<br />
http://10.20.1.140/insurance/family/checkout?promocode=promohcfb1&duration=1<br />
&ndash; duration nastavne dle hodnoty v url

5. nastavenie default duration, hodnota ma byt 1 ak produkt taku option ma<br />
http://10.20.1.140/insurance/flat

6. nastavenie default duration, hodnota ma byt 12 ak produkt nema option s duration=1<br />
http://10.20.1.140/insurance/goods?promocode=FreeShopping

7. manualne nastavenie 12 mes. duration na produkte, prechod na checkout a zachovanie 12-mes. duration<br />
http://10.20.1.140/insurance/family

8. nastavenie duration na checkout stranke z URL s promokodom v URL:<br />
http://10.20.1.140/insurance/cards/checkout?promocode=promohcfb1&duration=12

9. Produkt jenom na promokod, ma jenom 12-mes variantu, prod stranka:<br />
http://10.20.1.140/insurance/covid/?promocode=promohcfb1&duration=12<br />
http://10.20.1.140/insurance/covid/?promocode=promohcfb1&duration=1<br />
&ndash; vždy otevře 12-mes variantu, nespadne na variante co není nastavena.

10. Na prod strance uživatel vloží promokod ručně, v url není ani promokod, ani duration.
Očekaváné chování: systém zobrazí varianty produktu (tfr_id) s uvedeným promokodem (tpl_id), duration odpovídá nejmenší z nalezených.<br />
    - 10.1 produkt má varianty jenom na promokod<br />
http://10.20.1.140/insurance/covid<br />
    - 10.2 produkt má varianty i na promokod, i bez<br />
http://10.20.1.140/insurance/flat<br />

11.  Otevření checkout bez promokodu v url ale s jiným parametrem (duration) (#434) <br />
    - 11.1 Otevře checkout s varianty na měsíc<br />
http://10.20.1.140/insurance/family/checkout?duration=1 <br />
    - 11.2 Otevře checkout s varianty na rok<br />
http://10.20.1.140/insurance/family/checkout?duration=12<br />

&ndash; promokódy (platné 16.7.2020):
- hcfb_podarok - nastavený na produkty flat, covid, duration jenom 12
- MFHCIPROMO10 - nastavený na flat, home, family, má různé duration.