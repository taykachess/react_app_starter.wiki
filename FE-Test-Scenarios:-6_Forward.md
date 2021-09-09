## Test Scenario - 1 Telefon, neznamy IMEI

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