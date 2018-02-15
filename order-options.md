Актуальные 

## Вариант 1

Этот вариант установлен и эксплуатируется в [Фаблабе на Мильчакова](http://fablab.tilda.ws/).

Список комплектующих:

| Компонент     | Примерная цена, руб      |
| ------------- |:-------------:|
| Ридер карточек внешний [Smartec ST-PR160EK](http://kupi-cctv.ru/product/smartec-st-pr160ek) | 1 050 |
| Ридер карточек внутренний [Smartec ST-PR060MF](http://kupi-cctv.ru/product/smartec-st-pr060mf) | 850  |
| Плата управления [AC400](https://www.wallofsheep.com/collections/accx-products/products/ac400-open-access-v4-standard-assembled) | 12 000 (уже снято с производства) |
| Электромеханический замок [Cisa 16215.35.0](http://kupi-cctv.ru/product/cisa-16215350) | 4 500 |
| [RaspberryPi 3](https://www.modmypi.com/pis-and-peripherals-1139/raspberry-pi-3-model-b) | 4 000 |
| Бесперебойный блок питания [FALCON EYE FE-1220](https://www.onlinetrade.ru/catalogue/aksessuary_k_sistemam_bezopasnosti_i_videonablyudeniya-c1975/falcon_eye/bespereboynyy_blok_pitaniya_falcon_eye_fe_1220_12v_2a-575293.html) | 890 |
| Аккумуляторная батарея 12V [Delta DTM](http://www.anteyr.ru/magazin/istochniki-besperebojnogo-pitaniya-stabilizatory/batarei-dlya-ibp/p-3703061.html) | 830 |
| DC-DC преобразователь [MP2307DN](http://xn----7sbhgu4ahbanfnng.xn--p1ai/product/dc-dc-%D0%BF%D1%80%D0%B5%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C-mp1584en/) | 100 |
| Итого | 24 640  |


В этом варианте через Telegram реализована пока только отправка уведомлений о входе-выходе. 
Инновация заключается в разработанной [библиотеке для пинпада](https://github.com/FabLab61/FabKey/blob/master/main_sketch/main_sketch.ino)

Исходный код: https://github.com/FabLab61/FabKey


## Вариант 2

Этот вариант установлен и эксплуатируется в [ЦМИТ на Тургеневской](http://cmit.tilda.ws).

Список железа:

| Компонент     | Примерная цена, руб      |
| ------------- |:-------------:|
| [RaspberryPi 3](https://www.modmypi.com/pis-and-peripherals-1139/raspberry-pi-3-model-b) | 4 000 |
| Плата управления реле [ModMyPi PiOT Relay Board](https://www.modmypi.com/raspberry-pi/relays-and-home-automation-1032/relay-boards-1033/modmypi-piot-relay-board/) | 3 000 |
| Электромеханический замок внешний накладной [FALCON EYE FE-2369](https://www.onlinetrade.ru/catalogue/aksessuary_k_sistemam_bezopasnosti_i_videonablyudeniya-c1975/falcon_eye/nakladnoy_elektromekhanicheskiy_zamok_falcon_eye_fe_2369-165874.html) | 1 500 |
| Электромеханический замок внутренний [Cisa 16215.35.0](http://kupi-cctv.ru/product/cisa-16215350) | 4 500 |
| Электромагнитный замок на калитку [Smartec ST-EL150S](http://kupi-cctv.ru/product/smartec-st-el150s) | 1 200 |
| Бесперебойный блок питания [FALCON EYE FE-1220](https://www.onlinetrade.ru/catalogue/aksessuary_k_sistemam_bezopasnosti_i_videonablyudeniya-c1975/falcon_eye/bespereboynyy_blok_pitaniya_falcon_eye_fe_1220_12v_2a-575293.html) | 890 |
| DC-DC преобразователь на [LM2596](http://xn----7sbhgu4ahbanfnng.xn--p1ai/product/%D1%80%D0%B5%D0%B3%D1%83%D0%BB%D1%8F%D1%82%D0%BE%D1%80-%D0%BD%D0%B0%D0%BF%D1%80%D1%8F%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-%D1%81-%D0%B8%D0%BD%D0%B4%D0%B8%D0%BA%D0%B0%D1%82%D0%BE%D1%80%D0%BE%D0%BC-lm2596/) | 450 |
| Итого | 15 500  |

Система работает только через Telegram, у каждого пользователя есть свой пин-код

## Вариант 3 (перспективный)

Минималистичный вариант для одного замка, не требует ввода пароля (т.к. есть защита от случайного срабатывания) и написания компонента логгирования (можно использовать общий чат) для Telegram.
Можно использовать код: https://github.com/FabLabTC/simple_door_bot
Система работает только через Telegram

| Компонент     | Примерная цена, руб      |
| ------------- |:-------------:|
| [RaspberryPi 3](https://www.modmypi.com/pis-and-peripherals-1139/raspberry-pi-3-model-b) | 4 000 |
| [Модуль реле твердотельный](http://xn----7sbhgu4ahbanfnng.xn--p1ai/product/%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8C-%D1%80%D0%B5%D0%BB%D0%B5%D0%B9%D0%BD%D1%8B%D0%B9-%D1%82%D0%B2%D0%B5%D1%80%D0%B4%D0%BE%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-1-%D0%BA%D0%B0%D0%BD%D0%B0%D0%BB/) | 170 |
| Электромеханический замок Smartec ST-DB525MT либо [FALCON EYE FE-2369](http://videoglaz.ru/zamok-vreznoy-elektromehanicheskiy/smartec/smartec-st-db525mt) | 4 700 |
| Доводчик [FALCON EYE FE-B2W](https://www.onlinetrade.ru/catalogue/aksessuary_k_sistemam_bezopasnosti_i_videonablyudeniya-c1975/falcon_eye/dovodchik_na_dver_falcon_eye_fe_b2w_belyy-624853.html) | 900 |
| Бесперебойный блок питания [FALCON EYE FE-1220](https://www.onlinetrade.ru/catalogue/aksessuary_k_sistemam_bezopasnosti_i_videonablyudeniya-c1975/falcon_eye/bespereboynyy_blok_pitaniya_falcon_eye_fe_1220_12v_2a-575293.html) | 890 |
| DC-DC преобразователь [MP2307DN](http://xn----7sbhgu4ahbanfnng.xn--p1ai/product/dc-dc-%D0%BF%D1%80%D0%B5%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C-mp1584en/) | 100 |
| Итого | 10 590  |


## Другие интересные проекты

https://github.com/torehc/carontepass-v2

Интересный клиент на ESP8266 with RC522.

Можно также использовать вместо ESP8266 RTL8710