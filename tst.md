| Столбец 1 | Столбец 2 |
|-----------|-----------|
| Ячейка 1  | Ячейка 2  |

<html>
<body>
<!--StartFragment--><pre class="sc-fbPSWO iJRKio" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 400; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: inherit; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: flex; flex-direction: column; gap: 12px; overflow-wrap: anywhere; white-space: pre-wrap; width: 832.003px; color: rgba(8, 8, 8, 0.96); letter-spacing: -0.32px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(239, 240, 242); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h1 class="sc-iAvgwm gQWqbq" style="box-sizing: border-box; margin: 0.7em 0px 0.5em; padding: 0px; border: 0px; font-style: inherit; font-variant: inherit; font-weight: 600; font-stretch: inherit; font-size: 1.65em; line-height: 1.23; font-family: &quot;SB Sans Display&quot;; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; color: rgb(34, 34, 34);"><span class="sc-bZnhIo ArXrE" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline;">Таблица контактов микроконтроллера</span></h1><div class="sc-gSAPjG gbFCQY" style="box-sizing: border-box; margin: 4px 0px 12px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline; overflow: auto; width: 832.003px;">

Контакт | Сигнал | GPIO | Вход/Выход | GPIO | Вход/Выход | GPIO | Интерфейс | GPIO | Интерфейс | GPIO | Интерфейс
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
VDD | VSS | PIN_OUT1 | RA5 RA0 | PIN_INP1 | PIN_OUT2 | RA4 RA1 | PIN_INP2 | INT_RxD | RA3 RA2 | PIN_INP3 | RxD_CAN
RC5 RC0 | SCL_I2C TxD_CAN | RC4 RC1 | SDA_I2C PIN_PWM | RC3 RC2 | PIN_OUT3 |  

</div></pre><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><pre class="sc-fbPSWO iJRKio" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 400; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: inherit; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: flex; flex-direction: column; gap: 12px; overflow-wrap: anywhere; white-space: pre-wrap; width: 832.003px; color: rgba(8, 8, 8, 0.96); letter-spacing: -0.32px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(239, 240, 242); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h1 class="sc-iAvgwm gQWqbq" style="box-sizing: border-box; margin: 0px 0px 0.5em; padding: 0px; border: 0px; font-style: inherit; font-variant: inherit; font-weight: 600; font-stretch: inherit; font-size: 1.65em; line-height: 1.23; font-family: &quot;SB Sans Display&quot;; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; color: rgb(34, 34, 34);"><span class="sc-bZnhIo ArXrE" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline;">Таблица автономного управления освещением</span></h1><p class="sc-kgUAyh jOSWat" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline;"><span class="sc-bZnhIo ArXrE" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline;">Адрес узла: </span><span class="sc-bZnhIo ArXrE" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline;"><code class="sc-GVOUr fMgpMM" style="box-sizing: border-box; margin: 0px; padding: 0px 5px 1px; border: 1px solid rgb(234, 234, 234); font-style: normal; font-variant: inherit; font-weight: normal; font-stretch: inherit; font-size: 0.9em; line-height: inherit; font-family: &quot;SB Sans Text Mono&quot;, monospace; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; border-radius: 6px; white-space: pre-wrap; background: rgb(253, 253, 253);">NODE 0x0E</code></span></p><div class="sc-gSAPjG gbFCQY" style="box-sizing: border-box; margin: 4px 0px 12px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline; overflow: auto; width: 832.003px;">

Длина | Датчик | Действие                     | Лампа    | Функция
 -- | -- | -- | -- | --
LEN=2 | BUTTON | quickPress (_qp)             | LAMP_ONE | ON/OFF
LEN=2 | BUTTON | longPress (_lp)              | STATUS   | MODE CHANGE
LEN=2 | MOVE   | upStartLight (_upStartLight) | LAMP_ONE | AUTO START
LEN=2 | MOVE   | downStopLight (_dnStopLight) | LAMP_ONE | AUTO STOP
LEN=2 | DOOR   | upStartLight (_upStartLight) | LAMP_ONE | AUTO START
LEN=2 | DOOR  | downStopLight (_dnStopLight) | LAMP_ONE  | AUTO STOP

</div></pre><!--EndFragment-->
</body>
</html>