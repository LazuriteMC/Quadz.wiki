Firstly, thank you for wanting to contribute a translation to this mod! If you haven't already, please consider joining our [Discord](https://discord.gg/efCMR7U). Our translators are given a role that allows us to notify you when new keys are ready to be translated.

This entry will guide you on how to fork this repository, add a `.json` language file, and submitting a pull request. Once your pull request is merged, your translation will be available in-game the next time we make a release.

# Step 1

Ensure that you are viewing the [development](https://github.com/LazuriteMC/FPV-Racing-Mod-Fabric/tree/development) branch of the repository. Once there, click on `Fork` in the upper right.

![](https://media.discordapp.net/attachments/517129521745625089/774452754512478268/1.png?width=1248&height=702)

# Step 2

After clicking on `Fork`, you will be able to choose where you want to fork to. You will most likely see only one option here unless you belong to an Github organization, team, etc.

![](https://media.discordapp.net/attachments/517129521745625089/774452756856569857/2.png?width=1248&height=702)

# Step 3

Now your fork has been created.

Ensure that you are viewing your fork; then navigate to the `FPV-Racing-Mod-Fabric/src/main/resources/assets/fpvracing/lang` folder.

![](https://media.discordapp.net/attachments/517129521745625089/774452758526558228/3.png?width=1248&height=702)

# Step 4

Once there, click on `Add file > Create new file` in the upper right.

![](https://media.discordapp.net/attachments/517129521745625089/774452759659020288/4.png?width=1248&height=702)

# Step 5

Name your new file `lang_code.json` where `lang_code` is the language code that you are translating to. A list of Minecraft language codes can be found [here](https://minecraft.gamepedia.com/Language) under the `Locale Code` table header.

Now, copy and paste the contents of another language file and replace the value portion of each key with your translation. For example, one of the keys is `itemGroup.fpvracing.items` with a corresponding value of `FPV Racing` (in `en_us.json`). The `FPV Racing` part is what's to be translated for that key while the `itemGroup.fpvracing.items` part remains unchanged.

Note that some languages may have characters that need to be represented using Unicode codes. For example, in order to represent the `é` character, the string `\u00e9` would be used instead. A list of Unicode characters can be found [here](https://en.wikipedia.org/wiki/List_of_Unicode_characters). Under the `Code` header of each table, the code `U+????` would be replaced with `\u????` instead.

Ignore and keep `\n` when translating. This is a newline character that is needed for formatting when outputting these strings.

![](https://media.discordapp.net/attachments/517129521745625089/774452760685838356/5.png?width=1248&height=702)

# Step 6

Once all of the translations are entered, scroll down and click on `Commit new file` at the bottom of the page. This will make a commit for your new language file on your fork.

![](https://media.discordapp.net/attachments/517129521745625089/774452761785925682/6.png?width=1248&height=702)

# Step 7

Once you have committed your new file, click on `Pull request` in the upper right. This will start the process of creating a pull request from your fork into the repository from which you forked from.

![](https://media.discordapp.net/attachments/517129521745625089/774452763899854868/7.png?width=1248&height=702)

# Step 8

Ensure that the base and head repositories and branches are correct. The primary thing to check is that the base repository be `LazuriteMC/FPV-Racing-Mod-Fabric` and branch be `development`. The head should have similar values but with your Github name instead if you followed along with this guide.

Assuming this is correct, click on `Create pull request`.

![](https://media.discordapp.net/attachments/517129521745625089/774462224320299068/8.png?width=1248&height=702)

# Step 9

Here you can leave a comment on your pull request if you have something you'd like us to be aware of. A funny joke perhaps? :) No? That's okay, too. :(

Click again on `Create pull request`.

![](https://media.discordapp.net/attachments/517129521745625089/774452765837623345/9.png?width=1248&height=702)

# Step 10

Congratulate yourself!

Assuming there's no issues, we'll approve your pull request and your translation will be available in-game the next time we make a release.

If there's something you think should be added/removed on this guide, please let us know in our [Discord](https://discord.gg/efCMR7U).