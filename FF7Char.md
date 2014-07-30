**Use:** Data class providing all kinds of info about characters in FF7<br>
**Required Files from FF7tk:** /icons/characters.qrc<br>
**Image(s) Location:**  /icons/characters/<br>

Public Types:

* enum [FF7CharId](#enum-ff7charid)
* enum [FF7CharStatus](#enum-ff7charstatus)
* enum  [CharSpecial](#enum-charspecial)
* struct [Character](#character)
* static const Character [Chars](#chars)[11]
* static [_limitbitarray](#static-const-quint16-_limitbitarray0x07--0134679)[0x07]

Public Members: 

* quint8 [id](#quint8-id-int-who) (int _who_)
* int [statGain](#int-statgain-int-whoint-statint-stat_amoutint-current_lvl-int-next_lvl) (int _who_,int _stat_,int _stat_amout_,int _current_lvl_, int _next_lvl_)
* int [numberOfWeapons](#int-numberofweapons-int-who) (int _who_)
* int [weaponStartingId](#int-weaponstartingid-int-who) (int _who_)
* int [weaponOffset](#int-weaponoffset-int-who) (int _who_)
* QString [defaultName](#qstring-defaultname-int-who) (int _who_)
* QImage [image](#qimage-image-int-who) (int _who_)
* QIcon [icon](#qicon-icon-int-who) (int _who_)
* QPixmap [pixmap](#qpixmap-pixmap-int-who) (int _who_)
* QStringList [limits](#qstringlist-limits-int-who) (int _who_)
* quint32 [totalExpForLevel](#quint32-totalexpforlevel-int-whoint-level) (int _who_,int _level_)
* quint32 [tnlForLevel](#quint32-tnlforlevel-int-whoint-level) (int _who_,int _level_)

Private Members: 

* quint8 [stat_grade](#quint8-stat_grade-int-whoint-stat)(int _who_,int _stat_)
* int [mp_base](int-mp_base-int-whoint-lvl_bracket)(int _who_,int _lvl_bracket_)
* quint8 [mp_gradent](#quint8-mp_gradent-int-whoint-lvl_bracket) (int _who_, int _lvl_bracket_)
* int [hp_base](#int-hp_base-int-whoint-lvl_bracket)(int _who_,int _lvl_bracket_)
* quint8 [hp_gradent](#quint8-hp_gradent-int-whoint-lvl_bracket) (int _who_, int _lvl_bracket_)
* int [luck_base](#int-luck_base-int-whoint-lvl_bracket) (int _who_,int _lvl_bracket_)
* quint8 [luck_gradent](#quint8-luck_gradent-int-whoint-lvl_bracket) (int _who_, int _lvl_bracket_)
* quint8 [stat_base](#quint8-stat_base-int-rankint-lvl_bracket) (int _rank_,int _lvl_bracket_)
* quint8 [stat_gradent](#quint8-stat_gradent-int-rankint-lvl_bracket) (int _rank_,int _lvl_bracket_)

###MEMBER DOCUMENTATION

####enum FF7CharId 
Characters Names To Internal ID Value.
<table>
<tr>  <td>Name</td>  <td>Value</td></tr>
<tr>  <td>Cloud</td>  <td>0</td> </tr>
<tr>  <td>Barret</td>  <td>1</td> </tr>
<tr>  <td>Tifa</td>  <td>2</td> </tr>
<tr>  <td>Aerith</td> <td>3</td> </tr>
<tr>  <td>Red</td> <td>4</td> </tr>
<tr>  <td>Yuffie</td>  <td>5</td> </tr>
<tr>  <td>CaitSith</td>  <td>6</td> </tr>
<tr>  <td>Vincent</td>  <td>7</td> </tr>
<tr>  <td>Cid</td>  <td>8</td> </tr>
<tr>  <td>YoungCloud</td>  <td>9</td> </tr>
<tr>  <td>Sephiroth</td>  <td>10</td></tr>
<tr>  <td>Empty</td>  <td>255</td></tr>
</table>

####enum FF7CharStatus

Characters Status To Internal ID Value.
<table>
<tr>  <td>Name</td>  <td>Value</td></tr>
<tr>  <td>Sadness</td>  <td>16</td></tr>
<tr>  <td>Fury</td>  <td>32</td></tr>
<tr>  <td>BackRow</td>  <td>254</td></tr>
<tr>  <td>FrontRow</td>  <td>255</td></tr>
</table>

#### enum CharSpecial
Char Equptment Empty To Internal ID Value.
<table>
<tr>  <td>Name</td>  <td>Value</td></tr>
<tr>  <td>EmptyArmor</td>  <td>255</td></tr>
<tr>  <td>EmptyAccessory</td>  <td>255</td></tr>
</table>

####Character
DataType for FF7 Character. 

####Chars 
Stock Data for All 11 Characters in the game.

####quint8 id (int _who_)
Return id of Character[_who_]

####int statGain (int _who_,int _stat_,int _stat_amout_,int _current_lvl_, int _next_lvl_)
Return stat points gained  for _who_ depending on the _stat_ , the current _stat_amount_ their _current_lvl_ and the level they are becoming (_next_lvl_). 
_stat_: 0 str, 1 vit, 2 mag, 3 spi, 4 dex, 5 luck,6 hp,7mp

####int numberOfWeapons (int _who_)
Returns number of Weapons _who_ has in game.

####int weaponStartingId (int _who_)
Returns the ItemId for _who_'s first weapon.

####int weaponOffset (int _who_)
Return weapon Offset for _who_'s first weapon.

####QString defaultName (int _who_)
Return translated defalutName for _who_

####QImage image (int _who_)
Return QImage Version of _who_ character picture

####QIcon icon (int _who_)
Return QIcon Version of _who_ character picture

####QPixmap pixmap (int _who_)
Return QPixmap Version of _who_ character picture

####QStringList limits (int _who_)
Return translated QStringList of limits for _who_

####quint32 totalExpForLevel (int _who_,int _level_)
Return the total exp _who_ needs to reach _level_ 

####quint32 tnlForLevel (int _who_,int _level_)
Return the 'to next level' exp _who_ needs to level up from _level_

####quint8 stat_grade (int _who_,int _stat_)
Return the grade _who_ is at _stat_  (used for stat_gain)

####int mp_base (int _who_,int _lvl_bracket_)
Return the base mp _who_ is at _lvl_bracket_  (used for stat_gain)

####quint8 mp_gradent (int _who_, int _lvl_bracket_)
Return gradent of mp gain for _who_ at _lvl_bracket_ (used for stat_gain)

####int hp_base (int _who_,int _lvl_bracket_)
Return the base hp _who_ is at _lvl_bracket_  (used for stat_gain)

####quint8 hp_gradent (int _who_, int _lvl_bracket_)
Return gradent of hp gain for _who_ at _lvl_bracket_ (used for stat_gain)

####int luck_base (int _who_,int _lvl_bracket_)
Return the luck base _who_ is at _lvl_bracket_  (used for stat_gain)

####quint8 luck_gradent (int _who_, int _lvl_bracket_)
Return gradent of luck gain for _who_ at _lvl_bracket_ (used for stat_gain)

####quint8 stat_base (int _rank_,int _lvl_bracket_)
Return stat base for chars of _rank_ for _lvl_bracket_

####quint8 stat_gradent (int _rank_,int _lvl_bracket_)
Return stat gradent for chars of _rank_ for _lvl_bracket_

####static const quint16 _limitbitarray[0x07] = {0,1,3,4,6,7,9}