# Merdeka Bingo

A phone-based "human bingo" icebreaker for the office Merdeka celebration. One self-contained `index.html`, no backend, no build step.

## How it works

- The welcome screen carries a "Scan to join" QR of the game link, so the host can put it on a screen or a printed sheet and players join by scanning rather than typing a URL.
- Each player opens the link on their phone, enters their name and gets a 5x5 card: 24 Merdeka-themed traits shuffled into a personal layout (seeded by name, so a refresh never reshuffles) plus a free MERDEKA centre square.
- To claim a square, find a colleague who matches the trait, ask them to prove it (many squares carry a proof hint), then type their name into the square.
- The app enforces the fairness rule: one colleague's name can only be used once per card, and you cannot sign your own card.
- First completed row, column or diagonal triggers the BINGO screen the winner shows the host. Play continues to full house for a second prize.
- Progress is saved on the phone (localStorage), so an accidental refresh keeps the card.

## Hosting

Any static hosting works, phones only need the URL:

- GitHub Pages: push this folder and enable Pages, or
- drop `index.html` on any web server, or
- for a same-wifi office: `python3 -m http.server 8000` in this folder and share `http://<your-ip>:8000`.

## The join QR

The QR is generated in the page itself, so it needs no internet and no third-party service.

- By default it encodes the address the page is being served from.
- Tap the QR card to enlarge it for a projector or a printed sheet, copy the link, or save it as a PNG for a slide.
- If the page is opened from `localhost` or straight off disk, the QR would point somewhere nobody else can reach. The app says so and offers **Change link**, where the host pastes the address players should actually open, for example the GitHub Pages URL or `http://192.168.1.5:8000`. The chosen link is remembered on that device.

## Running the event (host notes)

1. Share the link or show the QR, give everyone a minute to open it and enter their name.
2. Read the rules from the app's start screen, announce the prizes, start a 10 to 15 minute timer.
3. First "BINGO!" shout wins; check their screen. Let the game run on to full house for the runner-up prize.
4. Tie-break suggestion: whoever can name more Rukun Negara principles on the spot.

## Editing the traits

All 24 traits live in the `TRAITS` array at the top of the `<script>` block in `index.html` (`s` = short label shown on the card, `t` = full text shown when signing, `h` = optional proof hint). Keep the pool at exactly 24 for the 5x5 grid.
