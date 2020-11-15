Welcome to the Projet_faible_NRJ wiki!  

[Reference manual STM23L476](https://www.st.com/resource/en/reference_manual/dm00083560-stm32l47xxx-stm32l48xxx-stm32l49xxx-and-stm32l4axxx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)   

1- Blue mode : GPIO-> Lecture dans le wile (1) = Surveiller le bouton bleu  
Passer en Sleep Mode : LL_LPM_ENABLE_SLEEP ,  ll_cortex.h  
Vérifier le bit SLEEP DEEP , qui active le mode DEEP SLEEP 
Mettre à jour la variable la variable blue_mode : permet de rendormir le processeur après une interruption  

Poser la question : pour l'incrémentation de la variable expe comment sait-on quand il faut le faire ?  -> Save la valeur bule-mode, incrémenter expe quand on passe en blue mode ?    

2- Le back up register pour sauver la variable  RTC_BKP_SetRegister (Tamp => juste mettre RTC ? , Backup0, data=expe)  
