# The Chase — Product spec (v1)

The rules of the game. `BRAND_BOOK.md` §1 has the story and cast; this file says what the app
does. Where they differ, **this file wins on mechanics** and the brand book wins on look and voice.

## In one sentence

A walking trivia game: players visit real places in their city, answer a multiple-choice
question at each one to recover a Diamond Beacon for Mr. Chase and Aero, and every player
earns coupons for local businesses.

## Game modes

| | **Free roam** | **Timed route** | **Live event** |
|---|---|---|---|
| What | Self-guided tour: learn about the city, at your own pace | A fixed route of locations, raced against the clock | A city-wide game on a set date and time; everyone plays together |
| Clock | No | Yes: starts at the first location, stops at the last | Yes |
| Wrong answer | Try again, no penalty | **+5 s, try again** until correct | **+5 s, try again** until correct |
| Win condition | Collect every beacon in the city over time (progress, badges) | Fastest total time on the route leaderboard | Fastest total time on the **live** event leaderboard |
| Main-board points | 25 per beacon, first collection only | Yes (×1, free and paid alike) | Yes (×1) |
| Price | **Free** | Some free (e.g. a starter route per city), some paid | **Paid ticket** |
| Steps counted | Yes | Yes | Yes |

**Paid games come in two kinds:**
- **Themed routes** for an audience (e.g. kids, history, foodies, nightlife). Anyone can buy one and play it solo.
- **Private group games** bought by **one organiser** for a set number of players (school class,
  company outing, bachelor party). The organiser picks one of your routes **or builds their own**
  (see *Creating games*). The group gets a join code; players join free.
  Adults (18+) each play **on their own phone**, solo, on a private group leaderboard. **These never
  count towards the main leaderboard.** Groups with under-18s (school classes, youth groups) play in
  teams with one adult per team instead (see *Schools and youth groups*).

**Paid never means more points.** A paid route earns exactly the same main-board points as a free
one. What you pay for is the route itself plus perks: route badges, cosmetics and Season rewards
(see *Money*).

**Exclusive prize games** are a fourth, invite-only kind: you invite top and Hall of Fame players
(via the in-app inbox) to play for big prizes. They have their own leaderboard **and** count towards
the main leaderboard.

## Creating games

Three kinds of creator:

| Creator | Can make | Visible to | Checks | Main-board points |
|---|---|---|---|---|
| **The Chase (you)** | Free routes, paid themed routes, live events, exclusive prize games | Everyone (or invited, for prize games) | You write and check every question | Yes |
| **Verified company** (school, employer, event agency, tourist office) | Private group games | Only people they invite | Business verification once, then auto-checks per game | No |
| **Player** (18+) | Private group games | Only people they invite | Auto-checks per game | No |

**Creator tool** (in the app): pick a city, drop beacon locations on the map, write a multiple-choice
question per location (1 correct + 3 wrong answers, optional "did you know"), set a par time, number of
players and date window, pay, and share the code. Aero's story lines are fixed and added automatically.

**Rules for player and company games**
- **Private only.** Never listed publicly, never searchable; joinable only by invite.
- **Creators must be 18+** (age confirmed at sign-up). Under-18s have no account of their own: they
  only ever play as a **child profile on an adult's phone** (see *Families*).
- **Automatic checks before a game goes live:** blocked words and offensive content in questions and
  names; locations must be public places (no homes, private property, schools after hours, motorways,
  railway tracks, water edges or construction sites); locations must be reachable on foot; a maximum
  walking distance between beacons. A game that fails is not published, and the creator sees why.
- **Report button** on every game and invite. You review reports and can take a game down or ban a
  creator. Three upheld reports = creator can no longer make games.

## Trusted invites

A player should only play with people they know or with a well-known company.

- **Verified companies** go through business verification (company registration number, website,
  work email) and get a **verified badge** on their profile and invites.
- **Players can only invite people they know:** friends in the app, phone contacts (only if the player
  allows contact access) or a join code shared in person. No inviting strangers by username, and no
  public "looking for players".
