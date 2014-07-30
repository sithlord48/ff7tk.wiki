**Use:** Data class providing all kinds of info about items in FF7. Converts pc int <-> ff7 item storage<br>
**Required Files from FF7tk:** /icons/items.qrc<br>
**Image(s) Location:**  /icons/items/<br>

Public Types: 
* [enum ItemType](#enum-itemtype) 
* [enum ItemElementalEffect] (#enum-itemelementaleffect)
* [enum ItemStatusEffect] (#enum-itemstatuseffect)
* [enum ItemNames] (#enum-itemnames)

Public Methods: 
* quint16 [itemDecode](#quint16-itemdecode-quint16-itemraw)(quint16 _itemraw_)
* quint16 [itemEncode](#quint16-itemencode-quint16-id-quint8-qty)(quint16 _id_,quint8 _qty_)
* quint16 [itemId](#quint16-itemid-quint16-item) (quint16 _item_)
* quint16 [itemQty](#quint16-itemqty-quint16-item) (quint16 _item_)
* QString [name](#qstring-name-int-id) (int _id_)
* QString [desc](#qstring-desc-int-id) (int _id_)
* qint8 [type](#qint8-type-int-id) (int _id_)
* QIcon [icon](#qicon-icon-int-id) (int _id_)
* QImage [image](#qimage-image-int-id) (int _id_)
* QImage [imageMateriaSlotNoGrowth](#qimage-imagemateriaslotnogrowth-void) (void)
* QString [styleMateriaSlotNoGrowth](#qstring-stylemateriaslotnogrowth-void) (void)
* QImage [imageMateriaSlot](#qimage-imagemateriaslot-void) (void)
* QString [styleMateriaSlot](#qstring-stylemateriaslot-void) (void)
* QImage [imageMateriaLink](#qimage-imagematerialink-void) (void)
* QString [styleMateriaLink](#qstring-stylematerialink-void) (void)
* qint8 [materiaSlots](#qint8-materiaslots-int-id) (int _id_)
* qint8 [linkedSlots](#qint8-linkedslots-int-id) (int _id_)
* qint8 [statHP](#qint8-stathp-int-id) (int _id_)
* qint8 [statMP](#qint8-statmp-int-id) (int _id_)
* qint8 [statSTR](#qint8-statstr-int-id) (int _id_)
* qint8 [statVIT](#qint8-statvit-int-id) (int _id_)
* qint8 [statDEX](#qint8-statdex-int-id) (int _id_)
* qint8 [statLCK](#qint8-statlck-int-id) (int _id_)
* qint8 [statMAG](#qint8-statmag-int-id) (int _id_)
* qint8 [statSPI](#qint8-statspi-int-id) (int _id_)
* qint8 [materiaGrowthRate](#qint8-materiagrowthrate-int-id) (int _id_)
* qint8 [elementRestoration](#qint8-elementrestoration-int-id) (int _id_)
* qint8 [elementFire](#qint8-elementfire-int-id) (int _id_)
* qint8 [elementCold](#qint8-elementcold-int-id) (int _id_)
* qint8 [elementLightning](#qint8-elementlightning-int-id) (int _id_)
* qint8 [elementEarth](#qint8-elementearth-int-id) (int _id_)
* qint8 [elementWind](#qint8-elementwind-int-id) (int _id_)
* qint8 [elementWater](#qint8-elementwater-int-id) (int _id_)
* qint8 [elementGravity](#qint8-elementgravity-int-id) (int _id_)
* qint8 [elementHoly](#qint8-elementholy-int-id) (int _id_)
* qint8 [elementPoison](#qint8-elementpoison-int-id) (int _id_)
* qint8 [elementCut](#qint8-elementcut-int-id) (int _id_)
* qint8 [elementShoot](#qint8-elementshoot-int-id) (int _id_)
* qint8 [elementPunch](#qint8-elementpunch-int-id) (int _id_)
* qint8 [elementHit](#qint8-elementhit-int-id) (int _id_)
* qint8 [statusDeath](#qint8-statusdeath-int-id) (int _id_)
* qint8 [statusSlowNumb](#qint8-statusslownumb-int-id) (int _id_)
* qint8 [statusDeathSentence](#qint8-statusdeathsentence-int-id) (int _id_)
* qint8 [statusParalysis](#qint8-statusparalysis-int-id) (int _id_)
* qint8 [statusPetrify](#qint8-statuspetrify-int-id) (int _id_)
* qint8 [statusSilence](#qint8-statussilence-int-id) (int _id_)
* qint8 [statusSleep](#qint8-statussleep-int-id) (int _id_)
* qint8 [statusConfusion](#qint8-statusconfusion-int-id) (int _id_)
* qint8 [statusBerserk](#qint8-statusberserk-int-id) (int _id_)
* qint8 [statusFrog](#qint8-statusfrog-int-id) (int _id_)
* qint8 [statusMini](#qint8-statusmini-int-id) (int _id_)
* qint8 [statusPoison](#qint8-statuspoison-int-id) (int _id__)
* qint8 [statusFury](#qint8-statusfury-int-id) (int _id_)
* qint8 [statusSadness](#qint8-statussadness-int-id) (int _id_)
* qint8 [statusDarkness](#qint8-statusdarkness-int-id) (int _id_)
* qint8 [statusHaste](#qint8-statushaste-int-id) (int _id_)
* qint8 [statusSlow](#qint8-statusslow-int-id) (int _id_)
* qint8 [statusStop](#qint8-statusstop-int-id) (int _id_)
* qint8 [statusBarrier](#qint8-statusbarrier-int-id) (int _id_)
* qint8 [statusMagicBarrier](#qint8-statusmagicbarrier-int-id) (int _id_)
* qint8 [statusReflect](#qint8-statusreflect-int-id) (int _id_)
* qint8 [statusShield](#qint8-statusshield-int-id) (int _id_)
* qint8 [statusRegen](#qint8-statusregen-int-id) (int _id_)
* qint8 [statusResist](#qint8-statusresist-int-id) (int _id_)



###Member Documentation
####enum ItemType
<table>
<tr><td>Name</td><td>Value</td></tr>
<tr><td>Unknown</td><td>0</td></tr>
<tr><td>Item</td><td>1</td></tr>
<tr><td>Armor</td><td>2</td></tr>
<tr><td>Accessory</td><td>3</td></tr>
<tr><td>WeaponCloud</td><td>4</td></tr>
<tr><td>WeaponBarret</td><td>5</td></tr>
<tr><td>WeaponTifa</td><td>6</td></tr>
<tr><td>WeaponRed</td><td>7</td></tr>
<tr><td>WeaponAerith</td><td>8</td></tr>
<tr><td>WeaponCid</td><td>9</td></tr>
<tr><td>WeaponYuffie</td><td>10</td></tr>
<tr><td>WeaponCait</td><td>11</td></tr>
<tr><td>WeaponVincent</td><td>12</td></tr>
</table>

####enum ItemElementalEffect
<table>
<tr><td>Absorb</td><td>-3</td></tr>
<tr><td>Nullify</td><td>-2</td></tr>
<tr><td>Halve</td><td>-1</td></tr>
<tr><td>NoEffect</td><td>0</td></tr>
<tr><td>Damage</td><td>1</td></tr>
</table>

####enum ItemStatusEffect
<table>
<tr><td>Protect</td><td>-2</td></tr>
<tr><td>Remove</td><td>-1</td></tr>
<tr><td>NoEffect*</td><td>0</td></tr> 
<tr><td>Infilict</td><td>1</td></tr>
<tr><td>SelfCast</td><td>2</td></tr>
</table>
\*NoEffect is part of ItemElementalEffect enum set

####enum ItemNames
<table>
  <tr><td>Name</td><td>Value</td></tr>
  <tr><td>Potion</td><td>0x00</td></tr>
  <tr><td>HiPotion</td><td>0x01</td></tr>
  <tr><td>XPotion</td><td>0x02</td></tr>
  <tr><td>Ether</td><td>0x03</td></tr>
  <tr><td>TurboEther</td><td>0x04</td></tr>
  <tr><td>Elixir</td><td>0x05</td></tr>
  <tr><td>Megalixir</td><td>0x06</td></tr>
  <tr><td>PhoenixDown</td><td>0x07</td></tr>
  <tr><td>Antidote</td><td>0x08</td></tr>
  <tr><td>Soft</td><td>0x09</td></tr>
  <tr><td>MaidensKiss</td><td>0x0A</td></tr>
  <tr><td>Cornucopia</td><td>0x0B</td></tr>
  <tr><td>Echoscreen</td><td>0x0C</td></tr>
  <tr><td>Hyper</td><td>0x0D</td></tr>
  <tr><td>Tranquilizer</td><td>0x0E</td></tr>
  <tr><td>Remedy</td><td>0x0F</td></tr>
  <tr><td>SmokeBomb</td><td>0x10</td></tr>
  <tr><td>SpeedDrink</td><td>0x11</td></tr>
  <tr><td>HeroDrink</td><td>0x12</td></tr>
  <tr><td>Vaccine</td><td>0x13</td></tr>
  <tr><td>Grenade</td><td>0x14</td></tr>
  <tr><td>Shrapnel</td><td>0x15</td></tr>
  <tr><td>RightArm</td><td>0x16</td></tr>
  <tr><td>Hourglass</td><td>0x17</td></tr>
  <tr><td>KissOfDeath</td><td>0x18</td></tr>
  <tr><td>SpiderWeb</td><td>0x19</td></tr>
  <tr><td>DreamPowder</td><td>0x1A</td></tr>
  <tr><td>MuteMask</td><td>0x1B</td></tr>
  <tr><td>WarGong</td><td>0x1C</td></tr>
  <tr><td>Locoweed</td><td>0x1D</td></tr>
  <tr><td>FireFang</td><td>0x1E</td></tr>
  <tr><td>FireVeil</td><td>0x1F</td></tr>
  <tr><td>AntarcticWind</td><td>0x20</td></tr>
  <tr><td>IceCrystal</td><td>0x21</td></tr>
  <tr><td>BoltPlume</td><td>0x22</td></tr>
  <tr><td>SwiftBolt</td><td>0x23</td></tr>
  <tr><td>EarthDrum</td><td>0x24</td></tr>
  <tr><td>EarthMallet</td><td>0x25</td></tr>
  <tr><td>DeadlyWaste</td><td>0x26</td></tr>
  <tr><td>MTentacles</td><td>0x27</td></tr>
  <tr><td>Stardust</td><td>0x28</td></tr>
  <tr><td>VampireFang</td><td>0x29</td></tr>
  <tr><td>GhostHand</td><td>0x2A</td></tr>
  <tr><td>VagyriskClaw</td><td>0x2B</td></tr>
  <tr><td>LightCurtain</td><td>0x2C</td></tr>
  <tr><td>LunarCurtain</td><td>0x2D</td></tr>
  <tr><td>Mirror</td><td>0x2E</td></tr>
  <tr><td>HolyTorch</td><td>0x2F</td></tr>
  <tr><td>BirdWing</td><td>0x30</td></tr>
  <tr><td>DragonScales</td><td>0x31</td></tr>
  <tr><td>Impaler</td><td>0x32</td></tr>
  <tr><td>Shrivel</td><td>0x33</td></tr>
  <tr><td>Eyedrop</td><td>0x34</td></tr>
  <tr><td>Molotov</td><td>0x35</td></tr>
  <tr><td>SMine</td><td>0x36</td></tr>
  <tr><td>EightInchCannon</td><td>0x37</td></tr>
  <tr><td>Graviball</td><td>0x38</td></tr>
  <tr><td>TSBomb</td><td>0x39</td></tr>
  <tr><td>Ink</td><td>0x3A</td></tr>
  <tr><td>Dazers</td><td>0x3B</td></tr>
  <tr><td>DragonFang</td><td>0x3C</td></tr>
  <tr><td>Cauldron</td><td>0x3D</td></tr>
  <tr><td>SylkisGreens</td><td>0x3E</td></tr>
  <tr><td>ReaganGreens</td><td>0x3F</td></tr>
  <tr><td>MimettGreens</td><td>0x40</td></tr>
  <tr><td>CurielGreens</td><td>0x41</td></tr>
  <tr><td>PahsanGreens</td><td>0x42</td></tr>
  <tr><td>TantalGreens</td><td>0x43</td></tr>
  <tr><td>KrakkaGreens</td><td>0x44</td></tr>
  <tr><td>GysahlGreens</td><td>0x45</td></tr>
  <tr><td>Tent</td><td>0x46</td></tr>
  <tr><td>PowerSource</td><td>0x47</td></tr>
  <tr><td>GuardSource</td><td>0x48</td></tr>
  <tr><td>MagicSource</td><td>0x49</td></tr>
  <tr><td>MindSource</td><td>0x4A</td></tr>
  <tr><td>SpeedSource</td><td>0x4B</td></tr>
  <tr><td>LuckSource</td><td>0x4C</td></tr>
  <tr><td>ZeioNut</td><td>0x4D</td></tr>
  <tr><td>CarobNut</td><td>0x4E</td></tr>
  <tr><td>PorovNut</td><td>0x4F</td></tr>
  <tr><td>PramNut</td><td>0x50</td></tr>
  <tr><td>LasanNut</td><td>0x51</td></tr>
  <tr><td>SaharaNut</td><td>0x52</td></tr>
  <tr><td>LuchileNut</td><td>0x53</td></tr>
  <tr><td>PepioNut</td><td>0x54</td></tr>
  <tr><td>Battery</td><td>0x55</td></tr>
  <tr><td>Tissue</td><td>0x56</td></tr>
  <tr><td>Omnislash</td><td>0x57</td></tr>
  <tr><td>Catastrophe</td><td>0x58</td></tr>
  <tr><td>FinalHeaven</td><td>0x59</td></tr>
  <tr><td>GreatGospel</td><td>0x5A</td></tr>
  <tr><td>CosmoMemory</td><td>0x5B</td></tr>
  <tr><td>AllCreation</td><td>0x5C</td></tr>
  <tr><td>Chaos</td><td>0x5D</td></tr>
  <tr><td>Highwind</td><td>0x5E</td></tr>
  <tr><td>_135thSoldier</td><td>0x5F</td></tr>
  <tr><td>SuperSweeper</td><td>0x60</td></tr>
  <tr><td>MasamuneBlade</td><td>0x61</td></tr>
  <tr><td>SaveCrystal</td><td>0x62</td></tr>
  <tr><td>CombatDiary</td><td>0x63</td></tr>
  <tr><td>Autograph</td><td>0x64</td></tr>
  <tr><td>Gambler</td><td>0x65</td></tr>
  <tr><td>DesertRose</td><td>0x66</td></tr>
  <tr><td>EarthHarp</td><td>0x67</td></tr>
  <tr><td>GuideBook</td><td>0x68</td></tr>
  <tr><td>BusterSword</td><td>0x80</td></tr>
  <tr><td>MythrilSaber</td><td>0x81</td></tr>
  <tr><td>Hardedge</td><td>0x82</td></tr>
  <tr><td>BytterflyEdge</td><td>0x83</td></tr>
  <tr><td>EnhanceSword</td><td>0x84</td></tr>
  <tr><td>Organics</td><td>0x85</td></tr>
  <tr><td>CrystalSword</td><td>0x86</td></tr>
  <tr><td>ForceStealer</td><td>0x87</td></tr>
  <tr><td>RuneBlade</td><td>0x88</td></tr>
  <tr><td>Murasame</td><td>0x89</td></tr>
  <tr><td>NailBat</td><td>0x8A</td></tr>
  <tr><td>Yoshiyuki</td><td>0x8B</td></tr>
  <tr><td>Apocalypse</td><td>0x8C</td></tr>
  <tr><td>HeavensCloud</td><td>0x8D</td></tr>
  <tr><td>Ragnarok</td><td>0x8E</td></tr>
  <tr><td>UltimaWeapon</td><td>0x8F</td></tr>
  <tr><td>LeatherGlove</td><td>0x90</td></tr>
  <tr><td>MetalKnuckle</td><td>0x91</td></tr>
  <tr><td>MythrilClaw</td><td>0x92</td></tr>
  <tr><td>GrandGlove</td><td>0x93</td></tr>
  <tr><td>TigerFang</td><td>0x94</td></tr>
  <tr><td>DiamondKnuckle</td><td>0x95</td></tr>
  <tr><td>DragonClaw</td><td>0x96</td></tr>
  <tr><td>CrystalGlove</td><td>0x97</td></tr>
  <tr><td>MotorDrive</td><td>0x98</td></tr>
  <tr><td>PlatinumFist</td><td>0x99</td></tr>
  <tr><td>KaiserKnuckle</td><td>0x9A</td></tr>
  <tr><td>WorkGlove</td><td>0x9B</td></tr>
  <tr><td>Powersoul</td><td>0x9C</td></tr>
  <tr><td>MasterFist</td><td>0x9D</td></tr>
  <tr><td>GodsHand</td><td>0x9E</td></tr>
  <tr><td>PremiumHeart</td><td>0x9F</td></tr>
  <tr><td>GatlingGun</td><td>0xA0</td></tr>
  <tr><td>AssaultGun</td><td>0xA1</td></tr>
  <tr><td>CannonBall</td><td>0xA2</td></tr>
  <tr><td>AtomicScissors</td><td>0xA3</td></tr>
  <tr><td>HeavyVulcan</td><td>0xA4</td></tr>
  <tr><td>Chainsaw</td><td>0xA5</td></tr>
  <tr><td>Microlaser</td><td>0xA6</td></tr>
  <tr><td>AMCannon</td><td>0xA7</td></tr>
  <tr><td>WMachineGun</td><td>0xA8</td></tr>
  <tr><td>DrillArm</td><td>0xA9</td></tr>
  <tr><td>SolidBazooka</td><td>0xAA</td></tr>
  <tr><td>RocketPunch</td><td>0xAB</td></tr>
  <tr><td>EnemyLauncher</td><td>0xAC</td></tr>
  <tr><td>PileBanger</td><td>0xAD</td></tr>
  <tr><td>MaxRay</td><td>0xAE</td></tr>
  <tr><td>MissingScore</td><td>0xAF</td></tr>
  <tr><td>MythrilClip</td><td>0xB0</td></tr>
  <tr><td>DiamondPin</td><td>0xB1</td></tr>
  <tr><td>SilverBarette</td><td>0xB2</td></tr>
  <tr><td>GoldBarette</td><td>0xB3</td></tr>
  <tr><td>AdamanClip</td><td>0xB4</td></tr>
  <tr><td>CrystalComb</td><td>0xB5</td></tr>
  <tr><td>MagicComb</td><td>0xB6</td></tr>
  <tr><td>PlusBarette</td><td>0xB7</td></tr>
  <tr><td>Centclip</td><td>0xB8</td></tr>
  <tr><td>Hairpin</td><td>0xB9</td></tr>
  <tr><td>SeraphComb</td><td>0xBA</td></tr>
  <tr><td>BehemothHorn</td><td>0xBB</td></tr>
  <tr><td>SpringGunClip</td><td>0xBC</td></tr>
  <tr><td>LimitedMoon</td><td>0xBD</td></tr>
  <tr><td>GuardStick</td><td>0xBE</td></tr>
  <tr><td>MythrilRod</td><td>0xBF</td></tr>
  <tr><td>FullMetalStaff</td><td>0xC0</td></tr>
  <tr><td>StrikingStaff</td><td>0xC1</td></tr>
  <tr><td>PrismStaff</td><td>0xC2</td></tr>
  <tr><td>AuroraRod</td><td>0xC3</td></tr>
  <tr><td>WizardStaff</td><td>0xC4</td></tr>
  <tr><td>WizerStaff</td><td>0xC5</td></tr>
  <tr><td>FairyTale</td><td>0xC6</td></tr>
  <tr><td>Umbrella</td><td>0xC7</td></tr>
  <tr><td>PrincessGuard</td><td>0xC8</td></tr>
  <tr><td>Spear</td><td>0xC9</td></tr>
  <tr><td>SlashLance</td><td>0xCA</td></tr>
  <tr><td>Trident</td><td>0xCB</td></tr>
  <tr><td>MastAx</td><td>0xCC</td></tr>
  <tr><td>Partisan</td><td>0xCD</td></tr>
  <tr><td>ViperHalberd</td><td>0xCE</td></tr>
  <tr><td>Javelin</td><td>0xCF</td></tr>
  <tr><td>GrowLance</td><td>0xD0</td></tr>
  <tr><td>Mop</td><td>0xD1</td></tr>
  <tr><td>DragoonLance</td><td>0xD2</td></tr>
  <tr><td>Scimitar</td><td>0xD3</td></tr>
  <tr><td>Flayer</td><td>0xD4</td></tr>
  <tr><td>SpiritLance</td><td>0xD5</td></tr>
  <tr><td>VenusGospel</td><td>0xD6</td></tr>
  <tr><td>FourPointShuriken</td><td>0xD7</td></tr>
  <tr><td>Boomerang</td><td>0xD8</td></tr>
  <tr><td>Pinwheel</td><td>0xD9</td></tr>
  <tr><td>RazorRing</td><td>0xDA</td></tr>
  <tr><td>Hawkeye</td><td>0xDB</td></tr>
  <tr><td>CrystalCross</td><td>0xDC</td></tr>
  <tr><td>WindSlash</td><td>0xDD</td></tr>
  <tr><td>TwinViper</td><td>0xDE</td></tr>
  <tr><td>SpiralShuriken</td><td>0xDF</td></tr>
  <tr><td>Superball</td><td>0xE0</td></tr>
  <tr><td>MagicShuriken</td><td>0xE1</td></tr>
  <tr><td>RisingSun</td><td>0xE2</td></tr>
  <tr><td>Oritsuru</td><td>0xE3</td></tr>
  <tr><td>Conformer</td><td>0xE4</td></tr>
  <tr><td>YellowMphone</td><td>0xE5</td></tr>
  <tr><td>GreenMphone</td><td>0xE6</td></tr>
  <tr><td>BlueMphone</td><td>0xE7</td></tr>
  <tr><td>RedMphone</td><td>0xE8</td></tr>
  <tr><td>CrystalMphone</td><td>0xE9</td></tr>
  <tr><td>WhiteMphone</td><td>0xEA</td></tr>
  <tr><td>BlackMphone</td><td>0xEB</td></tr>
  <tr><td>SilverMphone</td><td>0xEC</td></tr>
  <tr><td>TrumpetShell</td><td>0xED</td></tr>
  <tr><td>GoldMphone</td><td>0xEE</td></tr>
  <tr><td>BattleTrumpet</td><td>0xEF</td></tr>
  <tr><td>StarlightPhone</td><td>0xF0</td></tr>
  <tr><td>HpShout</td><td>0xF1</td></tr>
  <tr><td>Quicksilver</td><td>0xF2</td></tr>
  <tr><td>Shotgun</td><td>0xF3</td></tr>
  <tr><td>Shortbarrel</td><td>0xF4</td></tr>
  <tr><td>Lariat</td><td>0xF5</td></tr>
  <tr><td>Winchester</td><td>0xF6</td></tr>
  <tr><td>Peacemaker</td><td>0xF7</td></tr>
  <tr><td>Buntline</td><td>0xF8</td></tr>
  <tr><td>LongBarrelR</td><td>0xF9</td></tr>
  <tr><td>SilverRifle</td><td>0xFA</td></tr>
  <tr><td>SniperCR</td><td>0xFB</td></tr>
  <tr><td>SupershotST</td><td>0xFC</td></tr>
  <tr><td>Outsider</td><td>0xFD</td></tr>
  <tr><td>DeathPenalty</td><td>0xFE</td></tr>
  <tr><td>Masamune</td><td>0xFF</td></tr>
  <tr><td>BronzeBangle</td><td>0x100</td></tr>
  <tr><td>IronBangle</td><td>0x101</td></tr>
  <tr><td>TitanBangle</td><td>0x102</td></tr>
  <tr><td>MythrilArmlet</td><td>0x103</td></tr>
  <tr><td>CarbonBangle</td><td>0x104</td></tr>
  <tr><td>SilverArmlet</td><td>0x105</td></tr>
  <tr><td>GoldArmlet</td><td>0x106</td></tr>
  <tr><td>DiamondBangle</td><td>0x107</td></tr>
  <tr><td>CrystalBangle</td><td>0x108</td></tr>
  <tr><td>PlatinumBangle</td><td>0x109</td></tr>
  <tr><td>RuneArmlet</td><td>0x10A</td></tr>
  <tr><td>Edincoat</td><td>0x10B</td></tr>
  <tr><td>WizardBracelet</td><td>0x10C</td></tr>
  <tr><td>AdamanBangle</td><td>0x10D</td></tr>
  <tr><td>GigasArmlet</td><td>0x10E</td></tr>
  <tr><td>ImperialGuard</td><td>0x10F</td></tr>
  <tr><td>AegisArmlet</td><td>0x110</td></tr>
  <tr><td>FourthBracelet</td><td>0x111</td></tr>
  <tr><td>WarriorBangle</td><td>0x112</td></tr>
  <tr><td>ShinraBeta</td><td>0x113</td></tr>
  <tr><td>ShinraAlpha</td><td>0x114</td></tr>
  <tr><td>FourSlots</td><td>0x115</td></tr>
  <tr><td>FireArmlet</td><td>0x116</td></tr>
  <tr><td>AuroraArmlet</td><td>0x117</td></tr>
  <tr><td>BoltArmlet</td><td>0x118</td></tr>
  <tr><td>DragonArmlet</td><td>0x119</td></tr>
  <tr><td>MinervaBand</td><td>0x11A</td></tr>
  <tr><td>EscortGuard</td><td>0x11B</td></tr>
  <tr><td>Mystile</td><td>0x11C</td></tr>
  <tr><td>Ziedrich</td><td>0x11D</td></tr>
  <tr><td>PreciousWatch</td><td>0x11E</td></tr>
  <tr><td>Chocobracelet</td><td>0x11F</td></tr>
  <tr><td>PowerWrist</td><td>0x120</td></tr>
  <tr><td>ProtectVest</td><td>0x121</td></tr>
  <tr><td>Earring</td><td>0x122</td></tr>
  <tr><td>Talisman</td><td>0x123</td></tr>
  <tr><td>ChocoFeather</td><td>0x124</td></tr>
  <tr><td>Amulet</td><td>0x125</td></tr>
  <tr><td>ChampionBelt</td><td>0x126</td></tr>
  <tr><td>PoisonRing</td><td>0x127</td></tr>
  <tr><td>ToughRing</td><td>0x128</td></tr>
  <tr><td>Circlet</td><td>0x129</td></tr>
  <tr><td>StarPendant</td><td>0x12A</td></tr>
  <tr><td>SilverGlasses</td><td>0x12B</td></tr>
  <tr><td>Headband</td><td>0x12C</td></tr>
  <tr><td>FairyRing</td><td>0x12D</td></tr>
  <tr><td>JemRing</td><td>0x12E</td></tr>
  <tr><td>WhiteCape</td><td>0x12F</td></tr>
  <tr><td>SprintShoes</td><td>0x130</td></tr>
  <tr><td>PeaceRing</td><td>0x131</td></tr>
  <tr><td>Ribbon</td><td>0x132</td></tr>
  <tr><td>FireRing</td><td>0x133</td></tr>
  <tr><td>IceRing</td><td>0x134</td></tr>
  <tr><td>BoltRing</td><td>0x135</td></tr>
  <tr><td>TetraElemental</td><td>0x136</td></tr>
  <tr><td>SafetyBit</td><td>0x137</td></tr>
  <tr><td>FuryRing</td><td>0x138</td></tr>
  <tr><td>CurseRing</td><td>0x139</td></tr>
  <tr><td>ProtectRing</td><td>0x13A</td></tr>
  <tr><td>CatsBell</td><td>0x13B</td></tr>
  <tr><td>ReflectRing</td><td>0x13C</td></tr>
  <tr><td>WaterRing</td><td>0x13D</td></tr>
  <tr><td>SneakGlove</td><td>0x13E</td></tr>
  <tr><td>HypnoCrown</td><td>0x13F</td></tr>
  <tr><td>EmptyItem</td><td>0x1FF</td></tr>
  <tr><td>EmptyItemData</td><td>0xFFFF</td></tr>
</table>

####quint16 itemDecode (quint16 _itemraw_)
Decode raw FF7 item into usable quint checking for endianness

####quint16 itemEncode (quint16 _id_,quint8 _qty_)
Encode _qty_ of item _id_ into ff7 format.

####quint16 itemId (quint16 item)
Return ID of _item_ (_item_ can be raw ff7 item) 

####quint16 itemQty (quint16 item)
Return Qty of _item_ (_item_ can be raw ff7 item)

####QString name (int _id_)
Return translated Name of item _id_

####QString desc (int _id_)
Return translated description string of item _id_

####qint8 type (int _id_)
Return Type (see ItemType) of item _id_

####QIcon icon (int _id_)
Return QIcon for item _id_ (type dependent)

####QImage image (int _id_)
Return QImage for item _id_ (type dependent)

####QImage imageMateriaSlotNoGrowth (void)
Return QImage for materia Slot when ap=0x

####QString styleMateriaSlotNoGrowth (void)
Return QStyle for materia Slot when ap=0x (QPushButton only)

####QImage imageMateriaSlot (void)
Return QImage for materia Slot when ap!=0x

####QString styleMateriaSlot (void)
Return QImage for materia Slot when ap!=0x (QPushButton only)

####QImage imageMateriaLink (void)
Return QImage for materia link

####QString styleMateriaLink (void)
Return QStyle for materia link (QLabel only)

####qint8 materiaSlots (int _id_)
Return number of materia slots in item _id_

####qint8 linkedSlots (int _id_)
Return number of links in item _id_

####qint8 statHP (int _id_)
Return stat changes to hp caused by item _id_

####qint8 statMP (int _id_)
Return stat changes to mp caused by item _id_

####qint8 statSTR (int _id_)
Return stat changes to strength caused by item _id_

####qint8 statVIT (int _id_)
Return stat changes to vitality caused by item _id_

####qint8 statDEX (int _id_)
Return stat changes to dexterity caused by item _id_

####qint8 statLCK (int _id_)
Return stat changes to luck caused by item _id_

####qint8 statMAG (int _id_)
Return stat changes to magic caused by item _id_

####qint8 statSPI (int _id_)
Return stat changes to spirt caused by item _id_

####qint8 materiaGrowthRate (int _id_)
Return Growth Rate of Materia if item _id_

####qint8 elementRestoration (int _id_)
Return element effect of restoration for item _id_

####qint8 elementFire (int _id_)
Return element effect of fire for item _id_

####qint8 elementCold (int _id_)
Return element effect of cold for item _id_

####qint8 elementLightning (int _id_)
Return element effect of lightning for item _id_

####qint8 elementEarth (int _id_)
Return element effect of earth for item _id_

####qint8 elementWind (int _id_)
Return element effect of wind for item _id_

####qint8 elementWater (int _id_)
Return element effect of water for item _id_

####qint8 elementGravity (int _id_)
Return element effect of gravity for item _id_

####qint8 elementHoly (int _id_)
Return element effect of holy for item _id_

####qint8 elementPoison (int _id_)
Return element effect of poison for item _id_

####qint8 elementCut (int _id_)
Return element effect of cut for item _id_

####qint8 elementShoot (int _id_)
Return element effect of shoot for item _id_

####qint8 elementPunch (int _id_)
Return element effect of punch for item _id_

####qint8 elementHit (int _id_)
Return element effect of hit for item _id_

####qint8 statusDeath (int _id_)
Return status effect of Death for item _id_

####qint8 statusSlowNumb (int _id_)
Return status effect of SlowNumb for item _id_

####qint8 statusDeathSentence (int _id_)
Return status effect of DeathSentence for item _id_

####qint8 statusParalysis (int _id_)
Return status effect of Paralysis for item _id_

####qint8 statusPetrify (int _id_)
Return status effect of Petrify for item _id_

####qint8 statusSilence (int _id_)
Return status effect of Silence for item _id_

####qint8 statusSleep (int _id_)
Return status effect of Sleep for item _id_

####qint8 statusConfusion (int _id_)
Return status effect of Confusion for item _id_

####qint8 statusBerserk (int _id_)
Return status effect of Berserk for item _id_

####qint8 statusFrog (int _id_)
Return status effect of Frog for item _id_

####qint8 statusMini (int _id_)
Return status effect of Mini for item _id_

####qint8 statusPoison (int _id__)
Return status effect of Poison for item _id_

####qint8 statusFury (int _id_)
Return status effect of Fury for item _id_

####qint8 statusSadness (int _id_)
Return status effect of Sadness for item _id_

####qint8 statusDarkness (int _id_)
Return status effect of Darkness for item _id_

####qint8 statusHaste (int _id_)
Return status effect of Haste for item _id_

####qint8 statusSlow (int _id_)
Return status effect of Slow for item _id_

####qint8 statusStop (int _id_)
Return status effect of Stop for item _id_

####qint8 statusBarrier (int _id_)
Return status effect of Barrier for item _id_

####qint8 statusMagicBarrier (int _id_)
Return status effect of Magic Barrier for item _id_

####qint8 statusReflect (int _id_)
Return status effect of Reflect for item _id_

####qint8 statusShield (int _id_)
Return status effect of Shiled for item _id_

####qint8 statusRegen (int _id_)
Return status effect of Regen for item _id_

####qint8 statusResist (int _id_)
Return status effect of Resist for item _id_



