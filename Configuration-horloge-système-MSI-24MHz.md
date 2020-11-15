ne pas activer ni sélectionner comme source système la PLL  
->`LL_RCC_MSI_DisablePLLMode(void)`   
Le mode PLL est réactivé lorsque que le LSE est désactivé  

changer la fréquence du MSI, en changeant de "Range"  
-> `LL_RCC_MSI_EnableRangeSelection(void)`   
->`LL_RCC_MSI_SetRange(uint32_t Range)` Range=LL_RCC_MSIRANGE_9 pour 24MHz (cf Reference manual)  

Si le nouveau scaling nécessite d'augmenter la latence d'accés à la mémoire flash, cette augmentation doit être effectuée avant la réduction de voltage.

