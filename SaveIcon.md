**Use:** Decode Psx Save Icon  (Raw data <-> Pixmap) <br>
**Requirements From FF7tk:** NONE<br>

Public Members: 
* [SaveIcon](#saveicon) ()
* [SaveIcon](#saveicon-qbytearray-data-quint8-nbframes)(QByteArray _data_, quint8 _nbFrames_)
* void [setAll](#void-setall-qbytearray-data-quint8-nbFrames) (QByteArray _data_, quint8 _nbFrame_)
* QByteArray [sauver](#qbytearray-sauver) ()
* QPixmap [icon](#qpixmap-icon-bool-chocobo_world_icon) (bool chocobo_world_icon)

###Member Documentation

####SaveIcon
Creates an empty saveicon 

####SaveIcon (QByteArray _data_, quint8 _nbFrames_)
Creates a SaveIcon with _data_ with _nbFrames_ (number of frames min 1 max 3 default:1)

####void setAll (QByteArray _data_, quint8 _nbFrame_)
Set _data_ for SaveIcon , _nbFrames_ (number of frames min1 max 3 default:1)

####QByteArray sauver ()
Return raw data for SaveIcon

####QPixmap icon (bool _chocobo_world_icon_)
Return a QPixmap of SaveIcon set _chocobo_world_icon_ true if save icon from chocobo world (defalut: false)

