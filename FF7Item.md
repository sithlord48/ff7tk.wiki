**Use:** Data class providing all kinds of info about items in FF7<br>
**Required Files from FF7tk:** /icons/items.qrc<br>
**Image(s) Location:**  /icons/items/<br>

Public Types: 
* [enum ItemType](#enum-itemtype) 
* [enum ItemElementalEffect] (#enum-itemelementaleffect)
* [enum ItemStatusEffect] (#enum-itemstatuseffect)
    {
        Protect =-2,
        Remove=-1,
         //NoEffect=0, // declared above
        Infilict=0x01,
        SelfCast=0x02
    };
    enum ItemNames
    {
        Potion=0x00,HiPotion=0x01,XPotion=0x02,Ether=0x03,TurboEther=0x04,Elixir=0x05,Megalixir=0x06,PhoenixDown=0x07,Antidote=0x08,Soft=0x09,MaidensKiss=0x0A,Cornucopia=0x0B,Echoscreen=0x0C,Hyper=0x0D,Tranquilizer=0x0E,Remedy=0x0F,
        SmokeBomb=0x10,SpeedDrink=0x11,HeroDrink=0x12,Vaccine=0x13,Grenade=0x14,Shrapnel=0x15,RightArm=0x16,Hourglass=0x17,KissOfDeath=0x18,SpiderWeb=0x19,DreamPowder=0x1A,MuteMask=0x1B,WarGong=0x1C,Locoweed=0x1D,FireFang=0x1E,FireVeil=0x1F,
        AntarcticWind=0x20,IceCrystal=0x21,BoltPlume=0x22,SwiftBolt=0x23,EarthDrum=0x24,EarthMallet=0x25,DeadlyWaste=0x26,MTentacles=0x27,Stardust=0x28,VampireFang=0x29,GhostHand=0x2A,VagyriskClaw=0x2B,LightCurtain=0x2C,LunarCurtain=0x2D,Mirror=0x2E,HolyTorch=0x2F,
        BirdWing=0x30,DragonScales=0x31,Impaler=0x32,Shrivel=0x33,Eyedrop=0x34,Molotov=0x35,SMine=0x36,EightInchCannon=0x37,Graviball=0x38,TSBomb=0x39,Ink=0x3A,Dazers=0x3B,DragonFang=0x3C,Cauldron=0x3D,SylkisGreens=0x3E,ReaganGreens=0x3F,
        MimettGreens=0x40,CurielGreens=0x41,PahsanGreens=0x42,TantalGreens=0x43,KrakkaGreens=0x44,GysahlGreens=0x45,Tent=0x46,PowerSource=0x47,GuardSource=0x48,MagicSource=0x49,MindSource=0x4A,SpeedSource=0x4B,LuckSource=0x4C,ZeioNut=0x4D,CarobNut=0x4E,PorovNut=0x4F,
        PramNut=0x50,LasanNut=0x51,SaharaNut=0x52,LuchileNut=0x53,PepioNut=0x54,Battery=0x55,Tissue=0x56,Omnislash=0x57,Catastrophe=0x58,FinalHeaven=0x59,GreatGospel=0x5A,CosmoMemory=0x5B,AllCreation=0x5C,Chaos=0x5D,Highwind=0x5E,_135thSoldier=0x5F,
        SuperSweeper=0x60,MasamuneBlade=0x61,SaveCrystal=0x62,CombatDiary=0x63,Autograph=0x64,Gambler=0x65,DesertRose=0x66,EarthHarp=0x67,GuideBook=0x68,
        BusterSword=0x80,MythrilSaber=0x81,Hardedge=0x82,BytterflyEdge=0x83,EnhanceSword=0x84,Organics=0x85,CrystalSword=0x86,ForceStealer=0x87,RuneBlade=0x88,Murasame=0x89,NailBat=0x8A,Yoshiyuki=0x8B,Apocalypse=0x8C,HeavensCloud=0x8D,Ragnarok=0x8E,UltimaWeapon=0x8F,
        LeatherGlove=0x90,MetalKnuckle=0x91,MythrilClaw=0x92,GrandGlove=0x93,TigerFang=0x94,DiamondKnuckle=0x95,DragonClaw=0x96,CrystalGlove=0x97,MotorDrive=0x98,PlatinumFist=0x99,KaiserKnuckle=0x9A,WorkGlove=0x9B,Powersoul=0x9C,MasterFist=0x9D,GodsHand=0x9E,PremiumHeart=0x9F,
        GatlingGun=0xA0,AssaultGun=0xA1,CannonBall=0xA2,AtomicScissors=0xA3,HeavyVulcan=0xA4,Chainsaw=0xA5,Microlaser=0xA6,AMCannon=0xA7,WMachineGun=0xA8,DrillArm=0xA9,SolidBazooka=0xAA,RocketPunch=0xAB,EnemyLauncher=0xAC,PileBanger=0xAD,MaxRay=0xAE,MissingScore=0xAF,
        MythrilClip=0xB0,DiamondPin=0xB1,SilverBarette=0xB2,GoldBarette=0xB3,AdamanClip=0xB4,CrystalComb=0xB5,MagicComb=0xB6,PlusBarette=0xB7,Centclip=0xB8,Hairpin=0xB9,SeraphComb=0xBA,BehemothHorn=0xBB,SpringGunClip=0xBC,LimitedMoon=0xBD,
        GuardStick=0xBE,MythrilRod=0xBF,FullMetalStaff=0xC0,StrikingStaff=0xC1,PrismStaff=0xC2,AuroraRod=0xC3,WizardStaff=0xC4,WizerStaff=0xC5,FairyTale=0xC6,Umbrella=0xC7,PrincessGuard=0xC8,
        Spear=0xC9,SlashLance=0xCA,Trident=0xCB,MastAx=0xCC,Partisan=0xCD,ViperHalberd=0xCE,Javelin=0xCF,GrowLance=0xD0,Mop=0xD1,DragoonLance=0xD2,Scimitar=0xD3,Flayer=0xD4,SpiritLance=0xD5,VenusGospel=0xD6,
        FourPointShuriken=0xD7,Boomerang=0xD8,Pinwheel=0xD9,RazorRing=0xDA,Hawkeye=0xDB,CrystalCross=0xDC,WindSlash=0xDD,TwinViper=0xDE,SpiralShuriken=0xDF,Superball=0xE0,MagicShuriken=0xE1,RisingSun=0xE2,Oritsuru=0xE3,Conformer=0xE4,
        YellowMphone=0xE5,GreenMphone=0xE6,BlueMphone=0xE7,RedMphone=0xE8,CrystalMphone=0xE9,WhiteMphone=0xEA,BlackMphone=0xEB,SilverMphone=0xEC,TrumpetShell=0xED,GoldMphone=0xEE,BattleTrumpet=0xEF,StarlightPhone=0xF0,HpShout=0xF1,
        Quicksilver=0xF2,Shotgun=0xF3,Shortbarrel=0xF4,Lariat=0xF5,Winchester=0xF6,Peacemaker=0xF7,Buntline=0xF8,LongBarrelR=0xF9,SilverRifle=0xFA,SniperCR=0xFB,SupershotST=0xFC,Outsider=0xFD,DeathPenalty=0xFE,Masamune=0xFF,
        BronzeBangle=0x100,IronBangle=0x101,TitanBangle=0x102,MythrilArmlet=0x103,CarbonBangle=0x104,SilverArmlet=0x105,GoldArmlet=0x106,DiamondBangle=0x107,CrystalBangle=0x108,PlatinumBangle=0x109,RuneArmlet=0x10A,Edincoat=0x10B,WizardBracelet=0x10C,AdamanBangle=0x10D,GigasArmlet=0x10E,ImperialGuard=0x10F,
        AegisArmlet=0x110,FourthBracelet=0x111,WarriorBangle=0x112,ShinraBeta=0x113,ShinraAlpha=0x114,FourSlots=0x115,FireArmlet=0x116,AuroraArmlet=0x117,BoltArmlet=0x118,DragonArmlet=0x119,MinervaBand=0x11A,EscortGuard=0x11B,Mystile=0x11C,Ziedrich=0x11D,PreciousWatch=0x11E,Chocobracelet=0x11F,
        PowerWrist=0x120,ProtectVest=0x121,Earring=0x122,Talisman=0x123,ChocoFeather=0x124,Amulet=0x125,ChampionBelt=0x126,PoisonRing=0x127,ToughRing=0x128,Circlet=0x129, StarPendant=0x12A,SilverGlasses=0x12B,Headband=0x12C,FairyRing=0x12D,JemRing=0x12E,WhiteCape=0x12F,
        SprintShoes=0x130,PeaceRing=0x131,Ribbon=0x132,FireRing=0x133,IceRing=0x134,BoltRing=0x135,TetraElemental=0x136,SafetyBit=0x137,FuryRing=0x138,CurseRing=0x139,ProtectRing=0x13A,CatsBell=0x13B,ReflectRing=0x13C,WaterRing=0x13D,SneakGlove=0x13E,HypnoCrown=0x13F,
        EmptyItem=0x1FF,EmptyItemData=0xFFFF
* Item Items[320]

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