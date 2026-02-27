## Таблица назначения сигналов микроконтроллера
assignment|pin_fun|pin_mark|pin_num|CHIP_BODY|pin_num|pin_mark|pin_fun|assignment
:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:
|| +5V     | VDD| 1||14| VSS|GRN|
LAMP_ONE|PIN_OUT1 | RA5| 2||13| RA0| PIN_INP1|DOOR contact
LAMP_TWO|PIN_OUT2 | RA4| 3||12| RA1| PIN_INP2|MOVE infrared
CAN_INT|INT | RA3| 4||11| RA2| PIN_INP3|BUTTON control
CAN_RX|RxD  | RC5| 5||10| RC0| SCL_I2C |
CAN_TX|TxD  | RC4| 6|| 9| RC1| SDA_I2C |
PWM_LED|PIN_PWM  | RC3| 7|| 8| RC2| PIN_OUT3|STATE

## Таблица назначения бит в байте состояния
num_bit | pin_mark | dir |description
:--: | :--: | :--: |:--:
0 | RA0 | inp | DOOR contact
1 | RA1 | inp | MOVE infrared
2 | RA2 | inp | BUTTON control
3 | RA4 | out | LAMP_TWO
4 | RA5 | out | LAMP_ONE
5 | RC2 | out| STATE
6 | RC3 | out |PWM_LED
7 | none | none | none 
8 | none | none| none 

## Таблица автономным управлением светом 
NODE 0x0E
| состояние | функция | приемник | значение |
|:--: | :--: | :--: |:--:|
| |LEN=2  | BOTTON |0x12 
| qp | _quickPress | LAMP_ONE | 0x64 |
| lp | _longPress | STATUS | 0xED |
 ||LEN=2 | MOVE | 0x11 |
| up | _upStartLight | LAMP_ONE | 0x34 |
| dn | _upStartLight | LAMP_ONE | 0xB4 |
| | Len=2 | DOOR | 0x10 | 
| up | _upStartLight | LAMP_ONE | 0x34 |
| dn | _upStartLight | LAMP_ONE | 0xB4 |


Состояние |Действие|Значение 
:--:|:--:|:--:
up| Кнопка отпущена| 2
dn| Кнопка нажата | 0
qp| Короткое удержание <700ms| 1
lp| Длинное удержание >700ms| 3

# Режимы управления освещением
Режим | Описание
:--: | --
Ручной | Лампы включаются/выключаются коротким нажатием кнопки.
Автомат | Лампы включаются при срабатывании датчика дверей/движения или коротком нажатии кнопки и гаснут спустя 5 минут.
Удаленный | Управляемые реакции ламп могут быть вызваны дистанционно.


# Переключение режимов
* **РУЧНОЙ ↔ АВТОМАТИЧЕСКИЙ:** Длительное нажатие на кнопку (700–1200 мс) переключает режимы.
* **ИНДИКАТОР СТАТУСА (ручной/автоматический):** Горит при включенном ручном режиме.

