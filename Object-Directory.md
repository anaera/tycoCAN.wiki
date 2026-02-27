1000[] = {{ .num = 0, .type = T_SUB(INTEGER8, RO), .value = &device_type}};

1001[] = {{ .num = 0, .type = T_SUB(INTEGER8, RO), .value = &error_register}};

1008[] = {{ .num = 0, .type = T_SUB(INTEGER8, RO), .value = &hard_version}};

1009[] = {{ .num = 0, .type = T_SUB(INTEGER8, RO), .value = &soft_version}};

1014[] = {{ .num = 0, .type = T_SUB(INTEGER8, RW), .value = &emcy}};

1017[] = {{ .num = 0, .type = T_SUB(INTEGER16, RW), .value = &srvHBT.waitTime}};               //период HBT

1800[] = {{ .num = 0, .type = T_SUB(INTEGER16, RW), .value = &srvSYNC.waitTime},               // период сихронизации PDO0

	  {.num = 1, .type = T_SUB(INTEGER8, RW), .value = &ctlSYNC}};                          //режимы сихронизации PDO0

1f80[] = {{ .num = 0, .type = T_SUB(INTEGER8, RO), .value = &state_node},

	  {.num = 1, .type = T_SUB(INTEGER8, RO), .value = &state_prev}};

2000[] = {{ .num = 0, .type = T_SUB(INTEGER16, RW), .value = &dutyPWM} // заполнение PWM

};
2001[] = {{ .num = 0, .type = T_SUB(FUN_EXEC, RW), .value = &fun_val}};

2002[] = {{ .num = 0, .type = T_SUB(EPP_RW16, RW), .value = &epp.adr_val}};