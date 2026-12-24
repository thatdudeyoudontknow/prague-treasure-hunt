<img src="images/banner.svg" alt="prague-treasure-hunt" width="100%">

### A treasure hunt through Prague for a group trip: teams get a riddle, send in a photo or an answer, and get the next place.

**Status:** Retired. It was made for one trip and is not online any more.

## Run it

```bash
pip install -r requirements.txt
ADMIN_CODE=pick-a-code python app.py
```

Open http://localhost:5000 and log in with your own code as organiser, or as `PLAYER-01` to play. Without `ADMIN_CODE` the app makes a random code and shows it in the log.

For a server, copy `.env.example` to `.env`, fill it in, put your domain in `Caddyfile` and run:

```bash
docker compose up -d --build
```

## What it can do

- Players log in with a code, no password needed
- Divides players into teams of about four
- Gives each team its own route
- Has three hints per place, which cost points
- Takes photo or text answers and keeps the score
- Lets the organiser add players, places and routes

## What is still open

- A player code is easy to guess. Fine for a game, not for anything private
- Three sample places only. The real route is not included
- Everything is in one file

---

<sub>Made by [thatdudeyoudontknow](https://github.com/thatdudeyoudontknow)</sub>
