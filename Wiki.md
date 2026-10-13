
# StoreAnnouncer Wiki 🛒

## 📚 Index

1. [Installation](#installation)
2. [Tebex Setup](#tebex-setup)
3. [Commands and Permissions](#commands-and-permissions)
4. [Configuration](#configuration)
5. [GG Wave](#gg-wave)
6. [FAQ and Troubleshooting](#faq-and-troubleshooting)

StoreAnnouncer announces your Tebex store purchases in chat with the buyer's **real skin head drawn in pixel art**, and can trigger a **GG Wave** where players type `gg` to earn rewards.

## ⚡ Quick start

1. Put `StoreAnnouncer-1.0.0.jar` in `/plugins/` and start the server.
2. Edit `plugins/StoreAnnouncer/config.yml` and set `announcer.store-link`.
3. Add `#store advertise {username} {packageName} {quantity} {price}` to your Tebex packages.
4. Test it with `/store advertise <player> <product...> 1 9.99`.

---

## Installation

### Requirements

| Requirement | Version |
|---|---|
| Paper (or a Paper fork) | 1.21.4 or newer |
| Java | 21 |
| Tebex | Optional (only for automatic announcements) |

No other plugins are required.

You also need **outbound internet access** from the server: skin heads are downloaded from `mc-heads.net` and the Mojang API. If the download fails, a fallback head is shown instead.

### Steps

1. Download or build the plugin (`mvn clean package`).
2. Place the `.jar` in your `/plugins/` folder.
3. Start the server. `plugins/StoreAnnouncer/config.yml` is generated automatically.
4. Set your store link in `announcer.store-link`.
5. Run `/store reload` to apply changes without restarting.

### Build from source

```bash
git clone https://github.com/yourusername/StoreAnnouncer
cd StoreAnnouncer
mvn clean package
# Output: target/StoreAnnouncer-1.0.0.jar
```

### Generated files

```
plugins/StoreAnnouncer/
└── config.yml
```

---

## Tebex Setup

### Add the command

In the Tebex panel go to **Packages → your package → Commands** and add:

```
#store advertise {username} {packageName} {quantity} {price}
```

### Placeholders

| Placeholder | Description |
|---|---|
| `{username}` | Buyer name |
| `{packageName}` | Purchased package name |
| `{quantity}` | Quantity purchased |
| `{price}` | Price paid |

### The `#` prefix

| Command | Behavior |
|---|---|
| `#store advertise ...` | Runs even if the player is offline (queued until their next login) |
| `store advertise ...` | Only runs if the player is online right now |

### Test without buying

From the game or console:

```
/store advertise Steve Starter Rank 1 9.99
```

The last two numbers are read as `quantity` and `price`. Product names can have several words.

### What happens on a purchase

1. The announcement is built with the buyer's skin head (cached for 10 minutes).
2. The message and sound are broadcast to everyone.
3. If `ggwave.auto-start` is `true`, a GG Wave starts.

---

## Commands and Permissions

### Commands

| Command | Description |
|---|---|
| `/store reload` | Reloads `config.yml` |
| `/store advertise <player> <product...> [quantity] [price]` | Announces a purchase manually |
| `/store ggwave [seconds]` | Starts a manual GG Wave (default: `ggwave.duration-seconds`) |
| `/store ggwave stop` | Stops the active GG Wave |

`/store anunciar` works as an alias of `/store advertise`.

All commands support tab completion. `/store ggwave` suggests `15`, `30`, `60` and `stop`. The console can run every command.

### Permission

| Permission | Default | Description |
|---|---|---|
| `storeannouncer.admin` | op | Access to `/store` |

### How `advertise` reads its arguments

- If the last argument is a number, it is the **price**.
- If the one before it is also a number, it is the **quantity**.
- Everything else after the player name is the **product**.
- Without quantity, `1` is used. Without price, `0` is used (the price line is hidden).

Examples:

```
/store advertise Steve VIP Rank
/store advertise Steve VIP Rank 1 9.99
/store advertise Steve Crate Keys 5 14.50
```

---

## Configuration

All texts use [MiniMessage](https://docs.advntr.dev/minimessage/format.html). Run `/store reload` after editing.

### `announcer`

| Key | Description |
|---|---|
| `head.enabled` | Draws the buyer's skin head (8x8 real pixels with `█` blocks) with the text on its right |
| `sound` | Global sound when a purchase is announced. `""` to disable. Examples: `entity.player.levelup`, `block.note_block.pling`, `ui.toast.challenge_complete` |
| `store-link` | Your store URL. `""` hides the final line |
| `header` | First line. Placeholder: `%player%` |
| `product` | Product line. Placeholders: `%product%`, `%quantity%` |
| `price` | Price line. Placeholder: `%price%`. Hidden when the price is `0` or the value is `""` |
| `store-line` | Clickable final line. Placeholder: `%link%` (replaced by `store-link`) |

### `ggwave`

| Key | Description |
|---|---|
| `auto-start` | Starts a wave on every announced purchase |
| `duration-seconds` | Wave duration |
| `start-sound` | Sound when the wave starts. `""` to disable |
| `start-message` | Placeholder: `%time%` (wave duration in seconds) |
| `end-message` | Message when the wave ends. `""` to disable |
| `chat-format` | Chat format for participants. Placeholders: `{color}`, `%name%`, `%message%` (**required**) |
| `colors` | Hex palette that rotates with each `gg` typed |

#### `ggwave.reward`

| Key | Description |
|---|---|
| `mode` | `EXACT` (only `gg`) or `CONTAINS` (any message containing `gg`) |
| `commands` | Console commands run on reward. Placeholder: `%player%` |
| `max-per-player` | Maximum rewards per player in a single wave |
| `cooldown-seconds` | Minimum seconds between rewards (anti-spam) |
| `first-time-bonus.enabled` | Extra bonus on the player's first reward of the wave |
| `first-time-bonus.commands` | Bonus commands. Placeholder: `%player%` |
| `sound` | Sound when receiving a reward. `""` to disable |
| `message` | Private message. Placeholders: `%done%`, `%max%` |

### `messages`

| Key | Description |
|---|---|
| `usage` / `usage-advertise` | Usage hints |
| `reloaded` | Shown after `/store reload` |
| `announced` | Shown after `/store advertise` |
| `wave-stopped` | Shown after `/store ggwave stop` |
| `head-hover` | Tooltip on the skin head. Placeholder: `%player%` |

### Examples

Reward commands with other plugins:

```yaml
reward:
  commands:
    - "eco give %player% 100"             # EssentialsX
    - "crate give %player% normal 1"      # CrazyCrates
```

Gradient and click event:

```yaml
store-line: "<click:open_url:'%link%'><gradient:#00FFA3:#F5D90A><bold>➥ Visit our store!</bold></gradient></click>"
```

---

## GG Wave

A GG Wave is a timed chat event: everyone is invited to type `gg` and earns rewards.

### Flow

1. The wave starts automatically after a purchase (`ggwave.auto-start: true`) or with `/store ggwave [seconds]`.
2. The start message and sound are broadcast.
3. Each time a player types `gg`:
   - the message counts as a `gg` according to `reward.mode`;
   - if the player is under `max-per-player` and past `cooldown-seconds`, they receive the reward;
   - their first reward also runs `first-time-bonus.commands`.
4. After the first `gg`, that player's chat messages use `chat-format`, and the `{color}` changes with every `gg` (looping through `colors`).
5. When the time is up, the end message is sent. `/store ggwave stop` ends it earlier.

### Match modes

| Mode | Counts as `gg` |
|---|---|
| `EXACT` | Only `gg`. Symbols and spaces are ignored: `gg!`, `GG?`, `g g` |
| `CONTAINS` | Any message containing `gg`, like `gg ez` |

### Tips

- Keep `cooldown-seconds` above `0` to stop players from spamming.
- Rewards are console commands run on the main thread, so they work with any economy or crate plugin.
- `chat-format` must contain `%message%` or the player's text will not be shown.
- Disabling the plugin (for example on server shutdown) stops the active wave.

---

## FAQ and Troubleshooting

### The announcement does not appear

- Run `/store advertise <player> Test 1 1` from the console. If this works, the issue is the Tebex command.
- Check that the Tebex command is exactly `#store advertise {username} {packageName} {quantity} {price}`.
- Make sure the Tebex plugin or game server is correctly connected to your store.

### The skin head looks wrong or shows a fallback

- The server needs outbound access to `mc-heads.net` and the Mojang API.
- Skins are cached for 10 minutes, so a recent skin change may not show immediately.
- Set `announcer.head.enabled: false` to use text-only announcements.

### The price line is missing

It is hidden automatically when the price is `0` or when `announcer.price` is `""`.

### The store link line is missing

Set `announcer.store-link` to your store URL. An empty value hides the line.

### A product name ending in a number is read as the price

With manual `/store advertise`, trailing numbers are read as quantity and price. Always pass both:

```
/store advertise Steve VIP 2 1 9.99
```

Tebex always sends quantity and price, so this only affects manual use.

### Players do not receive GG rewards

- Check `reward.mode`: with `EXACT`, messages like `gg ez` do not count.
- Check `max-per-player` and `cooldown-seconds`.
- Test the reward command in the console with a real player name.

### Chat text disappears during a wave

Your `ggwave.chat-format` must include `%message%`.

### Can I use it without Tebex?

Yes. Use `/store advertise` manually or run it from any plugin that can execute console commands.