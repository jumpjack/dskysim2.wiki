iDSKY, just like DSKYSIM, is an AGC+DSKY simulator entirely written in HTML and javascript; it's interface is quite more realistici than the minimalist DSKYSIM interface, being a more modern SW:

![immagine](https://user-images.githubusercontent.com/1620953/153858727-e1c37aa6-985b-45ea-8029-de56c06eb167.png)

Behind the scenes, apart from the full AGC emulator, there is the code which handles the display; here it is a list of methods useful to interface the DSKY to a "telemetry replayer":

# display.js

## showSP(register, number)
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

## DSPVV(verb)
Shows specified verb.

## DSPNN(noun)
Shows specified noun.

## DSPMM(progam)
Shows specified program.

## clearRegister(register)
Delete all digits. No 00000, no 88888, just 5 blanks.

## BLANKALL()
Delete all digits of all registers.

# dsky.js

## dskyOn(AGCname)
AGCname = "LGC" or others

Turns on the dsky, starting the cycle which monitors the "flash flags" (doFlashUpdate()):

 - FlashVN: flash verb+noun
 - FlashKeyRel: flash Key Release lamp (KEY REL)
 - FlashError: flash Operator Error lamp (OPR ERR)

