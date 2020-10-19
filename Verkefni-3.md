# 3.1. Arduino og Raspberry Pi (1%)
  ## 1. Hver er munurinn á Arduino Uno og Raspberry Pi, nefndu helstu atriði?
  ###  rasberry pi er tölva og getur runnað mörg forrit á meðan arduino er microcontroller og getur bara runnað eitt forrit í einu.
  ###  rasberry pi er mikið dýrara heldur en arduino
  ###  það er létt fyrir rasberry pi að tengjast við netið með ethernet,usb eða þráðlaust
  ###  rasberry pi er með 4 usb port til að tengjast við ýmis tæki en arduino er bara með eitt usb sem er fyrir að tengjast við tölvuna
  ###  það er mikið léttara að frya rasberry pi heldur en arduino og það er yfir allt bara öruggara

  ## 2. Hvenær og afhverju getur það verið gagnlegt að tengja Arduino og Raspberry Pi saman?
  ### arduino er með lélegt user interface og lítið proccesing power en það er betra með öðrum hlutum eins og skynjara og myndavélar þannig þú getur notað arduino til að tengjast við hardwear en notað svo rasberry pi til að processa og kannski nota web server til að live streama t.d
# 3.2 
### i þessu verkefni fokkaðist eithvað upp og get bara ekki fengið þetta til að virka en herna er error kóðinn sme eg var að fá 
### [her er mynd af error koðanum](https://imgur.com/QYd5mcj) og herna er mynd af kóðanum sjálfum [hér ](https://imgur.com/AryHzIr)
# 3.3 Get ekki gert afþvi er ekki með arduino uno
# 3.4 [herna er mynd af kóðanum virka ](https://imgur.com/POTDXmi)
# 3.5 eg get ekki sent mynd af ljósinu kveikna afþví eg er að nota siman til að ýta a blue dot en eg er með mynd af kóðanum, hann er að runna og allt virkar [her](https://imgur.com/a/8YeGdqE)
# 3.8 
  ## 1. Það þýðir Serial Peripheral Interface og er eiginlega mest notuð til að senda data milli microcontroller og t.d shift register eða sensora. það góða við það er að hann er ekki bara fastur í að senda bara 8 bit í einu heldur getur hann gert meira eða minna, það þarf enga transceivers og  þu getur verið með margar slaves. en það slæma við það að það getur bara verið með eitt master device og lika ef maður er með slaves þá þarf maður seperate SS lines fyrir hvern slave og ef þú ert með marga slaves þá verður það vesen, það er heldu ekkert error checking protocol
  ## 3. I2C verður mjög flókið þegar mörg devices tengjast við það og það er lika með limited speed og er hægara heldur en SPI en kostirnir við I2C að þu getur verið með marga mastera og það adaptar ef það eru margar slaves og það þarf bara 2 víra til að tengjast á milli margra tækja. 
# 3.9  þegar eg gerði verkefnið upp i skola þa sa eg ekki að það atti ad vera nafnid mitt en eg er með það i kóða geymslunni minni [her er linkur af vekefninu](https://www.youtube.com/watch?v=zHZpNaFmC94&ab_channel=Kelvar)