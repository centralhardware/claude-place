# claude-place

Given a GPS fix, this service returns a short description of the public place you are at. It uses headless `claude -p` on a Claude subscription, with no API key.

```
POST /place  {"lat": 42.4247, "lon": 18.7712, "acc": 12}
-> 200 {"place": "Senso pastry shop, Kotor Old Town"}
-> 200 {"place": "Jalan Gading, Bukit Bintang", "street": true}   # a street: link the coordinates, not the name
-> 200 {"place": ""}        # not clearly a public place
POST /mentions  {"text": "coffee at Senso, then a walk", "locality": "Kotor", "country": "Montenegro"}
-> 200 {"mentions": [{"text": "Senso", "query": "Senso, Kotor, Montenegro"}]}
-> 200 {"mentions": []}     # the post names no place
GET /health
```

How it works: [Photon](https://photon.komoot.io) supplies the named OpenStreetMap features within 120 m (large venues such as malls, markets and parks count when their outline is that close), and [Nominatim](https://nominatim.org) supplies the address. Claude (no MCP, plugins or settings; web search is its only tool) picks the most likely feature and writes one line of at most 60 characters. When the post shows a kind of venue the map lacks, such as a new shop in a mall, it searches the web for the name and uses it only if the results place it there. It never invents a name. Residential or uncertain spots return an empty string.

`/mentions` finds the places a post's own words name, so they can be linked to a map search. It needs no GPS, and `locality` and `country` are optional. Claude has no tools here. It returns at most 5 specific, publicly visitable places; `text` is an exact substring of the post (at most 4096 characters are read) and `query` is a Google Maps search phrase.

It was built for [current_country_updater](https://github.com/centralhardware/current_country_updater), which adds a 📍 line to channel posts and links the places they name.

Optional fields: `text` (the post's text), up to 3 `image` JPEG files (multipart), and `recent`, the previous posts as `[{"text", "place", "minutes_ago", "distance_m"}]`. Recent posts are a hint for a series posted from one venue; the current post and position win.

## Run

```sh
python3 place-server.py
```

There is no auth, so run it on a private network only. Environment variables: `PLACE_PORT` (8788), `PLACE_HOST` (0.0.0.0), `PLACE_MODEL` (sonnet), `CLAUDE_BIN` (~/.local/bin/claude), `CLAUDE_CONFIG_DIR`.

To keep it running with cron:

```
* * * * * /usr/bin/flock -n /tmp/place-server.lock /usr/bin/systemd-cat -t claude-place /usr/bin/python3 /path/to/place-server.py
```

## License

AGPL-3.0, see [LICENSE](LICENSE).
