# Jianghu Chat (Go Edition)

[简体中文](README_CN.md)

Jianghu Chat is a self-hosted, text-based browser game set in a world of martial arts. Join a chat room from the lobby, bank points and take jobs to develop your character, find a mentor, or join a sect. You can also trade, duel, and dedicate songs to other players in your room. The login screen, lobby, chat rooms, and game pages retain the classic Jianghu layout and work on mobile devices.

[Download the latest release](https://github.com/yuwenlong/jh-build/releases/latest) · [Read the v1.1.3 release notes](https://github.com/yuwenlong/jh-build/releases/tag/v1.1.3)

- [How to Play](#how-to-play)
- [Download and Setup](#download-and-setup)
- [Classic ASP and Go Compared](#classic-asp-and-go-compared)
- [Public Chat Benchmarks](#public-chat-benchmarks)
- [Performance, Bandwidth, and Capacity](#performance-bandwidth-and-capacity)
- [Server Sizing and Costs](#server-sizing-and-costs)
- [Licensing and Support](#licensing-and-support)

## How to Play

1. Visit `/register` on your server and choose a character name. Sign in and enter a chat room (`/chat`) from the lobby (`/welcome`).
2. Chat, browse the room roster, or add friends. You earn points while online. Select **Save points** to bank them and **Leave** in the controls panel to collect any remaining earnings before you go. If you step away, check **Idle** to have the system post messages and bank points periodically. You earn half the usual points in this mode.
3. Earn silver through **Work**, deposit it at the **Bank**, or apply to join a sect under **Sects**. You can read `/guide` before signing in. Once signed in, visit `/help` for commands, fees, and eligibility requirements.

### Switching Languages

Since version 1.1.2, a language menu appears next to **Sign up** on the login page. Choose 简体中文 (Simplified Chinese), 繁體中文 (Traditional Chinese with Taiwanese terminology), English, 日本語 (Japanese), 한국어 (Korean), or ไทย (Thai). On your first visit, the site uses your browser's language if supported and defaults to Simplified Chinese otherwise. Your browser remembers your selection.

You can also switch languages in chat rooms, on game pages, and in the admin console without refreshing the page. Each player sees the interface and system messages in their chosen language. Character names, chat messages, and forum posts stay in their original language. Enter commands exactly as shown on the help page.

### Activities in the Lobby

| Activity | Where to go and what to do |
| --- | --- |
| Chat and rooms | At `/chat`, post public messages, whisper, use actions and stickers, choose an avatar, and view profiles. Each room can set its own entry requirements and rules for combat, gambling, random encounters, protection, and card use. |
| Social life | Visit `/social` to propose marriage, seek a mentor, or check family visits. Take an oath of brotherhood or sisterhood at `/sworn`. Send letters by carrier pigeon at `/letter` or instant messages at `/icq`. Read the forum at `/bbs`, keep a journal at `/diary`, grow flowers, raise pigs, or take part in Jianghu Style. |
| Banking and trade | Deposit, withdraw, or transfer silver and check stock prices at `/bank`. Buy items at `/shop`. In chat rooms, you can auction, drop, and pick up items. Gold, mana, and agility each have a separate vault. Bid for operating rights at `/bid`. |
| Combat and sects | Challenge another player to a duel in chat. In rooms that allow combat, you can also use martial arts, poison, or artifacts against players in the same room. Join a sect and check ranks at `/faction`. Take part in sect challenges, sect wars, and final battles in the showdown room. |
| Character development and challenges | Explore the Demon Realm dungeon at `/dungeon`. Join scheduled fights at `/boss`, where all participants attack a boss with a shared health pool. Other features include pets, pregnancy and children, mages, custom Xuanyuan techniques, crystals, and rebirth. |
| Events and entertainment | Answer quiz questions and discover random encounters in rooms with events enabled. At `/song`, listen to music, request a song for the room, or dedicate one to another player in the same room. Fees vary by request type. You can also try horse racing, table games, or head-to-head wagers. Check eligibility in the game. |
| Daily check-ins and rankings | Check in from the lobby, claim rewards you qualify for at `/reward`, and visit `/rank` to see rankings for combat level, wealth, monthly points, and more. |

The chat input suggests commands available to your character. Invitations that require the other player's approval can be handled in the inbox.

The VIP page (`/vip`) has two sections. In **Redeem code**, enter a prepaid card code or gift code to receive the corresponding rewards. In **VIP gold card**, check your card balance and transaction history. While connected to a chat room, you can exchange each card for 500 mana.

### Cards, Storage, and Room Activities

- **Card guide and card shop** · Browse all 63 cards at `/card-guide`, including 58 active and 5 passive cards. Buy listed cards with VIP gold cards at `/card-house`. When a regular player uses a Heavenly Eye card, their current chat window displays subsequent whispers in that room. The effect ends when they leave the page or reconnect. Moderators have a separate Heavenly Eye toggle with its own permissions.
- **Storage and transport** · Deposit and retrieve eligible items for free at `/storage`. You can store 10 distinct item types, plus 5 more for each active VIP level. Browse mounts and vehicles at `/vehicle`. Keep your chat window connected when making a purchase.
- **Divine beasts and zombies** · Manage your beasts at `/beast`. After 3 rebirths, you can create up to 3 beast slots. Once eligible, choose a target in the same room and use **Beast attack**. At `/zombie`, your administrative rank determines whether you can release the Zombie King or fight it in the same room.
- **Holy water, ghost shields, and sect leader summons** · Holy water (`/holy-water`) requires an active level 4 VIP membership. Ghost shields (`/ghost-shield`) require 2 rebirths. Both require an active chat connection. At `/faction/grant`, players with administrative rank 5 or serving sect leaders can spawn offline NPCs or monsters in the current room.

## Download and Setup

On the [GitHub release page for v1.1.3](https://github.com/yuwenlong/jh-build/releases/tag/v1.1.3), expand **Assets**, download `jh-v1.1.3.zip`, and extract the entire archive. The free edition supports 20 concurrent users and works without binding the license to a specific address. Run the executable that matches your operating system and processor.

| Operating system | x64 (amd64) | ARM64 |
| --- | --- | --- |
| Windows | `jh-windows-amd64.exe` | `jh-windows-arm64.exe` |
| Linux | `jh-linux-amd64` | `jh-linux-arm64` |

Keep the bundled `conf/`, `templates/`, and `static/` directories in place. Start the program from the root of the extracted archive. Jianghu Chat creates the SQLite database on first startup.

Version 1.1.3 is a performance-focused release: page and API response caches with ETag/304 validation, stronger static bundle and response compression, embedded first-screen command data, lazy-loaded avatar previews, smaller login screenshots, pooled WebSocket buffers, SQLite and GOMAXPROCS tuning, and improved contrast for the chat-room roster. See [Performance, Bandwidth, and Capacity](#performance-bandwidth-and-capacity) for measurements and sizing guidance.

### First Run

To try the free edition locally, open `conf/config.toml` and set `host` to `"127.0.0.1"` under `[server]`. Keep the default port of `8080`. Run the following commands from the extracted directory. These examples use the x64 executables.

Windows PowerShell

```powershell
.\jh-windows-amd64.exe
```

Linux

```bash
chmod +x ./jh-linux-amd64
./jh-linux-amd64
```

Open `http://127.0.0.1:8080/login` on the same computer. If your license is bound to an address, follow [Public Access](#public-access) to configure the listening address or reverse proxy first. Open the login page at the licensed address and restrict access until you have changed the initial password.

With an empty database, Jianghu Chat creates the site owner account `admin` with the initial password `admin123`. Follow the prompts to change the password on first login. Sign in again, open `/admin`, and set the site name and public address. Review the room rules before opening the site to players.

### Start at Boot

Stop any instance you started manually before setting up a background service. The service account needs permission to read the configuration, templates, and static assets, run the executable, and write to both the database file and its parent directory.

**Linux** supports running Jianghu Chat as a [systemd service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html). This example uses the x64 build extracted to `/opt/jh`. On ARM64, change `ExecStart` to the path of the ARM64 executable. Create an unprivileged service account named `jh`, then save the following file as `/etc/systemd/system/jh.service`.

```ini
[Unit]
Description=江湖聊天室
Wants=network-online.target
After=network-online.target

[Service]
User=jh
WorkingDirectory=/opt/jh
ExecStart=/opt/jh/jh-linux-amd64
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now jh.service
sudo journalctl -u jh.service -f
```

**Windows** users can create a task in Task Scheduler that runs at startup. Choose a dedicated standard user account and select **Run whether user is logged on or not**. In the **Start a program** action, enter the full path to the executable and set **Start in** to the extracted directory. Disable the task's maximum run time. Save the task, run it once from Task Scheduler, and open the login page to verify that the server started. See [Microsoft's documentation on the task working directory](https://learn.microsoft.com/en-us/windows/win32/taskschd/execaction-workingdirectory).

### Site Configuration and Administration

| Location | What you can do |
| --- | --- |
| `conf/config.toml` | Set the listening address, port, and trusted proxies under `[server]`. Set the database path under `[database]`. It defaults to `./data/jh.db`. Restart the service after changing the listening address, port, trusted proxies, or database connection settings. |
| Routine administration in `/admin` | The site owner and deputies on the administrator list can manage users, rooms, announcements, items, redemption codes, NPCs, membership tiers, and monthly reward distribution. Room settings include capacity, entry requirements, gameplay features, topics, and the online point multiplier. |
| Site owner settings in `/admin` | Set the site name, domain, owner's contact details, and login page introduction. Configure rules for banking points, level requirements for actions, chat rooms, registration, and monthly rewards. Settings saved in the admin panel persist across restarts and take precedence over the corresponding configuration file values. |

In-game officials gain chat moderation powers according to their rank. Muting, jailing, imprisonment, and issuing wanted notices each have their own rank requirements. Access to the admin panel depends separately on site ownership and the administrator list.

The **Search and Sharing** panel appears under site owner settings. Any account with admin panel access can use the API endpoints to read, save, and reset these settings.

On machines with many CPU cores, if the current runtime GOMAXPROCS value is greater than 12 and no explicit positive-integer `GOMAXPROCS` environment variable is set, Jianghu Chat caps the default concurrency at 12 at startup to avoid Go scheduler spinning. Container cgroup quotas and CPU affinity defaults take precedence, and machines with 2 or 4 cores are unaffected. To remove the cap, start with `GOMAXPROCS=24` (systemd users can add `Environment=GOMAXPROCS=24` under `[Service]`). The startup log records the effective value.

### Public Access

If the reverse proxy runs on the same machine, Jianghu Chat can continue listening on `127.0.0.1:8080`. Put the following example in the Nginx `http` block and replace `jh.example.com` with your public domain. For HTTPS, use the same proxy settings in the HTTPS server block. Jianghu Chat checks the licensed public address using the `Host` header and the header carrying the original protocol. The chat room WebSocket connection uses `Upgrade` and `Connection`. See [Nginx WebSocket proxying](https://nginx.org/en/docs/http/websocket.html).

```nginx
map $http_upgrade $jh_connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name jh.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $jh_connection_upgrade;
    }
}
```

When Nginx accepts player connections directly, `proxy_set_header X-Real-IP $remote_addr;` overwrites any incoming header of that name with the player's source address. Jianghu Chat checks the connecting proxy's address against `trusted_proxies` before using the forwarded player IP for login records, rate limits, and bans. For a proxy on the same machine, keep the default trusted addresses `127.0.0.1` and `::1`.

Preserve `Accept-Encoding`, `Vary`, `ETag`, and `If-None-Match` when proxying, and do not cache authenticated pages, `/api/online`, or `/api/chat/actions` as whole pages. The program already sets long immutable caching for static assets and returns 304 automatically for unchanged cacheable responses. Offload `/static` to a CDN or OSS to save server outbound bandwidth.

**Reverse proxy on a separate machine.** Suppose Nginx connects from `10.0.0.5` to the application server at `10.0.0.10`. Update the existing `[server]` section in the application's `conf/config.toml` as shown below. Set the Nginx upstream to `proxy_pass http://10.0.0.10:8080;`. Configure the application server's firewall to allow only that proxy to access the application port. Restart Jianghu Chat and reload Nginx.

```toml
[server]
host = "10.0.0.10"
port = 8080
trusted_proxies = ["10.0.0.5"]
```

For example, when a player at `203.0.113.8` connects through this Nginx server, Jianghu Chat uses `203.0.113.8` for login records and rate limiting. With an empty proxy list (`[]`), the `X-Real-IP` header still arrives, but Jianghu Chat records the TCP peer address, `10.0.0.5`. All players behind that proxy then share one IP address's rate limit.

**Direct access.** Set `server.host` to a publicly reachable network interface address, or use `0.0.0.0` to listen on all IPv4 interfaces. To use the TCP peer IP directly, explicitly set `trusted_proxies = []` under `[server]`. Open `server.port` in the firewall as needed, restart the program, and visit the site at its public address.

### Data and Backups

SQLite uses write-ahead logging (WAL) by default. For an offline backup, wait for all programs using the database to exit, then copy the entire data directory (`data/` by default). For a live backup, use the SQLite CLI's `.backup` command to create a standalone snapshot, or call `POST /api/admin/backup` from an account with admin panel access. The endpoint saves backups to `data/backups/` by default. Back up `conf/config.toml`, customized templates, and modified static assets separately. Test restores regularly on an isolated instance. See [SQLite's online backup documentation](https://www.sqlite.org/backup.html).

The **Initialize Jianghu Data** action in the admin panel clears player records and other operational data. To launch a new server, use a separate directory and database whenever possible, and keep a backup of the original site's data.

## Classic ASP and Go Compared

Taiyangguang Jianghu v10.0 and the commercial edition of Huiming Jianghu v10.0 serve as examples of how the classic ASP games worked.

| Feature | Classic ASP | Go |
| --- | --- | --- |
| Chat delivery | A hidden frame reads the application's message buffer and polls again about 6 seconds after each response. New messages arrive on the next refresh request. | Each chat window keeps a WebSocket connection open. The server pushes new messages to connections in the same room. |
| 300 connected chat windows | About 50 HTTP requests per second to fetch new messages (estimate) | 300 WebSockets, 0 HTTP polls for new messages |
| 1,000 connected chat windows | About 167 HTTP requests per second to fetch new messages (estimate) | 1,000 WebSockets, 0 HTTP polls for new messages |
| Runtime | Typically runs on Windows with the Classic ASP module enabled in IIS. | Windows and Linux builds are available for both x64 and ARM64. The built-in HTTP server and SQLite let you run the program directly. You can add an HTTPS reverse proxy if needed. |
| Settings and licensing | Both sample configurations set a site-wide limit of 200 concurrent players. Administrators can set a limit of 2–500 players per room when creating or editing a room. | Each room can have its own player limit and entry requirements. See [Licensing and Support](#licensing-and-support) for the site-wide limits of each build. |

The estimates assume one chat window per player, evenly staggered polling, and negligible request and response times. Requests per second roughly equal the number of windows divided by 6. If messages are sent uniformly between polls, polling adds a wait of about 0 to 6 seconds, averaging about 3 seconds. This covers only the wait for the next poll. Network and processing time also affect delivery. Go eliminates that scheduled wait, though WebSocket heartbeats and room-level message distribution still consume resources. Both versions handle logins, requests for other pages, and writes triggered by gameplay.

IIS limits concurrent requests through the number of ASP worker threads and limits pending requests through the queue length. Online player count, requests in progress, and the application's admission limit are separate measures. [Microsoft's guide to Classic ASP request limits in IIS](https://learn.microsoft.com/en-us/iis/configuration/system.webserver/asp/limits)

**Classic ASP has no universal limit of 300 or 1,000 concurrent players.** Once the application allows the target player count, stability still depends on the server and actual gameplay load. No head-to-head benchmark has yet compared both versions on identical hardware with the same player activity. Use the request estimates and license tiers to plan a load test, then use the results to determine capacity.

### Public Chat Benchmarks

On December 28, 2026, the client and server ran as separate processes over loopback on one Windows 11 Pro x64 machine with an Intel Core Ultra 9 275HX, 24 logical cores, about 63.5 GiB of RAM, and Go 1.27.5. The client used the remaining cores while the server ran with `GOMAXPROCS=2` to simulate a 2-core server. Regular player sessions were created in advance and joined 10 rooms via `/ws` (100 connections per room). Each room sent 5 short public messages per second for 18 seconds, for 898 messages in total.

| Connections across 10 rooms | Actual / expected deliveries | Lost | P50 / P95 / P99 delivery latency | Average server CPU during messaging | Server working set (before → after) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1,000 (100 per room) | 89,800 / 89,800 | 0 | 9.11 / 17.02 / 18.02 ms | 0.145 logical cores | 109.9 → 112.4 MiB |

Latency starts when the sender begins writing the message frame and ends when the recipient finishes reading it. Delivery counts include echoes to senders. CPU figures cover only the server process during the messaging interval. Working set readings were taken at the start and end of that interval. The test covered only short public-chat messages over loopback. It excluded TLS, Nginx, public Internet latency, page rendering, first-time static downloads, registration/login, and mixed workloads involving database writes for transactions.

### Performance, Bandwidth, and Capacity

The current source includes caching and compression for pages and APIs, WebSocket buffer pooling, SQLite tuning, and browser-cache optimizations. Measured over loopback with `GOMAXPROCS=2` simulating a 2-core server:

| Operation (2-core simulation) | Concurrency | Throughput | Average server CPU per request |
| --- | ---: | ---: | ---: |
| `/login` cached page | 120 | 66,144 QPS | 29.4 µs (saturated at 1.95 cores) |
| `/api/rooms` | 120 | 68,012 QPS | 28.6 µs |
| `/api/online` empty room | 120 | 71,182 QPS | 27.5 µs |
| `/api/chat/history` | 120 | 67,743 QPS | 28.7 µs |
| `/chat` cached page | 60 | 21,126 QPS | 73.2 µs (1.55 cores) |
| `/api/online` full list with 1,000 online | 20 | 20,061 QPS | 61.5 µs (1.23 cores) |

Memory: about **56 MB** at idle and about **112 MB** server working set with 1,000 WebSocket connections online. On a 2-core 4 GB machine, normal chat leaves ample CPU and memory headroom; **public outbound bandwidth is usually the bottleneck**.

**First screen and browser caching**: a cold `/login` is about **290 KB**, a cold `/chat` about **253 KB**, and a new visitor's login → chat path about **480 KB** (base bundle/CSS/runtime are shared in the browser cache). A warm `/chat` reload is about **35–40 KB**: `/api/chat/actions` is browser-cached for 10 minutes and revalidated with an ETag afterward (304 headers only when unchanged, instead of downloading the 34.8 KB body); `/chat` embeds command data and no longer fetches `/api/chat/commands`; the avatar preview loads lazily; login screenshots are thumbnails; and static bundles use BestCompression. Cacheable `/api/online` responses carry strong ETags: unchanged 30-second polls return empty 304 responses (formerly about 1.7 KB per poll for a 100-user room, or 17 KB for the 1,000-user list); join/leave-triggered roster refreshes are coalesced into a 400 ms debounce. For a 100-user room, polling traffic drops from about 4.9 MB/day/user to about 0.9 MB/day/user. Static assets use long immutable caching, and their URLs change version on each rebuild.

**Bandwidth and concurrent-user reference**: figures count **server outbound traffic** only (1 Mbps = 125 KB/s; 3M = 32.4 GB/day, 5M = 54 GB/day, 10M = 108 GB/day, 100M = 1.08 TB/day, 200M peak = 2.16 TB/day). Assume light/idle usage of about **5 MB/day/user**, normal active usage of about **25–35 MB/day/user** (30 MB midpoint, including chat, polling, page reloads, cache expiry, and room changes), and heavy usage of **60–100 MB/day/user**. Estimates assume 70% average bandwidth utilization and include practical guidance for a 2-core 4 GB server:

| Outbound bandwidth | Daily traffic cap (100%) | Light / idle (~5 MB/day) | Normal active (25–35 MB/day) | Heavy (60–100 MB/day) | Practical 2C4G recommendation (normal / light) |
| --- | ---: | ---: | ---: | ---: | --- |
| 3M | 32.4 GB | ~4,500 | ~650–900 | ~230–380 | 400–700 / 1,500–3,000 (not enough for an active 800–1,500-player site) |
| 5M | 54 GB | ~7,500 | ~1,100–1,500 | ~380–630 | 800–1,200 / 3,000–5,000 |
| 10M | 108 GB | ~15,000 | ~2,200–3,000 | ~750–1,260 | 1,500–2,500 / 4,000–6,000 (reasonable starting point for a large site) |
| 100M | 1.08 TB | ~150,000 | ~22,000–30,000 | ~7,600–12,600 | 3,000–6,000 / 6,000–8,000 (bandwidth no longer limiting; 2C4G practical ceiling) |
| 200M peak, pay-by-traffic | 2.16 TB | ~300,000 | ~43,000–60,000 | ~15,000–25,000 | Peak capacity same/higher than 100M; same practical 2C4G ceiling; billed by traffic |

**Conclusions and recommendations**:

- **800–1,500 concurrent players is already a medium-to-large site.** The 2-core 4 GB CPU and memory measurements can handle it (about 112 MB and 0.145 cores for 1,000 online under active broadcast), but **3M/5M bandwidth cannot sustain 1,500 normally active players**. Normal active usage is about 30 GB/day for 1,000 players (roughly 2.8 Mbps average) and about 45 GB/day for 1,500 players (roughly 4.2 Mbps average); including peaks and first visits, start at **10M** bandwidth. For heavy activity or room flooding, plan **20–50M**, or 100M fixed bandwidth; a 4-core 8 GB server provides more operational headroom.
- **Page loads**: warm reload is about 38 KB and cold `/chat` about 253 KB; approximate page-per-second ceilings (warm / cold) are 3M: 10 / 1.5, 5M: 16 / 2.5, 10M: 33 / 4.9, 100M: 329 / 49, 200M: 658 / 99. If each user refreshes every 30 seconds, multiply the warm figure by 30 for concurrent viewers, still bounded by the practical 2C4G limits above.
- **High-core machines**: the current source caps the default GOMAXPROCS at 12 when the runtime value is greater than 12 and no explicit `GOMAXPROCS` environment variable is set, avoiding scheduler spinning; container quotas and CPU affinity take precedence, and `GOMAXPROCS=24` removes the cap.
- **Alibaba Cloud pay-by-traffic (200M peak)**: 200M is only a bandwidth ceiling; billing is per GB of outbound traffic (commonly around ¥0.8/GB in mainland China, varying by region and promotion). At ¥0.8/GB, 1,000 normal active players use about 30 GB/day ≈ 900 GB/month ≈ **¥720/month**; 1,500 players ≈ **¥1,080/month**; 1,000 light/idle players ≈ **¥120/month**; heavy usage at 100 MB/day/user ≈ **¥2,400/month**. For stable sites, fixed bandwidth (10M/100M) plus a CDN/OSS for `/static` is usually cheaper; 200M pay-by-traffic suits bursts, events, or low-average traffic. Enable traffic-cost alerts.
- **Deployment**: static bundles and images can be served from a CDN/OSS; reverse proxies must preserve `Accept-Encoding`, `Vary`, `ETag`, and `If-None-Match` and must not cache authenticated pages, `/api/online`, or `/api/chat/actions` as whole pages. The program sets cache headers for those endpoints itself.

### Server Sizing and Costs

These estimates use Tencent Cloud Lighthouse plans in Hong Kong, China, with a Windows Server image for Classic ASP and a Linux image for Go. Prices were checked on December 3, 2026, and are in Chinese yuan (CNY). Each plan lists CPU cores, RAM, SSD system disk capacity, peak public bandwidth, and the monthly data allowance. [Tencent Cloud plans and discounts](https://cloud.tencent.com/document/product/1207/73452)

| Target concurrent players | Classic ASP (Windows Server) | ASP monthly and annual cost | Go (Linux) | Go monthly and annual cost |
| --- | --- | --- | --- | --- |
| 50 | 2 CPU cores, 4 GB RAM, 70 GB SSD<br>30 Mbps, 2,048 GB/month | ¥115/month<br>¥1,380/year | 2 CPU cores, 2 GB RAM, 40 GB SSD<br>20 Mbps, 512 GB/month | ¥38/month<br>¥456/year |
| 100 | 2 CPU cores, 4 GB RAM, 70 GB SSD<br>30 Mbps, 2,048 GB/month | ¥115/month<br>¥1,380/year | 2 CPU cores, 2 GB RAM, 50 GB SSD<br>30 Mbps, 1,024 GB/month | ¥54/month<br>¥648/year |
| 300 | 4 CPU cores, 8 GB RAM, 180 GB SSD<br>30 Mbps, 5,120 GB/month | ¥480/month<br>¥4,896/year | 2 CPU cores, 4 GB RAM, 70 GB SSD<br>30 Mbps, 2,048 GB/month | ¥90/month<br>¥1,080/year |
| 500 | 4 CPU cores, 16 GB RAM, 220 GB SSD<br>35 Mbps, 6,144 GB/month | ¥670/month<br>¥6,834/year | 4 CPU cores, 8 GB RAM, 180 GB SSD<br>30 Mbps, 5,120 GB/month | ¥320/month<br>¥3,264/year |
| 1,000 | 8 CPU cores, 16 GB RAM, 300 GB SSD<br>40 Mbps, 7,168 GB/month | ¥1,050/month<br>¥10,710/year | 4 CPU cores, 16 GB RAM, 220 GB SSD<br>35 Mbps, 6,144 GB/month | ¥430/month<br>¥4,386/year |

Both columns give starting budgets for testing on a single server. The Windows estimates allow extra resources for the operating system, IIS, and polling. The Go estimates start with smaller instances for light, everyday chat. For the same 4 CPU cores, 8 GB RAM, 180 GB SSD, 30 Mbps, and 5,120 GB/month, the Windows Server plan costs ¥480/month and the Linux plan costs ¥320/month. This price difference reflects the choice of operating system image. Test each version with its actual workload to determine capacity.

The table above lists cloud plans and prices from December 3, 2026, not the minimum performance requirement of the current source. Based on the December 28, 2026 measurements, a site with 1,000–1,500 normally active concurrent players (a medium-to-large site) can start with **2 CPU cores, 4 GB RAM, and 10 Mbps outbound bandwidth**; the 4-core 16 GB tier is a more generous configuration. See [Performance, Bandwidth, and Capacity](#performance-bandwidth-and-capacity) for bandwidth and player estimates.

Annual estimates for entry-level plans use the monthly price multiplied by 12. Eligible Hong Kong general-purpose plans assume a 15% discount for 12 months. Check the final price in the console for both purchases and renewals. Software licenses, domains, off-site backups, and excess traffic cost extra. Public connections from entry-level Hong Kong instances to mainland China may experience higher latency or packet loss. Test the route first if your players are in mainland China. [Tencent Cloud billing and network routes](https://cloud.tencent.com/document/product/1207/73452)

Configure the application to admit the target number of players before testing. The room limits in the classic samples require splitting 1,000 players across rooms. For Go, choose a build licensed for the target count. Use the same room distribution and activity rate for both versions. Check latency, errors, and disconnects at each load level, then adjust the server specifications based on the results.

### How Site Owners Can Choose

- **Player experience and billing.** On sites with active chat, song requests, and trading, Go removes the polling delay for new messages. Test public chat with two player windows. Then retry a completed paid song request and a completed Holy Water order, following the respective workflows and reusing each original order. Check receipts and balances to confirm each order was charged only once.
- **Busy rooms and bandwidth.** Each public message requires a separate delivery to every recipient window in the room. Even with fewer polls, reserve outbound bandwidth for message delivery and media playback. Before launch, simulate speakers, listeners, and song requests using the expected peak distribution across rooms. Measure both in-room latency and outbound traffic. For sizing by bandwidth and concurrent players, see [Performance, Bandwidth, and Capacity](#performance-bandwidth-and-capacity).
- **Deployment and data.** Both ASP samples use Jet to access local Access database files. The Go package includes an HTTP server and SQLite and runs directly on Windows or Linux. Site owners maintain configuration, templates, assets, and logs. SQLite's WAL mode allows concurrent reads and writes, with one write transaction at a time per database. If players frequently bank points or transfer funds, measure write wait times and practice restoring a consistent snapshot. Prefer a CDN/OSS for static assets, choose bandwidth from [Performance, Bandwidth, and Capacity](#performance-bandwidth-and-capacity), and do not size the server solely from the cloud plan's CPU/RAM tier. [Data and Backups](#data-and-backups) · [SQLite WAL concurrency](https://www.sqlite.org/wal.html#concurrency)
- **Permissions, addresses, and costs.** Test administrator privileges separately with the site owner and deputy accounts. Check that login logs behind a proxy record the player's IP address. Choose a license based on peak concurrent players and the public domain or IP address plus port. Budget for the price difference on upgrades, renewals, and paid remote assistance. [Public Access](#public-access) · [Licensing and Support](#licensing-and-support)
- **Migrating an existing site.** The public v1.1.3 package contains executables, configuration, templates, and static assets. It includes neither an Access/MDB importer nor server source code. Back up your old database and custom code first. Use a separate instance to verify player records, deposits, and items and to assess the changes needed to retain custom gameplay. If your existing site remains stable at peak times, you can keep running it while you weigh the cost of a trial migration against the player experience.

## Licensing and Support

| Edition | Licensed concurrent players | Price (CNY) |
| --- | ---: | ---: |
| Free | 20 | ¥0 |
| Trial | 50 | ¥199 |
| Standard | 100 | ¥399 |
| Advanced | 200 | ¥699 |
| Professional | 500 | ¥1,299 |
| Flagship | No limit compiled into the program | ¥1,999 |

All editions offer the same gameplay. The player count is the maximum number of players the license allows online at once. Consider your server configuration and load test results when choosing an edition. The Flagship edition still uses `cache.max_online` to control admissions at runtime. For builds tied to a specific address, the license covers the agreed domain name or IP address together with the external port.

Every edition includes documentation, deployment guidance, and free bug fixes and feature upgrades for the first year. Remote deployment assistance costs extra. You can pay the price difference to move up one tier or upgrade directly to Flagship from any tier.

| Service from the second year onward | Annual fee |
| --- | ---: |
| Bug fixes | 30% of the edition price |
| Feature upgrades | 30% of the edition price |
| Bug fixes and feature upgrades | 50% of the edition price |

Renew only the services you need. You can keep running the version you received after support expires. For purchases, changes to your licensed address, deployment assistance, or custom features, contact the [project author](https://github.com/yuwenlong).

## FAQ

- **What if the port is already in use?** Change `server.port` in `conf/config.toml` and restart the server. If you use a reverse proxy, update its upstream address as well.
- **Why am I getting HTTP 403?** If every page returns 403 and your license is tied to an address, check the public domain name or IP address, the external port, and the `Host` header and protocol forwarded by the reverse proxy. Some pages require a specific character role or status. Check the requirements shown on the page.
- **What if I forget the site owner password?** If you set a recovery password, select **Reset password** on the login page and enter your username and recovery password. Sign in with the temporary password and follow the prompts to set a new one. For help, contact the [project author](https://github.com/yuwenlong).
- **How do I customize the interface?** Edit the stylesheets, scripts, and images in `static/`, then refresh the page. If your browser still shows cached files, do a hard refresh. Restart the server after editing HTML in `templates/`.
- **Why are page loads slow or traffic high?** Built-in first-screen caching and 304 rules apply: a cold `/login` is about 290 KB, a cold `/chat` about 253 KB, and a warm `/chat` reload about 35–40 KB; `/api/chat/actions` has a 10-minute private cache and ETag, and `/api/online` returns 304 when the roster is unchanged. Make sure the reverse proxy preserves `Accept-Encoding`, `Vary`, `ETag`, and `If-None-Match`, then serve `/static` from a CDN/OSS. If bandwidth is still limiting, compare your outbound bandwidth and concurrent players with [Performance, Bandwidth, and Capacity](#performance-bandwidth-and-capacity).
- **How many players can a 2-core 4 GB server support, and how much bandwidth do I need?** Measured usage is about 56 MB at idle and about 112 MB with 1,000 players online, with active broadcasting around 0.145 cores under 2-core simulation, so CPU and memory are not the main bottleneck. At roughly 25–35 MB/day/user of normal active traffic, **1,000–1,500 concurrent players** (a medium-to-large site) should start with **10 Mbps** outbound bandwidth; heavy activity or room flooding may need 20–50 Mbps or 100 Mbps. 3M/5M suits lower activity or idle/light use, and 200M peak pay-by-traffic incurs per-GB charges. For more operational headroom, use 4 CPU cores and 8 GB RAM. See [Performance, Bandwidth, and Capacity](#performance-bandwidth-and-capacity).
- **Can I run multiple sites on one machine?** Give each process its own working directory, port, and database path.