- **Every invite shows who sent it:** name, photo, verified badge (if any), account age, games hosted
  and rating, plus where and when the game takes place. Buttons: **Accept**, **Decline**, **Report**,
  **Block**.
- **Block** stops that creator from inviting or messaging the player again. Blocked and reported
  creators are never told who blocked or reported them.
- Invites from someone who is **not** a friend, contact or verified company show a clear warning:
  "You don't know this person. Only join games from people you know or verified companies."
- Players never see each other's exact location, phone number or email, only name, photo and
  leaderboard times.

## Core loop (one location)

1. The map shows the next beacon (`marker-beacon`).
2. The player walks there. Within the **GPS radius** (≈ 30–50 m) the question unlocks; it can't be
   opened from further away.
3. A multiple-choice question appears, on the city, general knowledge or pop culture.
4. **Correct** → points, beacon collected (`marker-collected`), a short scripted line from Aero.
   **Wrong** → in timed modes **+5 s**, then the player answers again. No skipping and **no hints**.
5. Next location. After the last one: results screen with total time (including penalties), rank, steps
   walked and coupons earned.

## Rules

- **Solo only** at launch: one player, one phone, one score. Friends can still race each other's
  times and ghost runs (see *Friends*).
- **Account required** (Sign in with Apple, Google or email) before playing. **Accounts are 18+ only**
  (see *Age check*). Under-18s play only as child profiles on an adult's phone (see *Families*).
- **Online required** throughout a game: no offline mode. If the connection drops, the game pauses with
  a reconnecting screen; the clock keeps running (it is measured server-side).
- **Steps** are a stat only: steps per game and lifetime steps on the results screen and profile. They
  never affect score or rank.
- **No hints.** Aero tells the story, but doesn't help answer questions.
- **Aero** speaks in **scripted story beats**: at the start, at each beacon and at the end. Mr. Chase
  appears through the telepathic link.

## Points and leaderboards

**Time decides every game; points add games up.**

Every timed game has its own leaderboard ranked by **total time**, measured to the millisecond:
elapsed time + 5 s × wrong answers. Live events show the leaderboard **live** while they run.

Each game also earns **points** for the **main leaderboard**:

```
points = beacons collected × 100 × speed factor × game multiplier
speed factor    = par time ÷ total time, capped between 0.5 and 2.0
game multiplier = 1.0 for every game (free route, paid route, live event, exclusive prize game)
free roam       = 25 points per beacon, the first time it is collected (no clock, no multiplier)
```

- **Par time** is set per route by the route author (expected walking + answering time). Later it can
  be tuned to the median player time.
- Example: 10-beacon route, par 60:00, finished in 45:00.000 →
  10 × 100 × 1.333 × 1.0 = **1,333 points**, whether the route is free or paid.
- **Best score per route counts.** Replaying a route only adds the difference if you beat your best,
  so farming one route doesn't work. Each live event counts once.
- Points are calculated from millisecond times. Ties go to whoever reached the total first.
- **Private group games are excluded.** Free routes, paid routes, live events, exclusive prize games and
  free roam all count.
- Paid routes earn the **same** points as free routes, so nobody can buy a better rank. Paid routes
  are sold on their theme, badges and rewards instead.

**Main leaderboard** views: **worldwide**, **per country**, **per city** (a player's city total
counts only games played in that city).

**Hall of Fame** (per city): the city's all-time **top 10 by points**. Spots can be lost: anyone who
earns more points takes the place.
- **Heads-up:** when another player gets within 10% of a Hall of Fame member's points, the member gets
  an inbox message and push notification: "Someone is catching up on your Hall of Fame spot in
  Antwerp. Play a game to defend it." It suggests a route the player hasn't beaten yet. Sent at most once a week.
- Hall of Fame and top main-board players are the pool for **exclusive prize game** invites.

**Invites and messages** go only to the **in-app inbox** (with optional push notifications), never to
email. Players can turn prize-game invites off in settings. Sign-in email is used for the account
only (GDPR).

## Coming back (retention)

