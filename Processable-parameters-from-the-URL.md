- Пример URL с параметрами:

http://os-3455.homecredit.ru/insurance/flat?promocode=promohcfb1&hcfbagentid=mycredit&phsurname=Волков&phname=Владислав&phmiddlename=Александрович&phsex=1&phbirthdate=01.01.1980&phemail=vvolkov@hcinsurance.ru&phcellphone=9261234567&phdocnum=4505654123&phdocgive=ОВД&phdocgivedate=10.11.2005&phdocgivecode=123-321

- Список обрабатываемых параметров из URL:


№ | Параметр | Описание | Страницы, где   будет заполнено/сохранено | БД | Issue
-- | -- | -- | -- | -- | --
1 | promocode | Промокод | Product     Checkout | t_uni_source.tus_promocode | #44
2 | hcfbagentid | Номер   агента ХКФБ или признак откуда перешёл пользователь на сайт.     mycredit - для мой кредит | Checkout | t_uni_source.tus_hcfbagentid | #48
3 | contractnumber | Номер   договора страхования.     Используется для оплаты договора - pay.hcins.ru | Prolong/Form | t_uni_source.tus_contractnumber | #26
4 | premium | Сумма   платежа     Используется для оплаты договора - pay.hcins.ru | Prolong/Form | t_uni_source.tus_premium | #26
5 | phemail | Электронная почта | Prolong/Form     Checkout | t_uni_source.tus_phemail | #64
6 | phsurname | Фамилия страхователя | Checkout | t_uni_source.tus_phsurname | #64
7 | phname | Имя страхователя | Checkout | t_uni_source.tus_phname | #64
8 | phmiddlename | Отчество   страхователя. | Checkout | t_uni_source.tus_phmiddlename | #64
9 | phsex | Пол   страхователя     1 - Мужской     2 - Женский | Checkout | t_uni_source.tus_phsex | #64
10 | phbirthdate | Дата   рождения страхователя.     В формате DD.MM.YYYY | Checkout | t_uni_source.tus_phbirthdate | #64
11 | phdocnum | Серия   и номер паспорта.     10 цифр, без пробела | Checkout | t_uni_source.tus_phdocnum | #64
12 | phdocgive | Название организации,   выдавшей паспорт | Checkout | t_uni_source.tus_phdocgive | #64
13 | phdocgivecode | Код   подразделения, выдавшего паспорт.     Пример: 123-321 | Checkout | t_uni_source.tus_phdocgivecode | #64
14 | phdocgivedate | Дата   выдачи документа     В формате DD.MM.YYYY | Checkout | t_uni_source.tus_phdocgivedate | #64
15 | phcellphone | Мобильный   телефон страхователя.     10 цифр, начиная с 9. Пример: 9261234567 | Checkout | t_uni_source.tus_phcellphone | #64
16 | subid | Уникальный номер клиента ХКФБ в программе лояльности "Польза" | Checkout, Prolong/Form | t_uni_source.tus_subid | #159
17 | duration | Срок страхования по отображаемым вариантам продуктов (1, 12,36)| Product     Checkout | t_conf_option.tco_duration | #331