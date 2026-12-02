# Changelog

## v0.4.0-alpha (2026-12-02)
War Weariness from campaigning, nuclear deterrence, a naval rework, stronger ruins, Great Merchants and wonders. Start new games with it.

- **War Weariness rework** (playtest: the Great Bath or Honor made one side nearly immune, a free debuff on the other):
  - It now comes from **campaigning on enemy land** (+2 per turn while any of your military units, except Scouts, ended
    the turn there) and from **losses** (+2 per military unit), plus +5 for declaring war and +3 per city conquered.
    Being at war no longer costs anything by itself: defenders pay only for their losses, phony wars and dogpiles don't
    drain the victim, and losing a city adds nothing (Rally the Nation answers it).
  - While your armies are home it falls by 1 per turn at war, 3 at peace; making peace still halves it. It stops at 50.
  - **Effect:** +2% unhappiness from population per 3 points (max **+33%**, was +50%) and **−3% Production per 10 (max −15%)**.
  - The Great Bath, Honor, the Aztecs, Pax Dei and Total Mobilization now only speed up recovery while your armies are
    home (and scale with game speed), so nothing makes a side immune while it fights.
- **Imperial Strain:** no more free city. Strain = your cities beyond 125% of the rivals' average, rounded down.
- Missiles and atomic bombs that blow up on attack no longer count as lost units for War Weariness.
- **Market Quarter** tile +3 Gold (was +2): it now clearly pays for its upkeep.
- **Great Merchant** worth having: each Customs house brings an exotic luxury (Tea; with 2+ Customs houses also Porcelain;
  with 3+ also Chocolate), and the **Trade Mission** works with any civilization at peace (inside its borders): 300 Gold
  +50 per era, or 150 Science +25 per era.
- **Wonders:** Hadrian's Wall no longer slows enemies (the Great Wall does): a free Palisade in every city, +15% city
  strength. Terracotta Army spawns 3 defenders of your era. Mausoleum: 200 Gold (was 100) and 50 Faith per Great Person
  used, +25% Great People in its city.
- **Barbarian hints** in ruins: +20% Strength against Barbarians for 20 turns (instead of 50 Gold).
- **Nukes:** Anti-Aircraft Guns and Mobile SAMs intercept twice per turn (harder to bait).
- **Naval rework** (playtest: few ships, privateers annoying, frigates too strong):
  - New **Quinquereme** (Classical melee, Optics, 15 strength) and **Monitor** (Industrial ranged, Steam Power, 42 ranged
    strength, +25% vs cities). Lines: Trireme → Quinquereme → Caravel → Privateer → Ironclad → Destroyer, and
    Galleass → Frigate → Monitor → Battleship.
  - **Privateer** no longer captures the ships it sinks; it earns Gold equal to 50% of the damage it deals to ships.
  - **Frigate** 28 → 24 ranged strength, 185 → 200 cost, −25% against land units. Sweden's Regalskepp 30 → 27.
- **Nuclear deterrence** (playtest: whoever gets nukes first just wins):
  - Much more expensive: Manhattan Project 750 → 1200 (half price once any civ has one), Atomic Bomb 600 → 1200,
    Nuclear Missile 1000 → 2000, and every nuke you build makes the next one +300 / +400 dearer.
  - Your people fear them: −2 Happiness per nuclear weapon you own, +10 War Weariness each time you use one.
  - Answers: Anti-Aircraft Guns, Mobile SAMs, Fighters and Jet Fighters get +300% vs nuclear weapons and usually shoot
    them down; Nuclear Missiles can now be intercepted (Guided Missiles still can't). Bomb Shelters at Radio (was
    Telecommunications), 200 Production (was 300), half price once anyone has a Manhattan Project.
- **Ancient ruins buffed:** Gold 50–100 → 100–150, Culture 20 → 40, survivors +1 → +2 Population, training 10 → 20 XP,
  a free Worker on every difficulty (was below Prince only), barbarian-camp hints also give 50 Gold and reach 15 tiles,
  bigger maps, prophecy 33% → 50% of a Great Prophet. New: **ancient scrolls**, +60 Science. (All scaled by game speed.)

**Fortunes extension v0.2.0-alpha** (released together):
- Events come more often: about every 16 turns on Standard (was 25): 12% chance per turn after an 8-turn cooldown.
- New event, the **Wandering Wizard** (Classical to Renaissance, twice as likely as other events): alchemy (200 Gold,
  half the time), a blessing for your fields (+25% growth), burning him (+40 Faith), or the **Meteor** spell for
  300 Gold (or on credit: 15 Gold per turn for 30 turns, scaled by speed): a one-use unit that strikes within 10
  tiles like a small atomic bomb (blast radius 1).

## v0.3.2-alpha (2026-11-20)
Simpler, rarer Quarters: one terrain bonus each and one Quarter per 4 Population. Start new games with it.

