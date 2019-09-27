## 1.	Standardní uzavření pojistky
- **Testovací scénář 1:** Úspěšné uzavření pojistky přes /insurance/flat  /home /flat  /ourkidz  /cards
    - Pro produkt flat se již realizuje v [#188](https://github.com/HCInsuranceServices/RU_ONLINE/issues/188)
    - Pro ostatní produkty v [#193](https://github.com/HCInsuranceServices/RU_ONLINE/issues/193)
    - okno typu checking a použití edit (редактировать), po kterém proběhne návrat na checkout. Po přechodu na checkout následně nasimulovat zbytek procesu úspěšného uzavření viz TS1.
- **Testovací scénář 2:** chybně zadané údaje platební karty:
    - 1, až do přesměrování na stránku platební brány je proces shodný TS 1, pouze na stránce platební brány dojde k zadání neplatného CVC kódu. Např. 111	
    - 2, klient musí být přesměrován na stránku typu final/fail
    - 3, zde klikne na «Оплата»
    - 4, je přesměrován na okno typu checking
- **Testovací scénář 3:** okno typu SMS - prověřit opakované odeslání SMS kódu tlačítkem „Повторить“
    - 1, klient dojde až do okna SMS analogicky TS1 
    - 2, klikne na tlačítko „Повторить“. Testovací EP by měl vygenerovat novou SMS s kódem spolu s vytvořením nového záznamu v DB ve stavu 3
    - 3, SMS kód vyplní a následně by mělo dojít k přesměrování na platební bránu. Možné podle potřeby doplnit do TS1
- **Testovací scénář 4:** okno typu SMS - prověřit kliknutí na “отменить“
    - 1, klient dojde až do okna SMS analogicky TS1
    - 2, klikne na tlačítko “отменить“
    - 3, dojde k návratu na ckecking
    - 4, od tohoto kroku nasimulovat část procesu úspěšného zaplacení z TS1
Možné podle potřeby doplnit do TS1
- testovat funkčnost validací:
   - první sekce "Личные данные страхователя":  
      - u polí se jménem a příjmením lze psát pouze v azbuce, hlášení: Используйте кириллицу
      - pole s věkem osoby:
         - musí být starší než 18 let, hlášení: Допустимый возраст не менее 18 лет
         - nesmí být starší než 100 let, hlášení: Не заполнена дата рождения
   - sekce "Контактные данные страхователя":
      - správný formát čísla telefonu, chybně např. vyplnit 1993888777, hlášení: Некорректный формат номера телефона
      - správný formát emailu, hlášení: Некорректный формат e-mail
   - sekce "Паспортные данные страхователя":
      - první pole s číslem dokladu osoby:
           - nesmí obsahovat 10 stejných cifer, hlášení: Серия и номер паспорта не могут состоять из 10 одинаковых цифр
           - délka přesně 10 cifer, hlášení: Серия и номер паспорта должны состоять из 10 цифр
   - sekce "Адрес страхователя" А "Информация об объекте страхования":
       - vyplněnost adresy až po číslo domu: např. chybně "г Москва, ул Правды", hlášení : Адрес должен быть заполнен с точностью до дома
- prověření aktivnosti příznaku na shodnost adres pojistníka a pojištěného objektu    [screenshot](https://drive.google.com/open?id=1JVNgUC6G3jSYoQaCbFNlc7ESsmj8DHDt):
   - pro flat: pokud není v první adrese vyplněno číslo bytu, nesmí být příznak u druhé adresy aktivní
   - pro home: přesně naopak. příznak je aktivní pokud je pole s číslem bytu prázdné

## 2. Zaplacení pojistky přes /prolong/form
- **Testovací scénář 1:**
    - Úspěšné i neúspěšné uzavření již zrealizováno v [#186](https://github.com/HCInsuranceServices/RU_ONLINE/issues/186),
-	Do neúspěšného zaplacení ještě doplnit opětovné zaplacení
    - 1, klient provede neúspěšné zaplacení Viz TS1
    - 2, na stránce prolong/final/fail/ vybere tlačítko oplata
    - 3, dojde k návratu na stránku /prolong/from kde musí mít předvyplněné původně zadáné údaje
    - 4, klikne na «оплатить» a následně je třeba provést úspěšné zaplacení viz TS1
- testovat funkčnost validací:
    - první pole s číslem smlouvy: přesně 10 cifer, hlášení: Номер полиса должен состоять из 10 цифр
    - druhé pole s částkou: částka nesmí být větší než 15000, hlášení: Сумма одного платежа не должна превышать 15000 рублей

## 3. Odeslání pojistky přes /getpolicy
- **Testovací scénář 1:**
    - 1, klient vyplní telefon, který vyplnil při uzavření pojistky
    - 2, vyplní libovolný email (navrhuji požívat ten, na kterém se testuje uzavření pojistky)
    - 3, klikne na „Подтвердить“
    - 4, vloží SMS kód
    - 5, klikne na „получитьполис“
    - 6, zobrazí se mu text: НауказанныйВамиэлектронныйадрес <vyplněný email> отправленкомплектдокументовпоВашемудоговорустрахования.
- testovat funkčnost validací:
    - vložení neexistujícího čísla, které není na MW: např. 9993322322, po kliknutí na "Подтвердить" se pod polem s telefonem zobrazí "Номер телефона не найден" 
    - kontrola na formát emailu, hlášení :Некорректный формат e-mail
    - vložení špatného SMS kódu, pod polem s SMS se zobrazí hlášení : Введён некорректный код подтверждения

## 4.	Uzavření pojistky přes CallCentrum
- **Testovací scénář 1:** Úspěšný průchod uzavření pojistky realizován v [#74](https://github.com/HCInsuranceServices/RU_ONLINE/issues/74)
-	pro uživatele `brokers_kazan` doplnit alternativní úspěšný scénář doplněný o proces vyplněný SMS kódu po kliknutí na „Подписать“
-	ověření správné verze poslední stránky:
      * pro uživatele `brokers_kazan` [Odkaz na obrázek](https://drive.google.com/open?id=13wqUV2o81Q0JvG_XXL1OHFd4UsELNYGM)
      
      * pro uživatele `insurweb` [Odkaz na obrázek](https://drive.google.com/open?id=1rB2nv4pExpSLSAGVpAiOtpYAoHIj9Po_)
- testovat funkčnost validací:
    - po přihlášení, ještě před vyplněním čísla agenta, pokud kliknu u jedné z variant produktu na "Оформить", musí se zobrazit v horní části hlášení "Необходимо указать табельный номер"

- **Testovací scénář 2** Filtr historie prodeje - záložka История продаж na stránce /agent
   - uživatel se přihlásí (libovolný login) a uvede v polí číslo agenta lfdfqjnxtn 
   - systém vrátí výslednou sadu pro celý kanál (ani jedná hodnota v poli tus_hcfbagentid nerovná se hodnotě lfdfqjnxtn) 
     a zobrazí je na záložce История продаж ; 
   - provede se odhlášení tlačítkem pro odhlášení v pravém horním rohu
   - následně se uživatel se přihlásí jako broker_kazan a uvede v polí číslo agenta 123, v poli filtru vymaže všechny datumy a spustí filtr - systém vrátí výslednou sadu jenom s tus_hcfbagentid = 123
      
## 5.	Nahlášení škodné události Megafon přes /zabolel
- **Testovací scénář 1:** Úspěšný průchod nahlášením škodné události
(https://github.com/HCInsuranceServices/RU_ONLINE/issues/184)
    - 1, klient vyplní všechny údaje ve formuláři
    Pozn.:
      * nevybírat checkboxy: являюсь самозанятым, являюсь безработным
      * u "Способ получения страховой выплаты" vybrat druhou volbu "На мои банковский счёт по приложенным реквизитам" а 
      vybrat soubor (prověřit jeho zobrazení v poli se seznamem souborů)
      *  u "Прикрепите документы":vybrat dva soubory, prověřit jeho zobrazení v poli se seznamem souborů
    - 2, klikne na „Подтвердить“
    - 3, vloží SMS kód
    - 4, klikne na „создать заявление“
    - 5, zobrazí se mu text: Сообщение о страховом случае успешно создано и будет рассмотрено в течение пяти рабочих дней. Если нам потребуется дополнительная информация, с Вами свяжется специалист страховой компании. 
- testovat funkčnost validací:
    - pole s datem narození: osoba musí být starší 18 let, hlášení: Допустимый возраст не менее 18 лет
    - délka trvání nemocenské v sekci "Информация о страховом случае": zadaný interval nesmí být větší než 21 dní, hlášení : Период временной нетрудоспособности превышает 21 день. Заявление и комплект документов необходимо направить почтовым отправлением.
    - vložení neexistujícího čísla, které není na MW: např. 9993322322, po kliknutí na "Подтвердить" se pod polem s telefonem zobrazí "Номер телефона не найден" 
    - vložení špatného SMS kódu, pod polem s SMS se zobrazí hlášení : Введён некорректный код подтверждения