### Register Custom Stage


* You can check default stage by Dungeons to make example

MythicMobs Kill: [Listener](https://github.com/VoChiDanh/Dungeons/blob/master/src/main/java/net/danh/dungeons/Listeners/MythicMobs/MythicMobsKill.java), [Stage](https://github.com/VoChiDanh/Dungeons/blob/master/src/main/java/net/danh/dungeons/GUI/Stages/MythicKillMobs.java) <br>
Vanilla Kill Mobs: [Listener](https://github.com/VoChiDanh/Dungeons/blob/master/src/main/java/net/danh/dungeons/Listeners/VanillaMobs.java), [Stage](https://github.com/VoChiDanh/Dungeons/blob/master/src/main/java/net/danh/dungeons/GUI/Stages/VanillaKillMobs.java) <br>
Reach Location: [Listener](https://github.com/VoChiDanh/Dungeons/blob/master/src/main/java/net/danh/dungeons/Listeners/ReachLocation.java), [Stage](https://github.com/VoChiDanh/Dungeons/blob/master/src/main/java/net/danh/dungeons/GUI/Stages/ReachLocation.java) <br>

After you complete Stage and Listener then use Method 
```DungeonsAPI.registerStage(YourStage.class);```
in onLoad(); method to register it

If your stage has custom PreStage. Then use method
```DungeonsAPI.addPreStage("your_pre_stage_id");```
in onEnable(); to register PreStage ID