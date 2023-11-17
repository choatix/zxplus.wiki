`Default Ratios File:`

````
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
* 2 = Rock Smash encounters
* 3 = Old Rod encounters & Surf encounters
* 4 = Good & Super Rod encounters
* 6 = Headbutt encounters
* 7 = Standard wild encounters
* 10 = Bug catching contest encounters

Note that the way some of these are stored will lead to different rounding shown in the logs for the percentages listed. This is relevant as the fishing encounters in Crystal are listed in hex whilst most others are listed as decimal.

Wild logs have been updated to print the rates when normalise is enabled.
Using the ratios listed above, you would explain format similar to this:

![image](https://github.com/choatix/zxplus/assets/6518223/6b2f34c9-5ba9-4ec2-91d1-2ebc219fcfa1)

To use your own ratios, create a file called ratios.conf in the same directory as the rom following the same format. To leave a set the same, you can leave an entry blank and this should work fine.