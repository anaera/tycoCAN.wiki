
# Таблица каталога объектов CANOPEN
Индекс|Субиндекс|Тап данных|Данные|Описание
:--:|:--:|:--:|:--:|:--:
1000|0|(INTEGER8,RO)|device_type|
1001|0|(INTEGER8,RO)|error_register|
1008|0|INTEGER8, RO|hard_version|
1009|0|INTEGER8, RO|soft_version|
1014|0|INTEGER8, RW|emcy|
1017|0|INTEGER16, RW|srvHBT.waitTime|период HBT
1800|0|INTEGER16, RW|srvSYNC.waitTime|период сихронизации PDO0
.|1|INTEGER8, RW|ctlSYNC|режимы сихронизации PDO0
1f80|0|INTEGER8, RO|state_node|Текущее состояние устройства
.|1|INTEGER8, RO|state_prev|;Предыдущее состояние устройства
2000|0|INTEGER16, RW|dutyPWM|заполнение PWM
.|1|INTEGER8, RW |smoothPWM|скорость изменения
2001|0|INTEGER8, RW|temperture|температура датчика 0
.|1|INTEGER8, RW |set_temp|целевая температура
.|2|INTEGER8, RW |gst_temp|температурный гистерезис
.|3|INTEGER8, RW |pin_temp|номер пина управления
2100|0|FUN_EXEC, RW|fun_val | Принять код и выполнить комманду
2101|0|EPP_RW16, RW|epp.adr_val| Прочитать.Записать данные в EEPROM