- **Quarters, simpler and fewer** (playtest: too many, and planning a city took ages):
  - Base yield +2 (was +1); the Sacred Grove +2 Faith, +1 Culture.
  - One adjacency each: Academy +1 per Mountain, Market +1 per luxury resource, Sacred Grove +1 Faith per Forest,
    Artisan +1 per Mine, and every Quarter +2 next to a natural wonder. Gone: other Quarters, Great Person improvements,
    Jungle, Rivers, Quarries, Lumber mills, Mountains for the Sacred Grove.
  - **Quarter Slots:** a city has one slot for every 4 Population, and each Quarter uses one (replaces "needs 3 population").
  - The Inca Intihuatana keeps +2 Faith per adjacent Mountain on top of the Forest bonus.

## v0.3.1-alpha (2026-11-20)
Natural wonders become a gameplay point, plus a big balance fix for Korea, Egypt, Byzantium and Mali. Start new games with it.

- **Fix (big):** Korea's, Egypt's and Byzantium's +50% Quarter bonus and Mali's +100% boosted *every* yield of the whole
  city that had the Quarter, not just the Quarter's tile. These civs snowballed (AI tests: science victories 70-100 turns
  earlier than in vanilla). Now only the Quarter's own tile gets the bonus, as described.
- **Insight tracker:** banked Insights (earned, tech not researched yet) are listed in your capital's buildings as "Insight: <tech>".
- **Star Gazers** nerfed to 10 Faith per Insight (was 25), and the Faith now shows in the Insight popup (as does the House of Wisdom's Culture).
- **Natural wonders buffed:** their tile yields without a worker, yields are bigger, each one you own gives +2 Happiness, and Academy, Market and Artisan Quarters next to one get +2 (like the Sacred Grove).
- **Expedition:** Tall Tales 60 → 100 Gold, Pilgrimage 30 → 20 Faith.
- **Signature natural wonders:** every natural wonder now has its own effect. Nine give a permanent promotion to units that
  move next to them, like the Fountain of Youth's Rejuvenation (e.g. Mount Sinai +50% XP, Uluru ignores Zone of Control,
  Rock of Gibraltar +1 Movement for ships). The Great Barrier Reef damages every unit that ends its turn next to it, Krakatoa
  damages enemies inside its owner's borders, Old Faithful heals, and Cerro de Potosi gives +1 Gold to all your Mines.
  Full list in the Civilopedia (Natural Wonders) and the guide.

## v0.3.0-alpha (2026-11-20)
15 civilizations, each with a unique ability and 4 unique components. Start new games with it.

