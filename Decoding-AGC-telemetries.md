 - Source document: http://www.ibiblio.org/apollo/Documents/apollo_11_computer_words.pdf
 - Telemetries reference: https://ntrs.nasa.gov/api/citations/19720017954/downloads/19720017954.pdf
 - AGC source code: 
   -  [VirtualAGC](https://github.com/virtualagc/virtualagc/)
   -  [Chrislgarry Apollo-11](https://github.com/chrislgarry/Apollo-11/)

# DSKY lamps status #

![image](https://user-images.githubusercontent.com/1620953/151942773-e1cf65f8-871e-4907-b6c6-60881c9b489e.png)


## Left column

- **UPLINK ACTY**: "UPLINK ACTIV" in CHANNEL11 (p.34-42)
- **NO ATT**: "NO ATTITUDE" in DAPTAB+11d (pag.46)
- **STBY**: "ENABLE STDBY"  in CHANNEL13 (p.34-42)
- **KEY REL**: "RELEASE"  in CHANNEL11 (p.34-42)
- **OPR ERR**: "OPERATOR ERR"  in CHANNEL11 (p.34-42)


## Right Column

- **TEMP**: "TEMP CAUTION"  in CHANNEL11 (p.34-42)
- **GIMBAL LOCK**: "GIMBAL LOCK"  in DAPTAB+11d (pag.46)
- **PROG**: "PROG CAUTION"  in DAPTAB+11d (pag.46)
- **RESTART**: **not found yet**
- **TRACKER**: "TRACKER ALARM"  in DAPTAB+11d (pag.46)
- **ALT**: "HFLSHFLG" in FLAGWRD11, p.47-48 ("height flash flag")
- **VEL**: "VFLSHFLG"  in FLAGWRD11, p.47-48 ("velocity flash flag")

##Others## 

- "**COMP ACTY**" lamp: "COMP ACTIV"  in CHANNEL11 (p.34-42)
- **Verb and noun flashing** (=input required): "FL VERB NOUN"   in CHANNEL11 (p.34-42)
- "PRO"(ceed) key pressed: "PROCEED KEY" in CHANNEL32 (p.31-33) ("1" followed by "0" after each 1201/1202 alarm)


-------------

# Attitude #

## Attitude commands

Pages 31-33 show log of channels 30, 31, 32 and 33, and Channel 31show status of LEM "joysticks", the "Rotation Hand Controller (RHC)" and "Translation Hand Controller (THC)" (but beware that telemetries are sent every 2 seconds):

![image](https://user-images.githubusercontent.com/1620953/151947330-19a2c755-e8b6-41f1-86c9-23963b5503d0.png)

![image](https://user-images.githubusercontent.com/1620953/151947795-09e8387c-c62b-439a-a9e8-6d2e303abd93.png)

![image](https://user-images.githubusercontent.com/1620953/151947617-5e6d6773-2768-4e13-8d4e-27d014b4d8b3.png)

[Note](https://ntrs.nasa.gov/api/citations/19720017954/downloads/19720017954.pdf):

 - Roll = P
 - Pitch = Q
 - Yaw = R


## Yaw, Pitch and Roll
Yaw, Pitch and Roll are listed from page 53 to page 69, logged every 1 second rather than 2:
 - CDUX = Yaw
 - CDUY = Pitch
 - CDUZ = Roll


## Yaw rate and Pitch rate (rotational accelerations)

On page 11 there are ALPHAQ and ALPHAR; from [Sunburst120/ERASABLE_ASSIGNMENTS.agc](https://github.com/virtualagc/virtualagc/blob/3577d0b1de1ac147c1710524517c563b2bfe231c/Sunburst120/ERASABLE_ASSIGNMENTS.agc) :

```
OMEGAP		ERASE	+4		# BODY-AXIS ROT. RATES SCALED AT PI/4 AND
OMEGAQ		EQUALS	OMEGAP	+1	# BODY-AXIS ACCELERATIONS SCALED AT PI/8
ALPHAQ		EQUALS	OMEGAP	+2	# (IN DESCENT) OR PI/2 (IN ASCENT)
OMEGAR		EQUALS	OMEGAP	+3	# THESE W,A PAIRS ARE NEEDED, ALPHAP HAS
ALPHAR		EQUALS	OMEGAP	+4	# NO USE IN THE DIGITAL AUTOPILOT
```

So if I understand correctly:
 - **ALPHAQ** and **ALPHAR**: BODY-AXIS (ROTATIONAL) ACCELERATIONS SCALED AT PI/8 (IN DESCENT)

Hence:

 - ALPHAR = Yaw acceleration in PI/8 (Rotation around Z axis, vertical)
 - ALPHAQ = Pitch acceleration in PI/8 (Rotation around Y axis, left-right)



