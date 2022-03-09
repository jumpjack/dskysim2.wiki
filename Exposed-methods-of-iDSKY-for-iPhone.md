[iDSKY](http://idsky.genedorr.com/iDSKY.html) (DSKY for iPhone), just like DSKYSIM, is an AGC+DSKY simulator entirely written in HTML and javascript; it's interface is quite more realistic than the minimalist DSKYSIM interface, being a more modern SW (see also official and up-to-date repository [here](https://github.com/ehdorrii/idsky)), forked and "live" [here](https://jumpjack.github.io/idsky/iDSKY.html)):

![immagine](https://user-images.githubusercontent.com/1620953/153858727-e1c37aa6-985b-45ea-8029-de56c06eb167.png)

Behind the scenes, apart from the full AGC emulator, there is the code which handles the display; here it is a list of methods useful to interface the DSKY to a "telemetry replayer". 

**IMPORTANT NOTES**
1) At first start, iDSKY is run into "Command Module mode", i.e. it shows the DSKY of Command Module, which lacks ALT and VEL lamps; to restart the interface in "Lunar Module mode", you must set the bit 8 of FLAGWRD 5 to 0 rather than 1; you can do in 3 ways:
 - by hand, by inputting a specific verb/noun sequence in the DSKY, or
 - by forcing the contents of FLAGWRD5 and restarting the page:
    - programmatically, at low level:
        - Set FLAGWRD5 to correct value:  `e[FLAGWRD0 + 5] = 0 << 7` (The "0" is the value of the bit; use "1" to enable the "Command Module mode")
        - Restart iDSKY: `agcInit()`
    - programmatically, at high level, by putting at 0 ("resetting") the flag named "COMPUTER", by using `resetFlag(bit)`:
        - `resetFlag(COMPUTER)`
        - `agcInit()`
    - programmatically, at the highest level: `dskyOn("LGC")` will restart DSKY in "Lunar module mode", `dskyOn("CMC")` will restart DSKY in "Command Module mode".

See `memory.js` file, line 109 and following for detailed explanation.

2) The source code of iDSKY is not officially distributed; if you save the page locally on your PC, it will not work "out of the box", some tuning is required: 
 - in ui.js, in the section `$(document).ready(function()` , remove everything but the method calls from `defineImages()` to `mtInit()`
 - still in ui.js, change the content of `imgDir` variable to "iDSKY_files/", the folder where the images are saved by the browser, because digits of registers are dynamically reloaded by the code depending on registers status. Lamps, instead, are just turned on/off by changing the z-index of the "light on" lamp image, i.e. bringing it to foreground or sending to background.

# display.js

## [showSP](https://github.com/ehdorrii/idsky/blob/86a14f35ea552b9d89ecc204969b1ad8b04d38a9/js/display.js#L150)(register, number)
Shows the specified 5-digit number in specified register, in decimal format.

Possibly "SP" stands for "Single Precision"; the method shows 5-digit number in specified register, unlike the twin method showDP(register, number), which shows a 10-digits number divided in registers 1 and 2.

## showDP(register, number)
Shows a 10-digits number divided in registers 1 and 2.

## showHMS(number)
Converts the centiseconds passed as paramets into hours, minutes and seconds: R1 = hours, R2 = minutes, R3 = centiseconds.

Example:

 - 360000 --> 1h 0m 0s
 - 366000 --> 1h 1m 0s
 - 366100 --> 1h 1m 1s
 - 180000 -> 30m 00s

## showMMSS(register, number)
Converts centiseconds in hour and minutes and display in specified register.

## [DSPVV](https://github.com/ehdorrii/idsky/blob/86a14f35ea552b9d89ecc204969b1ad8b04d38a9/js/display.js#L312)(verb)
Shows specified verb.

## [DSPNN](https://github.com/ehdorrii/idsky/blob/86a14f35ea552b9d89ecc204969b1ad8b04d38a9/js/display.js#L319)(noun)
Shows specified noun.

## [DSPMM](https://github.com/ehdorrii/idsky/blob/86a14f35ea552b9d89ecc204969b1ad8b04d38a9/js/display.js#L305)(program)
Shows specified program.

## clearRegister(register)
Delete all digits. No 00000, no 88888, just 5 blanks.

## BLANKALL()
Delete all digits of all registers.

# dsky.js

## dskyOn(AGCname)
AGCname = "LGC" for Lunar Module, "CMC" for Command Module

Turns on the dsky, starting the cycle which monitors the "flash flags" (doFlashUpdate()):

 - FlashVN: flash verb+noun
 - FlashKeyRel: flash Key Release lamp (KEY REL)
 - FlashError: flash Operator Error lamp (OPR ERR)



# prolog.js 

Lamps codes:
- aVEL         = 1
- aNO_ATT      = 2
- aALT         = 3
- aGIMBAL_LOCK = 4
- aTRACKER     = 5
- aPROG        = 6
- aCOMP_ACTY   = 7
- aUPLINK_ACTY = 8
- aTEMP        = 9
- aKEY_REL     = 1
- aVN_FLASH    = 11
- aOPR_ERR     = 12
- aTEST_LIGHTS = 13
- aSTBY        = 14
- aRESTART     = 15

# pinball.js

(see lamps codes in section "prolog.js")

## setAlert(lamp)
Turn on alert lamps. Not operational if alert aTEST_LIGHTS (=13) is set to true. Alert `aTEST_LIGHTS` is on after V35E command (`beginLightTest()`). It is turned off by `endLightTest()` in `verbsReg.js` (V36E command).

[Possible values](https://github.com/ehdorrii/idsky/blob/86a14f35ea552b9d89ecc204969b1ad8b04d38a9/js/prolog.js#L184)s:

- const aVEL         = 1;
- const aNO_ATT      = 2;
- const aALT         = 3;
- const aGIMBAL_LOCK = 4;
- const aTRACKER     = 5;
- const aPROG        = 6; <<- use this to simulate PROGRAM ALARM 1201/1202
- const aCOMP_ACTY   = 7;
- const aUPLINK_ACTY = 8;
- const aTEMP        = 9;
- const aKEY_REL     = 10;
- const aVN_FLASH    = 11;
- const aOPR_ERR     = 12;
- const aTEST_LIGHTS = 13;
- const aSTBY        = 14;
- const aRESTART     = 15;

Simulating 1202 alarm:

```
setAlert(aPROG);
showOctal(1,642); // 642 is octal for 1202
showOctal(2,0);
showOctal(3,0);
DSPVV(5); // shows Verb 5
DSPNN(9); // shows Noun 9; V05N09E means "show FAILREG+0,1,2 contents in registers 1,2,3; it was typed by astronauts to display alarm code on DSKY)
```

## resetAlert(lamp)
Turn off alert lamps.

## testAlert(lamp)
Returns the on/off status of the lamp

# Fail registers (program alarms)

To load an alarm code into fail registers (FAILREG 0, 1 and 2), use:

`eStore(FAILREG, decimalNumber)`

Example: to store code which is displayed as "01202", you must store the decimal number corresponding to octal 1202,which is  642:

`eStore(1, 842)`

Then, if you press V05N09E or V5N9E on the dsky, you will see the infamous "1202 alarm" on the display:

![image](https://user-images.githubusercontent.com/1620953/157447846-5c4448ea-bb9a-4a92-98b2-6583686a034f.png)

