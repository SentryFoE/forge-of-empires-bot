<div align="center">

# SentryFoE: Forge of Empires bot for Guild Battlegrounds

**Run GbG on autopilot.** A Chrome extension that picks targets, strikes sectors the moment they open,
keeps your army topped up, and snipes Great Buildings, from a panel on top of the game.

[Website](https://sentryfoe.online) · [Setup guide](https://sentryfoe.online/docs/) · [Try the panel](https://sentryfoe.online/demo/) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/kfNY7h7Fqv)

![The SentryFoE panel waiting for the next Guild Battlegrounds sector to open](images/hero-1140.webp)

</div>

> [!WARNING]
> Automating gameplay is against the Forge of Empires Terms of Service, and InnoGames can act on accounts for it.
> Using SentryFoE is your choice and your risk. Read [what actually gets accounts banned](https://sentryfoe.online/forge-of-empires-bot-ban-risk.html)
> before you start.

## What this repository is

The public home of SentryFoE on GitHub: the [changelog](CHANGELOG.md), [docs](docs/), and a place to report bugs and
suggest features. **The extension's source code is not here.** Every copy is built for one account and downloaded
from your [dashboard](https://sentryfoe.online/dashboard.html) after you sign up.

## What it does

| Panel tab | What it does |
|---|---|
| **Run** | What the bot is doing right now, what Start will do, and why the last run ended. |
| **Targets** | Fights your best case first: part-finished conquests, then lowest attrition, then highest VP. Or pick sectors yourself on a live map. |
| **Army** | Record your line-up once; it is put back on before every attack. |
| **Combat** | Fight a set number of times, until nothing is left, or non-stop. Pace, attrition limits for attack and defence sectors, and beast mode for power users. Can also buy the diamonds in the GbG shop with your shop coins. |
| **Build** | Places the buildings you chose the moment you capture a sector. |
| **Alerts** | A Discord message a few minutes before a sector you can attack opens. |
| **Sniping** | Finds Great Building places worth taking, with your Arc bonus, and can snipe them for you. It never spends diamonds. |
| **Guild Expedition** | Fights the encounters wave by wave and collects the chests. |
| **Remote control** | The bot's whole panel on your phone: start and stop, armies, map and every setting, through the dashboard. |
| **Teams** | Guild leaders start and stop their members' bots and set their targets. |

<p>
  <img src="images/run.webp" width="49%" alt="The Run tab">
  <img src="images/targets.webp" width="49%" alt="The Targets tab with the Guild Battlegrounds map">
</p>

All pictures show the real panel on a made-up board, not a real game or account.

## How it works

SentryFoE runs inside the Forge of Empires page in Chrome, Edge or Brave on a computer. It reads the board the game
has already loaded and asks the game itself to act, instead of clicking on screen like a macro or an auto clicker.
The game tab has to stay open while it runs.

## Guides

- [Forge of Empires bots compared](https://sentryfoe.online/foe-bot.html): eight FoE bots, free and paid, with prices and the date of their last update
- [FoE GbG bot](https://sentryfoe.online/guild-battlegrounds-automation.html): what auto battle in Guild Battlegrounds does
- [FoE sniping and auto snipe](https://sentryfoe.online/foe-auto-snipe.html): the lock formula, the Arc bonus and worked examples
- [Guild Expedition bot](https://sentryfoe.online/guild-expedition-bot.html): auto battle wave by wave
- [Auto clicker, script, macro or bot?](https://sentryfoe.online/foe-automation.html): four ways to automate the game, and where each one breaks
- [FoE Helper or a bot?](https://sentryfoe.online/foe-helper-alternative.html): what each one does
- [FoE Extender vs SentryFoE](https://sentryfoe.online/sentryfoe-vs-foe-extender.html)
- [Can a Forge of Empires bot get you banned?](https://sentryfoe.online/forge-of-empires-bot-ban-risk.html)

## Getting it

1. Create an account at [sentryfoe.online](https://sentryfoe.online/login.html?tab=register). The **7-day free trial** needs no card.
2. Confirm your email and download your copy from the dashboard.
3. Load it in Chrome and sign in on the panel. The [setup guide](https://sentryfoe.online/docs/) has every step, with a two-minute video.

$12.90 for 30 days with PayPal, or $9.90 in crypto, every feature included. Nothing renews by itself.
Since v3.0.0 most updates load by themselves the next time you reload the game.

## Help, bugs and ideas

- **Something broken?** [Open a bug report](../../issues/new?template=bug_report.yml). Never post your email, account details or Discord name in a public issue; for anything about your account, open a ticket on [Discord](https://discord.gg/kfNY7h7Fqv).
- **An idea?** [Suggest a feature](../../issues/new?template=feature_request.yml).
- **Questions:** the [FAQ](https://sentryfoe.online/#faq) and [Discord](https://discord.gg/kfNY7h7Fqv).

## Not affiliated

SentryFoE is not made, endorsed or supported by InnoGames. Forge of Empires is a trademark of InnoGames GmbH.
