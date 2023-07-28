#** OUTDATED, CONTACT ME ON DISCORD FOR HELP (nickname: komorr)**


# Welcome to the AchievementCore wiki!

## Welcome fellow modder! Do you want your mods to have achievements? Well, you're in the right place.
## So, to set up this mod to have your own achievements, it's quite simple.
First, download the mod itself and add it as a reference in your VisualStudio mod project:

![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/Screenshot_19.png)
![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/Screenshot_38.png)

Adding achievements is quite easy, make sure you have the **Mod_OnMenuLoad** set up.

![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/Screenshot_20.png)

After you do that, navigate to the **Mod_OnMenuLoad** function, and add the following:

![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/achievementcreation.png)

Simple enough, right? Now, it'd be good to trigger your achievement so it's not locked forever. To do that, you have to do this:

![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/triggerachievement.png)

One more thing, if you want your mod to not crash when AchievementCore is not present, you need to do a check before any AchievementCore related stuff.
It's as simple, as this: `if (ModLoader.IsModPresent("AchievementCore") //anything AchievementCore related`
Remember to also put any Achievement variables etc. inside of this condition.

That's pretty much it! For any questions, message me on discord (komorr).