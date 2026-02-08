Welcome to the tycoCAN wiki!
PIC16F1825

          | VDD     VSS |
PIN_OUT1  | RA5     RA0 |  PIN_INP1 
PIN_OUT2  | RA4     RA1 |  PIN_INP2
INT_RxD   | RA3     RA2 |  PIN_INP3 BOTTON control
RxD_CAN   | RC5     RC0 |  SCL_I2C
TxD_CAN   | RC4     RC1 |  SDA_I2C
PIN_PWM   | RC3     RC2 | PIN_OUT3


num_ctl  chip  discription
   0     RA0  DOOR contact
   1     RA1  MOVE infrared
   2     RA2  BOTTON control
   3     RA4  LAMP_TOW
   4     RA5  LAMP_ONE
   5     RC2  STATE
   6     RC3  PWM_LED
   7          NONE
   8          NONE 

Таблица конфигурации пинов микроконтроллера
pin_ctl[8] = {.act(0/1),.dir(0/1),.val(0/1),.inv(0/1),.reg(A=0/C=1),.num(0-8)} [8]=
{0xE0,0xE1,0xE2,0x94,0x95,0x8A,0x8B,0x6,0x7}

Таблица  автономным управлением светом
                    NODE       0x0E    
        LEN=2       BOTTON     0x12
qp  _quickPress    LAMP_ONE    0x64
lp  _longPress     STATUS      0xED
        LEN=2        MOVE      0x11
up  _upStartLight  LAMP_ONE    0x34
dn  _upStartLight  LAMP_ONE    0xB4
        Len=2        DOOR      0x10
up  _upStartLight  LAMP_ONE    0x34
dn  _upStartLight  LAMP_ONE    0xB4 

Режимы управления светом РУЧНОЙ, АВТОМАТ, УДАЛЕННЫЙ
Переключение режимов РУЧНОЙ/АВТОМАТ -длительное нажатие на выключатель-кнопку( 700мс-1,2с).
В ручном режиме (горит индикация STATUS) короткое нажатие кнопки включить/выключить свет.
В режиме АВТОМАТ - срабатывание датчика двери, движения или нажатие кнопки вызывает включение лампа ONE, которая через время timeWait=5мин гаснет, если не следует ни одного из указанных событий, иначе цикл повторяется.
Как в ручном так и в автоматическом режиме можно удаленно вызвать любую из описанных реакций света.