Collecting every beacon once must not be the end. Four things bring players back:

| | What | Notes |
|---|---|---|
| **Rotating beacons** | A changing set of beacons is active each day/week; some locations swap in and out | Rotation costs no new writing. Each location has a **pool of 3–5 questions**, so a revisit gets a different question. Free roam points still count only the first time a beacon is collected; rotated beacons earn Season points and streak progress |
| **Story seasons** | A new Aero and Mr. Chase chapter every month (or quarter): new scripted lines, a themed route, Season rewards | Free track for everyone, optional paid track (cosmetics only) |
| **Streaks & challenges** | Daily/weekly streaks and challenges like "collect 3 beacons this week" or "walk 10,000 steps on routes" | Built on walking and beacons, not on new questions. Streaks forgive one missed day per week |
| **Live events** | A regular (e.g. monthly) city-wide event | Paid ticket, see *Game modes* |

A short daily game (10–15 min, a few nearby rotating beacons) sits next to the longer weekend routes.

## Friends (at launch)

Still solo play (one player, one phone, one score), but players can play **against** friends:

- **Race a friend's time:** challenge a friend to beat your time on the same route. Async, sent
  through the in-app inbox. Friends only (see *Trusted invites*).
- **Ghost runs:** while you play a route, a friend's ghost moves along the map showing where they
  were at that point in **their finished run**. Ghosts are recordings of completed runs only, never
  anyone's live position, and only friends' ghosts are shown.
- **Friends leaderboard** on every route.

## Money

**Principles:** free to play and the free game stays complete; paying never buys points, rank or
answers; never take away something that was free; all prices in **real euros** (no in-game currency);
always show the price before purchase.

### Launch timing

- **First 6 months after launch: free for players.** No ads, no Chase Pass, no paid routes or event
  tickets. The goal is players, partners and reviews.
- **Groups pay from day one:** Private Group Games are sold to companies and parties, and yearly
  licences to schools (after one free class trip); they cover running costs during the free period.
- **Partners join free** during the same 6 months, then move to a monthly fee.
- **Funding:** the free period (running costs ~€100–500/month at the start) is to be covered by
  startup grants (e.g. VLAIO in Flanders) or investors.
- After 6 months: ads, Chase Pass, paid routes and event tickets switch on. Players get notice in the
  app beforehand; nothing that was free in free roam or the free starter routes becomes paid.

### Income sources (all four matter in year one)

| Source | What they buy | Price (incl. VAT) |
|---|---|---|
| **Players** | Chase Pass, Remove ads, paid themed routes, live event tickets, extras | See *Player prices* |
| **Groups** (companies, parties, adult groups) | Private Group Games | Sliding, minimum 10 players: **10–19 players €6 each · 20–49 €5 each · 50+ €4 each**. See *Groups and companies* for self-built games and company extras |
| **Schools & youth groups** | Yearly school licence, unlimited class trips | **By pupils:** up to 250 **€199** · 251–750 **€349** · 751+ **€499** a year. **One free class trip** first. See *Schools and youth groups* |
| **Business partners** | Basic, Featured or Sponsor package | **Monthly fee** after the free start: **€29 / €59 / €99**. See *Partners* |
| **Cities & tourism boards** | Official city routes (one-off build fee + yearly upkeep), sponsored free live events, anonymous visitor stats reports | Quoted per city. Some cities get free launch help in exchange for promotion |

**Visitor stats reports** only ever contain anonymous, grouped numbers per area and time (never
individual players or routes) and need a privacy review (GDPR, DPIA) before the first one is sold.

### Player prices

