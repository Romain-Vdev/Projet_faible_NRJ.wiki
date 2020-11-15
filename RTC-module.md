# RTC : Real Time clock Module 
  
Module autonome qui connait l'heure et la date de façon indépendante  
C'est aussi dans l'un de ces registres qu'on va **stocker notre variable** `expe` qui incrémente le numéro des expériences   
Lien vers l'[application note](https://www.st.com/resource/en/application_note/dm00226326-using-the-hardware-realtime-clock-rtc-and-the-tamper-management-unit-tamp-with-stm32-microcontrollers-stmicroelectronics.pdf)  

Fonctions LL à utiliser (je pense)  
`LL_RCC_IsEnabledRTC`  
`LL_RCC_ForceBackupDomainReset`  
`LL_RCC_ReleaseBackupDomainReset`  
`LL_RCC_LSE_Enable`  
`LL_RCC_LSE_IsReady`  
`LL_RTC_EnableWriteProtection`  
`LL_RTC_DisableWriteProtection`  
`LL_RTC_SetAsynchPrescaler`  
`LL_RTC_SetSynchPrescaler`     



