This page answers some frequently asked questions.

- [Help, the buttons on Dungeon Master's Vault aren't working!](#help-the-buttons-on-dungeon-masters-vault-arent-working)
- [Help, VTT Bridge doesn't work with incognito mode/private browsing!](#help-vtt-bridge-doesnt-work-with-incognito-modeprivate-browsing)
- [Why does VTT Bridge need to "Access your data for www.dungeonmastersvault.com and app.roll20.net"?](#why-does-vtt-bridge-need-to-access-your-data-for-wwwdungeonmastersvaultcom-and-approll20net)
- [Do I need to have any specific content on Roll20?](#do-i-need-to-have-any-specific-content-on-roll20)
- [Do I need to have a Plus/Pro subscription on Roll20?](#do-i-need-to-have-a-pluspro-subscription-on-roll20)
- [Does VTT Bridge work when the Roll20 chat is popped-out?](#does-vtt-bridge-work-when-the-roll20-chat-is-popped-out)
- [How can I use VTT Bridge with my personal Dungeon Master's Vault server?](#how-can-i-use-vtt-bridge-with-my-personal-dungeon-masters-vault-server)
- [How does VTT Bridge work?](#how-does-vtt-bridge-work)
- [I found a bug! What should I do?](#i-found-a-bug-what-should-i-do)
- [I have an idea for a feature! What should I do?](#i-have-an-idea-for-a-feature-what-should-i-do)
- [What is the release schedule for VTT Bridge?](#what-is-the-release-schedule-for-vtt-bridge)

## Help, the buttons on Dungeon Master's Vault aren't working!

- Make sure that you clicked the `www` link. If you are on the correct page, the URL should end with `?frame`.

## Help, VTT Bridge doesn't work with incognito mode/private browsing!

- Extensions must be manually allowed to run in [incognito mode (Chrome)](https://support.google.com/chrome/thread/3194459?hl=en) or [private browsing (Firefox)](https://support.mozilla.org/en-US/kb/extensions-private-browsing).

## Why does VTT Bridge need to "Access your data for www.dungeonmastersvault.com and app.roll20.net"?

- On Dungeon Master's Vault, the extension adds event listeners to buttons.
- On Roll20, the extension runs commands in the chat.
- VTT Bridge will *never* make any changes to your account or your content on either site.

## Do I need to have any specific content on Roll20?

- No. All Dungeon Master's Vault content (including homebrew) will work, regardless of your Roll20 content.

## Do I need to have a Plus/Pro subscription on Roll20?

- No. VTT Bridge works with a basic (free) Roll20 account, and will not generate subscriber-only commands.

## Does VTT Bridge work when the Roll20 chat is popped-out?

- Yes. VTT Bridge works when the text chat is [popped-out](https://wiki.roll20.net/Text_Chat#Pop-Out_Chat) to a new window.

## How can I use VTT Bridge with my personal Dungeon Master's Vault server?

- VTT Bridge does not officially support personal Dungeon Master's Vault servers.
- However, you can follow the [wiki instructions](https://github.com/averycrespi/vtt-bridge/wiki/Modifying-the-extension) to create your own version of the extension.

## How does VTT Bridge work?

- See [this wiki page](https://github.com/averycrespi/vtt-bridge/wiki/How-the-extension-works) for a detailed explanation of how VTT Bridge works.

## I found a bug! What should I do?

- [Open an issue](https://github.com/averycrespi/vtt-bridge/issues/new/choose), select "Bug report", then complete the issue template.

## I have an idea for a feature! What should I do?

- [Open an issue](https://github.com/averycrespi/vtt-bridge/issues/new/choose), select "Feature request", then complete the issue template.

## What is the release schedule for VTT Bridge?

- VTT Bridge mainly follows the development timeline of [Dungeon Master's Vault](https://github.com/orcpub/orcpub).
- Most VTT Bridge releases focus on maintaining compatibility, adding new features, or fixing critical bugs.