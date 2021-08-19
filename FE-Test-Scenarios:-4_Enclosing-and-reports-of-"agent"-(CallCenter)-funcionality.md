## 4.	Uzavření pojistky přes CallCentrum
- **Testovací scénář 1:** Úspěšný průchod uzavření pojistky realizován v [#74](https://github.com/HCInsuranceServices/RU_ONLINE/issues/74) [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/01-agent-register-card-insurance.spec.js "Cards") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/02-agent-register-family-insurance.spec.js "Family") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/03-agent-register-flat-insurance.spec.js "Flat") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/04-agent-register-home-insurance.spec.js "Home") [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/09-agent-register-pet-insurance.spec.js "Pet")
-	pro uživatele `brokers_kazan` doplnit alternativní úspěšný scénář doplněný o proces vyplněný SMS kódu po kliknutí na „Подписать“ [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/05-agent-register-flat-insurance-by-alternative-broker.spec.js)
-	ověření správné verze poslední stránky:
      * pro uživatele `brokers_kazan` [Odkaz na obrázek](https://drive.google.com/open?id=13wqUV2o81Q0JvG_XXL1OHFd4UsELNYGM) [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/05-agent-register-flat-insurance-by-alternative-broker.spec.js#L51)
      * pro uživatele `insurweb` [Odkaz na obrázek](https://drive.google.com/open?id=1rB2nv4pExpSLSAGVpAiOtpYAoHIj9Po_) [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/03-agent-register-flat-insurance.spec.js#L94)
- testovat funkčnost validací:
    - po přihlášení, ještě před vyplněním čísla agenta, pokud kliknu u jedné z variant produktu na "Оформить", musí se zobrazit v horní části hlášení "Необходимо указать табельный номер" [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/06-agent-validations.spec.js#L10)
    - otestovat validace form elementů pro produkt PET [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/10-agent-form-validations.spec.js "Agent/Pet validations")
    - není-li v bloku pojištěného (clientisinsured) nic vyplněno, kliknu na sumbit, zobrazí se validační hlášky pod poli: aname, asurname, abirthdate, asex, acellphone (agent flat `10-agent-form-validations.spec.js`)
-	pre produkt flat prejst uspesny scenar ak je zobrazeny blok pre poisteneho (clientisinsured), vyplnit nasledovne polia: `acellphone, abirthdate, aname, asurname, amiddlename, asex` (`13-agent-register-flat-insurance-clientinsured.spec.js`)


- **Testovací scénář 2** Filtr historie prodeje - záložka История продаж na stránce /agent [[code]](https://github.com/HCInsuranceServices/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/07-agent-sales-filter.spec.js)
   - uživatel se přihlásí (libovolný login) a uvede v polí číslo agenta lfdfqjnxtn 
   - systém vrátí výslednou sadu pro celý kanál (ani jedná hodnota v poli tus_hcfbagentid nerovná se hodnotě lfdfqjnxtn) 
     a zobrazí je na záložce История продаж ; 
   - provede se odhlášení tlačítkem pro odhlášení v pravém horním rohu
   - následně se uživatel se přihlásí jako broker_kazan a uvede v polí číslo agenta 123, v poli filtru vymaže všechny datumy a spustí filtr - systém vrátí výslednou sadu jenom s tus_hcfbagentid = 123

- **Testovací scénář 3** 
Po vyplnění hodnoty do pole „Укажите табельный номер“, kliku «Применить» prověřit nedostupnost polí formuláře а tlačítek ve spodní části do doby než u některé z variant produktu kliknu na „Оформить“

- **Testovací scénář 4** 
Zobrazení odlišných tlačítek ve spodní části v závislosti na loginu:
  - Pro „bankoffice“ tyto tlačítka: check-form, send-sms, register-payment a clear-form
  - Pro „sovcombank“ tyto tlačítka: check-form, send-sms, generate-pdf a clear-form

- **Testovací scénář 5** 
Alternativní scénář k TS1 pro partnera/login „sovcombank“:
  - Scénář se začne odlišovat po kliku na «подтвердить» a «подписать» kdy je třeba v tomto případě kliknout na «подготовить для печати»
  - Následně je třeba prověřit, že se v novém tabu prohlížeče otevře PDF pojistka a v původním tabu se zobrazi success page 

- **Testovací scénář 6** [[code]](https://github.com/HCISIS/RU_ONLINE/blob/dev/frontend/cypress/integration/agent/15-agent-premium-tariffs-calculation.spec.js)
1. Otevřit střánku agenta pod kontom moneycare:
2. Vyplnit agentId
3. Vybrat "Страхование товара" (goods) a duration 12 měsicu (dle výsledku selectu)
4. Vybrat možnost vypočetného produktu a kliknout na tlačítko "Оформить".
5. Zpřistupni se pole "Страхавая сумма" (pojistná částka) pro vyplnění. Vyplnit a kliknout na tlačitko "рассчитать". Částka nesmi přesahovat nastavený limit: poslední sloupec z prvního selectu (Vyplnit např. částku 80000).
6. Vyplnit údaje ve formuláři a potvrdit tlačitkem "Подтвердить".
7. Zaktivni se tlačitko "Подписать". Klik na to tlačitko
8. Zaktivni se tlačitko "Перейти к оплате". Klik na to tlačitko
9. Otevře se finalni success stranka