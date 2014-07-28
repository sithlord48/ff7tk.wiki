**Use:** Convert FF7 Game String <-> Regular String<br>
**FF7tk Requirements:** None <br>

Public Members: 
* void [init](#void-init-bool)(bool)
* QString [toPC](#qstring-topc-qbytearray-text)(QByteArray _text_)
* QByteArray [toFF7](#qbytearray-toff7-qstring-string)(QString _string_)

###Member Documentation

####void init (bool) 
if Bool is True ToPC will return Japan Strings.

####QString toPC (QByteArray _text_)
Convert _text_ into QString

####QByteArray toFF7 (QString _string_)
Converty _string_ into FF7Text