| Item | Price | Notes |
|---|---|---|
| **Chase Pass** | **€3.99/month** or **€29.99/year** | **7-day free trial**, with a reminder before the first charge. Includes: no ads, one themed route free per month, early access to event tickets, Season paid track, exclusive Aero and map looks, detailed stats, extra partner coupons, free streak protection |
| **Chase Pass Family** | **€6.99/month** | Up to 5 people |
| **Remove ads** | **€9.99 once** | Removes all ads forever, nothing else |
| **Paid themed route** | **€2.99** | Foodie, history, nightlife (18+) etc. Same points as a free route |
| **Live event ticket** | **€4.99** | Pass holders get early access. Some events are free when a sponsor or city pays |
| **Gift a route or Pass** | Same price as buying it | Sent to a friend through the in-app inbox |
| **Streak protection** | **€0.99** (3 for **€1.99**) | Keeps a streak alive on a missed day; Pass holders get **2 free a month** |
| **Cosmetics** | **€0.99–€2.99** | Aero looks, trail colours, beacon effects, map themes, profile frames |
| **Own private game** (18+ player builds it) | **€19.99 flat** | Up to 20 players; see *Groups and companies* |

**Ads** (from month 7, never during a game or timed run): results screen, optional reward ads (bonus
cosmetic or Season progress, never points or answers), a small banner on the map browse screen.
Partner coupons are rewards, not ads: everyone gets them, paying or not.

### Partners

| Package | €/month | What they get |
|---|---|---|
| **Basic** | **€29** | Their coupon in every nearby player's wallet + a partner pin (`marker-partner`) on the map |
| **Featured** | **€59** | Basic + highlighted on results screens and route pages in their area |
| **Sponsor** | **€99** | Featured + a **sponsored beacon** at their door with a question about their place |

- **Partner dashboard** (web): coupons given, coupons redeemed, and players passing their beacon per
  month. Anonymous, grouped numbers only, never individual players. This is what keeps partners paying.
- Coupons for alcohol or 18+ venues are never shown to child profiles or school games.

### Groups and companies

- **Group price** (minimum 10 players): 10–19 players **€6** each, 20–49 **€5** each, 50+ **€4** each.
- **Own private game** built by an 18+ player in the creator tool: **€19.99 flat**, up to 20 players.
- **Company extras** (team building, invoiced): **custom route** built by The Chase around their office or
  event with their own questions (from **€299**), and **company branding** (logo and colours on the game
  and certificates; price to set).

### Early players (founders)

When money features switch on after the 6 free months, everyone who played in the free period gets:
- a permanent **Founding Explorer** badge and an exclusive Aero look;
- **one free month** of Chase Pass (on top of the 7-day trial);
- a **founder price** of **€2.49/month for life** if they start the Chase Pass within the first month.

### Countries and prices

Same euro prices across the eurozone. Outside it (e.g. UK, US) Apple's and Google's matching local price
tiers are used, cheaper in lower-income countries. Prices shown include VAT.

### Refunds and EU rules

- **Paid routes and tickets:** at checkout the player ticks "Start now — I understand I lose my 14-day
  right to cancel once I start" (EU digital content rule). Store refunds follow Apple's and Google's
  processes.
- **Chase Pass:** cancel any time in the store; the trial reminds the player before the first charge.
- **Cancelled live event** (storm, too few players): automatic **full refund**, or the player picks a
  **free ticket to another event** instead.

### Year-one target (suggested, to confirm)

An example for **month 12** (6 paid months in), with about **5,000 monthly players** across the
launch cities. Amounts are after VAT and store fees.

| Source | Assumption | €/month |
|---|---|---|
| Partners | 30 partners, average €45 | 1,350 |
| Live events | 1 event, 150 tickets | 525 |
| Group games | 4 groups of 25 players | 500 |
| Paid routes | 3% of players buy one | 315 |
| Company custom routes | 1 per month | 300 |
| Chase Pass | 2% of players subscribe | 280 |
| School licences | 10 schools, average €300/year | 250 |
| Ads | small at this size | 100 |
| **Total** | | **≈ 3,600** |

**Partners, events and groups bring most of the money at the start.** Player purchases grow with the
number of players. Suggested goal: **€3,500/month by month 12**, which means signing about 30 partners
and 10 schools in year one.

### Prizes

Exclusive prize game prizes come from **partners and sponsors** (products, vouchers, experiences),
never cash from The Chase, and never a prize pool paid from entry tickets (gambling rules).

