**Use:** For editing the achievements file found with the 2012 Square and 2013 Steam re-releases.<br>
**Required Files from FF7tk:** NONE.<br>
**Data File Notes:** achievements.dat is a 8 Bytes file that holds the status of the games 35 achievements.<br>

Public Members:
* bool achievementUnlocked (int bit)  - returns TRUE if achievement at bit has been unlocked.
* void setAchievementUnlocked (int bit, bool unlocked) - set bit to unlocked .
* bool openFile(QString fileName) - attempt to open the file <fileName> return TRUE if successful. 
* bool saveFile(QString fileName) - attempt to save the file <fileName> return TRUE if successful. 
* QString name (int bit) - return Translated name for Achievement that bit represents.

Private Members:
* QByteArray Achievements - copy of opened file; initilized to 8bytes of 0x00.