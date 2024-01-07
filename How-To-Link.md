# Requirements

Privacy settings from your Steam account can prevent the bot of obtaining the required data, for more info refer to the section [Steam Privacy Settings](Privacy-Settings#steam-privacy-settings).

Also, if you are set to **invisible** the bot won't be able to obtain the required data, for more info refer to the section [Steam Activity](Privacy-Settings#steam-activity).

# Linking process

There are 2 ways of linking your steam account:

- [Vanity URL](#link-through-vanity-url)
- [Steam ID](#link-through-steam-id)

Go to your **Steam profile page**.

**Right click** on the background and select **copy URL**.

If URL should contain **/id/** like this:

- steamcommunity.com<b>/id/</b>SavageBidoof/

The Steam vanity URL name is **SavageBidoof**, and you should follow the [Vanity URL](#link-through-vanity-url) steps.

---

If the URL contains **/profile/** like this:

- steamcommunity.com<b>/profile/</b>76561198170583259/

The Steam ID is **76561198170583259**, and you should follow [**Steam ID**](#link-through-steam-id) steps.

## Link through Vanity URL

Use the slash command **/link vanity** to link your Steam account through your Steam vanity URL name.

If the Steam vanity URL name is **SavageBidoof**:

Then, we would use the command, as follows:

![slash_command.png](src/HowToUse/link_vanity/slash_command.png)

If the vanity URL name specified was found, it will return your Steam Profile:

![shash_command_linked.png](src/HowToUse/link_vanity/shash_command_linked.png)

## Link through Steam ID

Use the slash command **/link steamid** to link your Steam account through your Steam vanity URL name.

If the Steam ID is **76561198170583259**:

Then, we would use the command, as follows:
![slash_command.png](src/HowToUse/link_steamid/slash_command.png)

If the Steam ID specified was found, it will return your Steam Profile:

![shash_command_linked.png](src/HowToUse/link_steamid/shash_command_linked.png)


# Unlink

To unlink the account, use the command **/unlink** anytime.

It will delete from the Database your Discord and Steam info.

![unlink.png](src/HowToUse/unlink.png)