### Payments

- Player purchases go through Apple and Google in-app purchases (15% fee in their small-business
  programmes, 30% above that).
- Group bookings by schools and companies, partner fees and city contracts are invoiced outside the
  app (e.g. website + Stripe or bank transfer). Check Apple/Google rules for each before launch.

## Adults (18+): solo play

What keeps adults playing on their own:

- **Health app sync:** steps and distance from every game go to Apple Health / Google Fit (only with the
  player's permission). Steps still never affect score.
- **Share cards and Year recap:** a shareable results card after each game (time, beacons, steps, city
  map; never the player's live location or home), and a yearly "Your city year" recap.
- **Commute and lunch routes:** 10–15 minute routes near work or on the way home, next to the daily
  rotating beacons.
- **Night-out routes (18+):** date-night, after-work and pub-quiz style routes that end at a partner bar
  or restaurant. Marked 18+, age confirmed, with the evening safety warning.
- **Tone is set per route:** history routes are informative like a good tour guide; nightlife and
  pop-culture routes are witty and cheeky. Never childish or school-like on adult routes.

## Families: children with an adult

**Children (under 18) only play with an adult present.**

- **Child profiles on the adult's phone.** The adult (18+) account adds up to **5 child profiles**
  (first name or nickname and age band only, never photos or birthdates). The family plays together on
  the adult's phone, so the adult is always physically there. Children never get a login, inbox,
  invites, friends, public profile or their own phone in the game.
- Before each family game the adult confirms: "I'm with the children and responsible for them."
- **Family routes:** shorter, daytime only, kid-level questions and fun "did you know" facts. Family
  routes end before dark. Accessibility labels (step-free, buggy-friendly) are not in v1.
- **Kid-friendly coupons:** ice cream, toy shops, museums, zoos, family restaurants. Never alcohol,
  nightlife or 18+ partners while a child profile is playing.
- **No ads** while a child profile is in the game, and **only the adult can buy**, protected by Face ID /
  fingerprint / password. Families can play for free; Chase Pass Family is optional.
- **Family scoring:** the family answers together as one **family team**, with its own family score.
  Family games never count towards the adult's solo main leaderboard.

**Family leaderboards** (families compete with each other):
- Shown to others: **family team name** (checked for bad words and personal details) **and home city**
  only. Never children's names, ages or photos, and never the adult's name.
- Boards: **per family route**, **per city**, **worldwide**, and a **Monthly Family Cup** with prizes
  from partners (e.g. zoo or museum tickets).

## Schools and youth groups

For primary schools (6–12), secondary schools (12–18), and youth groups such as scouts and youth clubs.
Students and groups who are all 18+ just play as a normal Private Group Game.

**Always an adult per team (all ages).** The family rule applies to classes too: pupils never play on
their own phones and never without an adult right there.

- The class splits into **teams of up to 6 pupils**, each with **one adult** (teacher, parent volunteer
  or guide). The team plays on that adult's phone.
- **Every team adult has their own quick 18+ account** and joins the class game with the class code, so
  the school knows exactly which adults are on the trip.
- Pupils have **no accounts and no profiles**. A team has a team name (checked for bad words); pupils
  can be added as first names or nicknames for the class results only, deleted after the trip.
- No ads, no purchases and no partner coupons for alcohol or 18+ partners in a school game. Coupons, if
  any, are kid-friendly and go to the team adult's wallet.
- School games are private and never count towards any public leaderboard.

**Teacher tools** (the organising teacher, on their own account):
- **Live team map:** where each team (its adult's phone) is, only during the game and only for their
  own class.
- **Message and recall:** message all teams, set a meeting point, end the game for everyone.
- **Results and certificates:** class leaderboard, printable certificates, what each team learned.
- **School-subject routes:** routes tied to subjects (history, languages, geography) with teacher
  notes. These need extra writing time: start with one per launch city.

**Buying:** the school buys a **yearly licence by school size** (unlimited class trips), invoiced to the
school outside the app. Every school gets **one free class trip** before buying. Schools are verified
companies (see *Creating games*).

## Age check

- Birthdate asked at sign-up, plus Apple's and Google's age signals where available. Under 18 → no
  account; the app explains that children can play in a parent's or guardian's family profile.
- 18+ night-out routes ask the player to confirm their age again before starting.

## Cities and progress

- The app detects the player's city and shows **that city's games**: free roam, routes and events.
- Progress is stored **per city**, per player. Visiting another city keeps the progress from earlier
  cities, and the player sees the new city's games alongside.
- Profile shows each city played: beacons collected out of the total, routes completed, best times, steps.

## Prizes: coupons

- **Every participant gets coupons** after **every** game, win or lose: free roam tours, routes, events,
  private group games and prize games. They come from local shops, bars, restaurants and businesses
  (partners, `marker-partner`).
- Coupons are **available immediately** after the last question is answered and the game or tour ends,
  on the results screen and in a **Coupons wallet**.
- A player gets **all coupons that are active** for that game's city at the moment it ends. Expired
  coupons are never given out (this matters for private games booked in advance).
- **Each partner sets its own expiry date.** The wallet shows it and warns 2 days before.
- Redeemed by **showing the screen**: a coupon screen with a live countdown or animation so a screenshot
  can't be reused; staff tap to mark it used. One use per coupon.

## Content

- **Capacity:** the founder can write and check **fewer than 50 new questions a month**, so content
  must last: question pools per location, rotating beacons, and new cities launched with one strong
  free starter route first rather than a full set of beacons.
- **Now:** the founder writes and checks every route and question per city. AI is used for
  **translation and spell-checking**, and every translation is reviewed before it goes live.
- **Soon (needed for several launch cities):** AI drafts location-based questions from photos and
  location data, always checked by a person before publishing. Checking is much faster than writing.
- Each location has a pool of **3–5 questions**; the player gets one they haven't answered yet.
- Every question has: location (lat/lng + radius), category (city / general / pop culture), 1 correct
  and 3 wrong options, and a short "did you know" fact shown after a correct answer.

## Launch

- **Platforms:** iOS and Android.
- **Audience:** adults (18+) playing solo, plus families: children play only with an adult, as child
  profiles on the adult's phone.
- **Cities:** several cities at once: several Belgian cities plus major cities abroad.
- **Languages:** English, Dutch, French, German, Spanish, Portuguese.

## Not in v1

Team play, hints, AI chat with Aero, AR, public player-made games, steps affecting score, offline
play, email marketing, direct chat between players.

## Safety

**Warnings the app shows**

| When | Warning |
|---|---|
| First launch and the start of every game | "Stay aware of your surroundings. Watch for traffic and never use your phone while crossing the street." |
| Joining any private game | "Only play with people you know or verified companies. Meet in public places. Tell someone where you're going." |
| Invite from someone not in your friends or contacts | "You don't know this person. Only join games from people you know or verified companies." |
| Moving fast (bike, car) | Questions stay locked: "Stop somewhere safe to answer." |
| Evening game or nightlife route | "It's getting dark. Stay in well-lit areas and keep your group together." 18+ routes need a confirmed age |
| Phone battery below 20% | "Battery low. Make sure you can still get home and contact someone." |
| Creating a game | "Choose public, safe places. Your game is checked before it goes live, and players can report it." |

**Other safety rules**
- Questions never unlock while the player is moving fast (e.g. on a bike or in a car).
- Nightlife and pub routes are marked **18+** and require a confirmed age.
- Routes avoid private property and dangerous crossings; live events have an end time before dark
  unless they're explicitly night events.

## Open questions

1. Player cap per live event, and how far ahead tickets can be bought.
2. Company branding price, and how long a partner contract runs (monthly vs. yearly with discount).
3. Confirm the year-one target (€3,500/month suggested).
4. Free roam badges: which milestones (e.g. 25 / 50 / 100% of a city's beacons)?
5. Business verification: done by you by hand, or by an external service?
6. Which grants or investors to approach for the free period.
