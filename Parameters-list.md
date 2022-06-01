   //1-2 Factores de corrección entre la velocidad dada en el comando y la que se debe aplicar para que en la práctica se obtenga la deseada en el robot real
  Kvel = 1.1; // Factor de corrección de la velocidad lineal
  Komega = 1.0; // Factor de corrección de la velocidad angular
  //3-5 Parámetros del modelo cinemático
  Kssr = 8.34; //Modificación del radio de las ruedas, para hacer equivalente el modelo Skid Steer al Diferencial
  Kssb = 1.65; //Modificación de la distancia entre ruedas, para hacer equivalente el modelo Skid Steer al Diferencial
  KssIccr = 1; //Modificación del radio de curvatura, para hacer equivalente el modelo Skid Steer al Diferencial
  //6-9 Parámetros de la línea entre PWM y omega, obtenidos de la calibración.
  SlopeLeft = 111.5; // Pendiente de la relación entre PWM y velocidad angular de rueda izquierda
  OffsetLeft = 112.41; // Offset de la relación entre PWM y velodidad angular de rueda izquierda
  SlopeRight = 101.5;
  OffsetRighet = 103.41;
  //10-12 Parámetros de los PID, para movimiento en línea recta, giro y movimiento en curva
  KpLine = 100;  
  KiLine = 3;
  KdLine = 0 ;
  //13-15 Parámetros de los PID, para movimiento en  giro
  KpSpin = 30;
  KiSpin = 0;
  KdSpin = 0;
  //16-18 Parámetros de los PID, para movimiento en arco
  KpArc = 10;
  KiArc = 0;
  KdArc = 0;
  //19-20 Parámetros de los valores de PWM máximos y mínimos que hacen que se mueva el robot
  PWMAX = 255;
  PWMMIN = 155;
