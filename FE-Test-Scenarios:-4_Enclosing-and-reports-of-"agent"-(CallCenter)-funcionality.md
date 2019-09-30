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