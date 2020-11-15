# RTC : Real Time clock Module 
  
Module autonome qui connait l'heure et la date de façon indépendante  
C'est aussi dans l'un de ces registres qu'on va **stocker notre variable** `expe` qui incrémente le numéro des expériences   
Lin vers l'[application note](https://www.st.com/resource/en/application_note/dm00226326-using-the-hardware-realtime-clock-rtc-and-the-tamper-management-unit-tamp-with-stm32-microcontrollers-stmicroelectronics.pdf)  

## 1- Initialisation du module   
`LL_RTC_EnableInitMode(RTC_TypeDef *RTCx)`  