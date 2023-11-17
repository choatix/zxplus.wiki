Default Ratios File:
`2=3:2`
`3=2:2:1`
`4=5:4:3:3`
`6=5:4:4:3:2:2`
`7=4:4:3:3:2:2:2`
`10=1:1:1:1:1:1:1:1:1:1`

Explanation:
Each entry in the configuration file is listed as a key and value pair.
{Key}={Value}
The key is the number of slots. For Crystal the slots are as follows:
2 = Rock Smash encounters
3 = Old Rod encounters & Surf encounters
4 = Good & Super Rod encounters
6 = Headbutt encounters
7 = Standard wild encounters
10 = Bug catching contest encounters

Note that the way some of these are stored will lead to different rounding shown in the logs for the percentages listed. This is relevant as the fishing encounters in Crystal are listed in hex whilst most others are listed as decimal.

Wild logs have been updated to print the rates when normalise is enabled.
Using the ratios listed above, you would explain format similar to this:

`
Set #43 - DARK CAVE Grass/Cave (rate=10)
SEAKING Lv3 (20%)        HP 80  ATK 92  DEF 65  SPATK 65  SPDEF 80  SPEED 68 
MISDREAVUS Lv2 (20%)     HP 60  ATK 60  DEF 60  SPATK 85  SPDEF 85  SPEED 85 
TENTACRUEL Lv2 (15%)     HP 80  ATK 70  DEF 65  SPATK 80  SPDEF 120 SPEED 100
SHUCKLE Lv4 (15%)        HP 20  ATK 10  DEF 230 SPATK 10  SPDEF 230 SPEED 5  
FLAAFFY Lv2 (10%)        HP 70  ATK 55  DEF 55  SPATK 80  SPDEF 60  SPEED 45 
BLASTOISE Lv4 (10%)      HP 79  ATK 83  DEF 100 SPATK 85  SPDEF 105 SPEED 78 
SANDSLASH Lv4 (10%)      HP 75  ATK 100 DEF 110 SPATK 45  SPDEF 55  SPEED 65 

Set #152 - FUCHSIA CITY Surfing (rate=5)
FLAAFFY Lv20 (40%)       HP 70  ATK 55  DEF 55  SPATK 80  SPDEF 60  SPEED 45 
PERSIAN Lv15 (40%)       HP 65  ATK 70  DEF 60  SPATK 65  SPDEF 65  SPEED 115
MARILL Lv10 (20%)        HP 70  ATK 20  DEF 50  SPATK 20  SPDEF 50  SPEED 40 

Set #159 - Fishing Group Old 2 (rate=0)
LUGIA Lv10 (40%)         HP 106 ATK 90  DEF 130 SPATK 90  SPDEF 154 SPEED 110
PERSIAN Lv10 (40%)       HP 65  ATK 70  DEF 60  SPATK 65  SPDEF 65  SPEED 115
NIDOQUEEN Lv10 (20%)     HP 90  ATK 82  DEF 87  SPATK 75  SPDEF 85  SPEED 76 

Set #160 - Fishing Group Good 2 (rate=0)
MISDREAVUS Lv20 (33%)    HP 60  ATK 60  DEF 60  SPATK 85  SPDEF 85  SPEED 85 
ELECTABUZZ Lv20 (26%)    HP 65  ATK 83  DEF 57  SPATK 95  SPDEF 85  SPEED 105
REMORAID Lv20 (20%)      HP 35  ATK 65  DEF 35  SPATK 65  SPDEF 35  SPEED 65 
YANMA Lv20 (20%)         HP 65  ATK 65  DEF 45  SPATK 75  SPDEF 45  SPEED 95 

Set #203 - Headbutt Trees Set 12 (rate=0)
DIGLETT Lv10 (25%)       HP 10  ATK 55  DEF 25  SPATK 35  SPDEF 45  SPEED 95 
BELLOSSOM Lv10 (20%)     HP 75  ATK 80  DEF 85  SPATK 90  SPDEF 100 SPEED 50 
CHIKORITA Lv10 (20%)     HP 45  ATK 49  DEF 65  SPATK 49  SPDEF 65  SPEED 45 
SNORLAX Lv10 (15%)       HP 160 ATK 110 DEF 65  SPATK 65  SPDEF 110 SPEED 30 
CYNDAQUIL Lv10 (10%)     HP 39  ATK 52  DEF 43  SPATK 60  SPDEF 50  SPEED 65 
XATU Lv10 (10%)          HP 65  ATK 75  DEF 70  SPATK 95  SPDEF 70  SPEED 95 

Set #204 - Headbutt Trees Set 13 (rate=0)
GOLDEEN Lv15 (60%)       HP 45  ATK 67  DEF 60  SPATK 35  SPDEF 50  SPEED 63 
PERSIAN Lv15 (40%)       HP 65  ATK 70  DEF 60  SPATK 65  SPDEF 65  SPEED 115

Set #205 - Bug Catching Contest (rate=0)
SNUBBULL Lvs 7-18 (10%)  HP 60  ATK 80  DEF 50  SPATK 40  SPDEF 40  SPEED 30 
SUNKERN Lvs 7-18 (10%)   HP 30  ATK 30  DEF 30  SPATK 30  SPDEF 30  SPEED 30 
JOLTEON Lvs 9-18 (10%)   HP 65  ATK 65  DEF 60  SPATK 110 SPDEF 95  SPEED 130
STEELIX Lvs 9-18 (10%)   HP 75  ATK 85  DEF 200 SPATK 55  SPDEF 65  SPEED 30 
PIKACHU Lvs 12-15 (10%)  HP 35  ATK 55  DEF 30  SPATK 50  SPDEF 40  SPEED 90 
MANTINE Lvs 12-15 (10%)  HP 65  ATK 40  DEF 70  SPATK 80  SPDEF 140 SPEED 70 
RHYHORN Lvs 10-16 (10%)  HP 80  ATK 85  DEF 95  SPATK 30  SPDEF 30  SPEED 25 
DITTO Lvs 10-17 (10%)    HP 48  ATK 48  DEF 48  SPATK 48  SPDEF 48  SPEED 48 
ODDISH Lvs 13-14 (10%)   HP 45  ATK 50  DEF 55  SPATK 75  SPDEF 65  SPEED 30 
KADABRA Lvs 13-14 (10%)  HP 40  ATK 35  DEF 30  SPATK 120 SPDEF 70  SPEED 105

`


To use your own ratios, create a file called ratios.conf in the same directory as the rom following the same format. To leave a set the same, you can leave an entry blank and this should work fine.