- **5 new civilizations:** Persia (Golden Ages), the Inca (hills and mountains), Sweden (alliances: perks last twice as long), the Ottomans (conquest without War Weariness) and the **Zulu** (never Shaken, cheap promotions).
- **Every civilization now has 4 unique components** (was 1–2), in the spirit of the "3rd and 4th unique component" mod but with our own picks. Some are **unique Quarters** (Rome's Castrum, Korea's Jiphyeonjeon, Egypt's Deir el-Medina, the Aztec Teocalli, the Inca Intihuatana) that count as the normal Quarter for everything else.

## v0.2.1-alpha (2026-11-20)
First playtest fixes. Start new games with it: Insight rules changed.

- **Insights fixed and reworked** (from the first playtest: they fired late, in bunches, "due to constructing Monument", and even for techs already researched):
  - Checked at the **start of every turn**, and only for techs you haven't researched yet. No more Insights (or Star Gazers / House of Wisdom bonuses) for known techs.
  - An Insight now makes its tech **cheaper to research** instead of adding progress. You can earn it long before you research the tech; nothing is wasted, and the research cost shows the discount.
  - A short **"Insight!" popup** tells you which tech got cheaper and why.
  - **Science pace back to roughly vanilla:** Insights are now **33%** (Babylon 50%) and techs cost **+33%** (was +25%). About 20 of the easiest conditions are harder (Masonry ← a Palisade, Civil Service ← capital at 10 population, Education ← 3 Academy Quarters, Architecture ← 6 Quarters, Fertilizer ← 3 Windmills…).
  - Known quirk: while you research a tech with an Insight, the tech screen shows every tech with that discount (the research itself is correct).

## v0.2.0-alpha (2026-11-20)
Built on v0.1.0-alpha. Start new games with it: rules changed, so ongoing v0.1 multiplayer games should finish on v0.1.

- **Great People meet Quarters**: Academy, Market, Artisan Quarters and Sacred Groves give 1 Great Scientist / Merchant / Engineer / Artist point per turn, and +2 to their yield for each adjacent Great Person improvement. Cluster your Great People around your Quarters.
- **Liberty and Freedom fixes**: Citizenship also gives +1 Happiness per Quarter; Meritocracy −10% unhappiness from population (was −5%); Constitution also +2 Culture per Great Person improvement.
- New wonders: **Grand Bazaar** (Guilds: Market Quarter tiles +2 Gold +1 Culture), **Palace of Versailles** (Economics: Golden Ages 25% longer, Golden Age focus twice as strong), **Crystal Palace** (Scientific Theory: one extra Legacy in every later era).
- First-time explanations for human players: a welcome popup on turn 1, and one the first time Imperial Strain or War Weariness appears.
- **How to play** guide in English and Spanish (`HOW_TO_PLAY.md`, `HOW_TO_PLAY.es.md`).
- Insights now cover **every era**: 58 more techs (78 in total; only Agriculture and Future Tech have none), many tied to Quarters and other new systems (Guilds ← Artisan Quarter, Architecture ← own 4 Quarters, Gunpowder ← 5 victories, Nanotechnology ← own 12 Quarters…). The +25% tech cost now applies in every era.
- New event **Casus Belli** when you declare war: *War Fervor* (new units +15 XP for 8 turns) or *Blitz* (+1 Movement for land units for 3 turns), each +2 War Weariness, or *Propaganda* (pay 60 Gold, −5 War Weariness).
- New event **Expedition** when you discover a natural wonder: *Survey* (Science), *Pilgrimage* (Faith + Culture) or *Tall Tales* (Gold); bigger from the Renaissance on.
- New event **Unrest** at −5 Happiness or worse (15-turn cooldown): *Martial Law* (+2 Happiness in garrisoned cities, −10% Production, no rebels, 10 turns), *Concessions* (15 Gold per city: +1 Happiness per city, 10 turns) or *Ignore them* (50% chance of rebels).
- Beliefs pass: weak and situational beliefs buffed (Faith Healers, God of War, Monument to the Gods, Goddess of Love, God of the Open Sky, Fertility Rites, Liturgical Drama, Religious Art, Reliquary). Peace Loving and World Church now count your own followers too, so they work in 1v1.
- New beliefs: **Star Gazers** (pantheon: every Insight also gives Faith), **Holy Groves** (follower: Sacred Grove tiles +1 Faith +1 Culture), **Warrior Monks** (follower: new military units +10 XP), **Pax Dei** (founder: War Weariness recovers faster, Culture per follower city while at peace).

## v0.1.0-alpha (2026-11-20)
Baseline: Unciv **5.0.1** *Civ V – Gods & Kings* ruleset (`yairm210/Unciv@82edba7`).

- Imperial Strain meter (anti-snowball): tech, policy and city-unhappiness costs scale with how far you're ahead in cities.
- War Weariness meter, speed-scaled.
- Comebacks: Rally the Nation event, Call to Arms (Mobilization), Reconstruction when a war ends, Desperate Defence.
- Early game: Palisade building, stronger base city strength.
- Insights: 20 Ancient and Classical techs get a 40% boost for doing something thematic (shown on the tech). Those techs cost 25% more.
- Quarters (light districts): Academy, Market, Sacred Grove, Artisan and Garrison. A city building places a tile that yields without a citizen, plus adjacency bonuses. University, Bank, Workshop and Grand Temple need their Quarter.
- Legacies: each era (and your first city) offers a choice of 3 permanent bonuses, plus a free tech ("Rising Star") for civs behind the tech average.
- Events: Conquest (plunder, integrate or garrison a captured city), Alliance perks on friendship or defensive pact, Golden Age focus.
- Military: Slinger (cheap ancient ranged), Battering Ram and Siege Tower (support units, +30%/+40% vs cities for adjacent melee, capturable), Field Medic (healing support), Mercenary Company (gold-only), morale (Shaken / Emboldened), unit upkeep +5% per era.
- Wonders: Great Bath (War Weariness heals fast), Hadrian's Wall (enemies spend +1 movement in your land), House of Wisdom (Insights also give Culture). Each World Wonder you own makes the next one 5% slower to build.
- Balance: University +25% (was 33%), Research Lab +40% (was 50%), Naval Tradition also gives Gold in coastal cities.
- Civilopedia: a welcome page and articles for every new system.
- Fortunes (separate optional extension): 10 random events (plague, harvest, drought, gold rush, comet, pirates, mercenaries, scholar, great fire, heresy), about one every 25 turns.
- Very Quick game speed (0.5×).
- Balance: Piety no longer exclusive with Rationalism, plus Piety buffs. Honor opener reworked.
- Roster: 6 Gods & Kings civs kept (Rome, Korea, Egypt, Aztecs, Byzantium, Babylon). The 28 others and their unique units/buildings/improvements were removed.
- New civs: Mapuche (anti-leader), Vietnam (defence), Mali (trade and Market Quarters), Poland (two Legacies per era).
- Base civ reworks: Babylon = Insights (60%, no free Great Scientist at Writing), Korea = specialists + Academy Quarters, Rome halves Strain, Egypt +50% Artisan Quarters, Byzantium +50% Sacred Groves, Aztecs recover from War Weariness faster.
- Tooling: `tools/check.py` static checker + CI. Engine tests (18) verify the systems inside Unciv 5.0.1's own game logic.
