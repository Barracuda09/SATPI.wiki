**It is important to remember to press 'Enter' key after changing values to save your changes**

- In the 'Frontend 0' Tab (see below) there is an section 'DiSEqC Configuration' there you have:
   - 'Repeat DiSEqC'&ensp;&ensp;&ensp;&ensp;&ensp;-- _specifies how many times the DiSEqC command should be repeated_
   - 'DiSEqC'&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;-- _specifies 'DiSEqC Switch' / 'Unicable (EN50494) / 'Jess/Unicable 2 (EN50607)'_
   - 'Channel Freq (MHz)'&ensp;-- _specifies the 'User Band' or SCR frequency_
   - 'Channel Slot (0-32)'&ensp;&ensp;-- _specifies the 'User Band' number **starting with 0 as first SCR, so always subtract 1**_
   - 'Delay before write'&ensp;&ensp;&ensp;-- _specifies the time to wait after 18V is set and before sending DiSEqC command_
   - 'Delay after write'&ensp;&ensp;&ensp;&ensp;&ensp;-- _specifies the time to wait after sending DiSEqC command and before 13V is set back_
   - 'PIN (256 disabled)'&ensp;&ensp;-- _specifies the PIN set for this Frontend_
   - **_When having difficulties getting a signal lock, try increasing<br> `'Delay before write'` and `'Delay after write'` to 100 or more_**
 - [Setup the correct LOF for LNB](https://github.com/Barracuda09/SATPI/wiki/Setup-the-correct-LNB)
***
![image](https://user-images.githubusercontent.com/6542445/111829979-aca42f80-88ed-11eb-9995-f3d1891b9aa1.png)