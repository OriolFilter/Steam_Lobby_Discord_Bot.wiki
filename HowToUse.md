## How to use the bot

The only requirement is to "link" your Discord account to your Steam account through the bot itself.

Once that is set, you can use the Steam related commands.

Keep in mind that privacy settings from your Steam account can prevent the bot of obtaining the required data, for more info refer to the section [Steam Privacy Settings](#steam-privacy-settings).

Also, if you are set to **invisible** the bot won't be able to obtain the required data, for more info refer to the section [Steam Activity](#steam-activity).

### Linking

There are 2 ways of linking your steam account:

- [Vanity URL](#vanity-url)
- [Steam ID](#steam-id)

Go to your **Steam profile page**.

**Right click** on the background and select **copy URL**.

If URL should contain **/id/** like this:

- steamcommunity.com<b>/id/</b>SavageBidoof/

The Steam vanity URL name is **SavageBidoof**, and you should follow the [Vanity URL](#vanity-url) steps.

---

If the URL contains **/profile/** like this:

- steamcommunity.com<b>/profile/</b>76561198170583259/

The Steam ID is **76561198170583259**, and you should follow [**Steam ID**](#steam-id) steps.

#### Vanity URL

Use the slash command **/link vanity** to link your Steam account through your Steam vanity URL name.

If the Steam vanity URL name is **SavageBidoof**:

Then, we would use the command, as follows:

![slash_command.png](src/HowToUse/link_vanity/slash_command.png)

If the vanity URL name specified was found, it will return your Steam Profile:

![shash_command_linked.png](src/HowToUse/link_vanity/shash_command_linked.png)

#### Steam ID

Use the slash command **/link steamid** to link your Steam account through your Steam vanity URL name.

If the Steam ID is **76561198170583259**:

Then, we would use the command, as follows:
![slash_command.png](src/HowToUse/link_steamid/slash_command.png)

If the Steam ID specified was found, it will return your Steam Profile:

![shash_command_linked.png](src/HowToUse/link_steamid/shash_command_linked.png)

### Profile

If the user is linked it will show the following:

![slash_command_profile.png](src/HowToUse/profile/slash_command_profile.png)

If the user is found and is playing a game, it will display the following:

![slash_command.png](src/HowToUse/profile/slash_command_gaming.png)

### Posting lobby links

There are 2 commands to display a lobby:

- [Lobby](#lobby)
- [Shlink](#shlink)

#### Lobby

Using the Slash command **/lobby** the bot will post the link to join to your open lobby.

![slash_command.png](src/HowToUse/lobby/slash_command.png)

#### Shlink

Shlinks does the same as the [Lobby command](#lobby), but instead of displaying the Steam Lobby URL, it will display the link shortener URL.

This is made for specific instances where you want to be able to copy-paste that URL.

On both instances links are clickable and functional.

![slash_command.png](src/HowToUse/shlink/slash_command.png)

### Posting <u>OTHER</u> people profile or lobby

[Lobby](#lobby), [Shlink](#shlink) and [Profile](#profile) allow you to specify a user to display their information.  

#### Lobby targeting
![slash_command_other.png](src/HowToUse/lobby/slash_command_other.png)

![slash_command_other_output.png](src/HowToUse/lobby/slash_command_other_output.png)

#### Shlink targeting

![slash_command_other.png](src/HowToUse/shlink/slash_command_other.png)

![slash_command_other_output.png](src/HowToUse/shlink/slash_command_other_output.png)

#### Profile targeting

![slash_command_other.png](src/HowToUse/profile/slash_command_other.png)

![slash_command_other_output.png](src/HowToUse/profile/slash_command_other_output.png)

### Steam Privacy Settings

For the bot to be able to check your Steam account activity, the Steam account privacy settings need to have the section `Game details` to **Public**.

![privacy_settings.png](src/HowToUse/privacy_settings.png)

To edit this, to go your Steam Profile page, and click on **edit profile**.

Then select the **Privacy Settings** section, and change as shown.

![privacy_settings_menu.png](src/HowToUse/privacy_settings_menu.png)

### Steam Activity

If the Steam account is set to invisible, when the bot checks your user it will display no activity.

For example:

![invisible.png](src/HowToUse/activity/invisible.png)

![invisible_profile.png](src/HowToUse/activity/invisible_profile.png)

As soon I set my activity back to online (but anything else also works).

![online.png](src/HowToUse/activity/online.png)

![online_profile.png](src/HowToUse/activity/online_profile.png)