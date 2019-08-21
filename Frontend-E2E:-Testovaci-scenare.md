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

## 2. Zaplacení pojistky přes /prolong/form
- **Testovací scénář 1:**
    - Úspěšné i neúspěšné uzavření již zrealizováno v [#186](https://github.com/HCInsuranceServices/RU_ONLINE/issues/186),
-	Do neúspěšného zaplacení ještě doplnit opětovné zaplacení
    - 1, klient provede neúspěšné zaplacení Viz TS1
    - 2, na stránce prolong/final/fail/ vybere tlačítko oplata
    - 3, dojde k návratu na stránku /prolong/from kde musí mít předvyplněné původně zadáné údaje
    - 4, klikne na «оплатить» a následně je třeba provést úspěšné zaplacení viz TS1

## 3. Odeslání pojistky přes /getpolicy
- **Testovací scénář 1:**
    - 1, klient vyplní telefon, který vyplnil při uzavření pojistky
    - 2, vyplní libovolný email (navrhuji požívat ten, na kterém se testuje uzavření pojistky)
    - 3, klikne na „Подтвердить“
    - 4, vloží SMS kód
    - 5, klikne na „получитьполис“
    - 6, zobrazí se mu text: НауказанныйВамиэлектронныйадрес <vyplněný email> отправленкомплектдокументовпоВашемудоговорустрахования.

## 4.	Uzavření pojistky přes CallCentrum
- **Testovací scénář 1:** Úspěšný průchod uzavření pojistky realizován v [#74](https://github.com/HCInsuranceServices/RU_ONLINE/issues/74)
-	pro uživatele `brokers_kazan` doplnit alternativní úspěšný scénář doplněný o proces vyplněný SMS kódu po kliknutí na „Подписать“
-	ověření správné verze poslední stránky:
      * pro uživatele `brokers_kazan` [Odkaz na obrázek](https://drive.google.com/open?id=13wqUV2o81Q0JvG_XXL1OHFd4UsELNYGM)
      
      * pro uživatele `insurweb` [Odkaz na obrázek](https://drive.google.com/open?id=1rB2nv4pExpSLSAGVpAiOtpYAoHIj9Po_)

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