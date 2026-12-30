# Hub2 8.0

The family version of the Hub. It looks the same, but it doesn't depend on the Hub in any way, and each person sets up their own. It asks for your name, then you add the tiles you want from **Add tile**.

**Link to share:** https://paulhessle-cyber.github.io/Hub2/

- **The app** (`index.html` and its icons) runs on GitHub Pages.
- **The helper** (`server/`) runs on the droplet at **https://hub2.screaminge.co.uk**. It fetches petrol and diesel prices from GOV.UK Fuel Finder (which needs a secret key that can't go on a phone) and bin dates from councils whose feeds only answer their own website (North Lincolnshire so far). It's separate from the Hub helper: its own service, web address, folder and copy of the keys.

## Switch it on (once)

### 1. GitHub Pages

In this repository, go to **Settings › Pages** and set **Branch: main**, folder **/ (root)**. The link above starts working a minute or two later.

### 2. A web address for the helper

At Fasthosts, open the DNS settings for **screaminge.co.uk** and add one record. Leave the existing records alone.

| Type | Name / Host | Value / Points to | TTL |
|---|---|---|---|
| A | `hub2` | `165.227.229.9` | default |

### 3. Run the installer on the droplet

```
ssh root@165.227.229.9
git clone https://github.com/paulhessle-cyber/Hub2.git
cd Hub2 && sudo bash server/install.sh
```

When it asks **Use the same Fuel Finder keys as your Hub?**, press Enter for yes. Hub2 gets its own copy in `/etc/hub2/fuel.env`, which only root can read. If the DNS record isn't live yet, the installer tells you: wait 15–30 minutes and run `sudo bash server/install.sh` again.

Check it with `curl https://hub2.screaminge.co.uk/api/status`. Within about a minute, `forecourts`, `petrolPrices` and `dieselPrices` should be in the thousands.

## Putting it on a phone

Open the link in Safari, type your name, then tap **Share › Add to Home Screen**. Allow location when it asks, so the weather and fuel are for where you are.

## The tiles

| Tile | What it does |
|---|---|
| Weather | Open-Meteo forecast for the place picked in Places. The tile shows now and the next 3 hours. Inside: feels like, wind, the next 12 hours with sunrise and sunset, and the next two days. |
| Surf | Like the Hub's, for any British beach. Pick beaches from the **Add a beach** dropdown (every British break Swell Otter covers, grouped by region) and they become favourites to tap between; remove one with the link under the list. North Bay and Cayton Bay are there to start with. Swell Otter first, Open-Meteo as backup. The tile shows the surf now (tomorrow's best after 6pm); inside, a star rating, 9am / midday / 3pm, tomorrow, sea temperature and tides. |
| Fuel | Every forecourt within 2 miles, cheapest first, with a **Petrol / Diesel** switch that the phone remembers. Petrol is standard unleaded (E10); a forecourt that only sells super unleaded (E5) is labelled. Tap a forecourt for directions. |
| To do list | Starts empty. Tick things off, tap one to change it, or use the bin to delete it. **Clear ticked** tidies up. |
| Shopping list | Starts empty. Add things as you need them and tick them off when bought (they're crossed out). **Clear bought** tidies up. |
| Birthdays | Name, birthday and year born (the year can be left blank). Shows everyone's age. Anyone with a birthday today, tomorrow or the day after shows on the tile itself. |
| Appointments | What, date, time and place. The tile shows the next one: amber the day before, red on the day. Each one clears itself the day after, or delete it sooner. |
| Bins | **Automatic** (North Lincolnshire so far): type your postcode, then your home's UPRN (find it at findmyaddress.co.uk). Dates come from the council through Hub2's helper, bank holiday changes included, checked every 6 hours; set each bin's colour once. **Anywhere else**: enter each bin's colour, how often (every 1–4 weeks) and one collection date, and Hub2 works out the rest. Either way the tile shows which bins go out next: amber the day before (put them out tonight), red on the day, and what's after. |
| Joke of the day | A new joke each morning, the same one all day, with a **Clean / Dirty** switch inside that the phone remembers (it starts on Clean). Clean ones are dad jokes from icanhazdadjoke.com; dirty ones are JokeAPI's rude jokes (jokeapi.dev), leaving out any flagged racist, sexist, religious or political. **Another joke** if it's a groaner. With no signal it uses one of 30 built-in clean jokes. |

**Places** works like the Hub's. It uses Current location unless you pick a saved place. Add a town or postcode, and delete one with the bin.

Move or remove tiles in **Settings**. Removing a tile keeps its items: add the tile again and they're back. Anything deleted can be brought back with **Undo** for a few seconds.

## Good to know

- Everything you add stays on that phone. It isn't sent anywhere or shared with anyone, and it doesn't move across to a new phone.
- Keep it on the Home Screen. On iPhone, a site in an ordinary Safari tab can have its saved data cleared if it goes unused for a while. A Home Screen app keeps it.
- Hub2 saves under its own name, so it never mixes with the Hub on the same phone.
- **Helper:** update with `cd ~/Hub2 && git pull && sudo bash server/install.sh`. Change its keys with `sudo bash server/install.sh --fuel-keys`. Logs: `journalctl -u hub2 -n 50`.
- The helper downloads every forecourt twice a day and the prices every 5 minutes, one request at a time, well inside Fuel Finder's limit of 100 requests a minute, even with the Hub's helper running too.
- Weather is from Open-Meteo, which is free and needs no key.
