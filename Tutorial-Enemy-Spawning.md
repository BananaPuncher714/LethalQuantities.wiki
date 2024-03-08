So you aren't satisfied with the current enemies that spawn per level, and now you want to change it? Well here's how. In this tutorial we'll go over how modifying enemies works.
1. Open the [web UI](https://bananapuncher714.github.io/LethalQuantities/)
2. Upload the [base preset](https://github.com/BananaPuncher714/LethalQuantities/files/14531269/Presets.json)
3. Click on `41 Experimentation` in the sidebar

![image](https://github.com/BananaPuncher714/LethalQuantities/assets/17506677/23c953b3-545c-4dca-aa71-7c7674521a13)

4. In order to make any changes, you'll need to enable the setting that you want to edit. For this demonstration, we'll be changing what enemies spawn, so enable the `Enemies` option. This will open up a menu with a list of enemies that would normally spawn on Experimentation. Everything will be expanded at first, but we don't want to see all that information, so press the `Hide All` button, which will make the list easier to see.

![image](https://github.com/BananaPuncher714/LethalQuantities/assets/17506677/5d8f1153-2cc2-44a4-b724-c9f0881b037e)

5. Experimentation is quite easy for Lethal Company veterans, so let's make it harder, by adding some masked enemies. You can do this by selecting the `Masked` option in the dropdown, then pressing the `+` button to the left. This will add a new entry to the bottom of the list.

![image](https://github.com/BananaPuncher714/LethalQuantities/assets/17506677/5c18ef09-1780-4c0f-8752-227822c165df)

6. Right now, the masked is in our "allowed to spawn" list, but does not have a rarity set. This means, it will use the default rarity of Experimentation. In this case, it is **0**, so unless we set the rarity manually, **it will not spawn**. Let's change that by enabling the rarity and setting it to 200. This should make it so there's a good chance that a masked enemy will spawn. However, it says in the setting below that the maximum enemy count for masked enemies is 10. We probably don't want to make it that difficult, so we can enable that option and set it to 2. This will ensure that no more than 2 masked enemies will spawn.

![image](https://github.com/BananaPuncher714/LethalQuantities/assets/17506677/803e563e-806e-4181-acbb-c69c1fd82ec9)

7. Another good thing is that since the rarity for the masked enemies is so high, there's a good chance that 2 masked enemies will spawn anyways, and afterwards, it'll start spawning the regular enemies instead. The maximum enemy count and spawn curve are really low though, so you'll probably want to up the numbers by a factor of 10 to make sure everything works. Enable the max power count and enemy spawn chance curve, then set the values higher. This will pretty much guarantee enemies to start spawning as soon as you land.

![image](https://github.com/BananaPuncher714/LethalQuantities/assets/17506677/60169a14-84bc-46a8-8a97-047a951d5df2)

8. Now it's time to export this and see the results. Create a new R2modman profile, and install LethalQuantities, BepInExPack, and UnityExplorer(this is to confirm enemies spawned). Press the download button and save in the config folder, under `LethalQuantities/Advanced/Presets.json`, and load a new game. Land on Experimentation, and you should see enemies begin spawning almost immediately, with at least one of them hopefully being a masked enemy.

![image](https://github.com/BananaPuncher714/LethalQuantities/assets/17506677/64c42f46-2e31-49f0-a6a3-b43504326fc7)