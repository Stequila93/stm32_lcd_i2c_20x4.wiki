Welcome to the stm32_lcd_i2c_20x5 wiki!
After i2c init in main

  `lcdi2c = hi2c1; //ESSENTIAL`
  `//TEST LCD`
  `lcd_init();`
  `lcd_setCursor(0,0);`
  `lcd_print("Testing Lcd i2c");`
  `lcd_setCursor(0,1);`
  `lcd_print("Testing Lcd i2c");`
  `lcd_setCursor(0,2);`
  `lcd_print("Testing Lcd i2c");`
  `lcd_setCursor(0,3);`
  `lcd_print("Testing Lcd i2c");`
  `HAL_Delay(1000);`
  `lcd_clearString(0,19,0);`
  `HAL_Delay(1000);`
  `lcd_clearString(0,19,1);`
  `HAL_Delay(1000);`
  `lcd_clearString(0,19,2);`
  `HAL_Delay(1000);`
  `lcd_clearString(0,19,3);`
  `HAL_Delay(1000);`

Loop

`  while (1)`
  `{`
	 `for(int i = 0; i < 20; i++){`
		 `lcd_setCursor(i,page);`
		 `lcd_printChar((char)(32 + counter));`
		 `counter++;`
		 `if(i == 19){`
			 `page++;`
			 `if(page>3){`
				 `page = 0;`
				 `counter = 0;`
				 `lcd_clear();`
			 `}`
		 `}`
		 `HAL_Delay(500);`
	 `}`
    `/* USER CODE END WHILE */`

    `/* USER CODE BEGIN 3 */`
  `}`