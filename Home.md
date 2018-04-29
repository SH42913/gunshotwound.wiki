# GunShot Wound

This mod is based on the SOB's idea and inspired by his mod Extreme Difficulty Health Realism. 
But it's fully my mod, from the SOB's mod i used only idea and some text-strings. 
Also i used mechanics(not code) from Paramedics Heal Player by ianw240.

## Description 
My script has wounding and bleeding system that totally changes gameplay and make it more realistic and hardcore.
My mod totaly reworks health and armor system, other mods that change this is uncompatible with my mod.
After the player is damaged, script identifies what body part damaged and what weapon made it happen. After this random select type of damage. 
Different types of damage lead to different bleeding and wounds. For example, bullet can fly through you and leave superficial damage and some bleeding, but also bullet can punctured lung and it will be a deadly wound. 
Damaged legs make you slow, and damaged arms make you hard to aim, damaged nerves make it both. 

My script has 5 states of wounds and bleeding: 
- None 
- Light 
- Medium 
- Heavy 
- Deadly 

Light and middle wounds almost doesn't affect to gameplay. 
With heavy wounds you got variable effects and slowly animation, also you can't sprint anymore. 
Deadly wounds start death-timer, you move very slowly and if you will not get an aid-kit you will die. In config you can turn on/off slowmotion on deadly wounds. 

Bleeding injuries of varying severity differ only how many health you loose. It doesn't change animation or something else. 
Wounds and bleeding injuries can be healed by itself after some time, except deadly wounds and deadly bleeding. 
Script's working with any damage. So simply сar accident can kill you like in IRL.


## Additional Features 
### Hit-based system 
Damages depend on what body part was damaged. Headshots almost always are deadly, armor can save your body, but not extremities. 

### Ambulance 
If you are wounded, you can try to call 911 or find medics to heal. You must to stay close near medic for healing. When medics close to you on 2 metres, you will increase your health and speeding up healing your wounds and injuries, but deadly wounds or damaged nerves/legs/arms you can heal only with aid-kits or death. 

### Motorbike Helmets 
Helmets can save your head from impacts or small-caliber weapons with 50% chance. 
You can get helmet for $30 with helmet-hotkey, by default J. 

### Wounded Peds 
In config you can find option that let script influence on surrounded peds. With this option you don't need realistic weapon damage anymore, but if you want to get more damage to your weapon, you can find damage-multiplier in config. 
Peds can bleeding now and they decrease movement speed, animation and accuracy after wounds. 
But use infuence on surrounded peds carefully, it can strike on your perfomance and possibly can create troubles in mission, when you have friendly ped!
If you got FPS drop, try to reduce working range. You can turn on this feature in WoundedPedsEnabled-option,

## For Other Modders 
If you want to create new variations of Enhanced Ped,
you must create implementations for two interfaces:
- **IEnhancedPed**

![](https://puu.sh/AcJBx/cf3ce192c9.png)

It will be connected to ped(including player's ped) and can update state every tick.



- **IEnchancedPedFactory**

![](https://puu.sh/AcJER/dbc6a9aee4.png)

It will create instance of your Enhanced Ped from PedConfig.



After you need **add your factory to LoadFactories** method

![](https://puu.sh/AcKAX/fe0b11cb5e.png)

You can see it on TestPeds-example.

## Default Hotkeys 
K - Heal Yourself 
J - Get/Remove Helmet 
Multiply(*) on NumPad - On/Off Subtitles Status(like on 2 screenshot) 
Divide(/) on NumPad - Check yourself. Generate notifications about wounds state.

## How to install 
1) Install ScriptHookVDotNet & ScriptHookV 
2) Download and unpack archive 
3) Set xml-config as what you want 
4) Place "GunshotWound.dll" and "GunshotWoundConfig.xml" inside a folder named "scripts" in your main GTA V directory 
5) Launch GTAV and try not to die quickly