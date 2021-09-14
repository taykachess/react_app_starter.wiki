## Test Scenario - 1 Telefon, neznamy IMEI [link](https://github.com/HCISIS/RU_ONLINE/blob/dev/frontend/cypress/integration/forward/01-forward-successful-submit.phone.spec.js)

1 Otevřit stránku Forwarda `https://10.112.65.140/forward`

2 Kombobox "object_type" neni defaultne prednastaven

3 Kontrola a vyplnění hodnoty v komboboxu "důvodu" -> Defaultně je nastaveno na "Поломка устройства"

4 Kontrola názvu poli IMEI устройства/Серийный номер устройства
- Defaultně je nastaveno na IMEI устройства

5 Vyplnit všechny povinne pole pro možnost "телефон"
- Datum
- Důvod nechat přednastaveny na možnost "Поломка устройства"
- IMEI - Neexistujicí IMEI v DB

6 Po vyplnění povinych poli Tlačitko potvrdit se zaktivní

7 Potvrdit

8 Najede hlášení "Проверьте и подтвердите IMEI телефона"

9 Klik na "OK"

10 Otevře se další blok pro vyplnění osobních údaju

11 Vyplnit všechny poviné osobní údaje, dokumenty - max 10, každy dokument max 5mb

12 Potvrdit

13 Zobrazí se text "Введите код из SMS, который вы только что получили"

14 Zjistit SMS code z DB a Vložit sms code do textového pole "код"

15 Tlačitko "Создать заявление" se zaktivni

16 Klik na tlačitko "Создать заявление"

17 Objevi se hláška "Ваша заявка принята. Мы свяжемся с вами в ближайшее время Если нам потребуется дополнительная информация, с вами свяжется специалист страховой компании."

18 Konec

=====

## Test Scenario - 2 Form validations and bussiness logic tests [link](https://github.com/HCISIS/RU_ONLINE/blob/dev/frontend/cypress/integration/forward/02-forward-form-validations-bussiness-logic.spec.js)

1 shows error if customer types in short IMEI

2 should show modal window in case of wrong IMEI

3 shows error if customer is not older than 18 years

4 shows error if customer fills in email in incorrect format

5 shows correct blocks based on reason select box

=====

## Test Scenario - 3 Jiné [link](https://github.com/HCISIS/RU_ONLINE/blob/dev/frontend/cypress/integration/forward/03-forward-successful-submit.other.spec.js)

1 Otevřit stránku Forwarda https://10.112.65.140/forward

2 Kombobox "object_type" je defaultne prednastaven na možnost "телефон". Vybrat ale druhou možnost - "Иное".

3 Kontrola a vyplnění hodnoty v komboboxu "důvodu" -> Defaultně je nastaveno na "Поломка устройства". Vybrat ale druhou hodnotu z komboboxu "Грабёж, разбой, кража"

4 Kontrola názvu poli IMEI устройства/Серийный номер устройства
- Pri "Иное" název pole se změnilo automaticky na "Серийный номер устройства"

5 Vyplnit všechny povině pole pro možnost "Иное".
- Datum
- Důvod nechat přednastavenou možnost "Разбил устройство"
- Серийный номер устройства - jen latinske pismena a číslice, jinak hláška "Используйте латиницу и цифры"

6 Po vyplnění povinych poli Tlačitko "Продолжать" se zaktivní

7 Klik na tlačitko "Продолжать".

8 Najede hlášení "Проверьте и подтвердите серийный номер устройства"

9 Klik na "OK"

10 Otevře se další blok pro vyplnění osobních údaju

11 Vyplnit všechny povinné osobní údaje, dokumenty - max 10, každy dokument max 5mb

12 Potvrdit

13 Zobrazí se text "Введите код из SMS, который вы только что получили"

14 Zjistit SMS code z DB a vložit sms code do textového pole "код".

15 Tlačitko "Создать заявление" se zaktivni

16 Klik na tlačitko "Создать заявление".

17 Objevi se hláška "Ваша заявка принята. Мы свяжемся с вами в ближайшее время. Если нам потребуется дополнительная информация, с вами свяжется специалист страховой компании."

18 Konec
