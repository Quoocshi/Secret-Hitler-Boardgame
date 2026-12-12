# Secret Hitler

Secret Hitler is a social deduction game for **5–10 players** with a Vietnamese interface for desktop browsers. Each player gets a secret role. As the group nominates leaders, votes on governments, and enacts policies, players must decide whose story to trust.

![The game board during a vote on a proposed government](docs/screenshots/vote.png)

## How to play

1. Enter your name, select **Create room** (*Tạo phòng*), and share the room code with your group. No account is required.
2. Other players enter their names and the code, then select **Join room** (*Vào phòng*). Once at least five players have joined, the host can select **Start game** (*Bắt đầu ván*).
3. Check your role in private. The President nominates a Chancellor, and everyone discusses the proposed government before voting **JA** (yes) or **NEIN** (no). Individual votes stay secret until voting ends.
4. If the government wins the vote, the President draws three policy cards and discards one. The Chancellor chooses which of the remaining two policies to enact. The group can then compare the enacted policy with each leader’s account of the cards they saw.

## Screenshots

| Create or join a room | Five-player lobby |
| --- | --- |
| ![Home screen with name and room code fields](docs/screenshots/home.png) | ![The host is ready to start a five-player game](docs/screenshots/lobby.png) |

### Legislative session

Everyone can see the election results. At this stage, only the President can see all three policy cards.

![The President’s view when choosing a policy card to discard](docs/screenshots/policy.png)

## Run locally

Open two PowerShell windows at the repository root.

**1. Start the Spring Boot server** on port 8080. These commands extract the compatible backend from commit `dab69b1` into `.tools` and run it with the included Maven Wrapper.

```powershell
if (!(Test-Path .tools/demo-dab69b1/Backend)) {
    New-Item -ItemType Directory -Force .tools | Out-Null
    git archive --format=zip --output=.tools/demo-dab69b1.zip dab69b1 Backend
    Expand-Archive .tools/demo-dab69b1.zip -DestinationPath .tools/demo-dab69b1
}
Set-Location .tools/demo-dab69b1/Backend
$env:DEBUG = 'false'
.\mvnw.cmd spring-boot:run
```

**2. Start the Next.js frontend** in the second window.

```powershell
Set-Location frontend
npm.cmd install --no-save
npm.cmd run dev -- --hostname localhost
```

Open [localhost:3000](http://localhost:3000). To simulate multiple players on one computer, use a separate browser profile for each player. Tabs in the same profile share a session.

By default, the frontend sends REST requests to `http://localhost:8080` and receives live updates over STOMP/SockJS at `http://localhost:8080/ws`. To change these endpoints, copy [frontend/.env.example](frontend/.env.example) to `frontend/.env.local`, edit both values, and restart Next.js.

**Session recovery** — Reload the page in the same browser profile to resume your session. The server stores rooms in memory, so restarting the backend ends all active games.
