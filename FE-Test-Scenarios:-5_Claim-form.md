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