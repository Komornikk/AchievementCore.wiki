# Welcome to the AchievementCore wiki!

## Welcome fellow modder! Do you want your mods to have achievements? Well, you're in the right place.
## So, to set up this mod to have your own achievements, it's quite simple.
First, download the mod itself and add it as a reference in your VisualStudio mod project:

![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/Screenshot_19.png)
![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/Screenshot_18.png)

Now, add `using AchievementCore;` on the top of your Mod class:



Adding achievements is quite easy, make sure you have the **Mod_OnMenuLoad** set up.

![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/Screenshot_20.png)

After you do that, navigate to the **Mod_OnMenuLoad** function, and add the following:

![image](https://github.com/Komornikk/AchievementCore/blob/master/wiki_images/Screenshot_21.png)

It doesn't have to be so spaced out, I did that for tutorial purposes. Also, you can just create a function and call it **Mod_OnMenuLoad**, doesn't matter as long as it's executed in **Mod_OnMenuLoad**

Quite easy, isn't it? Triggering achievements is also really easy! all you have to do is put this line anywhere you want to trigger the achievement!

`if (ModLoader.IsModPresent("AchievementCore")) AchievementIDHolder.AchievementHandler.TriggerAchievement("yourUniqueID");`
