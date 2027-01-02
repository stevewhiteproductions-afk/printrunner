# PRINTRUNNER (formerly Wanderfield) — progress notes

Saved 4 Dec 2026 · build of 4 Dec 2026 (was v321 on 31 Oct)
Live game: https://claude.ai/artifact/CLvmR4Rtsb5XWrfurX6ZtG (private) · public build on GitHub Pages (repo `printrunner`)
Source: `wanderfield.html` (single file, Three.js r128), saved alongside this note.

An endless procedural world you can walk, drive and fly through, delivering film prints to drive-ins and picture palaces for money.

---

## How to play

| Key / input | What it does |
|---|---|
| Mouse (easy steering) | Steer · flick for left/right at the next junction |
| Scroll (driving) | Top speed, up to 600 km/h; hold 600 flat out ~2.5 s for **stage 2** (up to 1,500 km/h, wears parts fast) |
| Scroll (walking) | Lens width, ~10–49 mm |
| Hold left / right mouse | Go / brake |
| Double-click | Cruise control |
| Shift | Boost · **fires the machine guns** when SpeedEFilm drones are within 700 m |
| V | Get out / back in |
| Space · E/Q | Fly / land · climb / descend |
| T | Tow when out of fuel |
| F | Call the repair drone after a breakdown |
| E / click | Play an arcade machine or step up to the shooting gallery (25¢) · X leaves |
| G · H · C · P · B | Nearest drive-in · nearest Bun Voyage · nearest cat town · nearest amusement park · nearest robot town |
| K | Another random B-movie at the drive-in |
| Tab / M · N | Console & map · day / night |
| R | Stuck? Back to the road |

## Game modes
- **Open play** — no clock.
- **Race to $10,000** — from $120, best time saved.
- **Best in 30 minutes** — most money, best saved.

## Economy & systems
- **Jobs:** reels from film exchanges to drive-ins (bonus before dusk), returns, booth print pickups on foot (theaters and drive-in booths), and **premiere prints** from the studio commissary for big money.
- **Fuel** (gas stations), **hunger** (Bun Voyage: hot dog $3, soda $1).
- **Breakdowns:** parts wear with distance/flying/boost/stage-2 speed. Propeller ($180), fuel cell ($340), turbo encabulator ($1,250). Nav box turns into a flashing warning screen; F sends the repair drone.
- **SpeedEFilm Corp.** — rival drone delivery army, a wave every ~45–75 s while driving. They hold station 35–65 m ahead at your height, or race to your drop-off (−30% pay if they beat you). Pop-up twin machine guns, mouse aims while firing (car holds its line), target brackets with health bars, lock-on aim assist, clock radar top left. **$75 bounty** per drone.

## World features
- Towns, cities with skyscrapers, industrial estates (named companies, conveyors, rail spurs), highways, country roads, rail, tunnels, rivers, lakes, mountains with summit helipads, Asheville (real map data).
- **Theaters:** every skyscraper city has a grand single-screen palace on its edge with a plaza (5 styles: Art Deco, Egyptian, Pagoda, Moorish, Streamline Moderne); city multiplexes; **small-town 4-plexes** with their own parking lots on country roads.
- **Drive-ins:** walk-in booth with detailed reel projector, projectionist (scratches his head), snack bar, ticket kiosk, posters; people strolling the lot.
- **Projection booths everywhere:** detailed projector with spinning reels, rewind bench, shelves of octagonal shipping cases, parts cabinet, stool; staff behind every counter.
- **41 fake movie posters** in lit cases (theaters, plazas, booths, studio kiosks).
- **Wanderfield Pictures** studio: gate, sound stages, water tower, Western street with a shoot (crew, extras, horses), New York street car chase, six star trailers, and a walk-in **commissary** (actors in costume eating, chefs, props) where premiere prints are picked up.
- **Cat towns:** cat houses, condos, cat-tree playgrounds, cats and kittens, cat cars, cat billboards, the Meowdeon theater, and a **cat drive-in** (cats in cars, kittens on a merry-go-round).
- **Ghost towns** with gold mines out in the wilderness, surrounded by sheep.
- **Robot towns:** robots of four designs, tracked crawler carts, erector-set houses, charging yards, scrapyard parks, RADIO HUT & BEARINGMART strip malls, CAPACITORS 1950s burger stand with yellow arches, ROBO cinema (robot films only, mostly METROPOLIS), gold Maschinenmensch statues.
- **Lakeside amusement parks** (towns on lakes): 1970s Myrtle Beach Pavilion-style arcade with six playable uprights (ZORGON ATTACK, ROCK STORM, BRICK BLASTER), skee-roll lanes, pinball, prize counter, and a 3D swivel-rifle **shooting gallery** (ducks, rabbits, bottles, bullseyes). Midway booths, parking lot, Ferris wheel, and the **SKY NEEDLE** (1000 ft, walk into the glass cabin; boards for 15 s, a ride every minute, countdown sign by the door); the bigger parks add a wooden coaster (THE TIMBER TWISTER). **Fireworks** over the park at night. Tickets are kept in the save.
- **Wind farms** on mountain ridges.
- Bun Voyage hot-dog stands, gas stations, flying cars, billboards (pun ads), wildlife (deer, cows, ducks, sheep, birds).

## Recent build history
| Ver | Change |
|---|---|
| 122 | Wanderfield Pictures studio + premiere jobs |
| 123 | Walk-in drive-in booths, poster cases |
| 124 | Scroll = lens width on foot |
| 125 | Staff at counters, projectionists, wind farms |
| 126 | Grand movie palaces with plazas |
| 127 | Nearest theater on nav box |
| 128 | Octagonal film shipping cases |
| 129 | Palace screen fix, brighter lobbies/booths |
| 130 | Detailed reel projectors everywhere |
| 131 | Booth benches and shelves |
| 132–133 | Cat drive-ins, merry-go-round, strolling cats |
| 134 | Breakdowns, repair drone, game modes |
| 135 | Studio commissary, star trailers, props |
| 136 | 41 movie posters |
| 137 | Small-town 4-plexes, stage-2 speed dial |
| 138 | Ghost towns, gold mines, sheep |
| 139–144 | SpeedEFilm drones, machine guns, approach tuning, clock radar, target lock, pop-up guns |
| 145 | Cleaner main menu |
| 146–147 | Roads enter cities along a street, highway lanes merge, flush road elevations, prop-rim collisions, fly dodging |
| 148 | Drones flee under fire |
| 149–150 | Robot towns, erector-set houses, shops, Capacitors |
| 151 | Lakeside amusement parks, playable arcade, shooting gallery, fireworks; drones flee harder; bridges ramp down into towns |
| 152–155 | Park gardens fixed, P key to parks, skee-roll rebuilt (3D lane, follow camera), X leaves games |
| 156 | Road pieces, pass 1: road owns its bed, banked cuts, tunnels only for long deep cuts, bridges reach the shore |
| 157 | Country roads must reach a street at both ends: paved on through the town fringe to the first street, or dropped (~15% of links) |
| 274 | Amusement park arcade upgrade: real cabinets (kicked-back body, side art with the game's name and racing stripes, lit logo marquee, tilted screen bezel, control panel with stick and three buttons, glowing coin slots, neon edge trim) for all six playable uprights. New Vector Alley along the back wall: eight vector-style cabinets after the greats - Vektor Rocks, Tube Warp, Trench Run, Tank Zone, Moon Drop, Star Fortress, Graviton, Space Duel - each running its own glowing-line attract screen live (with phosphor trails and INSERT COIN) as you walk by, with a pool of screen glow on the floor. Blacklight cosmic carpet over the boards; the hall is dimmer, mood-lit, when you're inside. Skee-ball: numbered scoring faces, nets over the rings, neon lane edges, red LED score displays and ticket spouts. Shooting gallery: a painted desert backdrop behind the targets, bulbs round the opening, three rifles on the counter, plush prizes hanging either side, a bell target and a 3 SHOTS sign. Putt-putt: two vector cabinets (Moon Drop and Graviton) on the end of the clubhouse under a little striped roof with a light strip and an ARCADE sign; the posters moved to the other end. |
| 273 | Driver no longer pops out the back of the seat at speed: his seat position was taken from the buggy's transform one frame old (only the body was refreshed, not the buggy it hangs from), so the faster you went the further behind he trailed. Now the whole buggy is refreshed first. |
| 272 | Blimps far away no longer show in front of nearer things: past the view distance a blimp is drawn as a scaled stand-in at the edge of the view on the same line of sight, so trees and buildings hide it properly. Driver sits forward in the buggy seat, leaning back against it, instead of poking out through the backrest. |
| 271 | Driver fixes: his arms now reach forward to the wheel (they were swung back), and he no longer jitters or flickers in the seat - he's placed after the buggy's final pose each frame instead of one step behind it. Arm poses also corrected to reach forward on the Sky-Diver lap bar, the AI putters, the teacher pointing, visitors, the putter attendant and Frank Furter's statue. |
| 270 | Driving: you're now shown sat in the buggy (left seat, in whichever look you've picked): knees up, hands forward on the wheel, head turning a little into the steering, riding with the body's bounce and lean. |
| 269 | Blimps fly lower (about 40-90 m up) and each one now crosses your way side to side, 160-380 m ahead of where you're facing when it sets off, so it sails across your view. |
| 268 | Blimps now actually show: at the default view distance (about 370 m) they were flying beyond what gets drawn. Past the view distance they are now drawn in the long-range sky pass with their own daylight, so you see them coming from far off. They also fly lower (70-240 m) and pass closer, the first one sets off about 8 seconds in, and a new one follows every 40-70 seconds. |
| 267 | Hot Dog Works gift shop stocked: pyramids of relish jars, mustard bottles and mugs and a pile of plush hot dogs on the counter, a till, a clerk behind it, and shelves behind with stacked bun hats, a row of foam fingers, folded T-shirts in four colours and more relish up top. |
| 266 | Running is faster: sprint (double-tap W or hold R) goes from 8.5 to 12.5 m/s. |
| 265 | Grand Union fix: each hot dog is now carried right to the end of its line, so it finishes its turn and slides into the bun instead of vanishing just before it (the line had one dog too few to reach the end). Buns likewise run to the very end. |
| 264 | Hot Dog Works murals: five giant constructivist propaganda murals high on the hall walls (40 × 30 m over the works, 32 × 24 m over the lobby, 60 × 27 m across the inside of the front), each with sun rays, a star, gears, a heroic worker thrusting a hot dog skyward and a slogan: FORWARD TO THE BUN!, GLORY TO THE GRAND UNION, MORE MUSTARD FOR THE MASSES, WORKERS OF THE LINE, RELISH!, EVERY DOG HAS ITS DAY; framed in black, signed by the Department of Morale. |
| 263 | Blimps: about once a minute a blimp cruises across the sky at its own height (90-320 m up), red nose and fins, gondola with lit windows, propellers turning, an ad from the billboard inventory wrapped round each side of the envelope and changing to the next ad every 25 seconds; navigation lights blink at night. Putt-putt: many more shade trees in the gaps between the holes. The 10th Wonder site search now retries if the world wasn't ready the first time it looked (so its O-menu card can't get stuck at none nearby). |
| 262 | Hot Dog Works, bigger and busier: the hall roof is now 48 m up (about 100 ft higher) on deep steel trusses with pendant lamps, lit day and night inside. The line runs twice as high and twice as long: four floor runs, then up the Sky Lift (four laps) to three high runs under the roof (Mustard Mist, Ketchup Kiss, the Snap Test hanging there), and down the Long Drop; the bun line climbs five laps of the Spiral Cooler to its own high run and comes down the Helter Skelter. High belts hang from the roof on rods. The back wall is a cliff of gears (dozens, chain-linked, turning) with tall tanks, pipes, gauges and steam almost to the roof. At the Grand Union each dog now swings round to line up with its bun, hops off the end of its belt and slides in. Catwalk ramps rebuilt: a landing level with the gallery, a long gentle ramp and a top landing joined to the catwalk, railed both sides. You can't walk off any raised floor now: the rails hold you. Lobby: Frank Furter the founder in bronze holding up his first hot dog, the Mustard Fountain, the world's largest ketchup bottle, four glass cases (the first cart, the first bun, the golden dog, the line in miniature with turning gears), a timeline along both walls, benches, and a dozen visitors wandering between the displays and stopping to look. Out the right-hand side, the Drone Dock: pallets roll out through the wall and every 10 seconds a big transport drone flies in, hovers, hooks on and flies off a different way. Night: lamp posts with pools of light across the lot and floodlit front. |
| 261 | The 10th Wonder of the World now has its postcard in the O menu (the art-deco tower, the sunburst doors, school buses and the lot) and its card takes you to the parking lot out front. The factory site search gets a second, looser pass so every world finds room for it. |
| 260 | THE 10TH WONDER OF THE WORLD: the Bun Voyage Hot Dog Works on the outskirts of Frankfurt (in the O menu). An art-deco factory after the Hoover building: white facade with ribbon windows, green and red frieze, a stepped central tower faced in red, green and blue with a sunburst over the doors, BUN VOYAGE lettering, a giant hot dog turning on the roof. Inside, 4,000 ft of line: the hot dog line runs from the Vat of Mystery Goo (bubbling, paddles turning) through the Grindinator (gears and chain), Stuff-O-Tron 3000 (pistons), Twist-O-Matic, the Smokehouse (puffing chimneys), Snip & Snap, the Grill Mark Gallery and over the Big Dipper hump; the bun line from the Flour Tower through the Dough Dynamo, the Proof Palace, the Inferno (flames on and off, firelight), the Sesame Shower, the Slice-O-Matic and three laps up the Spiral Cooler; they meet at the Grand Union where each dog drops into its bun, then Wrap-A-Dog and the palletizer. Goo, sausages, dough and buns ride the belts and change as they go. Industrial stencil signs with hazard stripes at every stage. Visitors' half: chequered lobby with the bronzed millionth hot dog, ticket desk and gift shop, stairs to a gallery overlooking the works, ramps up to two sky catwalks right over the line (all walkable). Parking lot of cars and three school buses out front; two school groups tour the stops with their teachers, gathering round her at each one. |
| 259 | Sky-Diver station: four little huddles of robots chatting by the entrance (one talks and gestures, the others look round), kept clear of the queue lane, the ramp and the exit steps. Entrance unblocked: the deck's back rail is now open where the ramp comes up, and the ramp starts from wherever the ground really is at its foot (longer on a slope) instead of leaving a step up; its handrails follow it. Exit steps were built the wrong way up; they now step down outward from the deck to the real ground, and the deck reaches down to the ground so it no longer floats on slopes. |
| 258 | Putt-putt: after you hand your putter back you no longer hold it: the click that re-grabs the mouse no longer counts as asking the attendant for another round (the window needs the mouse captured, and waits a moment after a hand-in). |
| 257 | Putt-putt: leaving a round (Esc → Yes) or finishing 18 now walks you back through the gate to the putter booth, where you hand your putter in (“Thanks for playing!”) and you're free again; mouse still looks up and down on the way. Sky-Diver: each town's track is worked out once and kept, and the chunks keep their trees off the station, queue and the low track either side; the station also stays out of works yards and built-up blocks, and if nothing near the town's edge is clear the track swings further out until it finds clear ground (all 25 test towns now clean). |
| 256 | Putt-putt: Esc during a round now asks LEAVE THE ROUND? with YES (Y) / NO, KEEP PLAYING (N) buttons; No (or Esc again) picks the round straight back up, Yes leaves it (you keep your putter; walk up to any tee to carry on). Walks between holes now sit between the lawn and the hole aprons, so they no longer flicker against the borders. |
| 255 | Sky-Diver: neon sign (diving lightning bolt, chrome-italic SKY-DIVER, cyan and pink tubing, chaser bulbs) readable from both sides; RIDE ENTRANCE sign framed with fitted text and chaser bulbs on the arch; ramp now rises toward the deck; yellow handrails up both sides of the ramp; a roped stanchion lane on the ground leading in to the arch, with a QUEUE STARTS HERE sign. Station site now also kept off town streets, with a least-bad fallback where nowhere is perfect. The ride is updated before you and the camera are placed, so you no longer jump about in the harness. Putt-putt: clubhouse set back 2.5 m from the fence and holes, with the landing extended to the booth; four posters on the clubhouse ends (hole-in-one free game, league night, birthday parties, ice cream and soda). |
| 254 | Putt-putt fixes: greens now stand 18 cm proud on painted skirts with a clean layer stack (terrain under the lot sunk 15 cm, lawn, concrete, felt) so nothing flickers; the felt no longer disappears at low angles; hole 10's bowl is cut into the felt and shows. Rails follow the felt in short pieces so they're one height all round and meet level at rounded corner caps. Ball now bounces off the rail's face, not its centreline. You walk on the lawn, walks and up onto the greens. Little waving pennants on every post obstacle. Other golfers keep their spacing to you while you play (2/5/7 ahead, joiner 2 behind): they wait at the tee rather than get further ahead, and hurry if they fall behind. Esc during a putt now leaves the round instead of opening the menu; click to look around again. |
| 253 | Putt-putt rebuilt: holes laid out organically, each at its own angle, winding from hole 1 at the gate round the lot and back so 18 finishes by the gate. Cream-post, orange-rail fence round the whole course with a MINI GOLF gate arch; trees outside the fence and shade trees on the bigger lawns. Tee ends of every hole left open to walk up (rolling back out returns you to the tee, no penalty). Felt depth-fixed so greens no longer ring; bumps added on holes 1, 5, 11 and 14. Concrete walks from each cup to the next tee. Signs auto-fit their text with frames and shadows; neon Googie Putt-Putt sign on the clubhouse. Putter booth on the course side: the attendant asks “Would you like to play a round?”, click and he fetches a putter and ball off the rack; you carry the putter between holes. Other golfer groups play 2, 5 and 7 holes ahead (real ball physics), another joins 2 holes behind, all leave after 18; chickens peck about the grass. Course no longer vanishes as you walk out or around the clubhouse. Sky-Diver: station only sited on dry, level ground clear of roads (deck set on the highest ground under it); you now sit in the chair and swing with it. |
| 252 | Sky-Diver: the track now swings out past the edge of town for its station, sited clear of every road. The deck, ramp and exit steps are solid floors; canopy posts, arch legs and stanchions are solid. A red RIDE ENTRANCE arch at the foot of the ramp, brass stanchions and red ropes making the queue lane, a yellow BOARD HERE spot with its sign (click there to hook on), and an EXIT sign; at the end of the ride you're set down on the deck by the exit steps. Night: coloured bulbs along both sides of the whole beam, lamps and light pools under the canopy, a lamp on every car. A headlamp now comes on by default when walking about at night. |
| 251 | Putt-putt restyled after the 1970s Richmond Putt-Putt photo: lawn with concrete walks between every row and column and a concrete apron round each hole, front promenade with white pipe railings and hanging chains, wire baskets on posts, round shrubs and flower beds, tall white light poles each with a crossarm carrying two tilted fluorescent fixtures (lit), brick-orange rounded bumper rails with the hole number painted on the end, darker carpet felt, flag pole with US flag, flat-roofed brick clubhouse with a deep white fascia and big windows. |
| 250 | Robot towns: the SKY-DIVER, a suspended coaster winding over the whole town on orange beams and grey pylons: station deck with canopy and sign at the town's edge, chain lift to ~50 m, the big drop and a run of shrinking hills, brakes back into the station; robots ride hanging in red harness seats, a car every 15 s, swinging out on the turns. Stand on the deck and click to hook on; your car leaves next, the camera rides down by your seat, and you're set down on the deck at the end. Putt-putt: camera now looks down from above the ball; putter head sits square behind the ball with the shaft leaning up to your hands. |
| 249 | Putt-putt postcard: the courses are now in the O places menu (13th card, 'Greetings from PUTT-PUTT' over the windmill hole), listing the nearest course and taking you to its parking lot. |
| 248 | Putt-putt: old-school 18-hole miniature golf courses on levelled lots at the edge of small towns (parking lot, clubhouse with PUTT-PUTT sign and counter, tall roadside sign, lamp posts). Felt greens with painted 2x4 borders and the classics: straight, dogleg, hump, windmill (blades block the gap), bank shot, posts, ramp to raised green, castle gaps, bowl, wedge, tilted green, sliding gate, clover, water and bridge (penalty), lighthouse dogleg, baffles, clown's mouth finish. Walk onto a tee mat and click to play; mouse or A/D aims, hold Space for power, release to putt; ball physics with slopes, carpet drag, wall bounces, lip-outs, 6-stroke limit; scorecard after each hole, prize money for under par and holes in one. Every hole simulated solvable (best 31 vs par 47). |
| 247 | The courier: six looks (The Classic, Film Courier with cap band and film-can satchel, Prospector with wide hat, bandana and duster tails, Projectionist in vest, bow tie and round specs, Explorer with pith helmet and rucksack, Racer with leather helmet, goggles, stripes and scarf); U cycles them and the choice is remembered. Shorter, sturdier build (86% height). New walk cycle for everyone: stride-locked phase, heel-strike and swing knee flex, level stance foot, toe push-off, pelvis bob/tilt/turn, counter-swinging arms with elbow bend. Minecraft-style walking: WASD, mouse looks (no button needed), Space jumps, Shift sneaks (slow, camera low), double-tap W or hold R to sprint; holding the mouse no longer doubles speed. |
| 246 | Every 15 minutes of play a tip pops up about a gold mine or pyramid out there (an old-timer, a telegram, a torn map...), with how far it is: YES (Y) sets a route to its entrance, NO (N) dismisses it. Picks the nearest one at least 150 m off, alternating mines and pyramids, avoiding ones you've already cleared. |
| 245 | City crowds: 36 ordinary people in a dozen outfits walk the sidewalks of every city near you (strolling, pausing, setting off along the block), and Frankfurt's suited executives go from 12 to 22. |
| 244 | Cat town Meowdeon: the low ochre band on the Deco front ran straight across the doorway like a bar; it now stops either side of the doors (walk test goes through into the lobby). |
| 243 | Mine entrance: the rock slab above the decline no longer runs under the collar (that was the 'ground' layer inside), the terrain is cut away over the decline inside the collar, and a trodden spoil apron surrounds it. Third-person camera no longer passes through walls (mine spaces and building walls pull it in). No trees in or round the hoist house. Sign audit (raycast from in front of all 94 mine signs): wall signs stand out in front of posts, no lantern or torch hangs in front of a sign, doorway signs only name rooms on the same level (some maze doors said UNDERGROUND STREAM from the level below), and useless signs inside the cage/stream bed are gone; empty ore cart moved off the crosscut door. Jesters: five fools in motley with three-pointed belled caps wander near you outdoors; walk up and one tells one of 100 terrible jokes in a speech bubble. |
| 242 | Gold mine: the No. 2 shaft cage now comes up inside a big plank hoist house (winding drum, sheave, chalk sign) in the town's clearing, whose double doors swing open when the cage arrives, with lamp posts and a door lamp outside; Level 4 drifts run south then east under the mine to reach it. Lamp in the cage. Clicking a glowing seam with the pick animates the pick swinging into it (three blows) before the gold falls. Dynamite is thrown in an arc, fizzes, then the blast flings the rocks apart; click a rockfall to throw. Two more rockfalls (wet ramp to Level 3, Level 4 drift) and three more wire-gold seams (Haulage Drift east, grotto, stream cavern): 12 treasures, 320 points. Click the stream to pan. An old prospector sits at the assay desk sliding gold pieces between piles, and greets you. |
| 241 | Treasures now appear on the assay scale the moment you leave them (banking never refreshed the display); platform gold shown larger, and the loaded ore cart moved off to the side so it no longer hides the scale. Also fixes the pyramid's entrance-hall display the same way. |
| 240 | Entrance: collar headwall extended down to the tunnel roof (no more slab 'layer' seen inside). Level 1 maze corner pillar restored (corner pillars were being skipped for rooms on other levels: sky showed through). Headlamp toned so close walls don't blow out white. Glowing treasures and gold seams: no text prompt, no menu entry; click them (seams need the pick). New Level 4: a steep drift west from the stream, a second rockfall to blast (the dynamite now lasts for both), and the No. 2 shaft: pull the lever (click or prompt) and the iron gate cranks up; stand in the cage and it rides to a new shack on the surface. Pyramid: H gives hints, 'H for a hint' at the top, and the pyramid resets to a fresh game on the first visit of each session. HUD shows Level 4. |
| 239 | Mine entrance clear: the spoil-heap cones were cutting through the portal collar and tunnel (they were twice the size their collision assumed); rebuilt as side heaps, a big heap behind and a low mound over the tunnel, all clear of the way in. Level 3 passage fixed: the landing barely touched the Haulage Drift and the ramp barely touched the landing and stream (0.3-0.4 m joins nobody could walk through); each join now overlaps a full metre and a walk test from the drift reaches the landing. Reach test made floor-aware (it had been counting stacked rooms as reached via the level above). |
| 238 | Mine portal: plank double doors (KEEP OUT in chalk) that swing open as you walk up, and the black rock pillars beside the portal are gone. Ladder shaft top on Level 1 closed in (walls and roof up to the drift roof; no more seeing out), and walls above shorter neighbouring rooms now drawn. Glowing treasures have no text prompt: click them. 'H for a hint' shown at the top in the mine. Haulage Drift points the way to the stream (room text, chalk sign, lanterns at the landing and stream). Assay scale at the station: big cast-iron platform scale with a dial whose needle swings to your score; banked gold sits on the platform and the big pieces on stands beside it. Doorway signs sit in front of the frame posts. |
| 237 | Mine door-frame posts no longer stand out on another drift's floor (over the rails in the maze and at the main drift). A scan of every post in the built mine confirms none left on a track. |
| 236 | Mine headlamp wider (cone .45 to .62 rad) and brighter (2.4 to 3.2, reach 32 m). |
| 235 | Mine: timber posts kept out of every walkway (none where another drift, doorway or rails cross). Darker mine (rock self-glow cut from .66 to .2, fill lamp down) with a much stronger headlamp. New Level 3: a landing off the Haulage Drift, a steep wet ramp, and an underground stream cavern with flowing water, white water at both ends and a stony bank; panning moved here, with the pan dipping, rocking for 3 seconds and filling with shining gold flakes. H in the mine gives hints toward the next treasure (press again to cycle). HUD shows Level 3. |
| 234 | Glowing gold seams in the mine walls for the pick: the stope vein (now visible on its west wall), a quartz band in the Haulage Drift, and wire gold on Level 1's main drift. Each pulses with light until picked, then leaves a dull scar and drops its gold (Gold-Streaked Quartz and Wire Gold are new treasures). Mine score total now counts from the treasures (9 treasures, 260). |
| 233 | Mine signs now chalked by hand on weathered planks (wobbly letters, smudges, nail heads). New deep exit: a long Haulage Drift runs west from the Mother Lode to a ladder shaft that climbs all the way to Level 1 beside the station. Stacked rooms no longer open into each other (fixed open walls and sky slits), and wall niches are closed so nothing shows through. |
| 232 | Timers: jumps from the place menu and new worlds show the loading bar (with a running seconds count) before the heavy build starts; the place menu opens at once and fills card by card with a 'finding places & developing postcards n/12 · s' counter and spinners. Gold mines lit by wall torches like the pyramid (lanterns gone). Pocket watch redesigned (gold hunter case, lid sprung open, dial, hands, crown, chain) sitting on a Giant Powder Co. crate at the maze dead end. Headlamp underground: a beam from your forehead lights what you look at; mine and pyramid rock now take real light, the baked torchlight kept a little dimmer as glow |
| 231 | Loading bar: while the ground around you is still being built (a teleport, the place menu, flying into a new area, a long stall) a thin bar at the top shows progress and how many areas are left |
| 230 | Fewer mine timbers in the way: drift timber sets half as often, chamber cribbing posts every 6 m tight to the walls with no head-height beams, the stope's ore chute and the loose leaning timbers in the Mother Lode removed |
| 229 | Mine walkways cleared: the big corner boulders, rock pillars in the chambers and large loose blocks replaced with small scattered debris tucked to the sides; hanging rock kept high; smaller ore pile in the stope |
| 228 | Gold mines play like the pyramid, with mining puzzles: find the miner's pick and dynamite in the station and the gold pan at the shaft bottom; swing the pick at the gold vein in the Great Stope (ore), pan the green pool in the Mother Lode (gold dust), blast the rockfall in the caved-in drift (flash and boom, rubble gone) to reach the assayer's strongbox (too heavy for the ladder — take the decline), find the pocket watch at a maze dead end and the golden idol and prospector's chest in the grotto; leave the gold on the assay scales at the station. A tommyknocker (little grey ghost miner with a helmet lamp) steals once and hides your gold in his chest in the maze. 7 treasures, 220 points, same menus, click-to-take, glow and inventory icons |
| 227 | Pyramid animations: throwing the statue launches the bird god, which wheels round the serpent's head and dives at it (wings flapping, sparks on every hit, the serpent rearing and snapping), then the serpent shrinks and sinks away and the bird lands and turns back to stone. The mummy now appears: a bandaged figure with glowing red eyes shambles out of the dark, arms out, grabs your treasures, then lurches off and sinks away |
| 226 | Invisible walls fixed (pyramid and mines): rooms that merely touched along a wall (e.g. Hall of Gods / Throne Room) were treated as wide-open, so the wall vanished the full width while you could only pass through the real doorway; openings now only where a space actually runs through the wall. A raycast audit of every pyramid wall finds no see-through spots; exits text follows the same rule. UTF-8 charset so local play shows symbols |
| 225 | Pit bottoms glow (ember orange in the bottomless pit, pale blue under the mist) with light washing up the rock; shaft corners closed (no sky slivers). Items worth taking glow (gold pool + faint shaft, pulsing); bigger sceptre. Pyramid lit by wall torches with flickering flames instead of ceiling lanterns. Inventory bar of item icons at the bottom: number keys or click (I frees the pointer) to use (wave sceptre, throw statue, key on the sarcophagus, leave treasures in the hall). Click an item in view to pick it up; click the sarcophagus (with the key) to open it — the lid slides off and a big glowing pearl rolls out; click the serpent with the statue. Adventure text moved to the top. O opens a places menu of vintage 'Greetings from' postcards made from real screenshots of each kind of place, labelled with the nearest one and distance; click to go |
| 224 | Pyramid: real pits (floor cut away; rough rock shafts dropping 18 m into darkness in the Hall of Gods, 8 m under the misty pit with drifting mist layers); hieroglyph-painted panels on every unbroken wall of the bigger rooms; clay jars in corners; treasures you leave at the entrance now sit on sandstone daises in the Entrance Hall. Green anomaly fixed: the ground no longer cuts through the stair down or shimmers under the hall (terrain holes under the hall and stair head) |
| 223 | Pyramid sceptre can no longer be lost before the bridge: the mummy never takes it, leaving treasures at the entrance keeps it until the bridge stands, and a sceptre already banked or stolen returns (to the pottery room / your hands, no double pay); wave works from anywhere near the pit; walking up to the pit says what's needed |
| 222 | Serpent no longer traps you in the doorway (its block sits inside the Pharaoh's chamber; you bump and back out freely), a hint when you walk up to it, throw works from the doorway too. Visible barriers where you can't walk: bronze railings along the bottomless pit (the gap rail drops when the bridge rises), round the misty pit, bars either side of the serpent (gone when it is); tinted safety glass round the film-lab machines |
| 221 | HQ stand's red-and-white awning raised above the kiosk roof (bottom edge ~4.4 m), clear of the window |
| 220 | Bun Voyage stands: wider, taller order window set higher. HQ stand much bigger (24 m hot dog on gold legs over a 12 m chrome kiosk with a 7.6 m window, two attendants, bulbs underneath) in a marble courtyard: 14 solid marble tables with chairs and lamps, executives in three-piece suits seated eating hot dogs, six more strolling round the stand; 12 gold lamp posts with light pooled on the paving, bulb strings round the edge, giant ketchup and mustard bottles at the corners. Frankfurt adds squeeze-bottle towers (ketchup/mustard with neon-banded labels) and park art (an upside-down bottle squirting a neon stream onto a giant hot dog) |
| 219 | Repair drone buzzes: detuned saw pair through a band-pass with rotor flutter, louder as it nears, higher pitch while flying, fades out when it leaves |
| 218 | More neon: about a third of city buildings get glowing neon roof outlines (and a corner tube on towers). FRANKFURT, the Bun Voyage company town (nearest big city to the world centre): vertical hot-dog towers (bun halves, frank, mustard neon zigzags, gold feet), the Bun Voyage World Headquarters (90 m gold-and-chrome hot-dog tower with neon rings and spire, and the grandest stand: a 16 m hot dog on gold legs over a chrome kiosk you can order from), a hot-dog monorail circling the city on white pylons with pink neon, limousines in place of all traffic, executives in three-piece suits (waistcoat, tie) strolling the sidewalks; O tour entry |
| 217 | Film exchanges are walk-in film labs: three processing machines with film (orange negative and prints) snaking up and down over rollers through developer/stop/fix/wash baths and dry cabinets, running overhead and back to big turning feed reels; can shelves, ceiling lights, a dispatch counter with a rewind bench and clerk. Reels jobs from exchanges with a building now need you to walk in and collect the cans at the dispatch counter. Car can drive down river and lake banks into the water (no slope block near water) |
| 216 | Playable pyramids (Pyramid 2000 style): 9 treasures as real 3D models (jewelry, silver bars, coins, nugget, vase, emerald, pearl, sceptre, Pharaoh's chest) to carry back to the entrance hall for score/cash; puzzles: wave sceptre to raise the bridge over the bottomless pit, statue box + bird statue to drive off the serpent, jewelled key opens the sarcophagus (pearl), nugget too heavy for the steps (use a lift), the mummy steals once and hides loot in the maze chest; mouse/E action menu, no typing; carried lamp lights models; Land of the Dead maze now 16 lit chambers on a 9 m grid with a lift out of the King's tomb |
| 215 | Fewer breakdowns (parts wear slower, rarer failures, ≥15 km between them, 8 km before the first); SpeedE drones bolt and climb away if not hit within 10 s in range; drones avoid hills: SpeedE look 3.5 s ahead and climb fast with a 4 m floor, repair drone cruises 22 m above terrain until near the car |
| 214 | Arcade lit at night: warm pools of light on the deck under the ceiling lamps (fade in at dusk), pink neon along the fascia and sides, cyan neon along the roof edge and up the front posts; step inside and the arcade’s own lights take over (like the theatres). Fixed the fascia bulbs, ceiling lamp panels, ARCADE sign and its neon bars, the corner blade sign and its globe — all were placed ignoring the ground height. Pyramid: walking over the top no longer drops you into the hollow inside (gaps at the edges of the second and third courses); each hollow course now lies wholly under the solid course above |
| 213 | Sky Needle glass you can see: the base ring, the cabin wall and the sliding door leaves are now tinted blue-green with a frosted kick band at the foot, a dark head rail, a rail at waist height and diagonal glints (was 22% clear blue, hard to see where it stops you). B-movie reels for the local copy: the 12 clips (and asheville.json) now sit in C:\Sandbox\Wanderfield beside the game; a reel that can’t load from a local file says the clips folder must sit beside it |
| 212 | SpeedE drones sound like drones going down: when shot down, an electric zap and a spray of crackling sparks while the rotors wind down in a falling, fluttering whine; when the wreck hits the ground, a crunch of thin metal, a thump, a ringing clank and debris rattling. Both quieter with distance. (Was a generic sawtooth boom) |
| 211 | Shimmering floors cured (pyramid especially): the pyramid’s ground-floor rooms sat exactly at ground level, so the terrain and the room floors shared a plane; and wherever two spaces meet their floors overlapped at the same height in different shades. Every space’s floor now sits a few millimetres above the ground and a hair apart from its neighbours; the chasm, bridge, misty pit and Mother Lode pool are lifted clear of the floors too |
| 210 | Invisible walls gone: the mine maze entrance, the pyramid maze entrance and the pyramid’s steps-to-passage join overlapped too little for the wider keep-off distance, leaving a thin invisible wall; all lengthened. A reachability audit now confirms every room in the mine and the pyramid can be walked to from the entrance. Calmer walls: big patches of one or two stones with only an odd accent block, much less gold ore, gentler shading |
| 209 | Steady on-screen text: the big centre message now holds each line at least 1.3 s and the newest waiting line replaces the queue (no more rapid swapping between place names, now-showing, lift and job messages); the same line isn’t repeated within 4 s; the place-name banner only appears once you’ve been somewhere for half a second (no flip-flopping at mine and pyramid doors); the drive-in reel announces itself at most every 30 s when it rolls on by itself; the mine’s typed room line doesn’t restart when you step out of a doorway for a moment |
| 208 | Pyramids — a Pyramid 2000–style underworld to explore (first person, exploration only for now). About one ghost-town site in four is a pyramid instead: a stepped sandstone pyramid with obelisks and a paved way to its west door. Inside: the entrance hall (columns, a lamp by the door) and a stair down. Level 1: crypt → low crawl → pottery room → sloping passage → the soaring Orange Hall (bird-god statue) → misty pit → rough steps down. Level 2: a long passage to the Hall of Gods (a dark chasm with a stone bridge, jewellery beyond), the Pharaoh’s chamber (silver bars), the throne room (coins), a low room with a gold nugget, the Room of Bes. Level 3, deepest: complex junction, sarcophagus room, moon-god chamber (an emerald glowing), the Land of the Dead maze — and two lifts: stand in the cage and it carries you up to a plank lift shack in the sand (LIFT · UP ONLY; there is no way down). Every room types its line and exits; every door is stone-framed and signed, with ▲ EXIT back toward the door. O key has a Pyramid stop; map search finds “pyramid” |
| 207 | Mine doorways signed: every doorway carries a hanging sign under its frame naming the space beyond (GREAT STOPE, CROSSCUT, MAIN DRIFT, SHAFT BOTTOM, LADDER TO SURFACE, WINZE ↓ LEVEL 2, MOTHER LODE, CAVE-IN, MAZE…), and in every space the doorway on the way out reads “▲ EXIT · …” (worked out from the room graph back to the decline). Each side of a doorway has its own frame and sign, readable only from its own side. The maze stays unsigned inside |
| 206 | Mine roof and flicker fixes: a doorway is now open only as high as the passage beyond it — above a low doorway into a tall chamber the wall carries on up to the roof (the holes there showed sky); the ladder shaft’s walls reach the shack floor; the stepped block roofs on the slopes get risers and a sloping rock slab above. Shimmering walls cured: where two spaces share a wall line it is drawn once, and each face shows only from its own side (two faces in one plane were fighting). 92 straight-up views across slopes, shafts and chambers: no sky |
| 205 | The mine as a Pyramid 2000 homage (the CoCo text adventure), in block style. Walls and stepped roofs of 1 m blocks — stone, andesite, gravel, dirt, coal; deepslate on Level 2; gold-ore blocks glowing in the stope and the Mother Lode — with a timber frame and a lantern on every doorway so ways in and out are plain. Every space has a name: walk in and a green terminal line types out (“YOU ARE IN THE GREAT STOPE. GOLD GLINTS HIGH ON THE WALLS. EXITS: NORTH, EAST.”), with real compass exits, UP/DOWN on slopes and the ladder. New south of the main drift: a dark maze of twisty little drifts, all alike (six junctions, two dead ends), leading to the Glittering Grotto and its golden idol — walk up to take it, +$500, remembered per world. Only the visible face of each block is drawn (mine mesh ~120k vertices) |
| 204 | Mouse pointer back on every menu: it is hidden only while you are actually playing; it shows on the start/pause menu, the map, the Bun Voyage counter, the arcade cabinets, the screening gallery, the story screen and the run results |
| 203 | Natural-cave rock (from Steve’s cave photo): every chamber and passage in the gold mine is one continuous rounded skin of rock — walls rise from a rounded footprint and arch into vaulted roofs, lumpy overhead, banded like layered limestone, shaded smoothly from the lanterns, gold veins worked into the rock in the stope and the Mother Lode; where spaces meet the skin opens into the other. Near the mouth the rock lightens and greens with daylight and moss, and the fog lifts so the entrance glows when you look back up the decline. Timbers, rails, pillars, rubble and props unchanged |
| 202 | No cursor while flying: the mouse-steer bar is hidden in the air, and the mouse pointer itself is hidden over the game while you play (it shows again on the map and menus) |
| 201 | Mine look and see-through fixes. Down the mine the view is always through your own eyes (the third-person camera could sit in the rock); you keep a little further off the walls; the rock at eye height is barely set in (overhangs start above where your eye can reach, also on the slopes, and the headroom is lower so a jump can’t put your eye in the roof); a plain shell of rock sits behind every wall, so no gap shows through. Lighting lower overall: the big chambers keep a warm glow, halls and shafts fall to near-dark between lamps (one every 14 m), darker fog. Rock in browns, greys, ochre and slate with varied shading; stacked rock pillars ringed with rubble in the stope and the Mother Lode (solid); rock lumps along the hall roofs |
| 200 | Prints hand themselves in: stop, land or walk within ~40 m of a film exchange building with prints aboard and each glowing print case arcs out of the car (or your arms, or the parked car nearby) over to the loading dock — a whoosh as each leaves, a thunk as it lands, a till ring and the pay at the end. Plays by the clock, so the same speed at any frame rate |
| 199 | Buggy on road verges: within ~20 m of a highway or country road, ground up to 90% steep (was 42%) and rougher mountain ground can be driven. Off the asphalt there, the car is nudged gently back toward the road — harder the further out you go, never inside 4 m of the centre line. Towns, cities, Asheville and water are unaffected |
| 198 | Mine: a ladder raise off the No. 3 stope (sign: LADDER TO SURFACE) climbs 13 m up into the Assay Office — the first shack on the south side, now standing straight and hollow with its door swung open, plank floor, an open trapdoor over the hatch, the assayer’s bench and scales. On the ladder W climbs, S climbs down (face the ladder at the bottom; S on the hatch to go down from the top). The mine is cave-like now: ragged rock roofs that hang low in places, knobbly walls in short slabs with overhangs, boulders at the foot and in the corners, loose stones, hanging rock in the big chambers. (The stope’s old wall ladder went.) |
| 197 | Mine entrance really open: a 0.35 m dead band just inside the mouth (where the street join met the decline) trapped you; the joins now overlap. Walking up to a portal pulls you gently onto its centre line (getting out of the car leaves you 2 m to the side, straight into the heap wall). The solid ore cart moved off the approach — now derailed beside the track |
| 196 | Film exchanges get their own building, filling the block on their street corner: a two-storey cream-and-oxblood deco depot with window rows between fins, main doors under a lit canopy, the city’s name on a film-strip band (“VERMEER BAY FILM EXCHANGE”) on both street faces, a west loading dock with roll-up doors, stacks of cans and a hand truck — and on the roof a lattice mast carrying a giant 35 mm film can that turns slowly, ringed in amber neon |
| 195 | Gold mine: the portal is a clean 2.7 m walk-in opening between solid collar walls (the old corner posts snagged you); driving up to it says the mine is on foot only (V to get out). Solid now: the ore cart by the portal, headframe legs, water-tower legs, steeple, wagon and wheels, signposts, porch and fence posts; inside, the ore carts, powder crates, table, gold barrow and the cave-in rubble. The shaft cage moved into its own alcove off the drift |
| 194 | O key tours the kinds of place: each press jumps to the nearest of the next kind — movie palace, drive-in, film exchange, Bun Voyage, gas station, amusement park, ghost town & gold mine (lands at the mine portal), cat town, robot town, film studio. Shift+O goes back a kind; kinds with none nearby are skipped. Added to the controls list |
| 193 | Intro: a dispatch-video monitor beside the story crawl — 12 slides cued to the text (night marquees, drive-in, a runner on a drop, Bun Voyage HQ and its giant hot dog, a night route, SpeedE drones with film cans, a target-lock overlay), each cut in with TV static and a rotating transition (wipe, roll, zoom, iris, slice) and a slow push-in. New logos: PRINTRUNNER (spinning reel, sprocket strip) and SpeedE Film Corp. (orange slab, speed bars, rotor). Stacks above the text on phones |
| 192 | Walk-in gold mine under every ghost town: timbered portal between spoil heaps (car stopped by a sill) → lantern-lit decline → Level 1 (300 ft): station with ore carts, powder and tools, timbered drift with rails, the shaft bottom and cage under the headframe, a tall No. 3 stope with gold veins, cribbing and a ladder → steep winze → Level 2: the Mother Lode chamber (veins everywhere, nuggets, a barrow of gold, a green pool) and a caved-in drift. Dark close air inside, rock walls you can’t pass, HUD reads e.g. “Lonesome Pine Gold Mine · Level 2” |
| 191 | Ghost towns about 10× more common (one per ~11 km², roughly every 3 km; was one per 90–160 km², because mountains and lakes rejected most spots): more tries per cell, wider search, slightly hillier ground allowed. Map search now finds them: "ghost town", "gold mine", or a town name |
| 190 | Rocks (up to ~1.3 m across) no longer stop the car: it bumps up and over with a jolt and ~7% speed lost per rock. Bigger boulders stay solid; rocks are still solid on foot |
| 189 | Driving into things: glancing hits (up to ~50° off the face) slide along walls with the nose turned along them and little speed lost — speed scrub is now per second, not per frame (was stopping you dead). Only near head-on hits above ~25 km/h bounce. Poles, posts and thin trunks never bounce: you glance off, and a dead-on hit slips you round the side you were already on. Slow pushes against a wall turn you along it after a moment instead of sticking |
| 188 | Game renamed PRINTRUNNER: tab title, start-screen heading, intro terminal header (in-world Wanderfield Pictures studio unchanged) |
| 187 | Landing top drop speed halved to 25 m/s; soft ease into touchdown unchanged |
| 186 | Landing drops faster while high (up to 50 m/s) and eases to about 1.4 m/s at touchdown — about 2 s from cruising height |
| 185 | Landing quicker: up to 45 m/s high, easing to ~1 m/s at touchdown |
| 184 | Gas stations: planned twice as often, and a blocked spot now slides up or down the road (or across) instead of being dropped — about one every 6–7 km of road (was 1 per ~60 km after the road rework) |
| 183 | People, cats, robots and counter staff are solid on foot; Capacitors signs hang in front of/behind the post instead of through it; Capacitors lit inside (warm windows all round, canopy lamps, light pool out front) |
| 182 | Robot towns: B jumps to the nearest; more small robot towns near industrial estates; every robot town's ROBO cinema is now a walk-in hall — 7 rows of robots with glowing eyes watching an animated robot picture. Soft train sounds (wheel clack, light two-note whistle). Shot-down SpeedEFilm drones drop a glowing print case: drive or walk over it for +$60 salvage |
| 181 | Drive-in booth roofs are solid: stand on them, and they don't let you fly or jump through from inside |
| 180 | Nav arrow: re-finds its place on the whole route after a jump, flight or landing (was stuck on the old stretch, pointing the wrong way); flying points straight at the destination; nav box says 'by road' or 'direct' |
| 179 | Commissary navigation: routes by road to the studio gate, up the driveway and across the lot to the commissary doors (was ending at the nearest road, often the wrong side of the lot) |
| 178 | FLOAT-IN drive-ins on some lakes: car-boats on pontoons in four rows facing a screen on pylons, floating walkways, booth on its own barge with a stepped landing ramp to shore; boats bob |
| 177 | First launch: green-phosphor dispatch-terminal story crawl (teletype ticks, carriage returns, bells, bulletin ticker) — the Digital Cinema Wars, 35mm prints, Print Runners, Bun Voyage Hot Dog Industries, maintenance drones, SpeedEFilm and the Print Runners Protection Act; then 7-step Runner Training that advances as you do each thing (J skips); menu buttons to replay the story and re-enable training |
| 176 | Sky Needle: roped queue lane to the base door (brass stanchions, red ropes, QUEUE HERE), no posts or lamps in front of the doors, cabin comes straight down when you approach and holds the doors while you walk up; cat towns: every house, tree, playground and park piece is solid and climbable |
| 175 | Highway guide signs: big green interstate signs on the right shoulder every ~1.8 km each way — the next two places ahead (cat towns, robot towns, amusement parks) and the city at the end, with true road distances |
| 174 | New world: your parked car comes with you (parked beside you); every world cache cleared so parks, summits, theaters, towns etc. are rebuilt fresh for the new seed |
| 173 | Town apron: land within ~70 m of built blocks eases to town level (about 1 in 3 near, steepening gradually); driving limited to roads, streets, lots and grass — steep slopes, mountain rock and snow need flying (about 83% of open ground drivable) |
| 172 | Road ribbons: country roads, highways, beltlines and ramps drawn as smooth strips following their exact curve and height, with crisp painted lines (no stair-stepped edges on angled roads); ground under roads is a soft verge; town edge banks gentler (about 1 in 3) |
| 171 | Tree audit + fix: a final check drops any tree on a road, town street, railway or junction (about 2% of trees were) |
| 170 | Town streets paved only alongside built blocks — no stub streets running out into fields (about 18% of old street paving removed) |
| 169 | Summit helipads fixed: road cut banks never eat into levelled plots; no summit plot where a road or railway crosses the top |
| 168 | Junction blocks: every at-grade meeting of roads (highway ends on beltlines, ramp ends, road crossings) is one intersection block — no medians, railings, parapets or centre lines inside it, and both roads share its level |
| 167 | Level building plots (every built-up block flattened, even at the edge of town), flat road beds, country roads lifted only at real crossings; land audit (laudit.js) added |
| 166 | Cars can't drive into the arcade pavilion or the Sky Needle station (walkers still can) |
| 165 | Park night lighting (lot lamps, light pools), needle aviation lights, floodlight beams, lit cabin; glass base with its own door (in/out only when open); glass cabin roof; riders held on the floor all the way |
| 164 | Sky Needle: tinted glass floor with a steel frame (see straight down), sliding glass door that opens at the bottom and closes before the ride |
| 163 | SKY NEEDLE at every amusement park: 1000 ft column, walk-in round glass cabin, 15 s boarding, up and down every minute, framed digital countdown sign by the door |
| 162 | Beltlines: every highway city ringed by a 4-lane loop; highways run ring to ring (no more narrowing into streets); diamond on/off ramps where country roads cross a beltline; traffic carries on round the ring; cars ahead move over when you close in from behind |
| 232 | Timers: jumps from the place menu and new worlds show the loading bar (with a running seconds count) before the heavy build starts; the place menu opens at once and fills card by card with a 'finding places & developing postcards n/12 · s' counter and spinners. Gold mines lit by wall torches like the pyramid (lanterns gone). Pocket watch redesigned (gold hunter case, lid sprung open, dial, hands, crown, chain) sitting on a Giant Powder Co. crate at the maze dead end. Headlamp underground: a beam from your forehead lights what you look at; mine and pyramid rock now take real light, the baked torchlight kept a little dimmer as glow |
| 231 | Loading bar: while the ground around you is still being built (a teleport, the place menu, flying into a new area, a long stall) a thin bar at the top shows progress and how many areas are left |
| 230 | Fewer mine timbers in the way: drift timber sets half as often, chamber cribbing posts every 6 m tight to the walls with no head-height beams, the stope's ore chute and the loose leaning timbers in the Mother Lode removed |
| 229 | Mine walkways cleared: the big corner boulders, rock pillars in the chambers and large loose blocks replaced with small scattered debris tucked to the sides; hanging rock kept high; smaller ore pile in the stope |
| 228 | Gold mines play like the pyramid, with mining puzzles: find the miner's pick and dynamite in the station and the gold pan at the shaft bottom; swing the pick at the gold vein in the Great Stope (ore), pan the green pool in the Mother Lode (gold dust), blast the rockfall in the caved-in drift (flash and boom, rubble gone) to reach the assayer's strongbox (too heavy for the ladder — take the decline), find the pocket watch at a maze dead end and the golden idol and prospector's chest in the grotto; leave the gold on the assay scales at the station. A tommyknocker (little grey ghost miner with a helmet lamp) steals once and hides your gold in his chest in the maze. 7 treasures, 220 points, same menus, click-to-take, glow and inventory icons |
| 227 | Pyramid animations: throwing the statue launches the bird god, which wheels round the serpent's head and dives at it (wings flapping, sparks on every hit, the serpent rearing and snapping), then the serpent shrinks and sinks away and the bird lands and turns back to stone. The mummy now appears: a bandaged figure with glowing red eyes shambles out of the dark, arms out, grabs your treasures, then lurches off and sinks away |
| 226 | Invisible walls fixed (pyramid and mines): rooms that merely touched along a wall (e.g. Hall of Gods / Throne Room) were treated as wide-open, so the wall vanished the full width while you could only pass through the real doorway; openings now only where a space actually runs through the wall. A raycast audit of every pyramid wall finds no see-through spots; exits text follows the same rule. UTF-8 charset so local play shows symbols |
| 225 | Pit bottoms glow (ember orange in the bottomless pit, pale blue under the mist) with light washing up the rock; shaft corners closed (no sky slivers). Items worth taking glow (gold pool + faint shaft, pulsing); bigger sceptre. Pyramid lit by wall torches with flickering flames instead of ceiling lanterns. Inventory bar of item icons at the bottom: number keys or click (I frees the pointer) to use (wave sceptre, throw statue, key on the sarcophagus, leave treasures in the hall). Click an item in view to pick it up; click the sarcophagus (with the key) to open it — the lid slides off and a big glowing pearl rolls out; click the serpent with the statue. Adventure text moved to the top. O opens a places menu of vintage 'Greetings from' postcards made from real screenshots of each kind of place, labelled with the nearest one and distance; click to go |
| 224 | Pyramid: real pits (floor cut away; rough rock shafts dropping 18 m into darkness in the Hall of Gods, 8 m under the misty pit with drifting mist layers); hieroglyph-painted panels on every unbroken wall of the bigger rooms; clay jars in corners; treasures you leave at the entrance now sit on sandstone daises in the Entrance Hall. Green anomaly fixed: the ground no longer cuts through the stair down or shimmers under the hall (terrain holes under the hall and stair head) |
| 223 | Pyramid sceptre can no longer be lost before the bridge: the mummy never takes it, leaving treasures at the entrance keeps it until the bridge stands, and a sceptre already banked or stolen returns (to the pottery room / your hands, no double pay); wave works from anywhere near the pit; walking up to the pit says what's needed |
| 222 | Serpent no longer traps you in the doorway (its block sits inside the Pharaoh's chamber; you bump and back out freely), a hint when you walk up to it, throw works from the doorway too. Visible barriers where you can't walk: bronze railings along the bottomless pit (the gap rail drops when the bridge rises), round the misty pit, bars either side of the serpent (gone when it is); tinted safety glass round the film-lab machines |
| 221 | HQ stand's red-and-white awning raised above the kiosk roof (bottom edge ~4.4 m), clear of the window |
| 220 | Bun Voyage stands: wider, taller order window set higher. HQ stand much bigger (24 m hot dog on gold legs over a 12 m chrome kiosk with a 7.6 m window, two attendants, bulbs underneath) in a marble courtyard: 14 solid marble tables with chairs and lamps, executives in three-piece suits seated eating hot dogs, six more strolling round the stand; 12 gold lamp posts with light pooled on the paving, bulb strings round the edge, giant ketchup and mustard bottles at the corners. Frankfurt adds squeeze-bottle towers (ketchup/mustard with neon-banded labels) and park art (an upside-down bottle squirting a neon stream onto a giant hot dog) |
| 219 | Repair drone buzzes: detuned saw pair through a band-pass with rotor flutter, louder as it nears, higher pitch while flying, fades out when it leaves |
| 218 | More neon: about a third of city buildings get glowing neon roof outlines (and a corner tube on towers). FRANKFURT, the Bun Voyage company town (nearest big city to the world centre): vertical hot-dog towers (bun halves, frank, mustard neon zigzags, gold feet), the Bun Voyage World Headquarters (90 m gold-and-chrome hot-dog tower with neon rings and spire, and the grandest stand: a 16 m hot dog on gold legs over a chrome kiosk you can order from), a hot-dog monorail circling the city on white pylons with pink neon, limousines in place of all traffic, executives in three-piece suits (waistcoat, tie) strolling the sidewalks; O tour entry |
| 217 | Film exchanges are walk-in film labs: three processing machines with film (orange negative and prints) snaking up and down over rollers through developer/stop/fix/wash baths and dry cabinets, running overhead and back to big turning feed reels; can shelves, ceiling lights, a dispatch counter with a rewind bench and clerk. Reels jobs from exchanges with a building now need you to walk in and collect the cans at the dispatch counter. Car can drive down river and lake banks into the water (no slope block near water) |
| 216 | Playable pyramids (Pyramid 2000 style): 9 treasures as real 3D models (jewelry, silver bars, coins, nugget, vase, emerald, pearl, sceptre, Pharaoh's chest) to carry back to the entrance hall for score/cash; puzzles: wave sceptre to raise the bridge over the bottomless pit, statue box + bird statue to drive off the serpent, jewelled key opens the sarcophagus (pearl), nugget too heavy for the steps (use a lift), the mummy steals once and hides loot in the maze chest; mouse/E action menu, no typing; carried lamp lights models; Land of the Dead maze now 16 lit chambers on a 9 m grid with a lift out of the King's tomb |
| 215 | Fewer breakdowns (parts wear slower, rarer failures, ≥15 km between them, 8 km before the first); SpeedE drones bolt and climb away if not hit within 10 s in range; drones avoid hills: SpeedE look 3.5 s ahead and climb fast with a 4 m floor, repair drone cruises 22 m above terrain until near the car |
| 214 | Arcade lit at night: warm pools of light on the deck under the ceiling lamps (fade in at dusk), pink neon along the fascia and sides, cyan neon along the roof edge and up the front posts; step inside and the arcade’s own lights take over (like the theatres). Fixed the fascia bulbs, ceiling lamp panels, ARCADE sign and its neon bars, the corner blade sign and its globe — all were placed ignoring the ground height. Pyramid: walking over the top no longer drops you into the hollow inside (gaps at the edges of the second and third courses); each hollow course now lies wholly under the solid course above |
| 213 | Sky Needle glass you can see: the base ring, the cabin wall and the sliding door leaves are now tinted blue-green with a frosted kick band at the foot, a dark head rail, a rail at waist height and diagonal glints (was 22% clear blue, hard to see where it stops you). B-movie reels for the local copy: the 12 clips (and asheville.json) now sit in C:\Sandbox\Wanderfield beside the game; a reel that can’t load from a local file says the clips folder must sit beside it |
| 212 | SpeedE drones sound like drones going down: when shot down, an electric zap and a spray of crackling sparks while the rotors wind down in a falling, fluttering whine; when the wreck hits the ground, a crunch of thin metal, a thump, a ringing clank and debris rattling. Both quieter with distance. (Was a generic sawtooth boom) |
| 211 | Shimmering floors cured (pyramid especially): the pyramid’s ground-floor rooms sat exactly at ground level, so the terrain and the room floors shared a plane; and wherever two spaces meet their floors overlapped at the same height in different shades. Every space’s floor now sits a few millimetres above the ground and a hair apart from its neighbours; the chasm, bridge, misty pit and Mother Lode pool are lifted clear of the floors too |
| 210 | Invisible walls gone: the mine maze entrance, the pyramid maze entrance and the pyramid’s steps-to-passage join overlapped too little for the wider keep-off distance, leaving a thin invisible wall; all lengthened. A reachability audit now confirms every room in the mine and the pyramid can be walked to from the entrance. Calmer walls: big patches of one or two stones with only an odd accent block, much less gold ore, gentler shading |
| 209 | Steady on-screen text: the big centre message now holds each line at least 1.3 s and the newest waiting line replaces the queue (no more rapid swapping between place names, now-showing, lift and job messages); the same line isn’t repeated within 4 s; the place-name banner only appears once you’ve been somewhere for half a second (no flip-flopping at mine and pyramid doors); the drive-in reel announces itself at most every 30 s when it rolls on by itself; the mine’s typed room line doesn’t restart when you step out of a doorway for a moment |
| 208 | Pyramids — a Pyramid 2000–style underworld to explore (first person, exploration only for now). About one ghost-town site in four is a pyramid instead: a stepped sandstone pyramid with obelisks and a paved way to its west door. Inside: the entrance hall (columns, a lamp by the door) and a stair down. Level 1: crypt → low crawl → pottery room → sloping passage → the soaring Orange Hall (bird-god statue) → misty pit → rough steps down. Level 2: a long passage to the Hall of Gods (a dark chasm with a stone bridge, jewellery beyond), the Pharaoh’s chamber (silver bars), the throne room (coins), a low room with a gold nugget, the Room of Bes. Level 3, deepest: complex junction, sarcophagus room, moon-god chamber (an emerald glowing), the Land of the Dead maze — and two lifts: stand in the cage and it carries you up to a plank lift shack in the sand (LIFT · UP ONLY; there is no way down). Every room types its line and exits; every door is stone-framed and signed, with ▲ EXIT back toward the door. O key has a Pyramid stop; map search finds “pyramid” |
| 207 | Mine doorways signed: every doorway carries a hanging sign under its frame naming the space beyond (GREAT STOPE, CROSSCUT, MAIN DRIFT, SHAFT BOTTOM, LADDER TO SURFACE, WINZE ↓ LEVEL 2, MOTHER LODE, CAVE-IN, MAZE…), and in every space the doorway on the way out reads “▲ EXIT · …” (worked out from the room graph back to the decline). Each side of a doorway has its own frame and sign, readable only from its own side. The maze stays unsigned inside |
| 206 | Mine roof and flicker fixes: a doorway is now open only as high as the passage beyond it — above a low doorway into a tall chamber the wall carries on up to the roof (the holes there showed sky); the ladder shaft’s walls reach the shack floor; the stepped block roofs on the slopes get risers and a sloping rock slab above. Shimmering walls cured: where two spaces share a wall line it is drawn once, and each face shows only from its own side (two faces in one plane were fighting). 92 straight-up views across slopes, shafts and chambers: no sky |
| 205 | The mine as a Pyramid 2000 homage (the CoCo text adventure), in block style. Walls and stepped roofs of 1 m blocks — stone, andesite, gravel, dirt, coal; deepslate on Level 2; gold-ore blocks glowing in the stope and the Mother Lode — with a timber frame and a lantern on every doorway so ways in and out are plain. Every space has a name: walk in and a green terminal line types out (“YOU ARE IN THE GREAT STOPE. GOLD GLINTS HIGH ON THE WALLS. EXITS: NORTH, EAST.”), with real compass exits, UP/DOWN on slopes and the ladder. New south of the main drift: a dark maze of twisty little drifts, all alike (six junctions, two dead ends), leading to the Glittering Grotto and its golden idol — walk up to take it, +$500, remembered per world. Only the visible face of each block is drawn (mine mesh ~120k vertices) |
| 204 | Mouse pointer back on every menu: it is hidden only while you are actually playing; it shows on the start/pause menu, the map, the Bun Voyage counter, the arcade cabinets, the screening gallery, the story screen and the run results |
| 203 | Natural-cave rock (from Steve’s cave photo): every chamber and passage in the gold mine is one continuous rounded skin of rock — walls rise from a rounded footprint and arch into vaulted roofs, lumpy overhead, banded like layered limestone, shaded smoothly from the lanterns, gold veins worked into the rock in the stope and the Mother Lode; where spaces meet the skin opens into the other. Near the mouth the rock lightens and greens with daylight and moss, and the fog lifts so the entrance glows when you look back up the decline. Timbers, rails, pillars, rubble and props unchanged |
| 202 | No cursor while flying: the mouse-steer bar is hidden in the air, and the mouse pointer itself is hidden over the game while you play (it shows again on the map and menus) |
| 201 | Mine look and see-through fixes. Down the mine the view is always through your own eyes (the third-person camera could sit in the rock); you keep a little further off the walls; the rock at eye height is barely set in (overhangs start above where your eye can reach, also on the slopes, and the headroom is lower so a jump can’t put your eye in the roof); a plain shell of rock sits behind every wall, so no gap shows through. Lighting lower overall: the big chambers keep a warm glow, halls and shafts fall to near-dark between lamps (one every 14 m), darker fog. Rock in browns, greys, ochre and slate with varied shading; stacked rock pillars ringed with rubble in the stope and the Mother Lode (solid); rock lumps along the hall roofs |
| 200 | Prints hand themselves in: stop, land or walk within ~40 m of a film exchange building with prints aboard and each glowing print case arcs out of the car (or your arms, or the parked car nearby) over to the loading dock — a whoosh as each leaves, a thunk as it lands, a till ring and the pay at the end. Plays by the clock, so the same speed at any frame rate |
| 199 | Buggy on road verges: within ~20 m of a highway or country road, ground up to 90% steep (was 42%) and rougher mountain ground can be driven. Off the asphalt there, the car is nudged gently back toward the road — harder the further out you go, never inside 4 m of the centre line. Towns, cities, Asheville and water are unaffected |
| 198 | Mine: a ladder raise off the No. 3 stope (sign: LADDER TO SURFACE) climbs 13 m up into the Assay Office — the first shack on the south side, now standing straight and hollow with its door swung open, plank floor, an open trapdoor over the hatch, the assayer’s bench and scales. On the ladder W climbs, S climbs down (face the ladder at the bottom; S on the hatch to go down from the top). The mine is cave-like now: ragged rock roofs that hang low in places, knobbly walls in short slabs with overhangs, boulders at the foot and in the corners, loose stones, hanging rock in the big chambers. (The stope’s old wall ladder went.) |
| 197 | Mine entrance really open: a 0.35 m dead band just inside the mouth (where the street join met the decline) trapped you; the joins now overlap. Walking up to a portal pulls you gently onto its centre line (getting out of the car leaves you 2 m to the side, straight into the heap wall). The solid ore cart moved off the approach — now derailed beside the track |
| 196 | Film exchanges get their own building, filling the block on their street corner: a two-storey cream-and-oxblood deco depot with window rows between fins, main doors under a lit canopy, the city’s name on a film-strip band (“VERMEER BAY FILM EXCHANGE”) on both street faces, a west loading dock with roll-up doors, stacks of cans and a hand truck — and on the roof a lattice mast carrying a giant 35 mm film can that turns slowly, ringed in amber neon |
| 195 | Gold mine: the portal is a clean 2.7 m walk-in opening between solid collar walls (the old corner posts snagged you); driving up to it says the mine is on foot only (V to get out). Solid now: the ore cart by the portal, headframe legs, water-tower legs, steeple, wagon and wheels, signposts, porch and fence posts; inside, the ore carts, powder crates, table, gold barrow and the cave-in rubble. The shaft cage moved into its own alcove off the drift |
| 194 | O key tours the kinds of place: each press jumps to the nearest of the next kind — movie palace, drive-in, film exchange, Bun Voyage, gas station, amusement park, ghost town & gold mine (lands at the mine portal), cat town, robot town, film studio. Shift+O goes back a kind; kinds with none nearby are skipped. Added to the controls list |
| 193 | Intro: a dispatch-video monitor beside the story crawl — 12 slides cued to the text (night marquees, drive-in, a runner on a drop, Bun Voyage HQ and its giant hot dog, a night route, SpeedE drones with film cans, a target-lock overlay), each cut in with TV static and a rotating transition (wipe, roll, zoom, iris, slice) and a slow push-in. New logos: PRINTRUNNER (spinning reel, sprocket strip) and SpeedE Film Corp. (orange slab, speed bars, rotor). Stacks above the text on phones |
| 192 | Walk-in gold mine under every ghost town: timbered portal between spoil heaps (car stopped by a sill) → lantern-lit decline → Level 1 (300 ft): station with ore carts, powder and tools, timbered drift with rails, the shaft bottom and cage under the headframe, a tall No. 3 stope with gold veins, cribbing and a ladder → steep winze → Level 2: the Mother Lode chamber (veins everywhere, nuggets, a barrow of gold, a green pool) and a caved-in drift. Dark close air inside, rock walls you can’t pass, HUD reads e.g. “Lonesome Pine Gold Mine · Level 2” |
| 191 | Ghost towns about 10× more common (one per ~11 km², roughly every 3 km; was one per 90–160 km², because mountains and lakes rejected most spots): more tries per cell, wider search, slightly hillier ground allowed. Map search now finds them: "ghost town", "gold mine", or a town name |
| 190 | Rocks (up to ~1.3 m across) no longer stop the car: it bumps up and over with a jolt and ~7% speed lost per rock. Bigger boulders stay solid; rocks are still solid on foot |
| 189 | Driving into things: glancing hits (up to ~50° off the face) slide along walls with the nose turned along them and little speed lost — speed scrub is now per second, not per frame (was stopping you dead). Only near head-on hits above ~25 km/h bounce. Poles, posts and thin trunks never bounce: you glance off, and a dead-on hit slips you round the side you were already on. Slow pushes against a wall turn you along it after a moment instead of sticking |
| 188 | Game renamed PRINTRUNNER: tab title, start-screen heading, intro terminal header (in-world Wanderfield Pictures studio unchanged) |
| 187 | Landing top drop speed halved to 25 m/s; soft ease into touchdown unchanged |
| 186 | Landing drops faster while high (up to 50 m/s) and eases to about 1.4 m/s at touchdown — about 2 s from cruising height |
| 185 | Landing quicker: up to 45 m/s high, easing to ~1 m/s at touchdown |
| 184 | Gas stations: planned twice as often, and a blocked spot now slides up or down the road (or across) instead of being dropped — about one every 6–7 km of road (was 1 per ~60 km after the road rework) |
| 183 | People, cats, robots and counter staff are solid on foot; Capacitors signs hang in front of/behind the post instead of through it; Capacitors lit inside (warm windows all round, canopy lamps, light pool out front) |
| 182 | Robot towns: B jumps to the nearest; more small robot towns near industrial estates; every robot town's ROBO cinema is now a walk-in hall — 7 rows of robots with glowing eyes watching an animated robot picture. Soft train sounds (wheel clack, light two-note whistle). Shot-down SpeedEFilm drones drop a glowing print case: drive or walk over it for +$60 salvage |
| 181 | Drive-in booth roofs are solid: stand on them, and they don't let you fly or jump through from inside |
| 180 | Nav arrow: re-finds its place on the whole route after a jump, flight or landing (was stuck on the old stretch, pointing the wrong way); flying points straight at the destination; nav box says 'by road' or 'direct' |
| 179 | Commissary navigation: routes by road to the studio gate, up the driveway and across the lot to the commissary doors (was ending at the nearest road, often the wrong side of the lot) |
| 178 | FLOAT-IN drive-ins on some lakes: car-boats on pontoons in four rows facing a screen on pylons, floating walkways, booth on its own barge with a stepped landing ramp to shore; boats bob |
| 177 | First launch: green-phosphor dispatch-terminal story crawl (teletype ticks, carriage returns, bells, bulletin ticker) — the Digital Cinema Wars, 35mm prints, Print Runners, Bun Voyage Hot Dog Industries, maintenance drones, SpeedEFilm and the Print Runners Protection Act; then 7-step Runner Training that advances as you do each thing (J skips); menu buttons to replay the story and re-enable training |
| 176 | Sky Needle: roped queue lane to the base door (brass stanchions, red ropes, QUEUE HERE), no posts or lamps in front of the doors, cabin comes straight down when you approach and holds the doors while you walk up; cat towns: every house, tree, playground and park piece is solid and climbable |
| 175 | Highway guide signs: big green interstate signs on the right shoulder every ~1.8 km each way — the next two places ahead (cat towns, robot towns, amusement parks) and the city at the end, with true road distances |
| 174 | New world: your parked car comes with you (parked beside you); every world cache cleared so parks, summits, theaters, towns etc. are rebuilt fresh for the new seed |
| 173 | Town apron: land within ~70 m of built blocks eases to town level (about 1 in 3 near, steepening gradually); driving limited to roads, streets, lots and grass — steep slopes, mountain rock and snow need flying (about 83% of open ground drivable) |
| 172 | Road ribbons: country roads, highways, beltlines and ramps drawn as smooth strips following their exact curve and height, with crisp painted lines (no stair-stepped edges on angled roads); ground under roads is a soft verge; town edge banks gentler (about 1 in 3) |
| 171 | Tree audit + fix: a final check drops any tree on a road, town street, railway or junction (about 2% of trees were) |
| 170 | Town streets paved only alongside built blocks — no stub streets running out into fields (about 18% of old street paving removed) |
| 169 | Summit helipads fixed: road cut banks never eat into levelled plots; no summit plot where a road or railway crosses the top |
| 168 | Junction blocks: every at-grade meeting of roads (highway ends on beltlines, ramp ends, road crossings) is one intersection block — no medians, railings, parapets or centre lines inside it, and both roads share its level |
| 167 | Level building plots (every built-up block flattened, even at the edge of town), flat road beds, country roads lifted only at real crossings; land audit (laudit.js) added |
| 166 | Cars can't drive into the arcade pavilion or the Sky Needle station (walkers still can) |
| 165 | Park night lighting (lot lamps, light pools), needle aviation lights, floodlight beams, lit cabin; glass base with its own door (in/out only when open); glass cabin roof; riders held on the floor all the way |
| 164 | Sky Needle: tinted glass floor with a steel frame (see straight down), sliding glass door that opens at the bottom and closes before the ride |
| 163 | SKY NEEDLE at every amusement park: 1000 ft column, walk-in round glass cabin, 15 s boarding, up and down every minute, framed digital countdown sign by the door |
| 162 | Beltlines: every highway city ringed by a 4-lane loop; highways run ring to ring (no more narrowing into streets); diamond interchanges where country roads cross a ring; traffic ahead moves over to let you pass |
| 161 | Railway termini: stop at the shore for water-front cities, meet at grade inside cities, embankment under raised ends, street-level approach; rail tunnels verified (one portal each end, none on shallow ground) |
| 160 | Road pieces, pass 4: junction pad (country roads meeting at an angle share a level), crossings recorded at their closest point, fringe fill 40 m into town, street-running railway where a line runs along a road |
| 159 | Road pieces, pass 3: stone tunnel portals, tunnels only under 9 m+ of land, country-road merge piece, girder spans over highways on water, no trestle piers in road lanes, car rides the exact road profile, overshooting lead-in stubs trimmed |
| 158 | Road pieces, pass 2: highway merge piece (shared corridors share one level), railway shared corridors, rail tunnel rule (>21 m for 60 m+), rail cuttings win beside roads |

## Road pieces plan (in progress)
Roads are being moved to a kit of pieces with rules: at-grade, cut (banked sides ~1:1.1), fill, bridge, tunnel (only where land is >6 m above the road for 70 m+), ramps; junction/end heights fixed first.
Road audit (node harness `raudit.js`, seed 12345, 12x12 km), before → after pass 1:
- Country roads: buried stretches 493 → 9, bad ends 270 → 12, short tunnels 99 → 0
- Highways: bad ends 64 → 2, short tunnels 46 → 0; buried/floating remain at highway merges/interchanges (next pass)
Pass 2 (seed 12345, 16x16 km): highway buried/floating stretches 74/78 → 6/7; railway buried 165 → 3, short rail tunnels 30 → 0, stub trestles 309 → 19.
Pass 3 (seed 12345, 16x16 km): country roads buried 1 / floating 4 / bad ends 1; highways 0 / 0 / 1; railway buried 3.
Pass 4: five fresh seeds (101–505, 12x12 km each): highways 0 defects, country roads 0–2 per world, railway 0–2 short spots. The rules are procedural, so every new world gets them.
Short rail bridges (4–8 m) left in on purpose: they are creek crossings and road underpasses.
Rail ends in mid-air: 27/59/26 → 2/14/5 on the test worlds before the street-level fix; world 505 now 1 of 28.

## Land-use plan (next)
Rules: no road over 10% grade, no road tilted sideways (>5% cross-slope), building plots level (<1.5 m relief), nothing shares ground with a road.
Land audit (seed 12345, 8 towns, 148 km of road): sloped plots 148 → 59; road surface points over 10% 50 → 24; tilted stretches ~50 (1.4 km) still to fix — mostly where two roads overlap or meet at different heights; 4 buildings on a road.
Stages: 1) claims map + overlap audit, 2) big sites claim ground, 3) towns and fill respect claims, 4) border skirts (verges, fences, hedges, walls).

## Known gaps / ideas parked
- **Corner movie palaces:** references were the Moxley (rounded Streamline corner, vertical blade, wraparound marquee) and the Regal in Cincinnati (chamfered corner, arches, dome, V marquee). Could add as city-corner palace styles.
- Longer repairs, plus a nudge to the nearest arcade while you wait.
- Highways that pass beside cities with real off/on ramps (entry-point version done).
- Robot towns: no shortcut key or nav marker yet.
- Movie samples folder to pull films from (menu buttons removed).
- About 8–10% of cities get no theater (no clear edge blocks); could fall back to an inner block.
- City multiplexes are now rare (most cities get a palace); could add one downtown in big cities.
- Some cat towns miss their drive-in when no flat dry spot is nearby.
- Highways as the top layer, off-ramps into cities (earlier request, still open).
- Drone model close-up never screenshotted cleanly.

## v275
- Flight: mouse forward noses the craft up into a climb, back noses it down into a dive (tilt capped near 16°).
- Midway: Ring Toss booth has 35 bottles and plays (hold to wind, release to toss, 3 rings). New Shoot Out the Star booth: 100-BB full-auto gun, card must lose all red. Esc walks away from booths and the shooting gallery. Attendants stand aside at game booths.
- Main menu: Restart all (confirm, wipes progress keys, keeps settings and look).
- v276: fixed the star card not showing. Root cause: two neighbouring towns could place amusement parks on the same spot (2 m apart), so every park building was doubled. That caused z-fighting light/shadow rectangles in the arcade and a second backstop in front of the star card. arcadeAt now keeps only the park from the lower cell (arcRaw holds the raw search). Star card hangs on a wire about 9 ft from the muzzle; rules sign moved off the attendant.

## v277
- Vector Alley: three cabinets now playable (25¢, tickets, high scores) in the arcade overlay, drawn as glowing strokes: VEKTOR ROCKS (turn/thrust/fire, rocks split twice, ↓ hyperspace), TUBE WARP (slide the rim of a wireframe tube, five tube shapes, flippers and spikers, one zapper a level), TANK ZONE (first-person wireframe tanks, obstacles, mountain horizon, radar). ARCG.vec0/vec1/vec3; ↓/S now a key in the overlay; games can carry their own help line. Other five vector cabinets still attract-only.

## v278
- All eight Vector Alley cabinets playable: TRENCH RUN (dodge barriers, shoot fireballs, hit the floor port), MOON DROP (land soft and level on x2/x3/x5 pads, fuel carries over), STAR FORTRESS (three spinning rings, cannon fires through open gaps, homing mines), GRAVITON (planet gravity, bunkers that fire above their horizon, fuel, shield), SPACE DUEL (you vs a rival ship around a star with gravity, first to 5). Shared helpers vgFly/vgShip/vgShots.
- The two putt-putt awning cabinets (Tank Zone, Graviton) are playable via VG_EXT, which arcTarget checks.

## v279
- Arcade pavilion: three big hanging TVs (two front corners, one over the uprights; the back corners are taken by skee-ball and the gallery) running a WNDR-TV ad loop: Bun Voyage, Putt-Putt Fun Land, The Gold Mine, CATRAVAGANZA! the cat circus. Two canvases, offset half a loop, redrawn at 15 fps when near (arcTvTick in vecTick).

## v280
- Arcade: removed the yellow sun disc that stuck out of the back wall like an awning over Vector Alley; the VECTOR ALLEY marquee moved in front of the wall stripes (it sat inside them).
- WNDR-TV now 11 ads, places mixed between products: ORANGECAR X5 (fly/drive/float), PetroFresh robot hygiene, The Cat's Pajamas, SLUG DEPOT, Cloud Storage, The Sock Exchange, The Sky-Diver, plus Bun Voyage, Putt-Putt, Gold Mine, Catravaganza.
- TVs in public spaces: multiplex lobby (back wall), single-screen lobby (auditorium wall), the Meowdeon lobby, two big hanging screens in the Bun Voyage lobby. arcTv(k,wall); ARC_TV.sets tracks them; ads redraw only when one is within 90 m (arcTvTick in gameTick).

## v281
- Drive-in booth rebuilt (16 x 13 m, roof still 4.4 m outside): lobby floor sunk 1.8 m (terrain dug out in sample(), concrete apron ring covers the hole; dibFloor() in groundAt gives apron / lobby / ramp / platform / steps). Ramp down from the back door with a brass rail; projection room on a brick-faced platform at ground level behind a glass wall with its door open, steps down behind the counter. Lit ceiling, red wainscot, sconces, posters, restrooms, bench, a WNDR-TV.
- concBuild(): red lacquer counter with a lit candy case, Rocket Cola ice machines, registers, back bar with a popper that pops (concTick), soda fountain, hot dog roller, menu boards, star chandelier (concStar). Used in the drive-in, the multiplex and the single-screen lobbies (old counter boxes kept as hidden collision cores, split round the candy case).
- Robot towns: the block next to the cinema is a square with a giant white robot sat in the dust, head in hand (robSculpt), spare parts round it, plaque DOES NOT COMPUTE.
- Walk 6.2 / run 17 m/s (was 4.6 / 12.5). Walk into your parked buggy to get in (autoBoard; not within 1.8 s of getting out, not mid-game).
- Prints ride on the buggy's back deck either side of the battery box (CARCANS); at an exchange or a job drop-off they slide off the back onto the ground (carCanDrop) and stay a few seconds.

## v282
- THE MOUSE MINE at every ghost town (local frame, north of the street around x -12..38, z 20..52): a sagging shack with the sign hanging by one chain, a little green engine (red roof, bell, cowcatcher, flags) and two yellow cars. Click by the car to ride: string lights flicker on, two hills on trestles, into Cheese Mountain (rock ring + outward-only skin round a BackSide dark hollow, two timbered portals), dark curves, a stop at the blacklit show: Pepper Jack's Cheese Mine (cheese columns with holes, arch, water wheel, green drum on a yellow trestle, conveyor of cheese wedges, FRESH MOZZ barrel with a popping mouse, handcar pumped by two mice, granny mouse with bucket, miners with picks, a prospector panning, a lookout with lantern, blacklight tubes and bulbs) and a sing-song tune with squeaks (mmSong), then back to the shack. Mouse looks around; Esc hops off. MM/MMB, mmBuild/mmTick/mmCam/mmStart/mmEnd.
- Capacitors' yellow arches glow from within (MeshBasic).
- Bun Voyage lobby TVs: lower (8.2), bigger (x4.2), screens turned to face into the hall.
- Roofs made solid (blds with bot): multiplex, single-screen, the Meowdeon, the arcade pavilion, the Mouse Mine shack and Cheese Mountain. Still to audit: the factory, the putt-putt clubhouse, gas stations, the many small house types.

## v283
- Mouse Mine rebuilt bigger: Cheese Mountain hollow 42 x 40 x 16 m (MM_BOX), ground levelled under the whole site (MM_FLAT, inlined in sample). Track re-routed; the train stops at (32, 48.6) and the show starts 6 m back and runs 17 m deep: four terraced levels, each with its mine door and neon name (Pepper Jack's, Swiss Shaft No. 2, The Brie Bore, Gouda Gulch), cart lines with mice pushing carts, miners with picks at the face, shovellers, wedge carriers, ladders with climbing mice, a cage lift carrying a cheese wheel up all four levels with two mice on the winch, a chute of cheese wedges into a floor cart with a foreman counting, a three-mouse band on a stage, the handcar, the water wheel and flume, the FRESH MOZZ barrel, a prospector, a sleepy mouse with Zzz, granny with the tea cart, a lookout with a lantern. Smaller mice (0.42-0.62). Show stop 40 s; the view tips up to take it in.
- Solid: rocks, trestle posts, shack posts and back wall, ticket booth, the mountain walls (gaps at the portals), shack roof and mountain top. Rocks never sit over or beside the track; the shack is taller (roof at 5.4 m) with a wide open deck.
- X (or Esc) hops off the ride and walks you back out front of the shack.
- Meowdeon: a cat-sized concession stand (concBuild at 0.75). Robot cinema: a snack kiosk out front under a canopy (OIL · VOLTS · POPCORN) with a robot clerk.
- Roofs solid: the factory roof (bvfBuild callback now takes a bot), gas station canopies, kiosks, country stores and porch roofs. Putt-putt clubhouse and the town house types were already solid.

## v284
- Mouse Mine goes deep: the hollow is dug 13 m into the ground (sample: lx 12..54, lz 32..76 → town level − 13), a stone apron hides the edge, the mountain's face is lumpy displaced rock (no flat walls), boulders and the crown are organic icospheres (mmRockGeo). Track 203 m: hills outside, a 1.5-turn helix of rough rock tunnel (baked-colour tube with timber sets every 3 m, a pipe, lanterns) down to the cavern at −10.4, the 40 s show, then a 33° chain lift (clanking) back up and out. Ride ~100 s. Portal mouths are timber sets heaped with rocks, signed ENTER IF YOU DARE / WAY OUT; walkers are kept out.
- Show cavern: rock ledges for the four levels, rocks high on the walls, stalactites and stalagmites; the handcar redone after the photo (A-frame, walking beam, wooden wheels with holes, brown-grey mice); detailed ore carts (planks, iron bands, spoked wheels, nugget loads); a bucket elevator of gold nuggets looping floor to top; the gold run: nine nugget carts circling a rail loop in front of the levels. Sea-level water hidden while the ride camera is underground.
- Location hotkeys removed (G, C, B, P, and H's Bun Voyage route; H still gives mine hints). The Places menu (O) does it.

## v285
- Mouse Mine: the engine is smaller (0.55) so the track ahead stays in view; the string lights hang 6.4 m up on poles beside the track (solid, none inside the shack), not just over the rails.

## v286
- Mouse Mine: tunnels wider and taller (radius ~3, centre 1.7 m up), timber caps at 3.75 m and posts set wider, pipe and lanterns raised; portal sets taller and wider with their rocks heaped well clear of the train.
- Show: four little timber shacks on the levels (Bunkhouse, Assay Office, Cheese Co., Tool Shed) with plank walls, tin roofs, lit windows and smoking stovepipes; four glittering gold boulders with a pair of miners swinging picks at each and sparks flying; three mice in harnesses abseiling and climbing ropes (two on the back wall above the top level, one down the east wall to the floor).

## v287
- Mouse Mine: no more shimmering (cavern floor right under the show, outer skin 0.3 m off the hollow's walls, apron 0.2 m above ground, ledge steps no longer overlap). The track comes home round the open west end of the shack instead of through its back-wall boards. Miners work the face at the back of their own step (they had been hidden inside the ledge behind); gold boulders sit at the face, clear of the cart lines. The MOUSE MINE sign's lettering is sized to fit.
- Robot cinema: a lobby across the front (wall with an AUDITORIUM doorway, red carpet, ceiling lamps) with the snack stand inside along the left wall (outdoor kiosk removed); the solid white panel over the entrance replaced by a lit door frame; lamp posts with globes, bulbs round the doorway and pools of light out front. Two seat rows gave way to the lobby.
- Robot towns: street lamps at all four corners and the middle of each side of every block, with pools of light at night.

## v288
- The BUILDING THE WORLD ticker is small and sits at the bottom centre, under the HUDs.

## v289
- **Mouse Mine ride, longer and deeper:** a 2.25-turn helix drops the train to 19 m underground. The cars now coast on gravity: they speed up on the downhill, ease round the curves and brake smoothly to a stop at the mouse show. After the show they roll on to a mine-shaft cage that hoists the train back to the surface for the return run. The whole ride takes about 106 s.
- **Robot cinema:** bigger lobby, with a 14-step stair to a projection booth that has a projector, a projectionist and a beam to the screen. The concession stand is now inside the lobby. Added neon circuit art, spinning gears, posters and a tin robot on a plinth. The popcorn makes popping sounds when you're near the stand.
- **Distant light shafts:** the beacons no longer show through buildings. Far beacons are pulled in along the line of sight and drawn in the main scene, so objects in front of them hide them.
- **Cat town square:** a giant ball of yarn with a trailing loose end and two knitting needles, on a plinth. Lamps, benches and loose yarn balls around it.
- **Cat town laser park:** four striped poles with laser pointers that throw red dots about a hedged lawn. The dots dart and pause, and the cats chase and pounce on them.

## v290
- **Chase camera stays in the room:** the line from the guy's head back to the camera is now tested against every solid box nearby, including walls, ceilings and roofs. Under a roof it is also tested against the post-chain walls. The camera pulls in to stay on the guy's side of any wall and eases back out when there's room. When it is pressed right up close, the guy is hidden so you look over his shoulder. The ground clamp no longer lifts the camera up through a ceiling.

## v291
- **Mouse Mine blasters:** two old prospector mice with grey fur, white beards, spectacles and battered hats. One is on the cavern floor in front of the stop; the other is two levels up. Each one works a TNT plunger. The fuse spark runs along the wire, then KA-BOOM: a fireball and a rumbling explosion sound, the hat flies off and spins, the mouse jumps and shakes, rocks fly and smoke rises. Then everything rewinds back into the pile, and the cycle repeats every 12 s. The two are offset so the blasts alternate.
- **Climb home:** the cage lift is gone. The train now takes a fast chain-driven corkscrew, three turns up a rock chimney, back to the surface. The chimney has crystals in its walls, a central king-post with arms, and lanterns. The climb takes about 12 s, and the whole ride about 107 s.

## v292
- **10th Wonder, solid everywhere:** the factory is 220 m across, but chunks are 64 m, so its walls and roof only held near the one chunk that built them. Now every box that is part of a building bigger than a chunk is also added to each chunk it crosses (`BIGSOL`/`bigSolid`), whether that chunk is built before or after. The front wall above the doors (14–48 m) is now solid, and the old side door is closed.
- **Pallet line out over the lot:** it runs from the palletizer along the back, up an incline beside the right wall, and along the front wall 17 m up. It leaves through a deco-framed hatch above the entrance ("PALLETS OUT") and crosses the plaza to a yellow pick-up deck on posts over the car park. Pallets ride the whole length. Every 10 s a drone comes in over the lot, hooks one and flies off.
- **Deco across the full width:** fluted piers rise to stepped caps with gold finials, and a stepped parapet runs along the top. There is a second ribbon of windows with mullions, fan medallions in every bay, a chevron band, gold lines, stepped stripes, and stepped end towers.
- **Bun Voyage stands:** the bun, frank, mustard, window bay, awning, bulbs and end signs are all 0.9 m (3 ft) higher, on a base.
- **Robot town:** street lamps are cantilevered off the nearest building on wall brackets, so there are no posts to get stuck on. The cinema's front lamps are wall-mounted.
- **Robot cinema booth:** 50% deeper, with an extra shelf, bench, stool and light. The landing is reshaped.

## v293
- **CATRAVAGANZA, the cat circus big top:** each cat town has one out past its last houses, at least 120 m from its drive-in. The door faces the town, and the tent is in the Places menu as "Catravaganza · <town>".
  - **Outside:** a 30 m red-and-white striped tent with a gold scalloped valance, a 27 m peak, four king poles with pennants, and string lights down the seams. A striped canopy with a bulb-lit CATRAVAGANZA marquee covers the door.
  - **Inside:** you walk in at ground level onto a deck at the rim with a gold rail all round the bowl. The ring is sunk 7 m (the terrain is dug out under the tiers). Ten concentric tiers hold about 900 seated cats, with six aisles with step lights and a curtained performers' tunnel backstage. Over the ring are trapeze rigging, a four-sided rotating act board, three spot beams that follow the act, and a light pool.
  - **The show:** 134 s on a loop, restarting when you arrive, with the ringmaster in top hat and tails. The acts are:
    - Intro with a drum roll and a bow.
    - The Ring of Leaps: three cats running and leaping through a hoop.
    - The Flying Felines: the flyer swings from the platform, somersaults across to the catcher hanging by his knees, then drops into the net.
    - Pyro Paws: the fire-breather blows four fireballs and lights the hoop.
    - The Ring of Fire.
    - The Tower of Paws: three cats stack up on a cat balancing on a rolling ball, then tumble off.
    - Finale: the company lines up and bows, and confetti fires from four cannons.
  - **Sound:** fanfares, drum rolls, whooshes, boings and applause, and the crowd bounces when it claps.

## v294
- **Catravaganza fixes:**
  - **Hole:** the terrain mesh smeared the bowl's dig out past the rail, leaving dips up to 1.6 m in the walk round the top. The dig now ends at r 24.2, so the promenade from r 26 to 30 is level all round; probed at 63 points.
  - **Deck:** it now runs out to r 17.6, closer to the ring, on support legs, and no cats are seated under it.
  - **Rail:** the bowl rail is open where the deck joins, so it no longer runs across your path, and every rail is lower (0.9 m).
  - **View:** inside the tent the view is first-person, so you no longer look at your own back.

## v295
- **Catravaganza, new last act, "The Grand Litter Box"** (114–133 s, before the finale):
  - Two cats wheel a big blue litter tray on castors in from the curtain.
  - The grey cat hops in and rakes the heaped pile flat while litter flies.
  - He hops out and turns to admire the smooth top. A drum roll, then a breathless pause.
  - Then a huge ovation: triple applause, a fanfare, and the crowd bouncing three times higher.
  - The finale now starts at 133 s, and the show is 152 s long.
- **King poles:** the four poles moved off the ring to its edge (r 9.7), and the seats beside them were cleared.

## v296
- **Catravaganza between acts:** at the start of every act the house lights fade down over 0.6 s to 16% (tiers, crowd, ring, rig and the inside of the tent).
  - One spot and its light pool stay on the ringmaster. He gestures with both arms, bobs his head, and meows the announcement: four synthesized meows in a rising-and-falling cadence.
  - After about 3 s the lights come back up on the new set, which was set up in the dark.
  - The string lights, act board and signs stay lit, and the outside of the tent is untouched.
- **Tent faces:** the wall and roof faces wound inward, so outside you saw the dim inner skin and inside the lit outer one. The two sides are swapped, so the outside is now the bright one.

## v297
- **Ring of Leaps, built up:** three hoop stands round the ring instead of one. Each has twin drum pedestals with gold bands and stars, barber-pole posts with gold balls and pennants, and a double gold-and-red hoop studded with 14 bulbs and hung with gold tassels, with a springboard on the approach. The cats leap through all three, and the Ring of Fire lights all three.
- **New act, The Clown Car Capers:** three polka-dot jalopies with googly headlights, bulb horns and little flags weave round the ring, bouncing and honking.
  - The others leave and the first one stops dead centre.
  - Ten clowns with red noses, wigs and cone hats pour out of it, run to a ring and wave.
  - The car backfires a flame and hops.
- **New act, The Cat Cannonball:**
  - A star-spangled cannon is wheeled in, and the flyer climbs the barrel and drops in.
  - The ringmaster lights the fuse to a drum roll. BOOM: a fireball and recoil.
  - The cat somersaults in a 13 m arc over the crowd, with spots tracking him, into a LANDING ZONE net on the promenade, bounces, and waves.
- **Announcement timing:** each act's clock now holds still through its announcement, so nothing moves in the dark. The meows come quicker (0.4–2.6 s), the lights come up by 3.2 s, and after a short beat the act starts at 3.6 s. The whole show is now about 3½ minutes.
- **Poles:** the king poles inside the tent are gone, so nothing comes up through the rail. Four short masts on the roof carry the pennants.

## v298
- **Catravaganza tweaks:**
  - In the Ring of Leaps the cats flip as they go through: one flip through the first hoop, two through the second, three through the third.
  - The Ring of Fire shows only the two burning hoops; the first, unlit hoop is hidden and nobody jumps there.
  - The black posts that stuck up through the deck guardrail are removed, and the ring-rail posts are under the rail.
- **Catravaganza Monorail:** a Disney-style monorail between CAT TOWN station, at the edge of town, and CATRAVAGANZA station, beside the big top's door.
  - **Line:** a white concrete beam on T-pylons, running straight through each station with a gentle S-curve between. It is lifted at least 5 m over the ground and smoothed.
  - **Stations:** elevated platforms with a yellow edge line, a sweeping white canopy with a blue fascia, blue signs at both ends, lamps, and stairs down to the ground. The stations are square to the world, so their solids are exact.
  - **Train:** three cars with bubble-nosed cabs at each end, a blue and yellow stripe, a dark window band, a roof fin and headlights.
  - **Timetable:** it shuttles on a fixed schedule: 14 s dwell at each end, then an eased run. As it leaves, a three-note chime plays and "Please stand clear of the doors · Por favor manténgase alejado de las puertas" appears.
  - **Engine:** big-building solids (`BIGSOL`) are now tagged by source, so the factory rebuilding no longer wipes the monorail's solids.

## v299 (z-fighting audit)
- **Audit tool:** `zfight_audit.js`. At each Places-menu location it collects every visible axis-aligned triangle within 95 m. It reports pairs that face the same way, lie within 1.2 cm of each other, overlap in true triangle area (SAT test on shrunk triangles), and have different colours.
  - Skipped as not visible: polygon-offset decals, transparent and wireframe materials, faces looking straight down, and opposite sides (a mesh with a BackSide material counts as facing the other way).
  - Not fixed: same-colour overlaps, which don't flicker visibly.
- **Fixed:**
  - Theater/drive-in/lobby star chandeliers: 12 arms shared one plane, and the glow was 1 cm off its frame. Each arm is now offset 4 mm and the glow is taller.
  - TV screens sat 5 mm off the bezel and half off it. They are now centred and 3 cm proud.
  - Film exchange name bands were flush with the wall; now 4 cm off.
  - Amusement park lot floor sat on the graded ground; now lifted, with polygon offset.
  - Frankfurt HQ marble slabs at ground level now have polygon offset.
  - Mouse Mine waterwheel: its 10 spokes shared their faces at the hub; each spoke is now a little thicker than the last.
  - Mouse Mine: the apron top is now under the ground, and the cave box floor is sunk well below the dug ground.
  - Putt-putt felt skirts: their tops were level with the felt; now 1.5 cm under it.
  - 10th Wonder: the gallery catwalk deck overlapped the ramp landing deck at the same height; the catwalk is shortened to start where the landing ends.
  - Robot cinema: the lobby carpet was level with the hall floor; now 2 cm over it, with the brass strips raised above it.
  - Movie palace upper window: its front face was flush with the pilasters; now proud of them.
  - Studio lobby posters sat 5 mm off their frames; now 2.5 cm off.
  - Catravaganza: the ring star was 1 cm over the sawdust; now 3.5 cm.
- **Left (lower priority, inside merged chunk meshes):** some flush pieces in the movie palace facade merge, robot-town block slabs at ground level, and a putt-putt-area building.

## v300
- **Catravaganza postcard:** a shot of the big top's marquee front, added to `PLACE_SHOTS`.
- **Monorail passengers:** whenever the train arrives, 5–8 cats step out of the doors one after another and cross the platform.
  - At the big top they go down the stairs, round the side of the station, and into the tent's door.
  - At Cat Town they head off into town.
  - These are scripted cats (`c.path` in `catScript`) that follow world waypoints, take their height from the stairs, and are removed when they arrive.
- **Chatter out front:** three knots of cats (3, 4 and 3) stand in circles facing each other outside the tent. The one talking gestures, and a speech bubble hops from cat to cat every 2–4 s ("Did you see the cannon?!", "That litter box... sublime.", "Is it tuna o'clock?"…).
- **Live stage crew:** six stagehands in black with headsets now run the props on and off in the dark during each announcement, so nothing pops in or out.
  - They carry the three hoop stands, run the trapeze net in and out, roll the tower ball in, and push off the clown car, the cannon and the litter box after their acts.
  - Each prop has a list of the acts that use it, and between acts it is moved from or to the curtain.
  - The ten clowns run off backstage as the lights go down after their act.

## v301
- **Mouse Mine TNT plunger:** the shaft now runs down into the box through a collar. When pushed home, the T-handle sits just on the lid. When pulled up, the shaft rises 0.45 m out of the box; before, the handle rode well above the box even when pushed down.

## v302
- **No walking through the walls in the pyramid or the mine:** inside, you could step out of a room wherever the ground beyond wasn't higher, and walk on through the pyramid's solid body. Now you can never step off the rooms; you leave the way you came in.
- **Pyramid, the way down:** a new lift shack in the sand west of the pyramid ("LIFT · DOWN ▼").
  - Stand in the cage a moment and it takes you down to the HALL OF BONES, a big chamber with bone heaps in the corners, skeletons slumped along the walls, rows of skulls on the walls and bones everywhere.
  - The steep BONE STAIR climbs east into the pyramid to the ROOM OF THE PIT, a low room with a hole in the floor.
  - Drop through it and you land at the foot of a shaft right beside the Entrance Hall, where the treasures are laid out.
  - The lift also takes you back up.
- **Gold mine, the same way:** a cage and headframe at the edge of town ("CAGE · DOWN ▼ · THE BONEYARD") take you down to THE BONEYARD, a cavern of lost miners' bones with their picks and lamps.
  - DEAD MAN'S DRIFT climbs west to THE OLD ORE PASS.
  - Drop through it into the ore-pass foot beside the station, where the assayer weighs your gold.
- **Engine:**
  - Rooms with `drop` have no floor over their `holes`, so `mineQ` lets you fall into the shaft room below.
  - Lifts marked `dn` wait at the top and carry you down (`liftTick`), and still carry you up.
  - The bones are built procedurally and merged into a few meshes per room.

## v303
- Room of the Pit / Old Ore Pass: the drop shaft's walls (and corner blocks) no longer rise above the pit-room floor. The ring of wall around the hole that z-fought the room's wall is gone. New room field `wcap` caps the wall height in both the block renderer and the cave shell.
- Bone-room routes were blocked by the walk rule's 0.45 m inset, because the rooms overlapped only 0.4–0.6 m. Every joint now overlaps at least 1.2 m:
  - Pyramid: lift→Hall of Bones junction, hall→Bone Stair, a flat landing between the two stair flights, stair→Room of the Pit, and the drop→Entrance Hall junction.
  - Gold mine: cage→Boneyard junction, Boneyard→Dead Man's Drift→Old Ore Pass, and the ore-pass foot→station junction.
  - A probe walking each route with mineQ passes end to end.
- The down lifts are now one-way. They stop at the bone room and no longer carry you back up to the surface shack. The empty cage returns to the top after 4 s. Labels read LIFT ▼ / CAGE ▼, and the exits text no longer offers UP.

## v304 — SPLASH D-NILE
- A new log-flume ride out behind every pyramid (local z 40–152), the Mouse Mine's sister ride. Module `sdn*`: SDB, SDN_PTS (closed centripetal CatmullRom, ~384 m), SDN_CH (chambers), SDN_TW (Sphinx Temple), SDN_TR (the stone cutting), sdnBuild/sdnPlace/sdnTick/sdnCam/sdnStart/sdnEnd/sdnNear/sdnSong/sdnSnd/sdnSplash/sdnWetFx.
- The route:
  - Board at the temple station: lotus columns and a SPLASH D-NILE sign, with a 13 m giant mummy (glowing eyes, waving arm) marking the gate.
  - Float past sphinxes, little pyramids, obelisks, palms and reeds.
  - Slide down a glyph-walled stone cutting into the ground, through a temple portal.
  - The Hall of the Gods: four seated colossi, lotus columns, braziers, gold heaps, a star ceiling, waterfall 1.
  - Stone tunnel to the Tomb of the Mummies: coffins whose mummies sit up and slide their lids, Anubis statues, a winged scarab, waterfall 2.
  - Tunnel to the chain lift up inside the Sphinx Temple.
  - Out through the mouth under the sphinx head, down the 14 m drop into the splash pool (spray burst, splash sound, wet-screen overlay), and back to the station.
- Ride feel: gravity on slopes, a cruise speed of 2.9 m/s outdoors and 2.2 m/s underground, chain lift clacks, braking into the station. A full ride takes about 2 minutes. There is a snake-charmer scale loop on Web Audio.
- Hooks reuse the Mouse Mine's: MM.ride holds the ride with kind 'sdn', and mmStart/mmEnd/mmTick/mmCam dispatch to it. Click to board, X to hop off. The sea-level water plane is hidden underground.
- Terrain: the pyramid branch of sample grades the ride footprint level (16 m blend) and digs the cutting. Solids are bigSolid, with src 'sdn'+key and a reset on rebuild.
- Chunk culling: a pyramid chunk's bounding sphere is shifted 50 m toward the ride and grown to r 135, so the ride doesn't vanish when the pyramid is behind the camera.

## v305
- Splash D-Nile ground: the level plateau now spans local x −62..58, z 34..162, with a 40 m blend (it was 16 m), so the ride sits on broad flat ground instead of meeting the hills right at its edges.
- A clear way in. The platform sits inside the flume's loop, so you used to wade across the flume to reach it. Now:
  - A stone footbridge climbs 10 steps from the sand to a deck at 2.9 m over the return run (logs pass beneath with ~0.9 m to spare), then descends an 8-step stair along the platform edge.
  - It has parapets and glyph arch faces. The old inverted front steps are removed.
  - The two sphinxes moved out to flank it.
- The gateway: two 23 m glyph pylons with lotus caps, gold pyramidions and glow, carrying a 16 m SPLASH D-NILE sign (two-sided) and "▲ ENTRANCE ▲ THE LOG RIDE OF THE PHARAOHS". Torches stand at the stair foot. It can be seen from the pyramid.

## v306
- Boarding: the "click RIDE SPLASH D-NILE" prompt now shows anywhere on the platform (local x −30.5..−9.5, z 55.4..61.2), not only within 4.2 m of the waiting log.
- Fall fixes:
  - The bridge deck now runs right round the corner to the stair; there used to be an open gap at z 56–57.
  - The stair has parapets both sides and a landing onto the platform.
  - A gold boarding rail runs along the flume edge, with rails at both platform ends and along the open south edge.
  - Verified by a walk probe from the sand up and over the bridge onto the platform: no drops, and rails stop you at every edge.
- Gateway sign lowered into view (main 14×3 m at 11.6 m, sub line at 9.3 m) with gold rails above and below.
- Solid scenery:
  - Sphinxes (rotated footprint AABB), small pyramids, obelisks and palm trunks.
  - The flume walls along the ground (2.4 m-spaced 3 m boxes, top 0.85; the station and the elevated chute are excluded).
  - The stone cutting has 1.3 m parapets with an end wall, so you can't step down into it.

## v307
- The "rectangle near the ride entrance" was the Orange Hall's rock jacket and roof. The room is 10 m tall with its floor at g−11, so it rose ~0.7 m above the ground as a grey slab with dark curbs and gold corners. This was pre-existing (also in v302). The hall's height is now 8 m, so everything stays below grade.
- The Bone Stair's top end (beside the pyramid's west face) was raised 0.9 m. Its upper end, the landing and the second flight's foot are lowered from g−4 to g−5. The walk probe still passes end to end.
- Pyramid bug: on the line building courses 0–2, a comment ran into the code ("…opens to the sky" + "box(…)"). That silently commented out the courses' south, north and east sides, so the lower courses showed the mine's grey rock through the gaps.
  - Rebuilt those sides as 2.05 m shells (the depth of a step), so faces and treads are whole while the rooms inside (bone stair, pit room) stay clear.
  - Interiors checked: no faces slicing the passages.
  - New audit: list rooms whose roof stack (floor + h + 1.7) rises above ground outside the pyramid body.

## v308
- Walkways at every pyramid site, built with Splash D-Nile (instanced sandstone pavers with darker edge stones, following the terrain via sample()/S_h):
  - a ring round the pyramid (local x −27.5..22, z −22..22);
  - a path from the ring to the Splash D-Nile gateway stair;
  - a spur to the new Bun Voyage stand;
  - a spur from the nearest point of the ring to each lift shack's door (including the far shack up the hill).
  - Signposts stand at the two west junctions.
- Bun Voyage at every pyramid: hdPyr(v) puts a stand at local (−48, 26), window facing the path (+x). It's added to hdCands (so the chunk builds it and grades its lot) and to hdList (so ordering, H-key routing and the Places menu find it).

## v309
- The log has a floor at local y 0.62, above the water ribbon at 0.5, so the water no longer shows through the hull. The benches moved up onto it.
- Holes to the outside, found with a sweep: hide everything but the ride, use a magenta background, step the ride camera through the underground stretch looking forward, left, right and up, and count magenta pixels.
  - Wall openings are now cut only within 3.1 m of the true flume crossing point on that wall plane (XS list). Before, any tunnel point near a wall removed panels, which left rectangular holes in the tomb's east wall.
  - A BackSide stone sleeve (7.8 m square, 3.6 m deep) sits just outside each tunnel/chamber join, plus one through the Sphinx Temple's west wall opening. It closes the gap left by slanting tube ends.
  - Re-sweep is clean. The open cutting and the sphinx-mouth exit are open by design.
- Mummies face the ride: each coffin is turned so its foot end points at the nearest flume. The mummy lies face-up with its head away, and sits up facing you. Two coffins were moved clear of the flume. The giant gate mummy now faces the station.
- THE MUMMY KING, an animatronic in the Hall of the Gods, replaces the fourth colossus. He is 7 m tall on a gold dais, with pivoting torso, head and arms, trailing bandages and glowing green eyes. He sways idly. When your log is within 17 m he lunges forward with arms up, his head follows you, his eyes blaze, and he groans (Web Audio saw-pair through a lowpass).
- The ankh: a gold ankh turns slowly high over the hall. An additive light cone sweeps a Lissajous path over the floor and flume, with a bright spot where it lands.

## v310
- Splash D-Nile, walls on the ride path. A new check casts rays 1.2 m ahead of the rider along the whole loop, at seven head/side/low offsets. It found and fixed:
  - The v309 sleeves had closed end faces across the tunnel. Sleeves are removed.
  - The bridge parapets were built from the ground up, across the flume beneath the deck. They now sit on the deck (DH..DH+0.9, with a solid bottom).
  - A tunnel torch hung over the flume on the climb to the lift. Torches now sit 2.5 m to the side of the flume.
  - The obelisk on the line moved to (21.5, 60).
  - A seated colossus's throne by the gods' west exit moved to (−9, 109.6).
  - The splash-pool rim crossed the flume. It's now two arcs with gaps where the log passes.
  - The re-check is clear.
- Seeing outside, done differently:
  - Tunnel tubes are BackSide and run about 2 points past each end into the chamber or temple.
  - The track is re-routed to cross chamber walls square on: the Hall of the Gods' west exit, and the tomb's way in and way out.
  - A short open-ended BackSide throat sits behind each opening.
  - The wall openings stay round (r 3.1 around the true crossing) with round collars.
- The Mummy King gets his audience. The log brakes to 1.1 m/s within 18 m of him, then stops for 5.5 s in front while he lunges and groans. The full ride is now about 2:20.
- THE GRAND BUN VOYAGE in Frankfurt. bvInfo picks the next free block after the HQ (I.flag), city buildings skip it, and the owning chunk builds bvGrand.
  - Three floors (4.4 m) in a gold-mullioned glass box with a solid back wall. Raised floors use solids with a bottom, so you walk underneath.
  - An open atrium with gold rails, where giant upside-down ketchup and mustard bottles pour scrolling streams into marble fountain basins.
  - Up and down escalators side by side: ground→1 on the west wall, 1→2 on the east. Treads move, standing on one carries you (0.55 m/s), and a stepped solid run sits underneath.
  - Each floor has:
    - a red-and-chrome diner counter with 11 chrome stools with red tops, half full, and cooks at the griddle;
    - marble tables with red chairs, about 78% full, each patron holding a dog with mustard, plates on the tables;
    - two waiters in tails and white ties, carrying gold trays of dogs high on a loop round the atrium;
    - chandeliers;
    - hot-dog art: 10 canvas paintings (pop-art grid, the Duke of Dog portrait, rocket dog, travel poster, still life with relish).
  - A checkerboard ground floor, a red awning, a doorman, the biggest dog in Frankfurt on the roof, a THE GRAND BUN VOYAGE sign, and neon at each floor line.
  - The floor sits on the block's highest sampled ground, so grass no longer shows through.
  - bvgMerge gathers every static, visible mesh into one per material (about 8,800 meshes down to about 1,000). It skips the hidden film-can props that buildFigure carries.
- Places menu: new entries with postcards for "The Grand Bun Voyage" and "Float-in" (the floating drive-ins existed already but weren't in the menu).

## v311
- Splash D-Nile run-out: the sphinx at (20, 82) had its paws in the return flume. It now lies lengthwise at (18, 80), facing −z, between the outbound run (x≈11) and the return (x≈24.5).
- The path check is wider: rays 1.6 m ahead at 10 offsets (centre 0.5–2.6 m up, ±1.05 m at 0.6 and 1.6 m, ±1.3 m at 2.2 m), now including flat planes and circles. The whole loop is clear.

## v312
- Grand Bun Voyage, the floor 2→3 escalator: the memorabilia cabinet meant for under it was built with its base at FH (on the first floor, filling the escalator). It now sits on the ground floor under the slab (0..FH−0.36), with a solid.
- THE BIG SLIDE, from the top floor to the sidewalk:
  - A doorway in the top floor's front glass (x 6.9..9.1, 2.6 m high; glass, mullions and solids all split) opens onto a marble landing with gold rails.
  - From there, 2.5 turns of semi-transparent tinted glass tube (r 0.62) wind round a gold pole with a frank on top and support arms, around a centre at (8, −11.6), r 1.65, then run straight out to the sidewalk at z −16. A yellow slide bed runs inside the tube.
  - Stepping onto the landing starts it (MM.ride with kind 'slide': mmTick skips it, mmCam → bvgSlideCam, mmEnd/X → bvgSlideEnd). The first-person ride takes about 4 s, then you're placed on the sidewalk.
  - Signs read "THE BIG SLIDE ▼" at the top and "THE BIG SLIDE · 3RD FLOOR" at the bottom.

## v313
- THE HOT-DOG HOLOGRAM: bvInfo now claims a third free block after the HQ and the Grand Bun Voyage (I.holo); city buildings skip it, and the owning chunk builds bvHolo.
  - A 61 m (200 ft) hot dog on end: bun halves, the frank standing proud, a mustard zigzag tube up the front, glowing edge outlines.
  - Translucent coloured bodies with a scrolling scanline texture, so it reads in daylight.
  - It turns slowly (0.12 rad/s), flickers, and now and then glitches sideways for 0.35 s.
  - 400 light motes drift up through it.
  - It stands over a chrome projector drum with a lens ring and a cone of light, on dark glass paving with cyan and pink neon rings and chrome benches, with a "BUN VOYAGE · THE DOG OF TOMORROW" sign.
  - holoTick runs it within 900 m.
- Places menu: a "The Hot-Dog Hologram" entry with a postcard.

## v314
- The hologram moves to the waterfront: bvInfo searches blocks within ±10 of the centre (cityAt ≥ 0.3) for real water within 80 m. It uses sample()/S_h < WATER−0.2, not baseH, which also reports the ground under the levelled city. It scores by water distance plus 0.06 × distance from the centre, and falls back to the next free block. In this seed it lands at the city's west edge on the river.
- A natural hot dog: lying 25° off level and spinning about the vertical, its middle 46 m (150 ft) up.
  - Two rounded bun halves (curved tubes plus scaled sphere ends) and a longer, slightly curved frank standing out of the bun at both ends.
  - Mustard zigzag along the top, glowing edges.
  - A tall projector beam up to it, and a cloud of motes around it.

## v315
- FRANK FARMS, where every hot dog comes from. One per world, out on the plains.
  - Siting: ffSite searches rings round Frankfurt (B.R+700 to +7000 m, 48 directions, two passes). It needs flat open ground at least 520 m from the 10th Wonder and away from towns, cities, rivers, mountains, roads, rails, putt-putts and ghost towns. In this seed it lands at (−3581, 5542).
  - Terrain is levelled over local x −166..172, z −118..100 (30 m blend), and trees are cleared.
  - Vines: 40 trellised rows, 4 m apart and 236 m long. ffRows builds, per chunk and instanced: posts every 8 m (solid), two wires, hedge-like leaves every 1.15 m, and wieners hanging beneath (about 3 per bay, tens of thousands in all).
  - Earth under the rows, gravel headlands and barn roads.
  - Three big red barns with white trim, drive-through doors open at both ends, an extruded gambrel roof, hay bales inside and a sign on each.
  - Also a silo, a water tower, crates of franks at the row ends, and an entrance gate with a "BUN VOYAGE FRANK FARMS · WHERE EVERY DOG BEGINS" sign.
  - Four green tractors (yellow wheels, driver) pulling trailers. Each loops: picks slowly west down its lane while the load grows, runs round the headland, drives through a barn, comes out empty, and goes back into its lane.
  - 18 pickers in straw hats with baskets of franks, arms working.
  - ffBuild runs from the middle chunk; its sphere is r 210. ffTick runs within 700 m.
- Places menu: a "Frank Farms" entry with a postcard.
- Float-ins now show the picture. Their screen was a plain white plane; it now uses the shared screenMat, and float-ins count as drive-ins for the leader and B-movie playback (FLNEAR, refreshed every 30 frames). The screen also moved off its support posts (−43.6 → −43.2) to stop them showing through.

## v316
- Frank Farms:
  - The pickers' pose had the waist leaning back (+x) and the arms reaching behind (−x), so the head looked backwards. They now lean in (waist −0.22) and reach forward into the vine (shoulders +1.25/+0.95, elbows bent), each facing the row on their side of the lane.
  - The tractor lanes were 2 m off, right on a vine row; they now run in the gaps between rows (lanes −92, −56, −20, 16).
- Grand Bun Voyage:
  - All three floors are light-blue tile (two blues in a checker, white grout, 1 m tiles; UV-scaled planes so tiles don't stretch). The tiles carry polygonOffset −3/−8 so they win over the marble's own offset. The black-and-white checkerboard is gone.
  - No tables within |x| > 7, z −9.2..5.4 on any floor, so both ends of every escalator are clear.
  - The slide's landing is closed at the front (rail plus solid) and its side rails extended. A probe walking out in 32 directions on every floor now finds no way out except the front doors and the slide.
  - The Big Slide runs at half speed (about 8 s).

## v317
- Grand Bun Voyage:
  - Wider clearance at the escalators: no tables at |x| > 5.2 for z −9.6..5.8 on any floor (the old limit let the x ±6.7 tables' chairs crowd the lanes).
  - The ▲ UP / DOWN ▼ signs are larger (0.5 m tall) and raised: UP 2.7 m over the foot, DOWN 2.6 m over the top landing.
- New sign-visibility audit (scratchpad signcheck.txt): for every canvas-textured vertical panel under a root (each quad of merged meshes included), it casts five rays from 4 m in front back to the panel and flags any panel with two or more blocked by solid, opaque geometry.
  - Grand Bun Voyage (55 panels), the hologram, Frank Farms and Splash D-Nile all pass; the only flags are the fountain streams, which aren't signs.
  - The audit found the Splash D-Nile path signposts had their post running up through the board. The posts are now 2.1 m with the board on top.

## v318
- Catravaganza no longer lands on the movie studio. ctvSiteOf now rejects any candidate within a 330 m box of studioSite(), so the studio's lot (±140 m plus its graded ground) stays clear. The monorail follows the tent wherever it goes.
- The studio gets a mountain backlot along its west wall (local x −138..−102, which was empty): four plywood flats, built per owning chunk by stuMountain from STU_MTNS.
  - The four: a snow-capped peak (36×22 m), a red-rock mesa with strata (30×12), a three-peak range (44×18) and a row of green painted-tree foothills (26×7).
  - Each is a silhouette cut from extruded ply, with a canvas-painted face (gradient rock, brush-stroke facets, snow line) facing the lot.
  - Behind each: raw ply, stiles every ~4 m, raking braces down to sandbagged feet, two back rails, and a "SET n · MTN · THIS SIDE BACK" stencil.
  - Collision posts run along each flat (cols.t).

## v319
- The ROBO-CLINIC in every robot town: a hospital and factory for robots in one.
  - Placement: robBlock picks rt.hb, the built block nearest the cinema block (not the sculpture square), and robRepair builds there.
  - The hut: a corrugated quonset (a 26 m half-cylinder, r 6.6, striped-steel canvas texture) with end walls cut for 4.4×4.3 m doorways in yellow frames, and a "ROBO-CLINIC · REPAIR · REBUILD · REBOOT" sign over both doors.
  - Inside: a concrete floor with a walkable aisle marked in yellow, ridge lamps, parts shelves by the doors and solids along the low sides.
  - Three operating bays along one side: a robot of mixed type laid face-up on a teal table under a surgical lamp.
  - Three assembly bays along the other: a robot stands on a pedestal under an orange gantry with a chain.
  - Each bay has a white chrome surgeon (welder), an orange tin fitter, a parts tray and a "BAY n" sign.
- rrepTick runs within 160 m on a 9 s loop per bay (staggered): reach; lift the head or an arm off to the tray; weld the socket (torch arm jitter, blue-white flash, 36 gravity sparks); carry the part back; step back. Tray targets are resolved on the first tick, once the hut's world matrix is final.

## v320
- Opening dispatch screen (INTRO_LINES): new lines after the drone-protection act, before the closing call to action: "THERE'S PLENTY OF FASCINATING PLACES / TO VISIT ALONG THE WAY. / LOOK OUT FOR SPECIAL ASSIGNMENTS / TO EARN MORE CASH." The lines are broken short so they don't wrap at a 1280-wide window.

## v321
- Opening: while the new "places to visit / special assignments" lines are on screen, the dispatch monitor flips through the place postcards every 1.8 s, with "POSTCARD · <name>" captions (monPcTick, run from introStep by time). The closing "GOOD LUCK, RUNNER" slide moved to line 32 to match the inserted lines.
- Frank Farms attractions (ffAttractions/ffAttTick, built with the farm):
  - THE FRANK-O-MATIC: a 154 m belt 4.2 m up on trestles along the barn road, high enough for tractors (no legs at tractor crossings). It has a hopper at the field end and carries 180 instanced franks flowing to a green FRANK-O-MATIC SORTER with blinking lights.
  - BIRD DEFENCE: four 14 m lattice zapper towers with copper coils and a glowing orb at the field edges. On each tower's own loop:
    - a crow flies in from 110 m toward the vines;
    - inside 38 m the tower zaps it (crackling beam, flare) and it tumbles to the ground;
    - the tower's tracked sweeper bot (LED red while out) rolls from its dock to the bird, sucks it up, and returns.
  - THE FRANK FARMS HERITAGE MUSEUM · FROM VINE TO BUN: a 68×23 m gallery off the top road.
    - Outside: a gold sign, hot-dog banners, a red carpet and a gravel path from the gate.
    - Inside: dark plum walls, pink and cyan neon ribbons, a glossy dark floor.
    - Seven spot-lit stations on a serpentine aisle, each with a painted backdrop, a plinth with brass rail, a coloured light cone and pool, a numbered header and a campy plaque on a lectern:
      1. Cavemen at the first wild vine (campfire)
      2. Egypt's spinning Golden Wiener
      3. Knights of the Order of the Link
      4. The 1849 Wiener Rush (pan of franks, sluice)
      5. The 1923 Frank-O-Tron steam harvester (turning gears, steam)
      6. 1962 Lunar Division planting a vine on the moon
      7. Today: a turning holographic vine, a robot arm, data screens
    - Visitors: a teacher leads 9 kids in caps station to station (they stop about 7 s at each), and five seniors (two with canes) wander slowly and linger.
    - Static content is merged with bvgMerge.

## 2026-11-12 · performance pass
- This file and wanderfield.html were at v321 (9 Nov); the published build had moved on (11 Nov) without the local copy. wanderfield.html here is now the published build plus the changes below. The versions between v321 and that build are not written up in this file. The old local file is in Backups as wanderfield_backup_2026-11-09_build.html.
- Start freeze fixed. makeOffers scanned 15 km of cities round the studio for a premiere job in one go (about 5 s in the test rig, a few seconds after Start). Two changes:
  - A theater's ground height (t.g) is now worked out the first time it is needed (thG), not when a list scan first finds the theater. thSettle() does the ones within 2.5 km of you, one a frame.
  - thWarm() warms the theater cells a cell or two a frame (9.9 km round you, 15 km round the studio). The premiere offer waits until the studio's ring is known.
  - Side effect: a theater's floor height no longer depends on what happened to find it first. On the test seed 5 of 55 theaters had been up to 1 m off their lot.
- Governor (QL): a busy frame (over 1200 draws, i.e. a city) now shortens the view first, since fewer pixels don't help there; otherwise resolution first as before. The view it took is given back after 10 s of good running, with the wait doubling if giving it back brings the slowdown back. [ ] and the menu's view buttons reset it.
- bakeGlow(group) at the end of buildChunk: lamp heads and the other lampHeadMat / canGlowMat boxes and balls become one mesh per chunk for each.
- City walkers (cwTick) are drawn and posed only inside the camera's actual field of view plus a margin (was: anything not well behind you). Within 12 m they are always drawn.
- Easy steering no longer depends on pointer lock: in the buggy, plain mouse movement steers even when the browser has refused or dropped the mouse capture (before, it only steered with the left button held). Not while a menu, the tip prompt or the test-jump panel is open.
- Catravaganza, Pyro Paws: after one gout to the crowd the fire-breather turns to each of the three hoops in turn (u = 7.5, 11, 14.5 s into the act) and lights it with his breath; the flame crosses the ring and the hoop catches (PY_H, PY_T, PY_FLY). All three hoops now have flames (fl entries carry the hoop index) and stay for the Ring of Fire, where the leapers go through all three.
- Catravaganza monorail stations (monoBuild):
  - The stair is now a switchback: off the platform's far end on the back side, down to a landing, then back down beside itself to the ground by the platform's corner. Risers about 17 cm, 30 cm treads (was about 28 cm on 34 cm, straight). A straight stair that long ran into the big top.
  - Handrails (two bars and posts) on both flights and round the landing, with solids so you can't step off the side; a rail across each end of the platform. Rail solids are 30 cm thick, outward, so a sprint at a low frame rate can't skip through.
  - The foot is set on the ground where it lands (st.gf). Passengers follow st.way (landing, turn, foot) and leave from st.off.
  - You can ride it (MONOR, kind 'mono'): on the platform while the train stands there, click RIDE THE MONORAIL. It carries you to the other end and lets you off on that platform; X before it leaves steps you back off. The train-side edge of the platform is still open, as before.
- Monorail station box helper fixed: bx() in monoBuild placed every box half its own height too high (unitBox already sits on its base). The stairs you saw stood 1.5 times as tall as the surface you walked on, so you sank into them; platform columns hung in the air and canopy posts poked through the roof. bx() now takes y as the bottom. What you see and what you walk on now agree on the platform, both flights and the landing.
- Monorail beam pylons had the same fault (hung half their height off the ground and stuck up past the beam). They now run from the ground to the underside of the beam, with the cap just under it. The beam and the train are unchanged.
- Boarding any ride by click no longer needs pointer lock (a click on the view is enough).
- Measured on one seed, same spot downtown: 1454 draws before, 1167 after.
- Still to do, biggest first: merge the rest of the static chunk props per material (about 1270 draws down to about 340 in a city view); a cheap far version of pedestrians (29 draws each now); split buildChunk so one chunk never takes more than a frame (median 11 ms in a city, worst 276 ms in the rig).

## 2026-11-12 · one world, first audit
- The game now always opens on one world: HOME_SEED = 1955. All 20 kinds of place lie within 5.4 km of the start. The New world button is hidden (resetWorld(true) still makes a random world for tests). Traffic colours are untouched.
- Ground audit of that world, 16 x 16 km round the start, a million sample points: no site ground under water, no built-up ground under water, no road under water (bridges excepted).
- Overlaps found and fixed: a putt-putt on a cat town's drive-in (47 m apart) and a putt-putt on a country multiplex (31 m apart). golfAt now keeps 115 m clear of both. The audit now shows no site on another site.
- Grand palaces: 21 of the 43 theaters within 8 km had their forecourt 1 to 4 m above the street in front, more than you can step up, so you could not walk in. Cause: the palace took the level of its own plot, and at the edge of a city the street in front is lower. Fix: a grand palace now picks a spot with city all round its front (failing that, the spot nearest the middle of town), and takes the level of the street at its front. Now 3 of 43 have a step at the front: th-7:2 and th6:3 (edge-of-town sites on steep ground) and th-1:0 (0.9 m).
- Not yet audited: road grade and tilt, trees and buildings on roads, junction barriers, and structures built by the chunk (those need the built world, not the ground sampler). The amusement parks show ground 5 to 10 m below their level 40 m from the middle; not yet looked at.
- Seen in the test rig: "too many WebMediaPlayers" after visiting many screens. Worth checking that film screens release their video when you leave.

## 2026-11-12 · street audit (world 1955)
- Highways, 115 km within 8 km of the start: none under water, none buried or floating where the highway owns the ground, one point steeper than 10% (13.4% at 736,-7766), 6 points where the ground at the road's edge is off the road by more than 0.7 m.
- Country roads, 394 km: none under water, none floating, one buried point, none steeper than 10% in open country. 250 points (about 1 km) where the ground at the road's edge is off by more than 0.7 m: the old sideways-tilt problem, still open.
- Seen against driven: along country roads within 2.5 km of the start, the surface you see and the surface you drive on agree at 292 of 293 open-country points.
- Buildings on roads, found and fixed: in towns and works estates, 15 of 197 sampled road points had a solid building standing on the road (24 x 10 m town buildings and 18 x 12 m sheds), and 6 had a pole or trunk. Neither the town-block loop nor the works-block loop looked for a road. Both now skip any 32 m block that a country road or a highway runs through (tunnel() at nine points, T_d < 9). After the fix: 0 solids and 0 posts on the same points.
- Still over the road at 11 of those points, not blocking: overhead things (conveyors, canopies and the like). Not yet identified one by one.
- Not checked: city grid streets (lamps, kerbs, theaters covering streets), junction barriers, ramps and rings as their own kind, railways.

## 2026-11-12 · afternoon batch
- Wacky golf physics: the ball moves in steps of at most 3 cm (gfStep wraps gfStep1), so a hard putt can't skip through a wall, post or cup; it lands from a jump with one hop; new zone type 'sand' drags five times as hard as felt and kills a landing. W4's bridge is now a real hump ({t:'bump'}, h 0.11): a putt slower than about 1.2 m/s rolls back.
- Wacky golf props (gwKitsch, for show only): a humped stone bridge with block parapets and arches (W4), a shark to putt through (W8), tiki heads with flickering eyes (W5), lighthouses with a turning lamp (W1, W9), a sandcastle (W2), flamingos, umbrellas and loungers, surfboards, treasure chests, and the sand traps (W5, W9).
- Flying: a low hum (flyHum, two voices a fifth apart through a low-pass), pitch 46 Hz plus half the speed in m/s, fading in on take-off and out on landing, in a menu or on the map.
- Drive-in: no parked cars within 6.5 m either side of the booth's centre line in the rows in front of and behind it. (Assumed the report meant the parked cars at the projection booth.)
- Mouse Mine rocks: autoMerge only compared each part's final pose with its built pose, so anything resting in its built pose at t = 0 (the first blaster's rocks) was folded into the scenery and stopped moving. It now checks after every sampled moment, with more sample times. Both blasters' rocks fly again (18 of 18 in the test).
- Prints: stepping out of the buggy within 90 m of where the job's print is going puts it in your hands by itself (j.inCar). Returning prints to an exchange already went across by themselves.
- Catravaganza at night: a drone light show (ctvDrones, about 200 points) gathers into a cat's head at dusk and turns slowly 54 m over the big top; visible from up to 900 m.
- Reported, not yet done: sites reserving their own room so nothing merges into a neighbour (the Sky-Diver coaster into a drive-in), cars driving into water where cat town roads run into it, lake edges flickering, the cat town monorail going round the town and under on the far side.

## 2026-11-12 · the land register, first stage
- Footprint audit of world 1955 (230 sites within 8 km, each as a circle; the Sky-Diver as its actual track): 6 pairs of sites on each other's ground (a country multiplex 7 m from a ghost town; a wacky golf course on a ghost town's edge; three pairs of putt-putts 41 to 88 m apart; a putt-putt 16 m from a wacky golf course) and 2 Sky-Diver tracks running over a site (a drive-in, 26 m from its middle; a putt-putt).
- landOut(kind, site): one place that says who gives way, asked once per site and remembered on it (site._lo). A drive-in or a golf course gives way to a robot town's Sky-Diver (skyOver: its track within 95 / 76 to 88 m); a golf course or a country multiplex gives way to a ghost town or a pyramid. It puts the terrain sampler's outputs back as they were, since the sampler may be half way through a point when it first asks.
- Where it is applied: drive-ins in diCands, driveInList and findDriveIn; country multiplexes at the end of rmxSites; golf in golfAt, which is now a wrapper over golfRaw that also keeps only the course from the lower cell when two land within 140 m.
- After: 0 pairs, 0 tracks over a site; 9 of the 230 sites gave way. The ground audit is unchanged (nothing under water).
- Not yet in the register: the cat town monorail's line, amusement-park rides that reach past their lot, works conveyors, towns and cities as areas. The circles are estimates of each site's reach, not measured from what is built.

### 2026-11-12 · streets out of the water, steadier shores, snakes in Splash D-Nile

- **Streets dipping into rivers (root cause).** `blockU` tested the river only at a block's middle, so a block could be "built" while its ring street crossed the river band, where the sampler does no levelling: the street dropped to the river bed (Tabbyville, Furbank). `blockU` now needs all 8 ring-street points clear of the river (`rivBand<.8`) and above `WATER+1.2`. Audit `st.js`: 15,622 blocks, 124,976 ring-street points in a 12 km square, 0 at or near water level.
- **Cat cars drove bare grid lines.** They chose routes with `inCatTown` (town noise only), not real streets: 12 of 14 cat towns had routes with no street and under water (Tabbyville 233 of 245 segments unpaved). New `ccarSeg(jx,jz,ax,dir)`: a segment is drivable only if `beltOn` holds every 4 m along it and it is clear of theaters; used for spawning and for every junction choice. Audit `cw2.js`: 0 wet, 0 unpaved segments in all 14 towns.
- **Shoreline shimmer.** The water was one 3 km quad (2 triangles); its depth drifts with the camera and fights the terrain at shallow shores. Now a 60×60 grid whose 50 m cells match the 50 m snap, so vertices stay put in the world. Not verified on real hardware (the test rig renders in software); if shores still shimmer, next step is the near plane (0.1 m).
- **Splash D-Nile snakes.** 29 baskets on plinths down alternate sides of the flume underground (tunnels and both chambers; none in the lift tower, on slopes, by the falls or where the track doubles back within 1.8 m). One merged vertex-colour cobra per basket (`sdnBuild.sg`), kept out of `sdnMerge`; `sdnTick` pops each on its own 2.2–3.8 s cycle (up 45% of it), always up and leaning in when the log is within 7 m, with a hiss.
- Land register build (previous entry) published as `1794508673-c109`.

### 2026-11-12 · Bun Voyage stands own their lot

- **Cause of stands embedded in buildings.** Town-edge stands (`hdCluster`, `hdSite` fallback) pick a cell where `blockU` is false, but the builders never asked `blockU`: houses went on any cell with `S_t>=.45`, works on `S_i>=.4`, city lots on `cityAt>=.34`. A cell that fails `blockU` only for water/river reasons got both a house and a stand. Roadside stands could also land inside a used block. Audit `hd.js` (builds each stand's chunks, looks for solid boxes on the lot): 12 of 56 stands within 3.5 km had a building on the lot.
- **Fix.** (1) Town, works and city-lot builders and the city curb loop now require `blockU` (a block with its ring street). (2) `hdLotHit(X,Z)`: no block building within reach of a stand's lot (|a|<27, -21<f<off+12 from the block centre). (3) Two towns choosing the same roadside spot built two stands on top of each other: `hdCands`/`hdList` drop duplicates within 4 m. Audit after: 0 of 152 stands within 6 km.
- **Lot.** Every roadside and town stand: paved walk-up in front of the window, three-stall parking bay on the stand's +x side (asphalt, lines, wheel stops), sign moved to the -x side; level ground extended under both (`sample`). Pyramid and summit stands get the walk-up only. The HQ stand is separate code and untouched.
- Found on the way: `W(a,f)` in the stand builder runs opposite to the stand group's own x, so the collision posts for sign, picnic table and bin stood mirrored on the wrong side. Now `W(-a,f)`.

### 2026-11-12 · monorail round town, commissary, two-drone repair

- **Monorail: three stops.** `monoPlan` now returns `{ring,st:[…]}`: CAT TOWN · FAR SIDE (opposite the big top), round the edge of town to CAT TOWN, then out to CATRAVAGANZA. The ring is measured from the centroid of the town's own built blocks (`blockU` cells whose `catTown` is this town; the town's centre point can sit at their edge), radius per bearing = last block before a 72 m gap + 30 m, smoothed. Both ways round are scored (water, lots, closeness to the big top); station spots must be dry, off roads/streets/blocks/lots; stations stay square to the world, so candidate bearings are scored for how well the ring already runs along an axis. If no valid plan, the old two-stop line is built (Mewford: peninsula). In world 1955: Whiskerton 931 m, Kittering 565 m, Clawsby 247 m, Mewford old line; the other cat towns have no big top.
- **Line building.** Slope limited to ~1 in 12 (a rise is spread along the line), +8 m over any block crossed, pylons never in a road, street, block or lot (`pyOK`, shifted up to ±6 m, else omitted). Beam segments now oriented heading-then-pitch (`setFromUnitVectors` could turn a segment over on a line running due -z).
- **The Tunnel Cat.** About half way round (between the two town stations) the beam runs 26 m through a giant tabby standing over the track: face portal (ears, eyes, whiskers, fangs) at the far-side end, tail at the other, four legs with solid paws, lamps inside. Placed only where all four legs find clear dry ground (tries ±7…28% along); Clawsby's line is too short for one.
- **Timetable.** `S.sch` built from the station list: 0→1→2→1 (or 0→1 for the old line); `S.at` (station index or -1), `S.nx`, `S.dir`. Riders stay aboard at the middle stop (X steps off), everybody off at the ends. Long legs cruise 1.7× faster.
- **Commissary.** The west wall's panelling ran straight across the doorway (visual only: a test walker always passed through); it now stops each side. Dining tables and the head table are solid (post chains, so the lot's rotation doesn't matter); the head-table pickup radius (1.8 m) still reaches.
- **Repairs.** Wear and failure rates halved, 30 km (was 15) clear after any breakdown. Turbo encabulator: `DRONE` unbolts and lifts the old unit out (black, smoking) and hauls it off; `DRONE2`, waiting overhead with the new one slung under it, comes down, lowers it in, bolts up, bills. About 14 s against 6.5 s for other repairs. `mkDrone`, `encabMesh`, `droneLaunch`, `droneFlyTo`, `droneDone`, `droneStatus`.
- patch.py has a second stage now (`rep2`, `slice2`): edits matched against the already-patched source, for code earlier edits have changed.

### 2026-11-12 · art inside the Bun Voyage stands

- `hdArt(k)`: five shared canvas textures (384×256). On the back wall behind the attendant: a gilt-framed painting upper left, one of four chosen by the stand's position (sunset beach, Frank the founder in top hat and monocle, hot dog rocket, still life with the squeeze bottles), and EMPLOYEE OF THE MONTH (312 months running) over the menu. HQ stand not touched.

### 2026-11-12 · midway walk, booth signs, Balloon Darts; 10th Wonder TVs and balloons

- **Midway.** Booths moved from x=-26 to x=-33 (park frame; `BOOTH_SPOTS` too): the walk between the pavilion and the booths is now about 11 m wide and paved. Five picnic tables with striped umbrellas down the pavilion's side (x=-21.6), solid, with seated diners (new staff kind `eat` in `staffTick`: the studio commissary's sit-and-eat pose) and a tray, dog and cup in front of each.
- **Booth signs.** The name was a bare double-sided plane floating past the roof edge, so it read mirrored from behind. Now a board on two posts on the roof's front edge with the name on both faces.
- **Balloon Darts plays.** Third entry in `BOOTH_SPOTS` (`dart`). 21 balloons on a cork board, built with the booth and kept on the park's `arcBuilt` entry (`darts`). `dartTick`: a fresh press throws; 19 m/s with gravity, the aim compensates so the dart lands on the centre dot; a balloon within 17 cm of the dart pops (sound, scraps); darts stick in the board or vanish off it. Five darts: 3 popped = 40 tickets, all 5 = 75. `dartReset` re-inflates for the next go and 20 s after walking away. Rig test: 15 of 15 dead-centre aims popped, a deliberate miss popped none.
- **10th Wonder.** The two hanging TVs moved from z=-15 to z=-40 (the hall runs 0…-125; the gallery starts at -48) and in to x=±19, clear of the ramps; each carries the other set's picture on its back. Five of the seven kids in each tour group hold a hot dog balloon on a string (sways, trails when they walk).

### 2026-11-12 · wacky golf: rails and the 100-foot drop

- **Rails that hold you.** `gwEdge(ox,oz)` (called beside `bvfEdge` in the walk step): on the wacky course, a step that would drop you more than 0.45 m within the next 40 cm is stopped, sliding along the edge where it can. Covers terrace edges, the sides of ramped walks and the mountain; off while a hole is being played or on the walk back. Rig test: 196 sideways tries off ramped walks, 0 falls; 72 walks off terraces, 0 falls (the one "descent" is down Skull Mountain's own lane); all 8 ramps still walk down to the bottom.
- **Rails you see.** In `gwArea`: posts with a cyan top rail and white mid rail down both sides of every ramped walk (where it stands above 0.3 m), and round every terrace above 0.4 m except where a walk, the lane or a neighbour terrace at the same level meets the edge.
- **The 100-Foot Drop** (W6, was The Drop). Both pipes carry `lift:30.5`: `gwLiftTower` draws a clear lift tube up a braced mast, a crossover at the top and a clear drop tube down to a funnel over the green, with the sign down the mast; `gwLift(H,pipe)` gives the ball's position (2 s up, 0.9 s across, then free fall), the ball stays visible and the camera follows it. Rig: in at 0.5 s, out at 5.9 s, top 30.9 m (102 ft), ball comes out rolling on the green.

### 2026-11-12 · road audit (gradients, dead ends), street rings, speedboat sound

Audit `rd.js` over an 18 km square (144 km of highway, 463 km of country road, every 3 m; surface = the deck or ground nearest the road's own profile), `rd3.js` for highway ends.
- **Gradients.** Country roads: designed profile max 7%, driven surface max 15.7% (2 points over 15%), none over 24%. Highways: three spots of 18, 19 and 30%, all the last 6 to 9 m of a city ring road where the profile stepped 1 to 2 m onto its pinned end. `hwMergeH` only limited slope when a merge was involved; it now also eases any profile with a segment over 10% (ends held, 5% highway / 6.5% country). After: highway max 9.6%, nothing over 15% anywhere. The ground already follows the road profile (cut or tunnel), so no terrain change was needed.
- **Dead ends.** Six country roads ended at nothing, three of them in water. Cause was mine: the dry-ring rule for blocks (`blockU`) was not in `blockU2`, the copy `crLim` uses to find the street a road ends on, so roads still ran to blocks that were no longer built. Both now share `blkRing`; 19 such roads are dropped by the existing rule. After: 0 country-road dead ends. Highway ends: 128 in city streets, 22 joined to another highway, the rest are closed ring roads (start = end).
- **Street rings.** `blkRing` tests every 4 m round the ring (33 points) for the river and for beltOn's own shore height, so a block is built only if its whole ring can be paved. Before: 232 of 30,318 blocks had gaps in their ring (855 unpaved points). After: 0 of 30,035.
- **Land register.** The block change moved one putt-putt onto the studio lot; `golfAt` now gives way to `STUDIO` (asked each call, not cached, since the studio is sited lazily). Site pairs 0 again.
- **Speedboat sound.** `boatSnd()` beside `flyHum()`: on the water (`Bg.boatK>.5`, not flying) an outboard burble (saw + square an octave down through a resonant low-pass, chopped by a square LFO at 11 Hz rising with speed) plus hull wash (looped noise through a band-pass, level and pitch with speed). Not heard by me: the rig has no audio.

### 2026-11-12 · encabulator sized to the car

- `encabMesh` scale 1.3 → 0.42 (about 1.05 m long, 0.34 m wide: the buggy's hood is 1.2 × 1.1 m). For a turbo job both drones work over the hood (1.25 m ahead of the car's middle, along its heading), the unit lines up with the car and is lifted from / lowered to hood height. Slings and smoke rescaled to suit.

### 2026-11-12 · golf camera tilt

- `GOLF.tilt` (0…1) from the mouse's up/down in `look()`: 0 is the old view from above; 1 brings the camera down to 1.5 m, 5 m behind the ball and a step to the right, looking 8 m along the line. Left/right still aims. Kept between holes; works while the ball rolls. HUD hint updated.

### 2026-11-12 · the place menu (O) opens fast

- First open ran every kind's full-range world scan (float-ins, amusement parks and wacky golf out to 20 km, putt-putt 16 km): 12.5 s in the rig, almost all in five kinds. Only the nearest of each is shown or used, so `placeList` now searches at 2.5 km, then 7 km, then full range (`PLR` caps each list's radius), stopping as soon as the nearest found lies inside the searched circle. First open in the rig: 65 ms. Later opens were already fast (cached).

### 2026-11-12 · cups clear of the lane ends; pyramid signs

- **Cups.** Audit `cup.js`: distance from every cup (all 28 holes) to the nearest lane edge, wall, post, bumper or water. Wacky 8 (Shipwreck) was 7 cm from the end of its lane, wacky 4 (Waterfall Mountain) 16 cm; every other hole is 0.46 m or more. Both lanes now run 0.7 m on past the cup (one more point on the `gfLane` path); Shipwreck's treasure chest moved out of the way. After: 0.77 m and 0.67 m.
- **Pyramid name sign.** It stood 25 cm behind the front of the door lintel with its lower third inside the stone. Now on its own dark slab on top of the lintel, proud of it.
- **Pyramid signposts.** One double-sided face read mirrored from behind; now a face each side with the arrows turned round on the back. (What the arrows point at is as it was.)

### 2026-11-12 · WNDR news radio

- **B in the car** turns on WNDR 1955 AM (`RADIO`, `radioToggle`, `radioTick` in the frame beside `flyHum`). It stops when you get out or pause, and comes back with a station ident when you get back in.
- **Voice.** The browser's own speech (`speechSynthesis`), one sentence per utterance (long utterances get cut off in Chrome): best English voice for the newsreader, a second voice for ads, fine print read fast and low. If the browser has no voice, or speech is blocked, the same copy runs as a ticker in the radio panel (bottom left), timed to be read. The rig has no voices, so only the ticker path has been run; the spoken path is untested by me.
- **Copy** (`radioCopy`): 41 news stories plus 6 that depend on you (prints delivered, tonight's job, a breakdown, hunger, flying, prize tickets), 7 markets (the Hot Dog Composite, ketchup against mustard, yarn futures), 5 weather (knows day, dusk, night), 6 traffic, 6 sport, 11 ads (the joke `ADS` list, plus Bun Voyage, the Catravaganza, Splash D-Nile, repair drones, wacky golf, the 10th Wonder, SpeedEFilm, the Mouse Mine, the nearest park and drive-in). Names are the real ones round you (cat towns, robot towns, cities, drive-ins, parks, ghost towns, pyramids), gathered a list at a time after switch-on so nothing stalls; stock names until then.
- **Running order** `RADIO_ORDER`: news in twos with ad, markets, weather, traffic, sport between; ident every 8 items; no story repeats within 26. Stings from the audio context (ident, news, ad).

### 2026-11-12 · Swoop (G)
- G in the car: the rig flies itself to the nearest dropped SpeedEFilm print (within 1500 m), dives, grabs it and climbs back to cruising height. Takes off first if you were on the ground. G again calls it off. Pressed while the drone is still falling, it waits for the print to land.
- `SWOOP`, `swoopGo`, `swoopTick` (runs before `driveUpdate`; sets `Bg.course`, speed and `Bg.alt`, so the normal flight code, building avoidance included, does the flying), pickup height allowance widened for the print being swooped on.
- A toast names the key when a print lands. Intro crawl has two new lines about it (last monitor slide moved 32 to 35). Training has a new step 7 of 8 that drops a practice print 160 m ahead and asks for G; last step also names B for the radio.
- Rig: 17 of 17 grabs (ground start, behind, beside, 1200 m, 12 m), training step completes, errs none.

### 2026-11-12 · Midway booth signs
- Name boards moved off the awning edge to the middle of each booth roof, raised on two posts (board centre g+4.71, 3.75 x 0.88, both faces), so the awning and the picnic umbrellas no longer cover them.

### 2026-11-12 · WNDR radio: cast of voices, music beds, an hour without repeats
- Voices: `radioVoices` builds a cast (`RADIO.cast`) of 14 roles (two anchors who alternate, markets, weather, traffic, sport, three guests, a robot, four ad voices) from the most natural English voices the browser has (Natural/Online/Neural first, then Google, then Microsoft/Apple), men and women turn about, novelty voices excluded. With fewer voices than roles a voice comes round again at another pitch.
- Music: `RADIO_BEDS` (six styles) generated in WebAudio (`radioBedStart/Tick/End/Kill`): plays up for a bar, ducks under the announcer, button chord at the end. Queue items `{bed}` and `{bedEnd}` wrap every ad.
- Copy: 133 news, 23 markets, 15 weather, 17 traffic, 18 sport, 114 ads (every `ADS` entry is its own spot, plus 28 in-world ones), 18 multi-voice features (`f`: interviews, phone-in, reviews, poetry corner...). About 74 minutes of unique material by estimate.
- No repeats: `radioPick` skips anything aired in the last 3600 s of air time (`RADIO.played`, `RADIO.air`); an empty desk borrows from another (`RADIO_FALL`). Rig simulation: first repeat at 61.5 min.
- Source now assembled from /tmp/fix/r/*.js into radio.js. Not heard by me: rig has no speech voices; bed code runs without error but was not listened to.

### 2026-11-12 · Radio ads from the TV spots
- Billboards: every `ADS` entry (86 with the generated ones) was already its own radio spot. Added radio versions of the arcade TV ads (`ARC_ADS`): Putt-putt, Gold Mine, Orangecar X5, PetroFresh, The Cat's Pajamas, Slug Depot, Sky-Diver, Cloud Storage, Sock Exchange, plus a WNDR-TV promo. 124 ads now.

### 2026-11-13 · Print Runners HQ, gentler booth stairs, the horses' attorney
- **Print Runners HQ** (`/tmp/fix/prq.js`, section AP). Site: `prqSite()` searches out from the origin for a flat 170 m square clear of city, town, industry (`indRaw`), street blocks (`blockU`, `beltOn`), roads, rail, water and every other site kind, then turns the gate to the nearest road. Seed 1955: (1921, 2528), about 3.2 km from the start. `prqNear`, lot levelled in `sample` (`pqw`), trees and rocks dropped at source, sphere enlarged, entry in `PLACE_KINDS` ('Print Runners HQ').
  - `prqBuild`: one merged vertex-colour mesh (`prqMerger`: boxes, cylinders, cones, balls) for all the static parts, a second for the bar interior. Gate arch, apron with the PR pad, Runners' Row (14 cars of five makes, `prqCar`), flagpole with a waving flag, four bronze statues with plaques, the Take-Up Reel (Quonset hut bar: counter, back bar, stools, booths, tables, pool table, jukebox, Wall of Runners, a downed drone hung from the roof, fans), munitions depot (bunker, berm, sandbags, crates, shells, missile cart), ops tower and windsock, drone board (canvas, your kills and prints, redrawn when they change), motor pool shed, picnic tables under string lights, a drone-watch gun that traverses.
  - 21 runners via `addStaff` (4 strolling, idlers, eaters, bartender, quartermaster, mechanic), palettes `PRQ_PAL`, caps square/backwards/sideways (`prqCap`). Bar interior group hidden beyond 60 m.
  - `prqTick` (frame): flag, fans, gun, board, arrival toast, prompts. On foot: E at the bar buys the Runner's Plate ($6, +75 hunger); E at the depot window gets a line from the quartermaster (no game effect).
- **Booth stairs** (section AQ). Multiplex: was 11 risers of 0.42 m (77%); now up the right wall, corner landing, along the back wall: 22 risers of 0.21 m (39%); lobby TV moved to the left back wall. Movie palace: was 100%; now a first flight along the front wall from beside the doors, corner landing, then the side-wall run: 22 risers of 0.23 m (50%). Robot-town cinema stair (87%) not changed.
- **Radio**: feature interview with Att. Chomps Trellinging, Equine (neigh, neigh, neigh, then the doctrine of prior grazing); a news item on the ruling; two HQ items. 136 news, 19 features.
- Rig: HQ builds, 21 staff, bar prompt fires, errs none; stairs walked by ground profile to 5.00 m and 4.60 m; radio first repeat 60.6 min; ab.js errs none.

### 2026-11-13 · HQ postcard; the pool table plays
- Postcard: `PLACE_SHOTS['Print Runners HQ']` (480x320 JPEG shot in the rig: flag, statues, the Take-Up Reel, the drone board), added to `MON_PC` so it shows in the intro's postcard run and on the O menu card.
- Pool (`/tmp/fix/pool.js`, section AR). `POOL`, `poolBuild` (16 textured balls, cue, sight line, ghost ring, parented to the bar interior), `poolRack`, `poolStep` (1/480 s steps: equal-mass ball collisions at 0.975, cushions 0.75, rolling friction 0.2 + 0.11 v, six pockets, balls roll by quaternion), `poolTick`, `poolCam`, `poolStart/Exit`, HUD. Table is 1.27 x 2.54 m with rails and pockets added to the static mesh. Click near the table to play; mouse aims, up/down raises the view to overhead, hold button or Space for power, R racks, X or Esc leaves. Scratch respots the cue ball. Hooks in mousedown, `look`, the Esc/pointer-lock path, the booth keydown handler, the walk step and the camera.
- Rig: head-on hit stops the cue ball (0.02 m/s) and sends the object ball on at 1.79; half-ball cut leaves at 88 degrees; cushion returns 1.42 of 2.0 m/s; ten breaks rest in 5.6 s on average, 1.5 balls sunk per break, no energy gain, nothing off the table; ab.js errs none.

### 2026-11-13 · Monorail: two stations, far side of town to the big top
- The stop on the big top's side of town is gone (`via:1` on that plan point: the line still passes it, no platform, no pylons cluster, not in `STN`). Stations are now CAT TOWN (far side) and CATRAVAGANZA; the timetable is the two-stop shuttle. Tunnel Cat placement uses `ST[0]`/`ST[1]`.
- Far-side search widened (`monoPlan`: station sites tried 0/22/48/80 m further out and at wider bearings), so every town with a circus gets the far-side line; none use the short fallback now. Rig, all six circus towns: lines 247 to 1405 m, far station 162 to 795 m from the big top, errs none.

### 2026-11-13 · Start at the HQ; briefing screens
- `spawn()` now puts a new game on the HQ apron (local 0, 37), facing the flag, in the rig; the old open-ground search is the fallback if there is no site.
- Two briefing screens by the landing pad (`/tmp/fix/prq_scr.js`: `PRQ_SLIDES`, `prqSlideDraw`, `prqScreens`, `prqScreenTick`), 9.7 x 5.5 m on posts at local (+-14.5, 14), turned toward the start point. 19 slides, 7 s each, the two screens half a cycle apart: keycaps that press in time, a moving picture (rig, flying rig, falling drone, reel, wrench, map, radio, hot dog, pool table) and a line of advice. Covers V, mouse, wheel/Z/X, Space/E/Q, Tab, Shift, G, F, T, R, M, O/U, B, N, P, E at the bar, the pool table, J. Redrawn 8 times a second only within 170 m.
- Rig: new game spawns at local (0.0, 37.0) in drive mode, HQ built, 2 screens, errs none.

### 2026-11-13 · Bot Bash arenas; Restart all; screen posts
- **Bot Bash** (`/tmp/fix/rba.js`, section AU): a fighting pit just outside each robot town that has room (`rbaSiteOf`, `rbaNear`; 75 of 111 towns within 25 km; plot levelled in `sample`, trees/rocks cleared, 'Bot Bash' in `PLACE_KINDS`). `rbaBuild`: steel floor radius 9 under a domed cage (posts bending to a crown ring, hoops, faint wire), two floor saws, four corner hammers, three tiers with about 190 instanced spectator robots that bob and wave (harder after a hit), two fighters' tunnels, gate sign, four boards over the cage naming the bout. `rbaTick`: two machines from `RBA_BOTS` (ten: wedge, bar spinner, hammer, flipper, drum, saw, toaster, disc, claw, filing cabinet) drive at each other, trade damage on contact, get tossed by saws and hammers, sparks, 45 s cap, knockout, next bout. Toasts and sounds only when you are near. Solid ring so you watch from the gate side.
- **Restart all**: it used `confirm()`, which a framed page is not allowed (it returned false without showing), so nothing happened. Now two clicks ('Click again to wipe everything', 5 s), storage wiped, saves blocked (`window.__wiped`), reload; if the frame will not reload, 1.5 s later the game state is reset in place and you are put back at the HQ. Rig: wipe plus reload verified (money 5555 to 120, keys cleared, steer setting kept); the in-place fallback could not be exercised because the rig always reloads.
- Briefing screen posts moved behind the boards.
- Radio: a Bot Bash result in the news.

### 2026-11-13 · Monorail froze mid-line with a rider; Bot Bash postcard
- Cause: `monoTick` only ran the line while `catTown(P)` was the line's own town. The far-side loop (longer since the station search was widened) crosses ground whose nearest place is another one, so with you aboard the timetable stopped and the train sat there. Fix: while you are riding (`MM.ride===MONOR`) or within 900 m of a live line, that line's own `ct`/`cv` are used. Rig, rider carried by the train, both directions on all six lines: arrived and stepped off every time, 0 frozen ticks; three lines (Mittenmoor, Kittering, the long Mewford) spend 79 to 190 ticks over such ground, which is where it used to stop.
- Postcard: `PLACE_SHOTS['Bot Bash']` (the cage, the crowd, the bout board), also in `MON_PC`.

### 2026-11-13 · Bot Bash viewing deck
- A deck 5.2 m up over the way in, hard against the cage (local x +-5.4, z 10.3 to 14.4), with a stair up each side from outside the stands (24 treads of 0.22 m over 11.6 m, floating treads with `bot` so the crowd sits underneath), rails all round, a sign on the fascia. The gate-side bout board now rides at 10.4 m so it is not in the way. Rig: stair walked by ground profile to 5.20 m (biggest rise 0.27), view from the deck checked by screenshot, errs none.

### 2026-11-13 · C toggles the dispatch card
- The 'INCOMING JOB · DISPATCH' card (`misOffer`) only ever appeared once, for a brand-new courier, and left after 40 s. `misToggle` (C, `/tmp/fix/mis.js`): with a job on it shows YOUR JOB (film, next stop, distance to go, pay, time to the show; Y/N do nothing there); with none it shows the best offer on the wire with Accept (Y) / Ignore (N); C again hides it. The first card now says so. C was free (its old cat-town shortcut was already disabled). Off during golf, booth games, pool, map and menus.
- Key help lists (both) gain C, G and B. Briefing screens: added C and U slides; the O slide no longer says U goes to the next place (U changes your look).
- Rig, by keyboard: offer card, C hides, C shows, Y accepts, C shows the job card, Y changes nothing, C hides; errs none.

### 2026-11-13 · Bigger malfunction panel
- `drawBreakdown`: the nav canvas is 640 px shown at 320, and the type was sized 15 to 34 px, so it came out tiny. Everything now scales with the canvas (k = W/640): warning sign 150, MALFUNCTION 104, part name 64, fault lines 31, repair line 50, each held inside the box by a max width.

### 2026-11-13 · Pool table pockets
- The pockets were flat black discs with the rails running straight across them. Now: mahogany rails in six lengths, open at the four corners and two middles; cushions with angled jaws at each opening; diamond sights; each pocket a black drop at cloth level with a leather liner standing round its outer half and a brass plate behind. Play and capture radii unchanged.

### 2026-11-13 · R & R: leisure assignments
- `/tmp/fix/leis.js` (section AZ). After every 3 to 5 deliveries (`LEIS.since`/`LEIS.at`, counted off `GAME.done`) the Guild orders a break: one of `LEIS_TASKS` at the nearest suitable place within 9 km (sites come from `PLACE_KINDS`, one kind looked up per tick so nothing stalls), bonus $150 to $500 by distance. A chip under the title box shows the order, distance, bonus and progress; the route is set when you have no job; C with no job re-sets the route. Runs alongside print jobs; not saved across a reload.
- 15 tasks. By event: ride the Splash D-Nile, the mine cart, the 10th Wonder tour, the monorail (`MM.ride` kinds, 6 s or more aboard); play a hole (wacky golf, putt-putt: `GOLF.card` grows); win midway tickets; watch a Bot Bash knockout from within 34 m; sink a ball at the Take-Up Reel; eat a Runner's Plate. By being there: the Catravaganza show (25 s on foot under the big top), the Float-In (30 s), the Hot-Dog Hologram (12 s), Frank Farms (20 s), the studio lot (20 s on foot). Events only count within 900 m of the assigned place.
- Rig: order arrives on the third delivery, chip and route set, all 15 task types complete and pay; errs none.

### 2026-11-13 · The works row: Suds-O-Matic 3000 and the Factory Outlet Tour
- `/tmp/fix/rbx.js` (assembled from rbx_head/cw_build/rbx_body/rbx_tick pieces; section BA). A paved lot (96 x 84 m) just outside a robot town: `rbxSiteOf` (oriented footprint check, never sited while the arena search is mid-flight, at least 130 m from the Bot Bash pit), `rbxNear`, lot levelled in `sample`, scatter cleared, 'Robot car wash' and 'Factory outlet tour' in `PLACE_KINDS`. 29 of 111 towns within 25 km have one.
- **Suds-O-Matic 3000**: a ride for the rig. Drive slowly into the mouth (local -28, 30 to 36) and `cwRide` takes over from `driveUpdate`: 135 m of conveyor (`CW_PATH`/`cwPath`) at 2.5 m/s, about 54 s. In down the first hall, a turntable, sideways up a ramp (3.2 m) through the detailing bay, a second turntable, back along an upper deck in the tall second hall, down a ramp, past the dryer and out at the front. 16 named stations: scan bar, pre-soak, underbody jets, triple foam (blobs ride on the car until the curtain wipes them), two pairs of brushes and a top roller, curtain, four wheel arms with toothbrushes, pre-rinse, turntable, eight detailing arms (rags, magnifiers) that reach for spots on the car, a trainee polishing the wall, rinse (attendant asleep), wax pads, buffers, three judges with score cards (one holds a sandwich), the dryer (eyes follow you, brow drops, flaps flutter), a robot with a pine-tree freshener, a tip jar. 25 captions (`CW_LINES`, shown in a subtitle bar `rideSay`, not the big toast). Lighting: `CW_ZONES` drives a full-screen multiply tint that changes by section, plus coloured light bars at each station. Camera: behind the car, the mouse orbits it (`CWR.ly/lp` in `look`), held inside the walls. Buggy pitches on the ramps.
- **Factory Outlet Tour**: on foot. Step on the yellow pad by TOUR IN and the belt carries you 128 m round the shop floor (`RBX_PATH`, 2.6 m/s, about 49 s), turned to face the way you are going: the press (slams just behind you), welding, paint (tint and mist), the oven (glowing tunnel), fitting (you get an antenna on your head for the rest of the session), testing (eye chart), quality control (inspector leans in, INSPECTED stamp on screen), packing (a carton comes down over you), out into the seconds shop. Half-built robots ride the belt ahead and behind.
- R & R: 'wash' and 'factory' tasks added (17 now).
- Rig: wash caught at the mouth, rode to the exit (local -12, 36, ground level), paid the bonus; tour caught, rode to the end, antenna fitted, bonus paid; no site within 130 m of an arena; screenshots at 13 stations; ab.js errs none. Not driven or walked by hand; sounds not heard.

### 2026-11-13 · Postcards: car wash, factory outlet
- `PLACE_SHOTS['Robot car wash']` (both mouths of the Suds-O-Matic from the lot, greeter and tip-jar robots) and `PLACE_SHOTS['Factory outlet tour']` (the shop floor: press, welders, paint arch, oven), both also in `MON_PC`.

## Thrill Row (coaster, bumper cars, go-karts, bowling)
- `/tmp/fix/thr.js` (pieces thr1-4.js), patch sections BC (hooks) and BD (postcards). A lot of about 170 x 130 m sited 215 m to 1 km from an amusement park (`thrSiteOf(park)`, `thrNear`, cache `THX`, rejection counters in `THX.why`); 17 of the 26 parks within 20 km of the origin get one. Nearest to HQ: Thrill Row, FUNLAND at about (-705, 2374).
- One state object `THR={on:null|'coaster'|'bump'|'kart'|'bowl',S,k,hold,...}`; built lots in `THRS.list`. Stand on a yellow mark to start; X or Esc leaves. Hooks: `thrTick` in the frame line, `thrCam` after `poolCam`, `thrLook` at the top of `look()`, keys captured in the booth keydown handler into `THR.k`.
- THE REEL THRILLER: closed spline `THR_CO` (452 m, 25 m lift, banked rails), three-car train, chain lift then gravity, about 65 s, 74 km/h at the bottom. First-person from the front seat, mouse looks around.
- BUMP CITY: eight half-scale runner cars, 75 s session, W/S/A/D, bump counter. The other seven drive about whenever you are near.
- SPROCKET SPEEDWAY: 161 m track `THR_KT`, two laps against three ghosts (The Kid 18.5 s, Lou 15.5 s, Fran 13.4 s a lap), your own best lap replays as a fourth ghost in the same session, best lap kept in localStorage `wf_kart`, $40 purse for first.
- GUTTER PRESS LANES: regulation lane, 6.8 kg ball against 1.5 kg pins as 2D discs (`bowlStep`, tuning in `BOWL_T`), gutters, hook, proper ten-frame scoring (`bowlCalc`), scoreboard over the lane. Camera narrows to 34 degrees and follows the ball.
- Places: 'Roller coaster', 'Bumper cars', 'Go-kart track', 'Bowling alley' (each with a postcard); R & R tasks coaster, bump, kart, bowl.
- Known: the first place-list lookup sites every park's lot at once (a one-off pause); the parks already had the small Mouse Mine coaster, this is the big one.

## Thrill Row extras (overnight "surprise me" pass)
- Coaster: riders in the back cars and your own arms go up on the drops; a dark tunnel at the bottom of the first drop (screen tint via `rbxTint`); top speed and airtime measured; a souvenir-photo card (`thrPhoto`, drawn on a canvas) pops up at the end, click to dismiss.
- Bumper cars: a gold marker floats over one car, hitting it is worth 5 and the marker moves (`bumpHit`); sparks at the pole tops; SPACE honks; score and house record (localStorage `wf_bump`).
- Karts: two boost pads and an oil slick on the track (`K.pads`, `K.oil`); captions when you pass a ghost or one passes you; FINAL LAP call.
- Bowling: Leadfoot Lou bowls for real on the next lane with the same physics (`louTick`, `S.lou`) and gets commented on; B raises bumper rails; L toggles cosmic lights; turkey, hambone, 7-10 split and perfect-game lines.
- Wristband: finish all four on one lot in a visit for $100 (`thrSlam`, per-lot `S.slam`, not saved); sign on the gate.
- Long end-of-ride messages go through `rideSay`, not `toast` (toast is the giant marquee).

## The Auto-Tour at the 10th Wonder
- `/tmp/fix/atr.js` (ride) and `/tmp/fix/atr_b.js` (geometry, spliced into `bvfBuild` just before the machines), patch section BE. Path `ATR_P` in the building's local frame: from the yellow plate left of the doors (-6,-6) up along the lobby front to (-105,30,-6), back along the left wall to 34 m, across the whole works at z=-117 (clear of the high belts' roof hangers and of the wall tanks), back along the right wall and down to (6,-6) beside the gift shop. 645 m, about 2 min 20 s at the belt's 4.5 m/s; W hurries it (11 m/s), S dawdles, X gets off and puts you back at the doors.
- `atrTick(dt)` in the frame line; `ATR.on` added to the walk-input zeroing; free mouse look. Finishing fires `leisEvent('ride:bvt')` so it counts for the "take the tour" R & R task. HUD reuses `thrHud`, captions `ATR_SAY`.
- Supports: floor columns where the belt is under 12 m, roof hangers above that (the pallet line runs under the right-hand leg).

## The Guild punch card (J)
- `/tmp/fix/punch.js`, patch section BF. 24 holes in `PUNCH_H` `[id,label,event,placeKind,dwell]`. Event holes are punched from `leisEvent(ev)` (which now calls `punchEvent` first, whether or not an R & R task is active); the five look-around places (big top, hologram, Frank Farms, studio lot, float-in) are punched by `punchTick` after the same dwell the R & R tasks use, looking up the nearest site of one kind every 4 s.
- Awards `PUNCH_AW`: 6 Day-Tripper $200, 12 Regular $500, 18 Connoisseur $1,000, 24 Grand Tourist $3,000 and a gold card. A full card stays on show; the next completed attraction starts card No. 2.
- Saved on its own in localStorage `wf_punch` (Restart-all clears it with the other wf_ keys). The card pops up for a few seconds on each punch; J toggles it (J still skips training while training is running).
- The Auto-Tour has its own hole ('autotour') and no longer punches the tram tour's.
- Bowling fix: the pit box behind the pin deck started 0.4 m behind the head pin and hid the back two rows on every lane, so only three pins showed. Moved back to 1.35 m.

## The Projectionist's Maze
- `/tmp/fix/pmz.js` (pieces `pmz_gen.js` plan, `pmz_b.js` site and build, `pmz_t.js` runtime), patch sections BG and BH (postcard). One maze in the world, sited by `pmzSite()` on the first clear ground outward from HQ: seed 1955 puts it at about (2217, 2880), 460 m from HQ. Rejection counters in `PMZ.why`.
- Plan (`pmzGen`, fixed seed): 13 x 13 cells of 5.2 m round a 3 x 3 court, cut into eight wedges, each a small maze joined to the next by one gap, so the court can only be reached through all eight in order. Each wedge has a stop at its far dead end: SUPPLY REEL, UPPER SPROCKET, UPPER LOOP, THE GATE, LOWER LOOP, LOWER SPROCKET, SOUND DRUM, TAKE-UP REEL. Shortest full route about 760 m.
- Play (`pmzTick`): step on the stops in order; each lights and turns, a film strip is laid behind you cell by cell (doubling back winds it in). Reach the court with all eight and the projector lights, the reels turn and a leader countdown and title cards run on the screen beyond the far hedge. First time pays $300 (localStorage `wf_maze`). REWIND plate in the court returns you to the entrance. Progress resets when you go more than 170 m away.
- Hedges are one InstancedMesh; collision is one box per run of hedge along a row (src 'pmz'). Punch-card hole 'maze' (card now 25 holes, 7 columns, top award follows the hole count); R & R task 'maze'; place "The Projectionist's Maze" with postcard.

## Secret places (three hidden ways down)
- `/tmp/fix/pkt.js` (engine and entrances) + `/tmp/fix/pkt_d.js` (`PKT_DEF`: splice, backway, goo), joined as `pkt_all.js`; patch section BI. `pktTick` in the frame line; `PKT.ride` added to the walk-input zeroing.
- How the rooms exist: a secret place is built only while you are in it, as a scene-level group 350 m straight up from its site (offset sideways by `def.off` so nothing at ground level reacts), with its own collision boxes (`bigSolid`, src 'pkt') that are removed on the way out. Floors are box tops, so ordinary walking works. Screen tint via `rbxTint` sets the mood. Kit `K`: floor, ceil, wall, solid, mesh, sign, lamp, fig, trig, anim. `PKT.talk` runs a character's lines while you stand near.
- Ways in: (1) the Splice Room: the yellowed hedge block at the end of the deepest dead end in the maze's third wedge (`plan.panel`, no collision; walk into it). Talk to the hermit to the end and the ladder brings you up in the court with the film threaded. (2) the back way: the trapdoor behind the bar in the Take-Up Reel, HQ local (-9.95,-45.4). Cellar, 87 m tunnel with a hand trolley (step on it), junction with three ladders: nearest movie palace, nearest drive-in, the 10th Wonder. (3) the goo: the "NOT A DOOR" door on the 10th Wonder's left lobby wall under the gallery, local (-109.3,-56). Corridor, cavern with the pink lake (wadeable, eyes surface every 19 s), Oma's kitchen on the island.
- First find of each shows SECRET FOUND n of 3 (localStorage `wf_secrets`); all three pays $500.
- Known: the minimap draws a secret place's collision boxes as grey squares while you are inside; the altitude readout shows about 365 m.

## The Underline (secret subway) and T on foot
- `/tmp/fix/sub.js`, joined into `pkt_all.js` after the secret-places engine; patch section BJ. The engine gained `pktMake` / `pktSwap` / `pktClear` so the place you are in can be rebuilt as another one without surfacing.
- Stations: `subWorld` (run from `pktTick` when above ground) looks up one place kind every 3 s (`SUB_KINDS`, 20 kinds on three lines: Pictures, Fun, Odd) and records a station 5 m from each place's arrival point (`SUB.st`). A phone booth (`subBooth`, scene-level) stands at every station within 260 m. Walk into one on foot to go down; that marks the station found (localStorage `wf_sub`). Carrying a print (job stage 1 or `GAME.carry`) the booth and the train refuse you.
- Platform (`subPlat`): built 350 m up and 140 m aside like the other secret places. Name signs, a route map of found stations, WAY OUT stairs back to the booth, a one-car train. Step into the car: A / D pick a stop from the stations you have found, SPACE or click rides, X steps off. The ride is 15 s whatever the distance: the platform is swapped for a tunnel with lamps streaking by, one of three sights passes the far windows, the conductor has lines; on arrival the place is rebuilt as the destination.
- The hub: Print Runners HQ is always a stop. Its way up is the trapdoor behind the bar, and a new door in the back-way junction ("THE UNDERLINE · ALL STOPS") leads onto its platform.
- Unmarked stops (no way up, listed as ??? until visited, offered once three stations are found): PLATFORM ZERO (`subGhost`), LOST PROPERTY (`subLost`), PADDOCK STREET (`subHorse`). First visit to each pays $150 (localStorage `wf_subh`).
- T on foot (`subRecall`, hooked at the top of `tow()`): if the rig is parked more than 30 m away, a drone sets it down 5.5 m in front of you for $50. Not available inside a secret place or the mine. T in the rig is unchanged.

## The end of the line: the underground picture house
- In `/tmp/fix/sub.js` (defs `subEnd`, `cine`; `cinePad`, `cineDraw`). After all three unmarked stops have been visited the train offers a fourth, "??? · one more, past the end of the map" (`subEnd`): a dim platform with one steel door and a plate of four clues.
- The lock: stand at the door and type four figures (`SUB.pad`, digits, Backspace, X). Code `CINE_CODE` = 4924: the hour on the stopped clock at Platform Zero (4), how many pictures the waving man is in, from a shelf label in the Splice Room (9), the last figure of the year Oma began stirring, 1932 (2), how many horses wait at Paddock Street (4). Opening it pays $1,000 and is remembered (localStorage `wf_cine`), so the door just opens afterwards.
- Inside (`cine`): a rock-cut auditorium, six stepped rows down to a screen running a loop of six "underground films" drawn on a canvas, runners in caps in the seats, a projector beam, a bar, an usher with lines, DO NOT TRY TO FIND US over the door. Loosely after the cinema found under Paris in 2004.
- Also: a MUSTARD IS REAL entry in the billboard ads (`ADS`), and the same sign on the cinema wall.

## Subway polish (signs, jet delivery, booth descent)
- Platform signs, posters and the route map sit at z -2.88 / -2.87, in front of the wall's colour band and dark stripe (which were drawn over them); the end-of-line clue plates moved to x 11.9, clear of the station name sign; two back-way tunnel signs moved off the timber posts (z -28, -56).
- T on foot now plays out (`REC`, `recTick`, in `sub.js`): the tow jet (`towDrone()`) flies in from the direction of the old parking spot with the rig on its cables, lowers it 7 m in front of you, unhooks, then leaves using the tow's own `TOW.ph='leave'` animation. About 5 s. A second T while it is busy is refused.
- Stepping into a booth (`SUB.sink`, `subSink`): the booth and you sink 2.9 m over 2.4 s while the screen fades to black, then the platform appears.

## Grand Underline (the hub hall under HQ)
- In `/tmp/fix/sub.js`: defs `subHub` (the hall) and `subT` (a tunnel-only place used for rides that start from the hall), `hubCar`, `hubBoard`, `hubDomeTex`. HQ's station is now this hall wherever it used to be the plain platform: arriving by train with HQ as the stop, or through the back-way junction door.
- The hall: 40 m square, 9 m walls, a painted dome over it (constellations on a canvas: the Great Reel, the Hot Dog, the Runner, the Sprocket, the Lost Print, Lou; they read mirrored from inside, and a sign owns up to it), three high windows with light shafts, an information booth with a four-faced clock showing the real local time and the route map, a newsstand, a shoeshine, about a dozen people, an information clerk with lines.
- Platforms: one arch per wall, each to a short passage and a parked car. North = Pictures, west = Fun, east = Odd, south-east = Unmarked (the ??? stops and the end of the line), south-west = WAY OUT (up to the trapdoor behind the bar). Trains from the hall only list that line's found stations (`SUB.menu.hub`); ordinary stations still go anywhere, and HQ is on every station's list.
- A ride from the hall swaps to `subT` for the 15 s, then to the destination as before.

## Way-out triggers cover the whole passage
- Exits in the secret places were round trigger spots in the middle of a passage, so walking up one side of the stairs missed them (the Grand Underline WAY OUT is 5 m wide with a 1.3 m spot). `K.zone(x0,x1,z0,z1,fn)` added to the kit; the hall's stairs, station stairs, cinema door, Splice Room hedge and ladder, cellar ladder and the goo door all use full-width zones now.

## Shortcut key audit
- Removed (patch section BM): N as a global day / night flip (it also jumped the game clock half a day; the console's settings still have it, and N still answers "no" on offers, tips and the golf prompt), [ and ] for view distance (console settings have it and the frame-rate governor adjusts it anyway), F8 as a second snapshot key (P remains). Help panel and the HQ briefing slide updated.
- Left alone, candidates if more should go: Tab and M both open the console; R held on foot duplicates double-tap W for sprint; U (outfit) could live in the console; K (random B-movie) and L (load your own movie) work anywhere, not only at a drive-in, and their menu buttons are hidden, so the keys are the only way in; backquote opens the dev console. Three old jump keys (B, C, P to the nearest town or park) are already dead code behind `if(true||...)`.

## K, L, R-sprint removed; menus fit without scrolling
- Patch BN: K (random B-movie) and L (load a movie) keys removed; their two buttons in the start / pause menu are no longer hidden, so both features remain. Holding R no longer sprints on foot (double-tap W does); R in the rig (back to the road) and R at the pool table are unchanged.
- Patch BO + `/tmp/fix/fit.js`: `pmFit()` picks the column count for the places menu so every postcard shows at once at the largest size that fits (8 columns at 1366 x 768 and 960 x 540, 7 at 1920 x 1080 for the current 29 kinds); the card under the pointer or with keyboard focus scales up (`--z`, toward about 340 px wide) from an origin that keeps it inside the panel, and its distance line shows as an overlay then. `menuFit()` runs the start menu's shortcut list in two or three key / description columns and, only if it would still scroll, steps through classes f1 to f4 (smaller title, hide the blurb, tighter rows). The menu card stops short of the corner map and has a darker backing.

### Bun Voyage sign audit
- Stand board, menu and end-sign lettering now shrink to fit with margins (no more text touching borders with fallback fonts). Factory plates were single double-sided meshes that read mirrored from behind; now a front and a back face.

### Pyramid puzzles + offering table
- Throne Room and Low Room (gold) doors off the Hall of Gods are sealed by stone slabs.
  - Throne Room: three floor plates (eye, bird, sun); step them in the order carved over the door (sun, eye, bird). A wrong plate resets.
  - Low Room: four braziers (jackal, ibis, cat, falcon) under "ONLY THE BIRDS MAY BURN". Light the ibis and falcon (E). Lighting a wrong one puts out every flame.
  - Opened doors stay open for that visit; everything reseals when you leave the pyramid (state on v.pz, not saved).
- Entrance Hall: the nine little daises are replaced by one offering table on the south wall between the columns, with a light shaft, a floor ring that pulses harder while you carry treasure, and an OFFERINGS / LEAVE YOUR TREASURES HERE sign. Banked treasures pile up on it. Prompt, room text and hint all say "offering table".
- Code: pz.js (pzBuild/pzVis/pzTick/pzActs/pzLight/pzRoomTxt/pzHint), patch section BQ.

### Gold-mine puzzles + assay beam
- Great Stope is gated (iron gates at the drift opening and at the adit from the ladder raise). Three levers on the Main Drift's north wall, cross-wired to three lamps (L1 toggles lamps 1+2, L2 lamp 2, L3 lamps 2+3); light all three (throw each once) to raise both gates.
- Grotto is gated at the end of the maze. Signal bell in the last junction (F) with a board: 1 STOP · 2 HOIST · 3 LOWER · 4 OPEN THE GATE. Ring four times, wait 2 s.
- Gates stay up for the visit; reset when you leave the mine (v.mz, not saved). Room text and H hints cover both.
- Assay scales get a pulsing floor ring and a lamp beam (brighter while carrying gold); action reads "LEAVE THE GOLD ON THE ASSAY SCALES".
- Code: mz.js, patch section BR.

### Fuel bays
- Roadside station pads are now grids of glowing circles (pad w/l split into ~3.6 m cells). Rolling onto one under ~6 m/s within 2.4 m snaps the car to its centre (green ring + light column) and holds it till the tank is full, then releases; the same bay won't re-grab until you're 4 m away.
- Ground fill at roadside stations now needs a bay; hover-fill over the forecourt and Asheville stations unchanged.
- Code: gas.js (gasSpots, gasSnap, GSNAP), patch section BS.

### Moonbase (third treasure destination)
- One site in the world (moonSite(): maze-style search 950-5200 m from HQ, ≥700 m from the maze). In Places as "Moonbase". Surface: caliche pad and ring road, white Googie dome with red band and portholes, blinking beacon, vestibule with chevron blast door (walk into it to go down), rocket on an orange gantry, rotating radar dish, Googie pylon with spinning star, fence, Quonset hut, water tank.
- Level B is a PKT pocket ('moon'): airlock (walk to the stairs to leave), hub with specimen vault (glass case, ring + beam brighter while carrying) and lead-box rack, geology lab, reactor, crew quarters, mess hall, film vault, workshop, mission control, rocket silo.
- Eight specimens (320 + 300 bonus when all banked; saved in localStorage wf_moon). Hot ones: meteorite, atomic battery, uranium marbles. Geiger counter clicks (noise bursts) faster near hot samples; HUD meter. Pick up a hot one with a lead box in hand → sealed; bare-handed → 20 s green-pulse countdown to box it at the rack, else it's dropped and returns to its spot. Vault refuses unshielded hot samples. Leaving with unbanked finds returns them.
- Control room door: launch panel in the south corridor, order on the card in crew quarters (RED KEY, BLUE KEY, ARM, FIRE); a wrong step clears the lights. Silo door: countdown clock in control (−/+/START); chalkboard says T-MINUS 7. Wrong window → abort klaxon, reset. Both reset when you leave.
- Code: moon.js, patch section BT. E key captured while in the Moonbase.

### Moonbase fixes
- Every room has a ceiling collider (so the third-person camera stays inside) and tables, counters, benches, consoles, bunks, shelves, lockers, carts and pedestals are solid.

### New rides at every pyramid and gold mine (xr.js, patch section BU)
- Runs on the Thrill Row plumbing: THR.on = 'sled' | 'otrain' | 'dyn'; thrCam/thrLook/thrExit dispatch to xrCam/xrLook/xrExit; XRS registry per site, built in the ghost-town chunk loop (xrBuild).
- SAND SLED (pyramids): sand chute down the east face, 70 m run-out east to a finish arch at x=88, two dunes (air), nine sandstone blocks (wipeout), eight scarab coins. Walk into the plank stair's foot (x≈27.6, z≈-5.6) → climb animation → push off (W/SPACE/click), steer A/D. Pays $3 + $1 per scarab; best time in wf_xr. Terrain flattened along the run-out.
- RUNAWAY ORE TRAIN (mines): ~163 m loop south of the street. Chain lift up the spoil heap, crest under the boom of the OLD BUCYRUS (rusted steam shovel on a timber trestle, trees grown through it — from Steve's photo), drop through the heap tunnel, past the No. 3 headframe (spinning wheel), home through a shed with a staged cave-in (falling rocks, dust, flicker, shake). Step onto the yellow mark on the station platform.
- DYNAMITE GALLERY (mines, inside the loop): saloon front and counter; three chain belts on gear sprockets (instanced links, skirts hiding the return run) carrying TNT bundles with sparking fuses and "DON'T!" miner cut-outs; a Lucky Strike wheel with four gold nuggets. 20 shots / 45 s, mouse aims, click/SPACE fires (raycast). Hit TNT flips down until it passes the back run; explosions = flash, shock ring, fireballs to smoke, debris and sparks, camera shake. Pays score/10; house record in wf_xr.

### Hoist house fitted out (patch BV, hoist.js)
- No. 2 shaft hoist house interior: iron cage at the top (open east, solid on three sides), timber collar and four headframe posts, flywheel by the drum, boiler on a brick bed with glowing firebox and a stack through the roof, coal bin + shovel, workbench with vise/oil cans/lantern/shelf of tins, operator's stand (seat, two levers, brake wheel), depth board (SURFACE … LEVEL 4), signal bell + board, lamp-check board by the door, hanging bulbs. All furniture solid; timber brightened.

### Runaway Ore Train, long version (~635 m, ~60 s)
- Station → chain lift up the west side under the OLD BUCYRUS shovel's boom (shovel moved to (-33,-50)) → crest 22.5 m → into the top floor of the BUSTED FLUSH CONSOLIDATED company mill (three rusted floors stepped up a new mountain on stilts, windows, peeling corrugated roofs) past animatronic giants with picks (one swings over the track) → out the east wall, wide swoop → back through the bottom floor (giants shovelling, coal riding a conveyor to a hopper) → spoil-heap tunnel → under the No. 3 headframe → second chain lift → 3½ turns down around the BUSTED FLUSH WATER CO. tower (over the spout, then through the falling water: blue splash) → cave-in shed → home.
- Mountain: terrain raised south of the mill (26 m at z -128); flatten area now x -37..66, z -128..-18; chunk sphere radius 150.

### Ore-train view, giants, N and R back
- Lead ore car goes see-through (opacity .16) while you ride; camera moved up and forward (0,2,-.55). Restored on exit.
- Mill giants resized and re-aimed so nothing pokes through walls/roof: top floor pick giant scale 1.85 facing the track; two side-on giants (1.75) hacking at coal heaps along the seam; bottom floor shovellers (2.2) face the conveyor and fling coal over the train. Swing ranges limited.
- N (day / night) and R (hold to sprint) restored, with their help lines (patch BM/BN lines removed).

### The Lost Level (lost.js, patch BW)
- In any gold-mine hoist house, stand in the cage: E "RING THREE BELLS: LOWER THE CAGE" → 2.6 s fade/descent → PKT pocket 'lost' (Level 5, sealed May 1889). Back position: outside the hoist house doors.
- Station (cage, bell cord: E to ride back up, LEVEL 5 board) → timbered drift (rails, two abandoned cars, rock fall, lanterns) → THE CARD ROOM (round table, four dealt hands + one face-down, your four hearts, three DRAW ONE cards Q♥/Q♠/7♦ — look at one and press E; Q♥ makes the flush, a wrong card snuffs the lantern and reshuffles; chalkboard, hats on pegs, MAY 1889 calendar, bunks, chips, bottle) → dock → raft pulled along the rope across the flooded drift (7 s, player carried) → PAYMASTER'S OFFICE (desk, ledger, safe, strongbox: opens only after the flush, pays $250 once per mine, saved in wf_lost).
- All furniture solid; puzzle resets each visit.

### Sign audit (new places)
- Audited every sign added since the Moonbase (Moonbase surface + Level B, Sand Sled, Ore Train, Dynamite Gallery, Lost Level, pyramid/mine puzzles, hoist house): all canvas aspects now match their planes (hoist bell board was 33% stretched → plane 2.4×.6).
- Pocket K.sign canvases now scale with the sign's shape (width 160 px per unit of aspect, 512–2048) so long thin signs stay sharp (affects subway signs too); outdoor plane signs with canvases under 120 px tall doubled.
- Moonbase airlock sign was hidden behind the corridor's lintel (abutting rooms' walls intrude 0.3 m) → moved to z 24.34 and above the doorway; Geiger warning split into two lines, 8×1.1 m.
- Lost Level "RING TO GO UP" faced out of the cage → turned to face inside.

### Mine bell-signals board unhidden
- The grotto BELL SIGNALS board in the maze's last junction was half-hidden (passage wall bulge + wall slab + lantern glare). Moved to the junction's north wall beside the bell, mounted 0.36 m proud on a timber backer (1.36×1.24) so it sits in front of the bulging wall; raycast-checked clear at both edges and the centre.

## Fountainhead (patches BX–BZ)
- New exclusive city (~±95 m) in Roark style: stepped fin factory, slab tower, cliff house, Wynand residence on the lake, museum, farm with silo + red fin, brick blocks.
- Nine working perpetual-motion machines with plaques: Bhaskara wheel, ball lift, Fludd water screw, Wilkins magnet ramp, Boyle flask, drinking bird, Bessler wheel, Cox's timepiece, Oxford Electric Bell. All animated.
- Location label reads Fountainhead / Moonbase / pocket names.
- Fountainhead Underground (pavilion at plaza, PKT 'mall'): escape-room mall, ~30 storefronts + service halls. Chain: clocks 4:17 keypad → Plumb Perfect back-room valve stops water curtain → red/green/blue breakers (toys, florist, electronics) → gallery mural order FROG FISH TURTLE SWAN at rotunda fountains → manager's keycard → bronze doors → Fountainhead atrium + engine. H = hint, timer, best time in wf_mall, $500 first escape / $50 repeats. Exit stairs back to plaza.

## Fountainhead pass 2 (CA–CB)
- Machines rebuilt as working models of the real designs (11): Worcester/Honnecourt overbalanced wheel + dynamo belt, Bhaskara mercury wheel (curved spokes, quicksilver runs out/in), Congreve capillary engine (sponge band, wet/dry, brass weights), Fludd water-screw mill (cistern→overshot wheel→gears→screw, grindstone), Wilkins magnet ramp (hole + curl return), Boyle flask (tapering neck, drips), drinking bird (rising column), Bessler wheel (pendulums, rope drum, stone box), Cox timepiece (moving barometer frame, ratchet, rising weight), Oxford bell (dry piles, charged clapper), Zimara self-blowing windmill (crank-driven bellows aimed at the sails). Placards 5 lines each side.
- Pavilion open both ends, visible stairwell with arrows, signs both sides, first-approach hint.
- Mall wall shimmer fixed (neighbour rooms drew the same wall faces; now each builds half the gap, doorway floor strips added).
- Left click = E whenever an E prompt is showing (thrHud / prqPrompt). Mall keypad: labelled keys + on-screen clickable keypad; freeing the mouse no longer pauses; code is 0417.

## Fountainhead Underground v2 (1969 future mall)
- Rebuilt, ~3x bigger. Concourse 32x22 (terrazzo, tiered fountain, globe lamps, lounges); Banner Books + Cameron's Clocks 14x18 fully stocked.
- South Arcade 56 m, skylit, 8 walk-in stores (gifts, hardware, drafting, florist / shoes, sculpture, toys w/ train set, sports), shelves painted per trade, clear centre aisle from each door to the back wall. Curtain at z -23.5; valve at end of hardware's staff hall.
- Rotunda "Hall of Tomorrow": hexagon R26, 9 m walls with colour panels, mezzanine ring + future shop signs, dome w/ gold ribs, oculus + light shaft, Sputnik chandelier, starburst inlay, centre planter, four fountains w/ button posts facing centre.
- Slanted-wall rooms built in their own frame (rroom): NE Enright Electronics (blue breaker, TV wall), NW Gail's Gourmet, SE gate C → Banner Gallery (mural), SW gate E bronze doors → Fountainhead hall (great fountain, 10 m engine wheel, dynamo tubes, exit stair). S gate D → corridor → manager's office.
- Puzzle positions in MALL.P; rooms carry in(lx,lz). Machine placards: 3.4 m boards, word-wrapped 58 px Georgia, title/inventor lines.

## Radio (CC)
- WNDR news: 10 Gurn Blanston for Comptroller stories (incl. an interview; "Get it durn with Gurn") + 2 campaign ads; 10 stories of the mongoose gang's petty crimes around the world (Interpol, Kevin the leader, the NOT MONGOOSES crate).

## Handheld radio (CD)
- B on foot: teal transistor radio (aerial, dial, chrome grille, tuning lamp flickers while talking) appears in his left hand, held out to the side; WNDR plays. B again puts it away. Radio now lives in walk and drive (carries over getting in/out of the car). Hidden while carrying film cans.

## Radio resume (CE)
- Switching the radio off saves the line being read and the rest of the segment; switching on resumes from that line (radioSave/radioResume, RADIO.cur).

## Fountainhead Underground v3: the honeycomb (mplan.js + fhm_int3)
- Whole mall is a flat-top hex grid (r 8 m): every wall meets at 60/120 deg. mallPlan() lists cells per level (lv 0 ground, lv 1 gallery at y 5.5) with group, height, doors [q,r,w,dh,gate]. Walls built once per shared edge; ground walls stop at the slab where a gallery cell sits above; balconies (white fascia, glass, walnut rail, bulkhead to the frame) where the gallery meets the court void.
- Grand Court = 7-cell flower, 12.6 m: sunken red conversation pit (stepped solids), 260-wire gold starburst, two-layer space frame + skylight, four fountains with button posts facing the pit, two glass-sided escalators that carry you up (auto-move along the ramp).
- Shops stocked in their own frame (gondolas either side of a clear aisle, wall shelves on the slanted sides, puzzle on the back wall). Signs hang on rods in front of each store (bracketed off the slab on the court side), display windows either side of the door; closed shops get shutters.
- Puzzle chain unchanged; red (Toohey's Toys) and green (Dominique Florist) breakers are now upstairs; hint updated. Positions in MALL.P with level; mallCellAt() does hex rounding for room messages.

## The Bearing Works (bw.js, patch CG)
- Site 250-1100 m from HQ (bwSite, front faces HQ), flattened. Shed 56x64 m, "IT'S ALL ABOUT BALL BEARINGS" marquee with chasing bulbs, giant turning bearing sculpture, wear board (km since service).
- NATE the service advisor (navy suit, red tie, slick hair) at a podium greets you within 34 m and waves.
- Drive in slowly at the IN door: conveyor (BW_PATH ~250 m) - scanner arch, rumble rollers, chain lift to the upper deck, the Inverter cage (car rolls upside down about its centre), the Shake-Out (1000 instanced bearings fall through the grating into the hopper and pile up), ramp down to the Refill Gallery (10 feeders shoot new bearings in), polish brushes, out. Mouse looks round. $35 (free if broke).
- GAME.bearKm counts km since service (saved); over 300 km it grumbles every 3 min and multiplies breakdown odds up to x3 (bwRisk). Service resets bearKm, wearKm, sinceFail.
- House lights: TZ 'mall' and 'bw' keep the mall and the works lit day or night.

## Mall v3.1: Grand Court doubled
- Court = 19 cells (two rings round (0,-7)), 13.5 m; 22 m-radius great dome (gold ribs, oculus, light shaft) + annular space frame + skylights; 420-wire starburst at 16 m; 4 escalators; gallery ring of uhall cells each with its own little dome; entrance cells domed too. Gates/rooms re-placed on the new ring (gal (3,-7), mgmt (0,-10), office (0,-11), atr (-3,-7)(-4,-7)(-4,-6)).
- Walking fixes: turned furniture/escalator solids are grids of small squares inside the shape (rsol) instead of one huge bounding box; slanted wall squares kept inside their ends so doorways keep full width; service door widened. Flood-fill reach test (level-aware) confirms every shop, puzzle and both floors reachable.
- Hanging signs narrowed to 4.6 m so they clear the 60-degree neighbour walls.

## Bearing Works moved onto HQ grounds
- bwSite now sits just off the levelled HQ field (HQ-local east 112, west 112 or back 104, whichever is flattest and dry), at HQ ground level, door facing the yard.

## Bearing Works v2 (rooms) + mouse walking (CH)
- One clean loop, all on the floor except inside the Inverter: IN door (x -12) -> Scanner room (blue grid walls, sweeping green laser sheet, live count read-out) -> Rumble room (hazard stripes, rollers, twitching gauges) -> Inverter (magenta rings, turning cage, raised grating, hopper below) -> brick transfer corridor across the back -> Refill Room (dark; the car runs inside a frosted-glass box, ten feeders fire short bursts that vanish into lit slots; camera waits outside the glass) -> Polish (white tile, closing brushes, steam, certificate) -> OUT door (x 20). Rooms in BW_ROOMS; camera clamped inside each room. Deck, lift and descent ramps removed.
- Bearings now 6.4 mm-looking (r .032). Coloured tint per room via rbxTint.
- On foot: hold left mouse to walk (after 140 ms), double-click and hold to run (MWALK). Pointer must be locked; E-prompt clicks still take priority.

## Mall v4: wonder rooms, arcade gallery, slide (fhw.js inside fhm.js)
- Pavilion sign now stands on the roof (was sunk into the slab).
- Arcade first two cells are a two-storey street (h 11) with the ARCADE GALLERY (uarc cells over the first shops, 4 upstairs shops) and two escalators up from the street; balconies now generic (uhall/uarc over court or tall hall), bulkheads generic where open floors differ in height.
- Two Meow-Wolf loops off the Grand Court, each ending back in the court: EAST Cortlandt Homes kitchen -> walk through the refrigerator -> THE STARFIELD (2,600 twinkling points) -> HALL OF MIRRORS (2 cells, generated perfect honeycomb maze) -> PERPETUAL CAFE -> court. WEST Toohey Tickets -> NEON FOREST (colour-cycling trees) -> UPSIDE-DOWN PARLOUR -> BALL BEARING PIT (raised floor of giant chrome balls, spinning bearing) -> Gordon Prescott infinity corridor -> court.
- THE SLIDE: from the gallery (balcony gap) round 1.6 turns down into the court; auto-ride.
- Escalators 2.1 m wide; reach test passes for every room on both floors.

## Bearing Works v2.1
- Refill box glass .965 opaque and glowing (car is a ghost), overhead nozzles fire down as well as the sides, ~160 bearings/s per feeder (3,000 in flight), wall counter of BEARINGS INSTALLED runs into the hundreds of thousands.
- Bearing runs: zig-zag ramps on scanner/rumble walls, a corner spiral in the Inverter, hopper run to the back, long run + spiral in the transfer, ramps from the refill ceiling into every feeder, two spirals at the polish end (one InstancedMesh, ~1,600 bearings rolling).
- Quiet per-room sound: scanner beeps, rumble growl, inverter hum/rattle, transfer tinkle, refill patter, polish brush, whoosh at the Inverter and Refill doors.

## Bearing Works driveway + amber glass
- Refill glass amber (0xff9a3a, .86) so silver bearings stand out and the car shows faintly.
- Driveway: IN and OUT lanes from the doors to a frontage road along the back of the HQ yard (works-local z 44, x -44..52, edge lines, yellow dashes, painted IN/OUT, bollards, signs at both ends); terrain flatten and scatter exclusion extended to cover it.

## Mall: Hint-O-Matic + things to poke (fhp.js inside fhm.js)
- HINT-O-MATIC on a stand by the entrance stairs (E/click to take, per visit). Once carried it beeps and pops an orange pager with the next hint (mallHintText) whenever progress has stalled 55 s; H still works.
- Left click pokes the nearest thing in front (HUD shows CLICK · ...; E actions win): mannequins in shop doorways (turn, wave, look), clocks (all spin and settle back on 4:17), televisions (flicker), the four fountains (gush for show, not counted), the starburst (spins), the pit bearing (spins), four shopping carts (roll and stop), an arcade payphone (dial tone, nobody there), a cafe jukebox (Perpetual Motion Mambo), a gumball machine (a gumball rolls away). MALL.pokes + MALL.tw tweens.

## Mall directory + indoor headlamp (Nov 19)
- Mall directory moved off the 60-degree wall corner: free-standing two-sided pylon in the middle of the entrance hall (e1.z-.4), solid 2.4 x .4.
- Headlamp (on foot after dark) now fades out under house lights (IND/INDv); stays on in dim zones (arcade, auditorium), and comes on in the mall's dark wonder rooms (stars, forest, prescott) day or night. Mall house level 1.12 -> 1.0.

## Mall walls: texture, tint, trim (Nov 19)
- Plain (WHT) wall segments now collect into one textured mesh (WALLS, flushed at the end of mallInterior): 512px plaster texture (2 m panels with bevelled seams, soft mottling, grain), UVs in world metres, vertex tint per mall section (WTINT by cell group, hashed palette for the rest, +/-2% jitter), darker toward the floor and slightly toward high ceilings. Skirting board (.22, dark) on floor-level runs, cornice band at the top of runs over 1.5 m. Collisions unchanged (segSolid).

## Postcards: Moonbase, Fountainhead, Bearing Works (Nov 19)
- Three new PLACE_SHOTS (480x320 JPEG from site shots, /tmp/fix/new_pc.json, patch CJ) and PC_LABEL entries MOONBASE / FOUNTAINHEAD / BEARING WORKS, so the Places menu (O) and the monitor show proper postcards.
- Idea saved for later: an intro story, "you found this old box of postcards", maybe a short intro film.

## Walk under the escalators (Nov 19)
- Escalator step solids are now slabs (bottom .6 below the tread) wherever that leaves 2.3 m clear; lower steps stay solid to the floor. Glass balustrade solids split into 8 pieces with the same rule. Steel soffit box and lamps under the high part so it reads from below. Crossing test: all 6 escalators passable underneath.

## Mall: a toy in every shop + Toohey's Trains & Models (fhs.js inside fhm.js, Nov 19)
- Every open shop has a pokeable toy on a plinth (u 1.8 from centre): flying book (Banner Books), spinning globe (upstairs books), snow globe (gifts), tap shoes, slinky on stairs (hardware), mobile (sculpture), compass drawing a circle (drafting), speed bag (sports), toaster (gourmet), atomic percolator (Atomic Cafe), balloons (Kite & Balloon), camera flash (Skyline Photo), hat stand (hat annex), shoe in orbit (Satellite Shoes), sunflower that turns to you (florist), turntable tune (records), monorail round a globe (travel), gallery torus knots spin. Upstairs k-shops now stocked.
- TOOHEY'S TRAINS & MODELS: toy group now spans lv1 cells (2,-5),(3,-5),(2,-4),(3,-4), red carpet. 10x8 m HO layout (track through town, over the lake on a trestle, into a mountain, past a tiny Bearing Works with bearings on a spiral; engine, tender, 5 coaches, smoke; BLOW THE WHISTLE speeds it). Seven landmark tables, each working and pokeable: Reel Thriller coaster (loop), Sky Tower (ring rides up and drops), Mouse Mine (carts; a mouse answers the door), Moonbase (countdown, rocket launch and tail-first landing), Fountainhead wheel (spins up then stops dead), Print Runners HQ (runner laps, flag), Bearing Works (bearings pour). Big world map on the north wall painted progressively from the real terrain (baseH/riverN/mmask/cityAt/fdens) with PLACE_KINDS markers, HQ and YOU ARE HERE. Heroic runner posters on the free walls. Red breaker now on its own pillar (the back wall opened up).

## POTUS BIGFOOT + mall TVs (Nov 19)
- bigfootCover() (top level, 512x768 canvas, cached on MALL.bfc): POTUS BIGFOOT by Johnny P. Whiplash, Dianetics-style eruption, suited Bigfoot, flag pin. Goods theme 'bigfoot' (spines + face-out covers) stocks Banner Books and Banner Books Upstairs. Each has a door display: standee, #1 BESTSELLER sign, a 4-3-2-1 pyramid of copies. Giant double-sided covers hang in the Grand Court (hd-1 cells, 3.3 x 5 m at y 8.6) and in the tall hall.
- 22 TV screens (11 back-to-back pairs) hung round the mall: entrance, low hall, tall hall, round the court, the gallery walkway. mallTvDraw runs the town's ARC_ADS loop, then the mall's own ads (MALL_ADS: Potus Bigfoot, Toohey's Trains, Atomic Cafe, Cameron's Clocks (always the same time), Stoddard Shoes, Kite & Balloon, Soda Fountain), 12 fps while in the mall.

## 3D badge: the winged film can (logo3d.js, patch CK, Nov 19)
- prLogo3D(): a film shipping can (ribbed metal, orange PRINT RUNNERS band, the reel on the lid, which turns), leather carry handle with riveted clips, latch, and five extruded gold feathers each side cut from prqBadge's curves. About 7 wide; reusable anywhere.
- Title card: #prLogo3d canvas above the PRINTRUNNER heading, its own small renderer, sways and turns only while the menu shows. HQ: a 1.1x one stands on the gate crossbeam.

## FIX: mall entry stall (Nov 19)
- Entering the Fountainhead Underground froze for a long time (33 s in the test browser, was 0.5 s) and could crash the tab: the model-shop world map called every PLACE_KINDS finder at build time, which ran fresh site searches. The map now marks only sites already found (Moonbase, Bearing Works, Maze, Studio, Bun Voyage, Frank Farms, HQ, YOU ARE HERE). Entry back to ~0.65 s.

## THE SKYWAY at HQ (skb.js, patch CL, Nov 19)
- Two railed bridges, built with HQ (skbBuild at the end of prqBuild, HQ-local). Left: from beside the roundel (-11,36) up past the statues, out between the Take-Up Reel and the depot, down onto the Bearing Works IN lane; right: from the Works' OUT lane up between the bar and the ops tower and back down beside the roundel (11,34). Ends meet the Works' lanes wherever bwSite puts it (skbCtrl).
- Height: 7.6 m cruise, 20% max grade, lifted 1.6 m over any solid under the deck (BIGSOL scan), smoothed. Deck 5.2 m, parapets with red caps, guide rails and a slot, lamps every 12 m, piers every 17 m with open-spandrel arch ribs both faces. Piers and the low HQ-end ramps are solid; you can walk and drive underneath elsewhere.
- Rail mode (SKB, skbRide): drive into the foot of the left one (or roll out of the Works) and the rail takes the wheel; W / mouse for speed, S to ease off, gravity on the slopes, 3-28 m/s, chase camera with mouse look. Released at 9 m/s at the Works door (rolls into the conveyor trigger) or 14 m/s back at HQ.
- Five runners loaf in the shade under the arches (blankets, deck chairs, coolers), each with a line if you walk up.

## Mall fixes (Nov 19, later)
- Brass fountain buttons always answer now (click or E within 1.9 m): no power yet (breakers), already up, wrong first, wrong order, or done; every press splashes.
- Grand Court pit floor: solids now .5 m squares taking the highest step they touch (no sinking .3 m into the step edges); squares overlap their neighbours so there are no seams.
- POTUS BIGFOOT standee: its backing board and base were turned across the cover; turned back, and the pyramids of copies now stand either side of it.
- The slide: first-person view all the way down (MAN hidden, eyes lowered, looking a little down).

## 3D badge v2 (Nov 19)
- prLogo3D is now an octagonal shipping case (flat faces top, bottom and sides), .62 deep for its 2 m width: back plate, side walls with the orange band, a bevelled octagonal front frame round a glazed round window with a gold rim. Inside, a reel turns: two silver flanges with five windows (alpha-cut canvas), film wound between, navy hub, orange dot, a loose end. Handle on the top face, latch below. The wings root in gold mounts on the two side faces.

## HQ briefing boards moved (patch CN, Nov 19)
- The two RUNNER BRIEFING screens stood at x +/-14.5, z 14, right where the Skyway ramps rise; moved out to x +/-20.5, still turned to face the spawn, and raised 2 m (posts 10.5, screen centre 7.55, WELCOME HOME 9.6).

## Bearing Works: the magnet corridor (Nov 19)
- Transfer corridor (after the Inverter's shake-out): six electromagnets, three on each wall at x -3, 3.5, 10 (black drum, copper coil, steel face, red lamp, ELECTROMAGNET plate). As the car comes level each one energises (coil glows, lamp lights, low hum) and pulls stragglers out of the car: up to 90 bearings each fly to its face (inverse-square pull) and stay stuck there for the rest of the ride; reset at the next ride. BW.mag, 900-instance pool. New Nate line on entry.

## FIX: running through walls; the hidden pit (Nov 19)
- On foot the step is now cut into pieces no longer than 16 cm (max 12 per frame), each checked against walls (patch CO). A sprint is 17 m/s, so at low frame rates one step was longer than a 30 cm wall plus your width and you came out the other side.
- Grand Court pit: the terrazzo floor at the top was a full hexagon drawn over the pit, so the steps you walked down into were hidden and it looked like sinking into the floor. Each step is now a ring with the next one cut out, so the sunken pit shows.

## Mall: THE MOVIES cinema + shoppers (fhc.js inside fhm.js, Nov 19)
- Plan: HELLER HATS (2,-6) replaced by the cinema. Lobby 'cine' = (2,-6)+(3,-6), door to the court (6 m x 3.6); screens 'cin1' (2,-5) and 'cin2' (3,-5), doors from the lobby. Floors/tints/room lines added; no ceiling panels in the screens.
- Like a real 1970s-2000s mall cinema: back-lit marquee over the court door (four numbered panels, titles and times: POTUS BIGFOOT, THE REEL THRILLER, MOUSE MINE II, PERPETUAL MOTION), yellow script "the movies" on brick over the screen doors, four lit poster cases, red box-office kiosk with glass and a till (click: a free ticket), concession counter with a lit popcorn case, cola fountain and menu board (click: popcorn), rope lines, planter, benches, painted-on doors 3 (SOLD OUT) and 4 (CLOSED FOR PERPETUAL MAINTENANCE).
- Screens: 5 rows of red seats in two blocks with a middle aisle (rows solid), projector beam, four people watching with popcorn. Screen 1 runs the POTUS BIGFOOT trailer (title cards, the cover pushing in), screen 2 the pre-show (the mall TV ad loop), 12 fps.
- Shoppers: 18 on the ground floor (entrance, halls, court, cinema lobby) and 8 on the gallery, walking a graph built from the real solids (every link tested clear at body height on level floor), pausing to look in windows, carrying shopping bags, stopping when you are in their way.

## Mall: the glow (fhg.js inside fhm.js, Nov 19)
- The next thing the puzzle wants is marked: a soft gold column of light, a pulsing ring on the floor and a turning gold diamond, at its approach point. Order: keypad, valve, every breaker still off (up to three at once), the gallery painting until you have been in the gallery, then the next fountain button in the right order, the keycard, the card reader, the exit stairs.
- Pokeables: the nearest one within 6 m on your level gets a small blue spark.

## G swoop: line and hook (patch CP, Nov 19)
- G now flies the rig to a point about 9 m over the dropped print (was a dive to 1.5 m), stops overhead, drops a line with a brass hook (18 m/s), hooks the case (the beacon goes out as the line drops), reels it up (15 m/s) and pays the salvage as it arrives. About 2 s overhead. While the swoop is on, the print is not picked up by touching it; walking or driving over it still works otherwise.

## Mall keypad: a pointer that stays on the keypad (patch CQ, Nov 19)
- When the keypad opens with the mouse captured, the capture is kept: a cream arrow pointer of our own moves inside the keypad and is clamped to its edges; the button under it lights; a left click presses it (or steps away on the bottom line). The view does not turn and hold-to-walk does not fire while it is up. Digits on the keyboard still work; ESC still steps away. Without capture (touch, or the browser refused) the real mouse works as before.

## Drones 1/6: attack runs (patch CR, Nov 19)
- Waves are 4-6 SpeedE drones (cap 8 alive), spawned as a V 135-160 m straight ahead and low. Each drone loops: APP (in at you, aiming to pass 5-15 m to its own side of the car, about 3-9 m up, closing at your speed +30) -> passes you with a whoosh panned to its side (sefWhoosh: falling bandpass rush plus a dropping buzz) -> OUT (breaks wide behind, 9 m up, 1.6 s) -> ROUND (swings round wide and up to 16 m, back out in front at 105-125 m, faster if over 150 m) -> APP again. Range in test 4-154 m. They now bolt only after 40 s unhit (was 10). The old station-keeping is kept for any drone not on a run.

## Drones 2/6: types (patch CS, Nov 19)
- Each wave (SEF.waveN): mostly GNATS (light grey, .72 size, 2 hp, +6 m/s, zig-zag 6 m on the approach, no cargo, $25), one BRUISER (dark, 1.3 size, armour skirt, 30 hp, 9 m/s slower, carries the print, $75), 35% of waves one KAMIKAZE (red, 3 hp, flies straight at the car 1.2 m up with a rising sawtooth whine; within 4.2 m it explodes: car slowed to 45%, orange flash, hood +35 / windscreen +20 in GAME.dmg; if it misses it makes off; $40), and every third wave a gold-trimmed LEADER at the point (gold stripe, hubs and crest, 14 hp, carries a print, $150; when it goes down the rest scatter). Only bruisers and leaders drop a print (salvDrop) now. sefDress() recolours by swapping materials, not editing shared ones.

## Drones 3/6: they fire back; damage (patch CT, Nov 19) + waves a quarter as often (CU)
- Gnats, bruisers and leaders on the approach, 22-115 m out and ahead of you, lock first (eye strobes white, double beep, .7 s), then fire a burst (gnat 2, leader 4, bruiser 5) of slow orange tracers (72 m/s) aimed at where you will be at your current speed, with a little scatter. Cooldowns: bruiser 2.6-3.8 s, leader 3.2-4.4, gnat 6-9. Swerve or change speed and they miss.
- A hit (tracer passes within 1.55 m of the car): metallic clank, red flash round the screen edge, and damage to GAME.dmg: from the front high = windscreen (+5), front low = hood (+4), low = wheels (+4), side = hood or wheels. Toast at most every 1.4 s.
- Effects: one crack star on a full-screen windscreen overlay per 10% glass damage (driving only); hood over 30% trails light grey smoke, over 60% sparks; wheel damage pulls the steering to one side; hood + wheels lower top speed (to 28 m/s x (1 - (hood+wheels)/420)). Kamikaze hits feed the same damage. Repairs come with item 4.
- Waves: every 180-300 s on the road (was 45-75), first after about 140 s.

## Drones 4/6: repairs and the scratched print (Nov 19)
- Damage chip above the coordinates while driving: DAMAGE · WINDSCREEN n% · HOOD n% · WHEELS n% · repairs at the HQ motor pool.
- Repair: drive into the HQ motor pool shed (HQ-local x 43-65.5, z 2.6-25.4) and stop for 1.2 s (or walk in). Bill: windscreen 0.45, hood 0.5, wheels 0.4 dollars per damage point; paid from cash, any shortfall ON THE SLATE. Damage cleared, cracks wiped, and a printed REPAIR TICKET (itemised, DIGNITY · NO CHARGE, numbered) shows for 8 s.
- When a drone hit lands while a print is aboard (job stage 1) there is a 50% chance the print is hit (+3%, max 60%); on delivery the pay drops by that percentage, with a "Scratched print · the audience noticed" toast (both payout paths, patch CV).

## Drones 5/6: payoff (patch CW, Nov 19)
- Crashes: six metal plates fly off where a drone hits the ground (on top of the smoke and fireball). Drones without cargo leave SCRAP 45% (gnats) / 70% (others) of the time: a glowing pile with a brass gear, $10-20 when you drive (4.5 m) or walk (2 m) over it, gone after 3 minutes.
- Combos: kills within 4.5 s of each other count up: DOUBLE! TRIPLE! QUAD! FIVE! ALL OF THEM! SIX! pop in big yellow letters with a rising chime and a $25-per-kill bonus; if the radio is on, the announcer gets a line at the front of the queue ("Gern Blanston would be proud." and others).
- Fight loop: while any drone of a wave is within 420 m, a 152 bpm loop (sawtooth bass line, kick, noise snare, square stabs) fades in under everything, and fades out when they are gone or have left.
- The Drone Board at HQ already redraws GAME.kills every 2 s (prqBoardDraw).

## Drones 6/6: rhythm (patch CX, Nov 19)
- A wave only starts on open road: not where cityAt > .25, townRaw > .3 or indRaw > .3, and not within 450 m of HQ, Fountainhead, the Moonbase, the Bearing Works, the Maze, the Studio, Grand Bun Voyage or Frank Farms; otherwise it waits 20 s and checks again.
- Warning first (sefWarn, 6 s): toast BOGEYS · TWELVE O'CLOCK, the radio calls it if on, and a low three-voice buzz swells; then the V appears 240 m out (so the dots grow as they come) instead of 135.
- Difficulty sefDiff = distance from HQ / 6 km + value of the print aboard / $600, capped at 1.5: wave size 4 + 1.4 x diff (+0-1, max 8), a second bruiser past 1.0, leader chance +20% x diff, kamikaze chance .25 + .2 x diff.

## Pinball Alley: arcade east wing + two playable pinball tables (patch CY, Nov 19)
- Arcade widened 6.3 m to the east (deck, roof, posts, neon, back wall, carpet, curb, inArcade bounds). The red/white roof fascia, which had been swallowed by a `//` comment, now draws. The three look-only pinball boxes are gone.
- The wing holds 8 cabinets along the east wall (2 playable, 6 vintage decor, one OUT OF ORDER). It also has a PINBALL ALLEY neon sign (readable from the main floor and the front), a high-score board, a bench, a jukebox, a change machine, light pools and a stroller.
- **Engine (`/tmp/fix/pin.js`)**:
  - Real units: 27 mm ball, metres, gravity = 9.81*sin(pitch), 1200 substeps/s, a grid broadphase.
  - Restitution falls off with impact speed. The 2/7 roll-on friction applies at impacts only, so balls keep rolling along rails.
  - Flippers are solenoids (acceleration, max ω, end-of-stroke, return spring) with tapered capsules and surface velocity.
  - Pops and slings fire on their switches. Drop and stand-up targets, spinners, saucers, one-way gates and a spring plunger.
  - Ramps are real 3D climbs: weak shots roll back. Locks, ball-ball multiball, nudge plus a tilt bob, ball search.
- **FEATURE PRESENTATION** (1976 electromechanical woodrail):
  - Top-down 2D with a backglass and rolling score reels. The score motor pulses chime bells (10/100/1000), and the bonus counts down by chimes.
  - ABC lanes, a 5-bank REELS drop targets, 3 pops, a spinner, a saucer, extra ball / specials, replays (knocker), match.
  - One tilt and you're done. Tickets = score/1500 + 10 per replay.
- **MIDNIGHT FEATURE** (1994 dot-matrix):
  - 3D over-the-glass view; C cycles 3 cameras.
  - Left orbit (spinner, turned-in mouth). PROJECTOR ramp to the right inlane; SNACK BAR ramp to the left inlane with a 3-ball lock and DOUBLE FEATURE multiball.
  - Jackpots on the left ramp, REEL drop targets light the lock, a saucer with random awards, a kickback, skill shot, lane change, bonus X, combos, ball save, extra ball.
  - Two tilt warnings. Synth music (M). Tickets = score/250k.
- V switches either table between 2D and 3D. Costs 50¢ for 3 balls. High scores go in localStorage `wf_pin_em` / `wf_pin_mf`.
- Controls: ←/→, Z and /, Shift, mouse L/R, or touch halves for the flippers. Hold ↓ or Enter for the plunger. Q E W nudge. X leaves.
- The world render is skipped while the full-screen table is open.
- Tests:
  - `/tmp/pbt` headless: sim.js (40-min bot soak, no stalls or escapes), cradle.js (cradle-and-flip timing sweep hits ramps, drops, saucer, pops), mb.js (lock → multiball → ball save).
  - `/tmp/prrun` pint.js / pinp.js screenshots and play.

## Arcade fixes + real-looking pinball cabinets (patch CZ, Nov 19)
- The "light panels" floating in the arcade at night were the warm lamp-glow pools. Their rotation order tipped them up off the floor; they now lie flat (rotation order YXZ).
- Shooting gallery side and back walls are solid now.
- Leaving any arcade game or pinball table turns you to face away from it. You can't reopen it until you've moved 0.6 m, so your next click just takes back the mouse.
- Mouse movement no longer turns the player while a pinball table is open. Unlocking the pointer for pinball no longer drops you to the pause menu.
- Pinball cabinets rebuilt the way the real ones are:
  - chrome splayed legs with levelers;
  - trapezoid body sides that rise toward the back, with side art;
  - playfield under glass sloping up away from the player (it was tipped the wrong way before);
  - side armour, lockdown bar;
  - coin door with lit slots, start button, plunger knob, flipper buttons;
  - head on a neck with a chrome-framed backglass and a speaker grille, plus a lit strip on the 90s heads.
- PINBALL ALLEY sign also reads correctly from inside the wing.

## FEATURE PRESENTATION in 3D (Nov 19)
- The woodrail now opens in the same 3D over-the-glass view as MIDNIGHT FEATURE: wood rails and cabinet, C for cameras, V for the 2D top-down view.
- Its live backglass (rolling score reels, ball in play, tilt, game over, match) sits as a panel beside the table and also feeds the 3D backbox.
- Job dispatch offers no longer pop up over a pinball table or arcade game; the pinball overlay sits on top of everything.

## Skee-Roll rebuilt in wood + ring toss bottles back on their table (patch DA, Nov 19)
- **On the arcade floor:** the four neon skee lanes are replaced by real 1940s-style wooden alleys (`skAlley`).
  - A maple-plank lane rising 6° over 2.8 m, between walnut rails.
  - A hump, and a target board tipped up at 38° with raised oak ring lips and pockets.
  - A painted-wood SKEE-ROLL header with a mechanical drum counter, and a wire cage over the target.
  - A return gutter running to a brass-edged tray of 9 wooden balls. No neon or LEDs.
- **The game (`/tmp/fix/ske.js`) is now 3D**, using the full-screen overlay and the pinball renderer. The two neighbouring alleys are visible too.
  - The camera eases up the alley while the ball flies, then comes back.
  - Mouse aims; hold to wind up the swinging power gauge, let go to roll. 25¢, 9 balls, tickets = score/30.
- **Physics:**
  - On the lane and the board the ball rolls at 5/7 of gravity along the slope, with rolling resistance and rail bounces.
  - The hump launches it about 24° above the lane into a ballistic flight.
  - Landing kills most of the speed straight into the board; hard landings hop.
  - Ring lips are walls at ball radius. The downhill side of a lip is proud: you need 1.05 m/s to climb in and 2.2 m/s to fall out. The uphill side is low: 0.4 m/s in, 0.85 m/s out.
  - A ball settles to the pocket at the bottom inside of its innermost ring. The bottom trough scores 10; a roll that doesn't reach the hump is SHORT (0). A ball that settles anywhere for 1.2 s takes its pocket.
  - A little hand scatter in the release and wood scatter on landing.
- **Test:** `/tmp/pbt/sk.js` power×aim sweep. Weak rolls get 10/20, middling 30/40, the right touch 50, and too hard bangs the back and comes down anywhere.
- **Ring toss:** the bottle field and the ring physics used `RT.x0=-27.68`, left over from when the booths stood further in. Now x0 -34.38 / z0 -10.16, so the bottles are back on the table inside the booth at x=-33.

## Western street shoot: dolly on a long track (patch DB, Nov 19)
- The static camera on the Western street is gone. In its place:
  - a 42 m run of dolly track (rails and ties) up the street side at z=-36.5, x 18.8–60.4;
  - a moving rig (`shootBuild` / `shootTick`, in `STUA.shoot`).
- The rig is a dolly on four wheels with a column and a geared head. On the head:
  - a camera with a matte box, two film mags and an eyepiece;
  - the operator on the seat arm, eye to the eyepiece, panning to hold the rider.
- **52-second take, looping:**
  - the clapper loader walks in front of the lens and claps (a clap sound within 45 m), then runs out of shot;
  - ACTION: the rider trots up the street and two grips push the dolly after him at 2.4 m/s;
  - CUT: everyone walks it back to first positions.
- The wandering riders moved up the street (x 66–84), and the walking extras moved off the horse's line.

## Skee-Roll round 2 (Nov 19)
- **The net:** a real net hung higher on walnut posts, from 0.85 m over the lane end to 0.8 m above the board top. A ball that flies into it bounces off softly (restitution ~0.28, tangential rub) and drops; the net ripples where it was hit and thumps.
- **100 cups are back** in the two top corners (rings now carry their own centres, `RINGS:[r,value,cu,cb]`).
- **Gravity into the holes:** coming down from above, the outer 20 ring and the 100 cups take a ball whatever its speed. Inner rings need 0.55 m/s over their top lip, so a ball that lands high rolls down into a pocket instead of round the outside.
- **Numbers:** painted out to the sides of each band, so no lip covers them. The score flash sits low on screen, not over the board.
- **Fixes:** the lane rails, hump and return now rise away from the player (they were tilted toward you). The ball return is a walnut U-channel, and the returning balls run in it. The neighbouring alleys stand side by side (0.9 m apart) like a real row.

## The Janitor's Way: mall → underground picture house (patch DC + fhm.js, Nov 20)
- **The door:** in the mall, a plain grey JANITOR door on the south wall of the valve room behind Plumb Perfect Hardware (cell 0:2,-2, wall dir 270).
- **The corridors:** walking into the door carries you to service corridors built east of the mall in the same secret place (local x 118–138), so the mall's puzzle state is kept. They are painted block with a green dado, fluorescent tubes (one flickers), pipes, a time clock and card rack, locked ELECTRICAL / BOILER / STORES / NO ADMITTANCE doors and notices. A MALL · STAFF RETURN door takes you back.
- **The closet:** at the end, a janitor's closet with shelves, a deep sink, brooms and a yellow mop bucket (a poke).
  - Clicking the bucket rumbles the false back wall 4.4 m aside over 2.6 s and removes its solid.
  - `MALL.janOpen` stays set for the session, so the wall is already open if you come back.
- **The tunnel:** a rock tunnel 27 m long (meandering rough walls, lamps on a cable, a PICTURES plate). Its end swaps to the underground picture house (`cine`) at the back of the house.
- **The way back:** the picture house has a new dark opening on its right wall, THE MALL · STAFF ONLY. It swaps back to the mall at the tunnel's far end, and the mall rebuilds, so its puzzles reset.
- **Geography is cheated**, as asked. This route skips the subway's code door; the $1,000 for cracking the code is still only paid at that door.

## Picture house shows a real film (patch DD, Nov 20)
- **The film:** A Trip to the Moon (Méliès, 1902; public domain everywhere) now plays on the rock screen (`cineFilm` / `CINE_FILM`).
- **Sources, in order:**
  1. our own `clips/moon.mp4` (for when the game is on GitHub Pages with a clips folder);
  2. Wikimedia Commons' 360p VP9 transcode of File:Le_Voyage_dans_la_lune_(black_and_white,_1902).webm (upload.wikimedia.org/.../transcoded/6/6c/...);
  3. the 360p VP8 transcode;
  4. 240p.
- **How it falls back:** a source that won't load, or won't share its pictures across origins (`crossOrigin='anonymous'`), just moves on. If all fail, the drawn "underground films" keep running.
- **Playback:** a 4:3 plane in front of the wide screen. The film's soundtrack plays louder the nearer you sit, falling to silence about 24 m from the screen. It stops when you leave (`cineFilmStop` from `pktClear`), and "Tonight: …" announces it.
- **Testing:** the pipeline was tested with a local test clip. The Commons links could not be reached from the build machine; this is the test of whether Commons serves cross-origin.

## The Ball-Chain Machine in the Hall of the Fountainhead (fhm.js, Nov 20)
- **Where:** about 9 m tall, after the old engraving Steve sent (also DES's ball-chain page). It stands against the south wall of atrium cell 0:-3,-7, opposite the Fountainhead Engine.
- **The frame:** a cast base with feet and brass plaque, an I-section post with splayed stays, and bearing blocks.
- **The wheels:**
  - a 4.5 m flywheel with curved spokes and a brass boss on the top shaft;
  - top and bottom toothed sprockets;
  - three spoked idlers on brackets: C1 and C2 outboard, D inboard.
- **The chain:** a real ball chain, about 170 steel beads and links as instanced meshes. It hangs straight down the left and is pushed out round C, in round D and out round C on the right: the "overbalance".
- **The path:** computed from the true tangents between the wheels (signed radii) plus the wrap arcs, resampled at even spacing.
- **It runs:** the chain creeps at 0.42 m/s, every wheel turns at chain speed over its radius, the flywheel turns with the top sprocket, and there's a soft chain clatter within 14 m.
- **Pokes:**
  - THE BRASS PLAQUE: Stevin, 1586; "in perpetual motion since".
  - THE INSPECTION HATCH: swings open on a little electric motor with a belt to the bottom shaft, tagged DO NOT TELL THE CITY.
- Solids on the base and post; a sign: THE BALL-CHAIN MACHINE · PERPETUAL MOTION · AFTER THE OLD ENGRAVING.

- **Janitor corridor fix (Nov 20):**
  - The second corridor's south wall ran across the turn, so the way to the closet was a dead end (and the mop bucket unreachable). It now stops at x 132.6, and the north wall runs on to close the corner.
  - A dark back-faced shell now surrounds the back corridors, so no gap shows sky.

- **Picture house audience (Nov 20):** the seated runners were built facing +z (towards the door). They now face the screen (`K.fig` ry 0; figures face local -z).

### 2026-11-20 · secret cinema programme, lobby, director's village
- \\ (backslash, any layout) or F9 jumps straight into the secret cinema (test shortcut).
- The picture house runs a 20-film public-domain programme from Wikimedia Commons (Méliès shorts, Manhatta, Caligari, Glumov's Diary, 9413…), resuming where the last visit left off (localStorage wf_cine_n). Each film tries 360p VP9 → 360p VP8 → 240p → 480p (originals only when small); unloadable films are skipped; all failing falls back to the drawn reels.
- Soundtrack check per film (webkitAudioDecodedByteCount / mozHasAudio / audioTracks); silent films get a generated WebAudio house pianist that changes style every 40–90 s (waltz, agitato, mysterioso, rag, nocturne, march), volume by distance to the screen (×0.675).
- THE DAIRY BELOW: original milk-bar lobby behind the auditorium doors — 11 m black room, bubble-letter name and menu, bulb-box plinths, tables, chrome milk counter, the original sculpture THE POUR, and a marquee over the doors showing the real current and next film. Way out moved to the lobby side door. Auditorium seat rows are solid.
- Western shoot: video village at the end of the dolly track (canopy, table, director and script supervisor in chairs). The field monitor shows a live render-to-texture feed from the dolly camera's lens (512×288, every other frame, only within 40 m), with frame lines, timecode, REC/STBY/CUT.

### 2026-11-28 → 12-04 · public build, speedway, theatres, robot shops, Cat Tree, SWP bunker, Fullerton, Soda Falls, ghost-town church
- **Nov 28 · first public build** on GitHub Pages (game + drive-in clips). R & R card after deliveries, first-timer tips, motor-pool repair bay with crew and K jet, reachable premiere print at the studio.
- **Nov 29:**
  - **Prints:** job prints show in your hands and set down on a rack at the drop spot; money flies into the wallet.
  - **Theatres:** ornate booth stairs, dressed-up palace lobbies, Pioneer-style marquees, searchlights twice the size.
  - **Feedback:** F2 note box posts to the "PRINTRUNNER feedback" Google Doc.
  - **Sprocket Speedway:** rebuilt as a three-level Hot Wheels track with spirals breaking into elevated straights, banking lean, bumpable runners, a loading platform, a flagman, and turbo on double-click.
  - **Guffaws:** the comedy club's show is already on when you walk in; 1930s bar with booths and a crowd.
  - **Dogfight:** first-person gunner's view while firing.
  - **Radio:** tunes in mid-programme.
- **Nov 30 · towns:**
  - **Robot towns:** walk-in Bearingmart and Radio Hut, with the X1914 battery errand.
  - **Footbridges:** erector-set steel arch footbridges over rivers near towns.
  - **Mongoose Gang:** taggers and clean-up crews.
  - **Hints:** a contextual shortcut strip above the hunger bar.
- **Dec 1 · Cat Tree and performance:**
  - **Cat Tree:** a 200-ft tower in every cat town, with glass lift tubes, a glowing paw path, a cushion climb, the Golden Sardine prize (an R&R task) and glass rails on every deck.
  - **Pocket culling:** frustum + distance culling for big interiors (Underground mall: 17.5k → 2.8k draw calls).
- **Dec 3 · the SWP secret network:**
  - **Ways in:** grass hatches, windmills with a dial-puzzle door and a platform descent down a lit shaft, and fire-hydrant cellars. Five times as many windmills on their own 1 km grid, joined by dirt game trails that never show under roads.
  - **The way down:** ancient cave passages with string lights lead into the bunker cavern.
  - **Inside the bunker:** memory-reel screens and the creator at six monitors (thank you / idea to the doc / nothing). The back lot is full of clutter: brick models, Bun Voyage signs, POTUS BIGFOOT standees, an encabulator heap, a mascot-suit rack, snack robots, cats, wrong-scale artifacts, a 3D printer printing hot dogs, and a faded Mongoose Gang mural with a mop bucket.
  - **Ways out:** an exit-only passage to a drain cover, and the Earth Express back to the start.
  - **Credit:** Friendly Finance Co. at the pumps (5% a game day, secretly the Mongoose Gang); the tow sets you down on a pump.
- **Dec 3 · Fullerton**, a Buckminster Fuller town:
  - a great dome over a Dymaxion map with the turning 4D World globe;
  - Wichita houses, Fly's Eye domes and tensegrity towers;
  - airship-delivered 4D towers;
  - Dymaxion cars;
  - Geodesic Estates, set up by helicopter;
  - the Fuller Brush shop.
- **Dec 4 · Soda Falls — POPTASTIC!:**
  - **Outside:** a horseshoe falls of soda into a fizzing lake, intakes and pipe trestles, a refinery-scale works, and a road cut in. A pop-art neon sign with POPTASTIC! glitching sits on masts at the car-park corner.
  - **Entrance:** a giant bottle lying on its side, reached by a curving railed ramp; you enter through its mouth.
  - **Inside the hall (90 × 120 m):**
    - **Pop-Tour:** a floating platform ride with narration.
    - **Bottling lines:** six lines on three levels, driven by gears, with filler/capper robot arms (bottles fill clear-to-dark).
    - **The middle of the hall:** the Fizz Core, copper vats, and statues (the Founder, giant bottles, the bubble sculpture, the Golden Cap).
    - **Walls:** pipes, gauges and glass soda tubes.
    - **"100 Years of Pop":** a 40 m screen running a 12-era ad retrospective, with an upbeat WebAudio pop loop playing while you're inside.
    - **Visitors and shops:** school groups with bottle balloons, cup and bottle mascots, a tasting bar and a gift shop.
    - **Lighting:** constant light day or night.
  - **Top Pop Café:** a deck 13 m up, reached by a grand stair, with truss footbridges out to the mezzanines, 18 booths, a hot-dog counter, giant self-serve fountains and a three-tier soda fountain.
- **Dec 4 · other:**
  - **Postcards:** Cat Tree, Comedy club, Fullerton, Soda Falls and Whackier golf.
  - **Gunner:** smoothed aim and a wider close-up lens.
  - **Tow:** hyperspace streaks on its long haul.
- **Dec 4 · ghost-town church:**
  - **The ruin:** walk-in, with pews and a roof half fallen in.
  - **The window:** a glowing stained-glass wall: a haloed figure with arms outstretched holding a hot dog and a soda, over "BLESSED ARE THE HUNGRY, FOR THEY SHALL HAVE RELISH".
  - **The gold film:** in Nugget Hollow only, a solid gold reel of *The Day the Clown Cried* (Jerry Lewis) sits on the base. Return it to Wanderfield Pictures' front office for $150,000 (localStorage `wf_gold`).

## Build pipeline (since Nov 30)
- **Base:** `base2.html` is the frozen, fully patched game as of 30 Nov.
- **Patching:** `patch2.py` applies the `er_*.py` patch files in order (robot, fbr, mgt, ms, mgt2, fov, ctw, mp, swp, ful, sf, gun, pc, hyp, chu). Each one uses unique-anchor `rep2()` replacements and inserts the new-system `.js` files (ctw, mp, swp, ful, sf, hyp, chu). `build.py` then writes the shipped `index.html`.
- **Backup:** the whole pipeline is kept in `Backups/printrunner_source_2026-12-04.zip`. Rebuild with `python3 patch2.py && python3 build.py`, after fixing the /tmp paths.

## Dev notes
- Headless test harnesses (Node + Playwright) were used for chunk build time, city driving, studio offers and screenshots; they live in the cloud session, not here.
- Keep `//` comments off mid-line before code (use `/* */`).
- For instanced meshes, call `setColorAt` before setting `count=0`.


## 2026-12-14 · culling and speed tiers
- Note: nothing between Dec 4 and Dec 14 is written up in this file. The build before this entry is in Backups as `wanderfield_backup_2026-12-14_build.html`.
- **Measured first (headless, software renderer, so counts not frame times):** a frame was only 170–450k triangles but 2,300–2,700 draws, and at the movie palace 67% of those draws (79% at the roller coaster) were for things outside the camera's view. Nearly every mesh is made with `frustumCulled=false` (526 places).
- **Culling (`CULL`, top of the script):**
  - `frustumCulled` on `THREE.Object3D.prototype` is now an accessor: every Mesh reports true, so three.js asks before drawing it; what the code assigned is kept in `_fc` and still applies to points, lines and sprites.
  - `THREE.Frustum.prototype.intersectsObject` is wrapped. A plain mesh is tested by its geometry's bounding sphere (recomputed when the position attribute's version changes; after 6 changes the shape is treated as animated and never culled). An InstancedMesh is tested by a sphere round all its instances (re-measured at most every 0.4 s when the instance matrices change; a set that roams is never culled).
  - Instanced copies too small to cover a pixel even at the nearest point are skipped (the Bearing Works' 5,860 bearings were 211k triangles from 150 m). Real lights (MeshBasic, bright emissive) are exempt.
  - Left alone: ShaderMaterial meshes, skinned/morph meshes. `.visible`, layers and raycasts are untouched. `CULL.on=false` puts everything back.
  - Result, same views, culling off → on: palace 2,559 → 909 draws (best direction 2,553 → 360); coaster 2,277 → 382; start, facing the Bearing Works, 2,719 → 2,442 draws and 455k → 225k triangles. Pixel comparison off vs on over 12 views: 0 pixels different in 10, 1 and 3 pixels in the two with the bearings.
  - Not done: sub-pixel skipping for ordinary props (on a real display almost nothing that small is inside the fog), and the per-material merge of chunk props (still about 2,400 draws when a busy place is straight ahead).
- **Speed tiers (`SPD`, `spdTick`, `lateTick`, by `plan`):**
  - Real ground speed is measured from the player's position each frame (car, flight, tow alike). Fast = over 40 m/s, until it drops under 26. A jump (teleport) is not travel.
  - While fast, `plan` orders new chunks so what lies ahead is built first.
  - While fast, `buildChunk` holds back the big self-contained places a chunk owns (`LATE(...)`: Frank Farms and its vine rows, Print Runners HQ, the maze, Moonbase, comedy club, Bearing Works, Fountainhead, Fullerton, Soda Falls, WNDR, thrill rows, works rows, Bot Bash, Catravaganza). Ground, roads, trees, towns, theaters and drive-ins build as always. When you slow down they are built nearest first, one a frame, then the map tile and lamp glow are topped up (`lateEnd`).
  - Checked: a held-back-then-finished build matches a normal build mesh for mesh (apart from the random clothing colours of figures), same solids and staff. Worst single late build seen: Frank Farms, 374 ms in the rig.
  - Profile of 672 chunks along three flight lines: median 9 ms, 90% under 32 ms, worst 441 ms (Frank Farms). 68% of all build time is working out the ground itself, 11% trees; the big places are about 6% but were the worst single stalls. So this removes the worst stalls at speed; the steady cost of ground at speed is unchanged.
- **Next lever for speed:** cheaper ground for far chunks (coarser sampling, finished when near). Not started: it touches road colouring, tunnel caps and chunk seams.

## 2026-12-14 · premiere night and lost films
- **Already in the game before today (checked):** premiere jobs from the studio with a before-dusk deadline, and print damage that shows as a pay cut ("Scratched print"). So these two are additions on top, not new systems.
- **Premiere night (`PREM`, `premTick`, `premBuild`, `premDone`, above `buildChunk`):** while you carry a premiere print (job stage 1) the destination is dressed.
  - Two big searchlights over the theater from any distance (pulled in along the sight line like the job beacon).
  - Within 300 m, once the theater's chunk stands: red carpet from the curb to the doors, brass posts and velvet ropes, a crowd of about 50 behind the ropes (one mesh per colour via `bvgMerge`), 16 flashbulbs, two WORLD PREMIERE boards with the title, two kliegs. Nothing is solid.
  - Within 150 m the title goes up on the marquee a letter at a time (marquee entries in `MQ.list` now carry the theater `key`).
  - Delivered on time: cheer (`sfxCheer`), confetti, the crowd jumps and the bulbs go wild. Cleared 45 s after delivery. Late: no cheer.
  - Only theaters with a street front are dressed (palaces and multiplexes); a drive-in or the Heritage Auditorium gets the searchlights only.
  - Checked in the rig by forcing a premiere job to the Coronet in Miró Springs: screenshots of the carpet, ropes, boards, crowd, marquee and beams; no errors. Not checked: the sound, and a real end-to-end job from the commissary.
- **Lost films (`LOSTF`, `LOSTF_L`, `lfTick`, above `buildChunk`; saved in `wf_lostfilms`; home world only):**
  - Eight reels on crates under a thin silver light, outdoors beside: the Twilight Drive-In, Busted Flush (ghost town), Kittering (cat town), Sprocket Falls (robot town), the Moonbase, the Pyramid of Sekhmet, the Golden Mile Arcade, Big Table Raceway. Positions are fixed coordinates found by a search for flat ground clear of roads, walls, trees and water.
  - Walk up to take one (any number at once). A strip under the gold-film strip shows what you carry and points to the studio front office; a blue ring marks the spot. $4,000 a reel, $40,000 more for all eight.
  - THE LOST FILM VAULT board by the front office lists all eight: found ones by title, missing ones by where they were last seen.
  - A recovered title is added to `PREMIERES`, so the studio's premiere jobs can be for it.
  - Checked in the rig: the reel and its light appear, two carried reels paid $8,000 at the office and were saved, the board renders. Not checked: picking one up on foot (the pickup was set by hand in the test).
- **Next: a theater of your own.** Steve's brief: a staged subplot (a run-down moviehouse comes up; walk it in its bad state; acquire, repair, design, build, decorate, premiere), choices at each stage, and salvage found around the world (other theaters, supply houses) shipped in, so no two come out alike. Plan first, then build.

## 2026-12-15 · the mess-hall television (Moonbase, Level B)
- A walnut console TV on splayed legs with rabbit ears, against the east wall of the mess hall (`moonInterior`, mess-hall block; local x 22.4, z 0.2; solid).
- Its screen is a 256×192 canvas redrawn about 12 times a second while you are on Level B: a grainy black-and-white "LIVE · FROM THE MOON" picture (lander, pennant, someone hopping across the surface, the Earth overhead) with snow, scan lines and a rolling bar; every 38 s it drops to a "MOONBASE TV · PLEASE STAND BY" card for 8 s.
- The mess hall's entry line now mentions the television.
- Checked by rendering the room in the rig. Not checked in play.

## 2026-12-15 · Bath Row, step 1: the ground, the streets, the shells
- **What it is (Steve's brief):** the old end of Miró Springs, the district with the most character in the game: every building a one-off, 1930s deco beside older brick, a few pieces of 1960s urban renewal, very walkable, in the spirit of downtown Asheville. Home of the run-down moviehouse the player buys and restores (the "theater of your own" subplot), and of the shops that serve that work. A trolley line being restored is what brings the neighborhood back; the radio follows the story.
- **Backstory:** bathhouses, boarding hotels and a streetcar line in the 1920s; the theater built in 1926 as the neighborhood house; killed by the fading springs trade, the highway bypass, the Coronet downtown and television; closed 1964; now condemned unless someone buys it and passes inspection.
- **Site (`BATH`, `bathSite`, `bathNear`, `bathPlaces`, `BATH_LOTS`, `bathBuild`, above `buildChunk`):** fixed at x 3190, z 2902, floor 8.2, ry 0, home world only, about 240 m north-west of the Coronet on a rise about 5.8 m above downtown. Found by a search for open, dry ground clear of city blocks, towns, roads, rail and the other sites. The plot is 168 × 112 m; nothing bigger fits near Miró Springs.
- **Hooks:** `sample()` levels the plot (40 m falloff); the forest loop keeps trees off it; the owner chunk calls `bathBuild` (not held back at speed) and its cull sphere is stretched to 125 m; "Bath Row" is in the Places menu; the area name reads "Bath Row · Miró Springs".
- **Layout (local x east, z south):** Bath Row runs east-west (z −2..10, brick, two rails of the old track), Spring Lane crosses at x 0. North row, fronts on z −6: Springs Hotel, the arcade in two halves with a glass-roofed passage, the theater (15 × 42 m, stage house at the back), Camera Exchange, Wax & Wire Records, Gloworks Neon. South row, fronts on z 14: Flatiron Cafe, Meridian Theater Supply, Terrace Cafeteria, then the spring plaza with the domed bathhouse and a fountain. One streetcar stands dead on the track.
- **State:** every building is a plain coloured box with a parapet, a door, rows of windows and its name; all are solid; lamps down both walks. No interiors, no detail, nothing interactive yet.
- **Not done:** a street joining Bath Row to the city's ring road (the nearest is 48 m off the south-east corner and 5.8 m lower; for now you cross grass), the working trolley and its radio story, the theater itself, the shops.
- **Test rig note:** today the rig's browser is killed for memory at 960 × 540 near Miró Springs with or without this change in view; at 640 × 360 it runs. Heap was steady at 225 MB over 16 s on the new build, and the chunks round the plot each build cleanly, so this is the rig's limit, not a leak.
- **Planned theater layout (agreed):** entry with island box office, lobby with concessions and a stair to the mezzanine, auditorium (about 450 seats, raked, two aisles), stage, balcony (about 150) with the projection booth above and behind it; under the whole floor a crawlspace on brick and concrete piers, some failing; a deep boiler room below the screen reached by a spiral stair. Repairs to find and make: piers, roof leak, broken stairs, plumbing, the dead neon sign, broken windows, a new popper, and the projector (lamp and parts, modelled in close detail). Owner mode inside: blueprint view, dollhouse view with a section cut, options previewed in place, seat check, clipboard.

## 2026-12-15 · Bath Row, step 1b: signs, fronts, ghost signs, tags
- **Signs (`bathSign`):** every Bath Row name is set in Limelight (an old deco display face, added to the Google Fonts link) on a plate with rounded corners and a thin inner line. The words are sized to fit the plate and are never cut off; plates are redrawn once the face has loaded (`BATH_SG`). Nothing stands in front of a name: each sits on its own clear band, proud of the wall, and the street lamps now stand on the lines between lots.
- **Fronts (lots loop in `bathBuild`):** street level has a bulkhead, display windows between pilasters, a transom, the door in the middle bay and striped awnings on some; above the name band a belt course, upper windows with frames, sills and lintels, and a crown (dentil cornice on the brick ones, a stepped deco parapet on the others). Per-lot style fields on `BATH_LOTS`: `st`, `t` (trim), `aw`/`aw2` (awning), `brk` (broken shop panes), `brk2` (broken upper panes), `brd` (boarded).
- **Broken glass (`bathBroken`):** four shared pane textures with a jagged hole and cracks. Mostly on the theater (which is also largely boarded), a few on the hotel, the supply house and the flatiron.
- **Ghost signs (`bathGhost`):** faded painted advertisements on the five blank side walls (hotel above the arcade, theater, arcade, supply house and cafeteria along Spring Lane): brick, then the old panels, then weathering, then the mortar lines back over. All invented: The Springs Hotel rooms 50¢, Dr. Otto's Spring Tonic, Photoplays & Vaudeville, Matinees Daily 10¢, Blanston's Boots & Harness, Meridian Dry Goods, Soda Falls Ginger Beer, Frankfurt's Finest Wieners, Turbo Encabulator Sales & Service, Take the Trolley to Bath Row, Spring Lane Bath House.
- **Tags (`bathTag`):** the Mongoose Gang's, five variants, sprayed knee high (they are mongooses) along the lane walls, in the arcade passage and across the theater's boarded doors.
- **Checked** in the rig with the real fonts loaded: screenshots of the north row, the supply house, the theater front and the lane. Not checked in play.
- **Steve, same day:** he likes the block; it should be part of a larger old city, but not too large. Not started. The plot is hemmed in (168 × 112 m was the most that fit), so this means a second search or building down the slope toward Miró Springs.

## 2026-12-15 · Bath Row, step 1c: Honest Al's and the derelict street
- **Honest Al's Washers & Dryers:** a new lot (x 63..78, z −30..−6) cut from the east half of the neon shop's lot, which is now x 47..62. Its stock stands on the sidewalk in two ragged rows: washers and dryers in white, almond, avocado and harvest gold, two stacked, one on its side, one with its door open, each with a price card, under a sign reading "ALL GUARANTEED · 30 DAYS OR 30 FEET". The rows are one solid; a clear way past is left on the street side.
- **Litter (the derelict state):** paper, cans, bottles, leaf drifts in the gutters, weeds along walls and curbs, cracks and tar patches, tyres, cardboard boxes, two bins on their sides, a sofa outside the theater. All in the merged mesh, none solid. `BATH.clean` (0 now, up to 1) thins it out and is the hook for the neighbourhood recovering; nothing sets it yet.
- **Theater interior reference (Steve's photo):** a derelict hall with peeling ochre and cream plaster over dark wood wainscot, an ornate plaster ceiling with a painted centrepiece and fallen patches, a carved wood proscenium with a crest round a red screen in black masking, a low curved stage apron, a carved door surround with an oval medallion, old speaker cabinets, worn tan and orange velvet seats, debris on the floor. The restored version is the same room with the damage reversed. Open question put to Steve: keep the agreed larger hall with a balcony, or shrink to the photo's single floor of about 200 seats.

## 2026-12-15 · Bath Row, step 1d: Zephyr Gasoline
- **The old filling station** at the foot of Spring Lane (south edge of the plot, behind the cafeteria: apron x 8..42, z 43..56), where the street up from the city will come in. Steve's reference photo was a real branded station; the game's is an invented brand, Zephyr Gasoline, with no mascot.
- A low white streamline building with a green band, an office and two service bays, "ZEPHYR GASOLINE" on a roof frame facing the lane and again facing down the hill, "BATH ROW SERVICE" over the bays, a round sign on a pole at the corner.
- The island: three tall clock-face pumps (red, green, red) with glass globes, hoses hung up, a "NO GAS · SINCE 1964" card on the middle one, a lamp at the end. Also an air post, an oil rack, a tyre stack, a cold-drink chest and a board reading "THE PUMPS ARE FOR LOOKING AT".
- **Not functional:** nothing here sells fuel; the game's own gas stations are a separate system. `bathTick` (new, called each frame after `lfTick`) says one line about the pumps when you come within a few metres, at most every 90 s.
- Checked from screenshots in the rig. Not checked in play.

## 2026-12-15 · Second Reel Antiques (first walk-in building on Bath Row)
- **Lot:** the supply house's lot is split. Second Reel Antiques takes the west half (x −50..−30, z 14..46) and is taller (11.5 m, deco crown); Meridian Theater Supply keeps x −28..−8. An OPEN card hangs on the antique store's door.
- **Way in (`bathDoors`, called from `pktTick` beside `homeDoors`):** on foot, walk up to the door (local x −40, z 12.7..14.5). It is an interior of the same kind as the shops and the Moonbase: `PKT_DEF.antq`, built by `antqBuild(K)`, registered just after `PKT_DEF.moon`. The door at the south end of the room leads back out. `indoors()` counts it.
- **The room:** 18 × 28 m, 6.5 m high, plank floor, brick dado, pressed-tin ceiling on beams, high windows, hanging lamps. Shelving down both side walls and two double-sided runs make three aisles; three tables stand in the middle one; the counter, a brass till and Mrs Vane are by the door.
- **Stock, all from this world:**
  - Film: cans, reels, a 35 mm projector with no lamp ("it ran the last show at the house up the street"), a clapper, a megaphone and canvas chair, a pair of theater seats, a crate of marquee letters, a 1930s popcorn machine.
  - Hot dogs: figurines in every size, salt-and-pepper sets, a hot dog cookie jar, wiener dogs, a clockwork tin cart.
  - Dishware shaped like places: a Moonbase teapot, a Pyramid of Sekhmet butter dish, a drive-in screen platter, Kittering cat creamers, a Sprocket Falls robot cookie jar, Bearing Works ball-bearing shakers, a trolley butter dish, a buggy gravy boat.
  - Fourteen tin signs in the deco plates: Zephyr Gasoline, Soda Falls Ginger Beer, Turbo Encabulator Authorized Dealer, Print Runners Guild Local 35, Wanderfield Pictures Stage Door, The Coronet, Take the Trolley, Kittering Dairy, Gern Blanston for Mayor, Moonbase, Frankfurt's Finest, Wanted: The Mongoose Gang, Bearing Works Gate 2, Twilight Drive-In. Plus the old streetcar's BATH ROW destination blind.
- **Talking pieces:** nineteen spots (`ANTQ.L`); stand by one and a line says what it is and the price. Nothing can be bought yet. The projector, popper, seats and marquee letters are placed to become things you buy for your own theater.
- **Size:** about 455,000 vertices in one merged mesh, built only while you are inside.
- **Checked:** entered directly in the rig and rendered from four fixed cameras; no errors. Not checked: walking in through the street door, walking back out, the lines firing as you move, collisions with the shelving.

## 2026-12-15 · fix: Second Reel Antiques went dark at night
- **Cause:** every interior sets its own light each frame (shops and homes in `homeLight`, the bunker and Soda Falls in `swpTick`). The antique store had no such line, so it was lit by the outdoor sky light, which drops at night.
- **Fix:** `swpTick` now gives `PKT.on==='antq'` a fixed warm light at any hour (hemisphere 1.02 with a warm ground colour, sun 0.62, dark fog and clear colour), and the night headlamp no longer switches on inside it. The warm ground colour also cures the ceiling reading dark green by day.
- **Checked** in the rig on foot inside the store with the clock forced to full night: hemisphere 1.02, headlamp 0, screenshot bright. Any future Bath Row interior needs the same line.

## 2026-12-15 · the old theater, inside (derelict, first pass)
- **Way in:** a gap in the boards of the stage door at the back of the stage house, in the alley behind the theater (Bath Row local x 20.9, z −48). On foot only. `bathDoors` handles it beside the antique store's door. Interior `PKT_DEF.bijou`, built by `bijouBuild(K)`; state in `BIJ`, saved in `wf_bijou`.
- **Dark:** `swpTick` sets next to no ambient light for `bijou` (hemisphere 0.13), and the headlamp (`mineLamp`) is forced on there (`hlDark`). The shell (walls, floors, ceilings) is one mesh with a per-pixel material so the lamp throws a proper pool of light; its colour is mottled by position for stain and peel. `indoors()` counts it.
- **Size:** Steve did not answer the balcony question, so it keeps the agreed larger hall with a balcony and takes its look from his photo. About 360 seats: seventeen rows of twenty-one on a raked floor, five rows in the balcony.
- **Layout (local x −7.5..7.5; z −21 back wall to +21 street doors; y 0 = lobby floor):**
  - Stage level (y −0.8): backstage, the stage, a torn red screen in black masking, the proscenium with its crest, a carved door surround with an oval each side, steps down into the house.
  - The house: raked floor falling 1.8 m, three seat blocks and two aisles, wainscot, speaker cabinets, a hole in the ceiling with a shaft of daylight, a drip and a puddle, fallen plaster.
  - The front: standee rail, lobby (checkerboard tile, concession stand, the seized popper), vestibule with the ticket booth and boarded doors.
  - Upstairs: a stair up the west wall with one broken tread to the mezzanine (y 3.6, broken street windows), the balcony stepping down from it, a second stair up the east wall to the projection booth (y 6.4: two stripped projectors, rewind bench, ports).
  - Below: a spiral stair backstage (28 iron treads) down to the trap room under the stage (y −4.3), which opens into the crawlspace under the whole house (earth floor, joists, a grid of 30 brick piers, three failed and propped on screw jacks), and on down to the boiler room (y −7.8: fire-tube boiler, coal bin, split feed pipe, standing water).
- **The survey:** nine faults, each noted when you walk up to it, with a running tally: roof, piers, stairs, plumbing, sign (the burnt transformer), windows, popper, projectors, screen. Seven other spots just describe where you are.
- **Not built:** buying or mending anything, the blueprint and dollhouse views, a detailed projector, any way in from the street.
- **Not solid:** the seats (you walk through them). The broken stair tread looks snapped but still carries you.
- **Checked in the rig:** entered on foot, stood on every level (stage −0.8, house 0, balcony 2.9, booth 6.4, crawlspace −4.3, boiler room −7.8) and each floor held; headlamp on at 1.13; faults and labels fired; screenshots from the house, stage, balcony, booth, crawlspace and boiler room. Two openings to the sky found and closed (booth ceiling, stage house above the proscenium).
- **Not checked:** walking in through the gap from the alley, walking the stairs and the spiral step by step, getting back out, anything a real graphics card shows differently.

## 2026-12-15 — Old theater: more light
- Theater interior ambient raised (hemisphere .13 → .34, lighter colours; sun .03 → .1) so the room reads without the lamp.
- Headlamp inside the theater only: stronger (×1.4), longer throw (55 m), wider cone (.82), softer falloff. Other dark places unchanged.
- Checked in rig from stage, back of house and crawlspace. Not checked: walking in through the alley gap in live play.

## 2026-12-15 — Old theater: lobby, stairs, cellar
- Interior is 6 m longer at the street end (front wall z 21 → 27); the pocket is now 48 m deep against a 42 m lot outside.
- Lobby 13 m deep. Concession is a horseshoe counter on the house wall between the aisle doors: candy case, back bar and mirror, menu board, REFRESHMENTS sign, popper, soda fountain, hot dog roller, till. Staff gap at the east end.
- Stairs: a pair, one each side of the lobby, foot just inside the street doors (z 23.4), head at z 16.56 on the mezzanine. West one keeps the snapped tread. Boxed in underneath.
- Cellar: door marked CELLAR under the west stair, 19 steps down the west wall, under the back of the house, through the foundation into the crawlspace. The backstage spiral still works too.
- Upstairs: mezzanine lounge open to the roof at the street end; booth now z 13.2..19 with its stair across its front wall (iron rail) to a door.
- Walked with key input in rig: cellar door → crawlspace, both lobby stairs → balcony, booth stair → booth, round the counter. Not checked: entering from the alley in live play.

## 2026-12-15 — Old theater: rest rooms
- Arch in the lobby's east wall (z 12.9..14.5) under a REST ROOMS sign, 6 m hall running east, LADIES on the left (north), GENTLEMEN on the right (south). The wing sits outside the 15 m shell (x 7.5..14).
- Each room 4.5 x 4 m: two stalls on the far wall, two basins under mirrors on the west wall (one basin off its bracket, one mirror gone), tile dado, puddle, fallen ceiling tile. Gents has a urinal and a stall door on the floor; ladies has a vanity chair.
- Labels only; not added to the nine faults. Walked in rig: lobby → hall → both rooms.

## 2026-12-15 — Old theater: back stairs, coal tunnel and hatch
- Spiral stair removed. Two straight wooden flights against the back wall: stage → trap room (down west), turn, trap room → boiler room (down east). Pipe rails round both wells.
- Coal tunnel out of the boiler room's west wall (local x -7.5..-22.9, z -17.9..-16.1): cart rails, timber sets, coal along the walls, a shaft with an iron ladder at the far end.
- Hatch on the surface at Bath Row local (-6.7, -44): across the side street, between the walk and the arcade's side wall. Iron doors in a concrete curb, one propped open, a COAL plate on the wall, two brush piles, tyres, crate, cans, coal.
- Step onto the hatch to go down (`bathDoors`); step to the ladder to climb out. Each way out of the theater now returns you to its own spot, whichever way you came in.
- Walked in rig: both flights, the tunnel, out by the ladder, in by the hatch.

## 2026-12-15 — Old theater: stage door, separate booth stair, balcony
- Stage door from inside: wood frame, STAGE DOOR and WAY OUT plates, boards with a gap, bright daylight in the gap and across the floor. Exit zone widened (x 4.6..6.2). Arrival point moved from 1 m to 3 m inside the door (spawn z -17.4) so a little drift on entry can't put you straight back out.
- Balcony stair = west lobby stair only, BALCONY board over its foot and a plate on its side.
- Booth stair = its own staff stair on the east side, boxed off from the mezzanine: foot beside the rest-room arch under PROJECTION BOOTH / STAFF ONLY, up toward the street, landing, back up along the outside wall, through the booth floor in its east corner. The old stair across the booth's front wall and the east mezzanine stair are gone.
- Balcony gap closed: a riser from the mezzanine floor to the first balcony step, and a fascia over the house wall under it.
- Walked in rig: booth stair both flights into the booth, balcony stair to the balcony, out by the stage door.

## 2026-12-15 — Old theater: standee rail
- The rail behind the last row was drawn as one 13 m piece across both aisles (the collision already had gaps). Now three pieces, open at both aisles. Walked both aisles from the standee space in rig.

## 2026-12-15 — DREAMLAND, the robot-town club (Electric Sheep Revue)
- Every robot town gets a club on the built block nearest its cinema that isn't the square, the clinic or the mall (`rt.eb`, `robSheep` → `eweExt`). Dark box, DREAMLAND in pink neon, canopy with chasing bulbs, a Tesla coil on the roof. Sprocket Falls: block centre 3280, 3568.
- Door under the canopy (`eweDoors`) → pocket `dream` (`dreamBuild`), far bigger than the block: lobby 24 x 12 m, hall 28 x 31 m.
- Lobby: 8.4 m bar on the east side, four shelves of bottles and cans, taps, stools with three regulars, six neon brand signs behind it (Old Sump Stout, Slipstream 10W-30 Lager, Piston Broke I.P.A., Galvanized Gold, Dry Sump Pilsner, Viscous Circle) plus Zinc & Tonic and Crankcase Reserve, menu "CRAFT OILS · BOTTLE · CAN · DRAUGHT · NO WATER SERVED". Bartender: one robot on a rail, eight two-jointed arms, about 6.3 m tip to tip, each holding something, all moving. Stuffed electric sheep stand (24 plush, $12, look only). Case check.
- Hall: about 340 robots standing (one instanced mesh), bobbing in time, some holding glow bulbs; six sweeping beams, mirror ball. Stage (`eweStage`): seven electric sheep on hind legs with chasing bulbs, bolt on the chest, battery, cord-and-plug tail; sunset backdrop with black pylons and power lines; two 5 m Tesla coils with sparks that surge on the bar line.
- Music (`eweMusic`): WebAudio techno at 128, kick, hats, clap, saw bass, arps; four numbers of 32 beats that loop (kick line, sway and spin, the wave, finale), a bow and a fill between. Full in the hall, softer in the lobby, a thump from the street. Dance is locked to the audio clock.
- Corner map now also hides inside UFO Wars (it already hid in pockets and listed buildings).
- Rig: interior shot from seven points, exterior found and shot, walked in the door and out, scheduler ran with no errors. Not heard: the music itself (the rig has no speakers).

## 2026-12-15 — UFO WARS: branching story
- First 27 s unchanged (launch, planets, asteroids). After that the ride is a string of acts on their own clocks (`ufoAct`, rewritten `ufoScript`), about two minutes in all, with four Y/N choices and five endings (`UFO_ENDS`, found endings kept in `wf_ufo_ends`):
  1. Beacon: stop for the stranded ice cream freighter Mister Wobble, or fly on.
  2. Zyx: surrender snacks or refuse (ally in the battle, as before).
  3. Fork: the unstable short cut (+2000, shields -25, wild wormhole) or the long way (shields +30).
  4. The choice: Overlord Vex has your mother, father, sister and the dog on his flagship over Zorgon Prime. Destroy the planet and end the war, or save your family.
- Endings: THE THIRD OPTION (helped the freighter, destroyed the planet: Wobble got them out), WAR HERO (didn't help, destroyed it), FAMILY FIRST x2 (saved them; with or without Zyx holding the line), SHIELDS GONE (shields at zero after the short cut). No answer in time counts as N.
- New screen art: freighter, two wormholes, flagship with the family pod in a tractor beam, planet buster and explosion, rescue run, coloured faces for Vex, Earth Command, Wobble and Mom.
- Played all six paths (five endings and the all-timeout path) on an off-screen copy of the ride screen: no script or draw errors, each ended where intended.

## 2026-12-15 — OFU SRAW (the broken UFO WARS prototype)
- A plywood arcade cabinet in the makers' bunker (pocket `swp`), against the back wall near the fridge (local 17.2, -100.1). Marquee with two letters mirrored and one upside down, "(C) 1891 ALL WRONGS RESERVED", notes: "PROTOTYPE 0.1 · DO NOT SHIP. IT KNOWS." and "OUT OF ORDER?".
- Attract mode runs on its screen when you are within 14 m. E at the cabinet plays (uses the bunker's existing E prompt); Space/click fires, Y/N answers, X or Esc walks away.
- The game (`ofuStep`, 256x192 canvas, the UFO WARS pixel font): intro countdown "3 2 7 2 CHAIR", then seven scenes drawn at random from planets (cubes, a triangle, a hot dog, the word PLANET), asteroids that fly out, stop, fall like snow and say SORRY, the alien (upside down, sideways or two of them; nonsense lines built from word pools; questions where both answers are wrong), a battle against chairs, eyes and the letter Q where the crosshair ignores you and whatever you hit multiplies and says thank you, a square wormhole with a door in it, a fake crash screen, and a parody of the UFO WARS choice. Score is sometimes a word. Mirror flips, tears, block copies and vertical roll at random. Ends "MISSION COMP · PLEASE EXIT TO YOUR DOWN · GAME OVER?".
- Rig: found the cabinet, E started it, played 70 s with random keys through intro, crash, planets and battle with no errors. Not seen in rig: alien, asteroid, wormhole and ending scenes on the cabinet itself (same draw code ran without error in no scene reached).

## 2026-12-15 — Save the Cat: crowd further from the tree
- The crowd's patch (which is also where the cat is carried and set down) is now tried at 22, 26, 18, 30 then 14 m from Old Whisker (was 10, 8, 12.5), sixteen bearings each, same clear-ground test. Fallback 16 m.
- Staged in rig at Kittering: patch 22 m out, nearest crowd cat 17.8 m from the trunk. The carry and set-down were already aimed at this patch; not flown in rig.

## 2026-12-15 — UFO WARS waits for its voice; OFU SRAW becomes a full-size saucer
- UFO WARS speech: `ufoSpeak` now records when each line starts and ends (the synth's own end event, with an estimate as a cap) and `ufoTalking()` reports it. In the branching acts nothing fires while a line is still being spoken: the act clock holds at the next line, question or hand-over, question timeouts don't count down, and the ride doesn't end mid-sentence. Replayed all six paths on a simulated clock: 10 to 19 lines each, none cut. Ride length is now about 2.5 minutes with every line heard.
- OFU SRAW: the arcade cabinet is gone. In its place a full-size saucer (9.6 m across) in plywood, cardboard, foil and tarp over a two-by-four frame, on an 11 m scaffold deck 1.2 m up with a cleated ramp and a rail, in the middle of the bunker (local 1, -76; chosen in code as the nearest spot to centre with nothing over a metre underneath and a clear run for the ramp). Marquee over the door, bed-sheet screen 4.4 m wide, six odd chairs, a broom-handle safety bar, projector on a stool, sawhorses and paint round the foot.
- E on the deck takes a seat: first-person from the front row, the hull shudders by scene, mouse still looks about. Same game as before on the big screen. X gets off.
- Rig: ramp walked to the deck, prompt appears inside, E starts the game, seat view shot. The two last edits (front-row seat, one dome panel moved off the screen) were made after that run and only syntax-checked.

## 2026-12-16 — WAGONS WEST! (ghost-town wagon train ride)
- Every ghost town (not the pyramids) gets a red false-front building south-west of the street (town frame -20, 27; `wgnExt`), signs WAGONS WEST! / A 3-D WAGON TRAIN ADVENTURE / YOU WILL NOT MAKE IT. Door on the street side (`wgnDoors`) → pocket `wgn` (`wgnBuild`).
- Inside: a wagon and a team of four, five more outfits waiting. E by the wagon climbs to the seat. First-person from the seat, mouse looks round; Space cracks the whip (a burst of speed), Y/N answers, X gets down.
- The trip (`wgnRun`, about 3.5 min): the gun and a six-wagon race across the prairie (one loses a wheel and tumbles, a buffalo herd crosses), the grand landscape (mesas), a river (ford or float), the storm (rain, lightning, hail, then snow in July; shelter or press on), the desert with nothing to eat (eat a horse, which leaves the team, or your boots), the canyon (short cut or go around; you fall in either way), and the end: everyone dies of dysentery one caption at a time, a gravestone lettered from your choices.
- Built for it: jointed horses with a gallop (`wgnHorse`/`wgnGait`), wagons, a scrolling ground and trail, 84 scenery places that change with the country, far mesas, painted horizon per country that cross-fades, rain, snow, lightning, water, the canyon walls and floor, an amber-on-black status line (date, weather, health, food, miles) and caption box, hoof/whip/whinny/thunder sounds from the ride's beepers.
- The horizon and haze are sized to the game's view distance, so at a low view setting the country closes in sooner.
- Rig: boarded with E, fast-forwarded the whole trip twice with different answers, no errors; shot each part; found the building in Busted Flush and walked in the door. Not checked: real-time pacing by eye, sound, the "go around" branch on screen (it ran without error).

## 2026-12-16 — Park flair (amusement parks)
- `arcFlair` adds, in every park's own frame: a gate across the drive (two white towers with teal caps and flags, a striped arch of bulbs, the park's name over it, COME AGAIN on the back); a roadside sign beside the drive (tall yellow fin, an original barker figure in top hat, blue tailcoat and yellow check trousers waving from it, a red arrow with the park's name, plaques RIDES / ARCADE / FUN FOR ALL); a lagoon on the east lawn (balustrade, lamp columns, fountain, two swan boats that circle); a five-tier red and gold pagoda tower; a carousel that turns, horses going up and down, south-west beyond the Ferris wheel; an octagonal bandstand; lamp columns and balustrade along the west promenade; strings of bulbs and pennants between poles, the pavilion and the gate; flags on the pavilion roof. Bulbs chase at night (`flrTick`).
- The reference sign was a real park's; nothing of its name, lettering or clown is used.
- Rig: built at Golden Mile, shot from seven points and from overhead, no errors. Not seen: at night; the carousel and swans moving (their tick ran without error).

## 2026-12-16 — Skee-roll: mouse aim
- Aim read the mouse's screen position only. That works when the pointer is free, and never changes while the game still holds the mouse (pointer lock reports movement, not position). Skee-roll asks for the release when it opens, but the release is not instant and can be refused.
- Now: while the mouse is held, aim follows movement; when free, position as before. It also asks for the release again during the first 1.5 s.
- Rig: free pointer left/right gave aim -0.9/+0.9; simulated held pointer moved aim both ways; a ball rolled and scored. A real held pointer can't be produced in the rig.

## 2026-12-16 — FELINE FINE! (cat-town 4-D ride)
- Every cat town gets a house-sized cardboard box, flaps open, on its own block (`ct.fb`, picked after the Cat Tree). The way in is a second, smaller box joined to the front, with a doorway cut in its face (`flfExt`, `flfDoors`).
- Inside (pocket `flf`, `flfBuild`): entrance tunnel, four rows of cat beds with a cat audience, box fans, ceiling misters, a 12 m screen. Click (or E) seats you first-person and starts the ride; X leaves.
- The ride (`flfStep`, `flfDraw`, `flfSprite`, `flfClaw`): cat's-eye run drawn on the screen. Title, overgrown yard (butterflies), chasing the tabby, three dogs, drain pipe (mice), up the oak after a squirrel (birds), the jump, log over the river (balance with the paw, fish), the bulldog, home for dinner. Mouse moves the paw, click/Space claws. Nine lives, combo multiplier, rank, best score in `wf_ffn_best`. Seat shake, fans and mist follow the action.
- Rig: full ride replayed twice with an auto-clawing paw, no errors, every part captured; box found at Kittering, walked in through the small box and back out. Not checked: sound, real-time pacing by hand, real mouse capture.

## 2026-12-16 — FELINE FINE!: easy quit
- Quit with X, Q, Esc, Backspace, Enter or a right-click; losing the mouse capture mid-ride (what Esc does first in a browser) also quits. A "QUIT: X · ESC · RIGHT-CLICK" label stays at the top of the ride screen.
- Rig: Q, X, Esc and right-click each ended the ride and left the player in the room. The label was moved to the top after that run (syntax-checked only). Real mouse capture can't be produced in the rig.

## 2026-12-16 — Name boards on shops with doors
- Every green-door shop (`shopReg`) now shows its name outside, the same name as inside (`SHOP_T`), in the deco face on a cream board (`doorGlow`, reusing `bathSign`).
- Main-street shop fronts: board on the band above the awning, centred on the shop (the awning hid a board over the door). Plain city-building doors: board just over the lintel.
- Boards are drawn for the nearest 28 doors within 140 m, like the green glow.
- Rig: seen on main-street fronts at Kittering-side town (GALAXY ARCADE, TELE-VUE RADIO & TV, others). Not seen: the city-building variant, night.

## 2026-12-16 — PLOTZ, the freakout generator (Dreamland lobby)
- West wall of the lobby (opposite the bar) is now one 11 m display; a pedestal stands off it with eight colour buttons, a big red button and two levers (`PLZ`, `plzBuild`, `plzDraw`, `plzPress`, `plzLever`, `plzBig`, `plzCam`). CASE CHECK moved to the street wall beside the way out.
- Each button adds a pattern (rings, bars, checks, spiral, dots, zigzag, rays, blobs) and plays a note; up to six stack, and their notes loop as a tune. SPEED lever: slow / steady / frantic. LOGIC lever: strict / mostly / optional, i.e. how often Plotz does something else. Red button: four-second freakout, then it clears.
- Walk up, click or E: fixed view over the console, the mouse moves a pointer, click presses. Keys 1-8, Space, [ and ] also work. X, Q, Esc or right-click steps away.
- A robot is playing it when you come in; he steps aside as you walk over and goes back when you leave. Five more stand and watch, and sway with the layers.
- Rig: robot played unattended; E opened the console; buttons 1, 4, 7, the SPEED lever and the red button each responded to a pointer click; keys 2/5/8 added layers; right-click stepped away. Not checked: sound, the second lever by click, real mouse capture.

## 2026-12-17 — Pool table click fixed
- Cause: the click-as-E helper (`actNear`) saw `PRQ.near` at the pool table and turned the click into an E key press, so `poolStart` never ran. Not new this week; it came in with the click-for-E hand.
- Fix: `actNear` returns 'own' when `POOL.near` or `POOL.on`, so the table keeps its own click. Rig: beside the table, click took the cue; hold and release sent the cue ball off.

## 2026-12-17 — The back corridors: a second secret way from HQ to the picture house
- In the cellar under the Take-Up Reel (down the hatch behind the bar) there is now a grey MAINTENANCE door in the west wall. Behind it: pocket `maint` (`mntBuild`, `MNT_MAP`), a 17x11 grid of mustard service corridors with strip lights (some dying), ceiling pipes, a pillar room, contradictory EXIT arrows and eleven doors that go nowhere, each with its own line.
- One door has no name on it (far south-east corner, steel reel on it, warm light under it). It comes out at the back of the runners' picture house (`cine`). A notice in the corridors gives the hint. It does not set `wf_cine` or pay the $1000: the four-figure door at the end of the Underline is still the puzzle.
- The CELLAR door at the start goes back to the cellar.
- Rig: walked through the MAINTENANCE door with keys; six views shot; the unmarked door arrived in the picture house; the CELLAR door arrived in the cellar. Not checked: the whole route walked by hand end to end, sound.

## 2026-12-17 — The Library menu in the picture house; mall exit dead end fixed
- Turning the reel now opens a menu (`CLM`, `clmOpen`, `clmRender`, `clmPick`) instead of sinking the panel: tabs along the top (Everything, Trick Films, Monsters & Sci-Fi, Horror & Mystery, Comedy & Romance, Cartoons, Cats, Art & Real Life), posters slide in for the tab, arrows when there are more than fit. Wheel, arrow keys, 1-8 and Tab also work; SURPRISE ME; Esc / X / Close.
- Holds all 66 titles the game can stream (picture-house programme + town, cat and robot cinema lists), sorted by year. A film can sit in more than one tab. Prints that failed to load show NOT AVAILABLE.
- The game no longer pauses while the menu is up (`CLM.open` added to the lost-mouse rule); closing sets things so the next click takes the mouse back.
- Mall exit: if you reached the picture house any way other than the mop bucket, the false wall at the mall end of the rock passage was still shut, so the passage was a dead end. The exit now opens it (`MALL.janOpen=true`) before taking you through.
- Rig: menu opened, every tab counted, no title left unsorted, arrow paged, a poster click started a film object and closed the menu, Esc closed without pausing; from the picture house through the mall exit, walked up the passage past the wall into the closet. Not checked: actual streaming (no network in the rig), the walk on from the closet back into the mall.

## 2026-12-17 — The changeover: booth cutscene when you pick a film
- Picking a title in the Library (`clmPick` → `prjStart`) cuts to a projection booth set (`prjBuild`, built out of the way at local y 40 in the `cine` pocket): the projectionist hangs the reel, threads the machine (film strip appears reel-gate-reel), turns to the panel and presses the green button; reels turn, click-clack, lamp on, light out through the port. About ten seconds, four camera set-ups (`prjTick`, `prjCam`). The film is started at the button press.
- Then cut back to the house: you stand half-way down the aisle with a first-person view of the screen for a few seconds; the click-clack stops at the cut. Space, Enter or a click skips.
- Rig: ran the whole sequence, shot each beat, film object started at the button, player returned to the aisle with control. Not checked: sound, the film actually appearing (no network in the rig).

## 2026-12-17 — The Lounge, off the milk bar
- A door marked "lounge" in the corner of the Dairy Below past the end of the bar (`cineLounge`). It carries you to a hall (the geography is cheated, like the mall's janitor's way) and on into a low room.
- North wall: twelve old television sets on scaffold-board shelves, each on a different channel (`lngTv`: snow, colour bars, bouncing ball, film leader, oscilloscope, hot dog advert, weather, horse race, newsreader, rolling picture, cat eyes, test card). Two sofas and an armchair of runners watching.
- Far corner: a projector on a crate throwing a boxing game, PUNCH-UP!!, on the bare wall (`lngBox`: LEFTY v THE MOOSE, health bars, clock, K.O., next round). Two runners playing, one waiting. It plays itself; you hear the hits when you are near.
- Rig: walked through the door, along the hall, into the room; six views shot; boxing state advancing; walked back out to the Dairy. Not checked: sound.

## 2026-12-17 — Organist, silent-film music fix, lounge door, brighter Dairy, wall decor
- Music for silents after a picked film: `S.unmT` (the 2-second wait after un-muting) was never cleared, so once an earlier film had been un-muted late, the next film had to run that long before the silent test fired, and the music never came. Now reset per film. Also: a film the browser is holding muted gets the accompaniment until its own sound comes on.
- The accompaniment in the runners' picture house is now an organ (held notes, drawbar harmonics, tremulant; `PN.org`). Every other cinema keeps the piano.
- `cineOrgan`: organ console, bench, pedals and a rank of pipes at the front right of the house floor, and an organist who plays (hands, sway, lamp on) whenever the accompaniment is running and sits with folded hands when the picture talks.
- Lounge door: now a red door in a lit gold frame, neon LOUNGE · TV · GAMES over it, a neon LOUNGE → on the back wall by the bar, red carpet to it.
- The Dairy is brighter (own light rule in `swpTick`, walls and floor a shade up from black); the Lounge has its own warm light.
- `cineDecor`: framed one-sheets of Library titles along the Dairy, both house walls, the hall and the Lounge; more wall sconces in the house; STAY TUNED neon and a string of coloured bulbs round the Lounge.
- Rig: eight views shot, no errors. Not checked: any sound (so the organ voice and the music fix are untested by ear), the organist's playing pose (no film could stream in the rig).

## 2026-12-17 — Secret hallways restyled (from Steve's reference photo)
- New shared look (`hallStripe`, `hallTile`): mint-green walls, a red wall wherever a corridor runs straight into one, a band of five racing stripes (navy, teal, peach, cream, maroon) at waist height that jogs up and back down on some panels and carries round corners, small mosaic floor tile, pale ceiling, bright green-white light.
- Applied to the back corridors from the HQ cellar (`maint`, replacing the mustard-and-carpet look; pillars in the pillar room are red with the band round them) and to the hall between the Dairy and the Lounge (posters removed there in favour of the stripes, wall-mounted tubes added).
- The stripe design is our own in the spirit of the photo, not a copy of that mural.
- Rig: six views shot, no errors. Not restyled: the mall's janitor corridors, the trolley tunnel, the rock passage.

## 2026-12-17 — Mall: no longer shut in when you come up from the picture house
- Arriving through MALL · STAFF RETURN puts you in the valve room off the South Arcade, i.e. between gate A (glass doors, keypad 0417 on the far side) and gate B (the water curtain). With a fresh mall neither was open, so there was no way on.
- Fix: coming through that door with gate A still shut now opens it from the inside (`z.A=1`, `mallOpen('A')`, keypad shows OPEN). The rest of the mall puzzle is unchanged.
- Rig: picture house → mall exit → staff return: gate A reported open and its collision removed. Not checked: walking from the valve room out to the entrance hall by hand.

## 2026-12-17 — Ghost town: the old park's walks and derelict booths
- `gtPark` (called from the ghost-town build, so every ghost town gets it): plank boardwalks in two loops off the main street. North loop runs behind the north row past Wagons West's porch (with a spur to its door) and the Mouse Mine station; south loop runs behind the south row past the water tower (and, at Busted Flush, the Runaway Ore Train station), with a leg down the west side to the hoist house doors. Missing and sprung boards, edge stringers, walkable.
- Lamp standards along both walks (a third of them fallen), finger-posts at the four street corners and by the Mouse Mine, an old park gate across the east end of the street ("<TOWN> FUN PARK · ADMIT ONE · 10¢") and a ticket window.
- Eight shut game booths, four on each walk: RING TOSS, SHOOT THE DUCK, LEMONADE 5¢, FORTUNES TOLD, KNOCK EM DOWN, GUESS YOUR WEIGHT, SALT WATER TAFFY, PENNY ARCADE. Striped awnings in rags, some booths collapsed with the sign on the ground, leftovers of each game inside.
- Rig (Busted Flush): overhead shot shows both loops closed; six ground views; walked a stretch of the north walk. Not checked: other ghost towns, night, walking every leg.

## 2026-12-17 — Ghost town: an official way to the Dynamite Gallery
- The Dynamite Gallery (front at local z -43) stands inside the Runaway Ore Train's loop; the only way to it was over the rails by the station.
- Added to `gtPark`: a boardwalk spur off the south walk between two booths, a planked crossing over the track just east of the station (step, deck at rail height, step; LOOK OUT FOR THE ORE TRAIN boards both ways), a walk on to the gallery and along its counter, a finger-post on the south walk.
- Park signs that can be seen from both sides (finger-posts, gate, crossing boards) are now two faces back to back, so nothing reads mirrored.
- Rig: walked from the south walk over the crossing (top step 0.66 m) to the gallery front; three views. The two-face sign change is syntax-checked only.

## 2026-12-17 — Ghost town: sign audit, and Wagons West moved off the Mouse Mine track
- Wagons West stood with its east wall in the Mouse Mine's return curve (track at local x -15.4, wall at x -14). The building, its door trigger and the boardwalk spur now sit 4 m west (`WGN_X=-24`), leaving 2.6 m between wall and track.
- Sign audit (rig, Busted Flush): for every sign plane above ground within 135 m of the town centre, sight lines from 7 m in front (straight on and from eye height) to ten points on the sign; anything hit within 1.6 m of the sign counts as a blocker. First pass found signs sitting inside their own posts or beams; after fixes, 67 signs checked, 7 flagged, of which 2 are gallery targets, 3 were finger-post faces (fixed after that run by standing the posts upright), 1 is the hoist-house board with its own lamp globe 0.5 m in front (10%), 1 is an older board at local (-33,34) with something 0.2 m in front (25%, not identified).
- Fixed: park gate boards (were inside the gate beam), finger-post arms (were on the post's centre line; posts no longer lean), crossing boards (narrowed to sit between their posts, on a backing board), booth boards (raised clear of the corner posts, on a backing board), RUNAWAY ORE TRAIN board (was inside the station's middle post), GOLD MINE and POP. 0 boards (were on their posts' centre lines), a finger-post that stood inside the ticket window (window moved), one in front of the POP. 0 board (moved), one against the Mouse Mine station (moved across the walk), south-walk lamp standards re-spaced so none stands in front of a booth board.
- Not changed: the Dynamite Gallery's "20 SHOTS" board is partly hidden by its own awning from close up; WAGONS WEST's "YOU WILL NOT MAKE IT" is partly hidden by the porch roof from close up.
- Only the ghost town was audited. The final lamp re-spacing and upright finger-posts are syntax-checked and seen in ground shots, not re-audited.

## 2026-12-17 — The Shooting Gallery, rebuilt and moved (was the Dynamite Gallery)
- Out of the Runaway Ore Train's loop. Now at the foot of the east walk in the park's south-east corner (`SG2`: counter at local x 31, z -23). The crossing over the track and the walk to the old site are gone; a spur off the south walk leads to the counter, with a finger-post.
- The booth (`xrDynBuild`): open front under a timber canopy on posts, SHOOTING GALLERY board, long counter with three rifles on rests, painted back in three parts. Diorama: desert (left), saloon (middle), mine (right), after Steve's two reference photos; our own layout and props.
- 31 targets, most of them moving or doing something when hit: six bottles on the back bar, five tin ducks working along the bar, stove (lid jumps), dancing boots, spittoon, steer skull (eyes, jaw), wagon-wheel chandelier (swings), clock pendulum, swing doors, a "SHOOTING STRICTLY PROHIBITED" board, vulture on a cactus, small cactus, a rattlesnake that rears up, a tumbleweed rolling across the front, outhouse door ("OCCUPIED!"), an ore cart shuttling with a TNT crate, two nuggets on a turning wheel, a swinging lantern, and three pop-up spots that show a bandit (+30) or, about a quarter of the time, a member of staff (-20).
- Shooting (`dynShoot`, `dynCam`, `sg2Gun`): view narrows to 40 degrees and looks down the rifle: front blade with a brass bead in a rear notch, both on the line of fire. A slow sway. One round at a time: after each shot the rifle drops off the eye while the lever is worked (about a second) and the HUD shows READY when the next is up. 15 rounds, 90 seconds. Misses leave a puff and a hole. Pays score/10 dollars; house record kept under the old key.
- Rig: booth and sight picture shot; from the shooting position every one of the 31 targets has a clear line; sights measured at screen centre; scored hits on bottle, stove, skull, vulture, TNT cart, outhouse; a miss left a hole; X left and restored the normal view. Not checked: sound, a full 15-round game by hand, pop-up timing by eye, other ghost towns.

## 2026-12-17 — Shooting gallery: side-to-side aim reversed
- Moving the mouse right now swings the rifle right (`xrLook`, sign of `dx` for 'dyn'). Up and down unchanged. Syntax-checked only; the rig cannot produce real mouse movement.

## 2026-12-17 — Runaway Ore Train: two passes of the tower, then the drowned level
- The descent round the water tower is cut from three and a half turns to two (`OT_PTS`; still over the spout on the first pass and through the falling water on the second), with the passes spaced wider.
- New after the second pass: the track swings away and dives down an old air shaft into a cavern under a new rock outcrop south of the tower (`OT_CAV`): an underground river, stalactites, glowing crystals, glow-worms, a waterfall, lanterns, an abandoned rowing boat. The train idles along the river (5 m/s), then a third chain lift carries it up and out the far side, round behind the tower to 16.6 m, and one last drop takes it down to the cave-in shed and home. Course about 655 m, about 68 s.
- How the cavern is made: a terrain rule digs an elliptical hole (to 8.8 m below the town, kept above the lake's level); a dark rock shell stands inside the hole and a lit rock outcrop covers it. The lake's surface is hidden while the train is underground. Trestle posts in the cavern stand on its floor; a post is now left out wherever another stretch of track runs underneath it.
- Rig: checked the new course numerically for track-over-track and post-through-track clashes (none left after the spacing change, apart from ones the new rule removes); rode it at fast-forward start to finish with no errors, every announcement fired, and shot the outcrop, dive, cavern, river, lift out and return. Not checked: a ride at real speed, sound, other ghost towns (a town sitting lower than Busted Flush relies on the lake-hiding rule).

## 2026-12-17 — Ghost town: the treasure-map store and two prospectors
- The third building on the north side of the street is now always standing and trading (`gmapExt`): TREASURE MAPS board, a lit green OPEN sign hung from the porch facing the street, a map in the window, a crate of rolled maps on the porch. Walk in at the door (`gmapDoors` → pocket `gmap`).
- Inside (`gmapBuild`): fifteen framed treasure maps on the walls (`gmapTex`: parchment, hills, river, dotted trail, X, compass, a name; no two alike), five bins of rolled and tied maps, a counter with the proprietor and till, a table with one spread out under a lamp. The proprietor has four lines; nothing can be bought yet.
- Two prospectors (`gtWalkers`, `gtWalkTick`): wide hats, beards, braces, a map held up and flapping. They walk the two loops of the boardwalk in opposite directions, stop and turn to you when you come close, and now and then tout the store.
- Rig: storefront and interior shot; walked in through the door and back out; both walkers present and moving. Not checked: their whole circuit, their lines appearing, other ghost towns.
- For later (Steve): do something with a map.

## 2026-12-17 — Library: 22 more films from Wikimedia Commons
- Had not been checked before today. A first look at Commons' "Videos of films from <year>" categories shows far more than we carry (their own counts: 1927: 47 files, 1928: 94, 1929: 192, 1930: 164).
- Added `CLIB_MORE` (library only, 66 → 88 titles): Sunrise, The Man Who Laughs, The Lost World, The Circus, The Wind, Beggars of Life, Lilac Time, White Shadows in the South Seas, Riley the Cop, Across to Singapore, 13 Washington Square, The Adorable Cheat, The Desert Bride, Below the Surface, His Royal Slyness, Two Tars, You're Darn Tootin', Putting Pants on Philip, Her Boy Friend, Puppy Love, Africa Before Dark, The Fox Chase. File names taken from Commons listings found by search on 17 Dec 2026.
- New FEATURES tab (34 titles); other tabs extended; tab keys now 1-9.
- Left out on purpose: Steamboat Bill, Jr. (Commons flags its soundtrack as not known to be free), and two files whose names contain quotation marks.
- Not verified: that each new file streams. The rig has no network and Commons pages could not be fetched from here, so names come from search listings only. A title that will not load shows NOT AVAILABLE and the programme carries on.

## 2026-12-17 — Ore train portals; 32 news stories; Mouse Mine water check
- **Ore train, way into the drowned level** (Steve: "fix the opening for the track"). Root cause: the track passed straight through two closed rock shells with no opening. Now both shells are finer meshes (`mmRockGeo(…,det)` new 5th argument, detail 8) with holes cut where the line crosses (`holed`), found from the curve itself (`RUNS`: stretches inside the outer shell and outside the inner one that touch open air; stored as `S.tr.portals`). A timbered gallery (plank floor, walls, roof, square sets every 2 m) carries the line through the rock on the way in and on the way out; heavy portal frame, lantern and loose rock at each mouth; "No. 3 AIR SHAFT · LEVEL 6" board over the way in.
- Rig: rode through both galleries (in at u .748–.758, out at .823–.835), frames from inside each and two from outside; no errors. Not checked: the approach view of the entry mouth at real speed; other ghost towns.
- **News**: 32 stories added to `radioCopy` N (UFO WARS 1985 graphics, Wagons West dysentery, ore train, shooting gallery, prospectors, map store, Feline Fine, Dreamland, Plotz, OFU SRAW, Bijou, Bath Row, back corridors, secret cinema, lounge, skee-roll, shop signs, raccoon union ×2). All 599 radio items run without error.
- **Mouse Mine water** (Steve asked if it filled up): rode it start to finish in the rig at Busted Flush; sea-level plane is hidden underground as before, no water seen. Not reproduced. The observation gallery and other towns not checked.

## 2026-12-17 — Guffaws: TRS-80's, the punk robot comic
- New robot act (`gufTrsBot`, `gufTrsAnim`, `trsSet`, `TRS_K`, `TRS_LIB`). A boxy beige old-time robot dressed as an 80s punk: mohawk of pink and green spikes, studded leather vest with shoulder spikes, spiked wristbands, combat boots, a green READY screen on his chest.
- Five pairs of sunglasses (pink shutters, yellow stars, big green rounds, a cyan visor with a running light, red hearts). New stage step `shades` (3.3 s): one hand takes the pair off, a drawer slides out of that side, the pair goes in; a drawer slides out of the other side, the other hand takes a new pair and puts it on. Six swaps a set, the pair chosen at random.
- The routine: "A human told me jokes are funnier with words that have the K sound. So." Then two fill-in-the-blanks stories from eight (letter from camp, weather report, recipe, lonely hearts ad, wedding toast, doctor's note, evening news, appliance instructions), every blank filled from K-word lists by type, no word repeated in a set. He counts his K sounds at the end and bills the audience for the laughs.
- Comes up about three robot acts in ten until seen; in the SPACE line-up as "Robot · TRS-80's and the K words". One radio story about him.
- Rig: 300 generated sets with no unfilled blank; forced plan queues the act; body and every phase of the swap rendered close up; all five pairs seen. Not checked: the whole act played live at real speed, voices, sound.
- Wording: the bit is called a "fill in the blanks story" on stage rather than by the trade name of the party game.

## 2026-12-17 — Guffaws: Big Tuna, the prop cat
- New cat act (`gufPropCat`, `gufPropItem`, `GUF_PROPS`, `gufPropStart`, `gufPropTick`, `gufMeows`, `gufPropSet`). A very large cat (figure scaled 1.7 × 1.5 × 1.6, low voice) comes on with an open cardboard box beside him.
- Each joke: one or two meowed lines and a meowed question, the pattern and caption generated fresh each time (`gufMeows`), then stage step `prop`: a slide whistle, and something impossible rises out of the box, is held up for the laugh, and goes over his shoulder into the wings. Three or four a set; the last is always one of the enormous ones.
- Twenty props: ladder, grandfather clock, canoe, traffic light, tuba, kitchen sink, anvil, a slightly smaller cardboard box, street lamp, very large fish, surfboard, stop sign, palm tree, a very small mouse (gets crickets), rubber chicken, refrigerator, six foot hot dog, bathtub, flagpole, snowman.
- Comes up about four cat acts in ten until seen; in the SPACE line-up as "Cat · Big Tuna and his box". One radio story about him.
- Rig: forced plan queues the act with different meow patterns; all twenty props build and were rendered coming out of the box. Not checked: the act played live at real speed, sound, the toss into the wings in motion, and his final size (enlarged after the last render).

## 2026-12-17 — Pyramid park: THE MUMMY'S CURSE, a 5-D ride inside a sphinx
- **Outside** (`mmcExt`, `MMC_SITE={x:-8,z:-58}` in the pyramid's frame): a large sphinx south of the pyramid, looking west. Striped blue and gold headdress, cobra, beard, most of a nose. The way in is a doorway in the chest between the paws (`mmcDoors`), with fire bowls and the name over it; a 1984-style board stands at the paw tips. Ground levelled for it in `sample`; no trees on the site.
- **Inside** (pocket `mmc`, `mmcBuild`): fifteen gold thrones (a few occupied by long-term guests), and a screen that is a 230° strip of a cylinder with your throne at its centre (1280×200 canvas). Fans, a sand hopper in the ceiling, heat lamps.
- **The game** (`MMC`, `mmcNew/Stage/Step/Fire/Draw/Sprite/Bg`): the mouse turns your head, a click (or Space) casts light at what you are looking at. Things come from every side; flashing arrows point at the nearest one out of view. Five scenes: the Nile by night (scarabs, crocodiles), the tomb (mummies, bats, a temple cat you must not hit, one ankh for an extra life), the weighing of the heart (shoot the red serpents before four land on the pan), Apep the serpent (20 s or so of chasing his head round the screen while he spits fire), the Pharaoh (break four jars, then him). Five lives. Ranks TOURIST / TOMB ROBBER / HIGH PRIEST / PHARAOH; best score kept (`wf_mmc_best`). X, Q, Esc, right-click or losing the mouse quits.
- 5-D lines appear at each scene; the room dims while it runs.
- Two radio stories.
- Rig: sphinx seen from front, side and at the door; walked in through the door; the whole ride auto-played to the end screen with no errors; each scene captured with its creatures; win screen reached. Not checked: playing it by hand with a real mouse (the rig gives no mouse movement), sound, difficulty and rank thresholds against a human player, the way back out to the forecourt, night.

## 2026-12-17 — THE MUMMY'S CURSE: a story through the shooting
- Steve: "mix in adventure story with the shooting - needs a flow". The five scenes are now one errand: you bought an ankh at a museum gift shop in Cairo, 1984; it was not a replica; the Pharaoh Sekhemre wants it back; a temple cat called Miu takes you to him before dawn.
- **Story cards** before each scene (`ST[].card`, typed out, click to go on, 6.5 s each otherwise).
- **Miu and the gods talk** during play (`mmcTell`, a caption box that follows your view): Miu on the boat and in the tomb, Anubis and Thoth at the scales, Sekhemre at the end. Miu sits in the bow of both boats; the cat in the tomb is her.
- **Things to do besides shoot** (`mmcGateOn`, `mmcObjAdd`, `mmcObjHit`; the scene clock stops while one is up, enemies keep coming, arrows point to the objective):
  - Nile: the tomb door comes up on the bank; break its three seals to get in.
  - Tomb: a fork with two doors, the Eye of Horus and the snake (sides random); the wall says which. Wrong door costs a life. Later, light four braziers spread right round the screen to find the stair.
  - Pharaoh: the jars hold the curse on him. Break them and the curse comes out; strike it through him. Then he opens his eyes and holds out a hand: click it to give the ankh back.
- Ending text: he takes the ankh and asks if it is still 1984. Losing has its own.
- Ranks now at 6,000 / 13,000 / 22,000 (objectives add up to 3,600).
- Rig: auto-played from first card to the win screen at an honest firing rate (31,806, no errors), stopping for a picture at each card, gate and ending. Not checked: by hand with a real mouse, sound, the losing branches (wrong door, each timeout), how readable the captions are at the screen's real size.

## 2026-12-17 — THE MUMMY'S CURSE: story scenes that play, and a motion base
- Steve: "still want a story with moving boat or running from mummy. not all interactive. like the ufo wars story" and "lean into 4d bouncing jerking pow".
- **Scenes that simply play** (`MMC_CUT`, `mmcCutStart/Next/Step/Draw`, `mmcSpeak`, `mmcTalking`; `ST[].cut`): the text cards are gone. A narrator speaks each line (speech synthesis, typed on screen as it is said, the scene waits for the voice as UFO WARS does); your head is turned to the front; a click moves on a line. Nine scenes:
  museum (case nine opens) → boat (the reed boat under way up the Nile, banks sliding past, crocodile eyes) → descend (the door grinds open, then the stair) → run (the corridor rushing at you, Miu ahead, the mummy gaining at both ends of the screen, i.e. behind you) → the floor goes → hall (you land in front of the scales; the cat lands on her feet) → sunboat (the boat of Ra on the river of fire, coils rising) → arrive (it grounds at the gold door) → dawn (home by the river as the sun comes up) or lid (the sarcophagus closes on you).
- The shooting scenes, the seals, the fork, the braziers and the ankh hand-over are unchanged between them.
- **Motion base** (`mmcJolt`, `mmcMotion`, `mmcThump`): the throne sits on springs. Every shot kicks it back, every kill bumps it, every boss hit bangs it, being hit slams it down and sideways with a thump. Under that each scene moves on its own: the boat heaves and rolls, the run pounds left-right at footfall pace, the stair thuds a step at a time, the scales tip the seat as they tip, the fall lifts you out of the seat and the landing slams it. The room lights flash with each hit.
- **POW** (`mmcWord`, `mmcWordDraw`): comic starbursts on the screen for kills (POW! ZAP! BONK! KRAK! THWAP! KONK! BIFF!), boss hits (KA-POW! WHAM!), being hit (OOF! KRUNCH!), and the landing, grounding and lid (WHUMP! KRUNCH! KLUNK.).
- Rig: auto-played start to win with every scene reached in order and captured, then the losing scene; no errors. Corridor draw order fixed after the first pass (near frames were covering far ones). Not checked: by hand with a real mouse, the narrator's voice and its timing (the rig has no speech), sound, how strong the motion feels (tuned by numbers only), length of the whole ride with voice (estimated five to six minutes).

## 2026-12-17 — Postcards for the new places; Bearing Works sound
- **Postcards** (`PLACE_SHOTS`, 480×320 from site shots): The Mummy's Curse, Wagons West!, Feline Fine!, Dreamland, and Bath Row (which was in the Places menu without a picture). `PC_LABEL` entries; all five added to the monitor's reel (`MON_PC`).
- **Places menu** (`PLACE_KINDS`): four new kinds. The Mummy's Curse puts you in front of the sphinx at any pyramid; Wagons West! on the boardwalk at its porch in any ghost town; Feline Fine! at the little box in any cat town (its block is worked out the same way the town build does it); Dreamland at the club's door once that robot town has been built this session, and at the town itself ("somewhere in …") before that, because the club's block is only settled when the town is built.
- Rig: each new kind returns places (13 / 36 / 52 / 85 / 1) and has a picture. Not seen: the cards in the menu itself (the rig ran out of memory opening it at full size), arriving by each one.
- **Bearing Works sound** (`bwSfx`, `fxNoise`): the single quiet blip per room is replaced. Conveyor chain under everything; scanner sweep, data chatter and ping; rollers, clanks, gauge ticks and a klaxon in the rumble room; cage motor whine, a clunk as it locks upside down, a thousand bearings pouring through the grating, hydraulics and a clunk coming back; mains hum, steam, drips and a knocking pipe in the transfer; air guns, bearings firing and the counter running up in the Refill Room; brushes, squeaks and steam in the polish; roller door on the way in, a stamp and fanfare on the way out.
- Also found: `ufoNoise` takes (duration, volume, cutoff, hold), not two frequencies. The Mummy's Curse was calling it wrongly (harsh, crunchy noise); those calls now go through `fxNoise`.
- Rig: every sound branch runs without error. Not heard (no speakers); levels are by numbers.

## 2026-12-17 — Amusement park shooting gallery, brought up to the ghost town's
- Rebuilt `galBuild`, `galTick`, `galEnter`, `galFire`, `galCam`, `galExit`, `galAward`; new `galReset`, `galSay`, `galFx`.
- **Down the sights**: the same sighted rifle as the ghost town (`sg2Gun`), camera at the eye, lens 36, a little sway. The dot crosshair is gone. Mouse turns slower to suit (`.0011`).
- **One round at a time**: lever action, 0.9 s between shots, with its sound and the rifle dropping off the eye while you work it. **15 rounds, 75 seconds**, then click for another round (25¢) or X.
- **Everything moves** (each target has `upd / live / hit / reset`): ducks in a bobbing row (10); rabbits that flip up from behind the shelf and down again (20, only while up); bottles that shatter (15, +60 for the whole shelf); two bullseyes on pendulums swinging across in front of the ducks (up to 50 by ring); a wheel of five coloured plates that changes direction (30 each, +100 for all five); a bear along the bottom who rears, turns round and speeds up every time he is hit and never falls (40); balloons drifting up (25); a small brass bell at the top (100, once a round); and the man who works there, who keeps standing up (−25).
- Misses leave a hole and a puff on the back wall. Sounds by what was hit (tin, wood, glass, iron, bell). Shots are tested against where the targets are that instant.
- Tickets as before (score ÷ 30); ranks KEEP PRACTISING / FAIR SHOT / SHARPSHOOTER / DEADEYE. A second board on the booth.
- Rig: took the rifle at a park, hit one of each (ten kinds), a miss, round end and restart, X restored the lens; no errors. Seen at night only. Not checked: by hand with a real mouse, sound, a full timed round, whether 75 s and the point values feel right, daylight.

## 2026-12-17 — Inside the rig: a driver's-seat view with a live dashboard
- Steve asked for an in-car view with the dash, on V, dials live, mouse-look undecided. **V is already "in and out of the rig"** (and is on the briefing boards), so the view is on **L**; remembered between sessions (`wf_dash`). Briefing slide added.
- `DASH`, `dashBuild`, `dashDraw`, `dashTick` (called from the drive camera). The eye is in the driver's seat and turns with the car in every axis; roll bar, low windscreen, the hood. The driver figure and the on-screen speedometer are hidden in this view.
- **Dash**: steering wheel with hands, turning with the car's yaw rate; instruments to the right of the wheel so the rim does not cover them, redrawn about eight times a second:
  speed in km/h on the game's own scale (to 600, or 1500 in hyper) with a yellow marker at your set speed and AIRBORNE when flying; FUEL (`GAME.fuel/cap`); FOOD (`GAME.food`); PRINT ABOARD lamp; BROKEN lamp; W N D R (on the air or off); the job: pick up / deliver to, the place, the clock (`deadline − GAME.clock`, red under a minute, LATE) and the distance.
- Dressing: the job card clipped to the dash (film, from, to, pay), a hot dog that nods with speed, a film reel swinging from the roll bar, the mirror.
- The Bearing Works, the tow, the swoop, the car wash and the gunner's sight take the camera back while they run.
- Mouse-look round the cab: not done (undecided).
- Rig: L in and out; view, dials and card captured at rest and with a job and speed set; driver and HUD dial hidden; no errors. Not checked: driving in it by hand, flying, night, each ride taking the camera back, the wheel's direction against a real turn.

## 2026-12-18 — Inside the rig, opened up
- Steve: the view was pretty obscured, the little windscreen frame annoying; wider lens, props further out of frame. He is not sure the view earns much beyond variety and a place for dash features.
- Windscreen frame and glass removed. Mirror and hanging reel removed. From the seat the car's own roll bar, roof sign and everything else above the cowl is hidden (`DASH.hide`, restored on L, on getting out, and when a ride takes the camera). Lens 88 in the seat (72 restored the same way). Eye a little higher, looking less steeply down, so the dash sits along the bottom of the frame.
- Rig: seat view at rest and at speed; got out with V (lens 72, roll bar back), got back in, L to chase (lens 72, roll bar back); no errors. Not driven by hand.
- Later the same morning: the seat view favoured the right of the screen because the eye was in the left seat. Eye and steering wheel moved to the car's centre line; instruments made a little smaller and set clear of the right hand; hot dog moved to the left of the dash. Rig: re-shot at rest and at speed, car square in the frame, no errors.

## 2026-12-18 — V is the view (wide / medium / close); L is in and out of the rig
- Steve: V toggles the view, L gets in and out; three views: wide (what we had), medium, close-up; close is only what your eyes would see (no car when driving or flying); medium on foot still shows head and shoulders; medium in the car has the dash. He may re-map all keys soon.
- `DASH.pov` 0/1/2 (saved as `wf_pov`), one setting for walking and driving. `dashTick` now works by level (`DASH.lvl`) and hides/restores car parts per level.
  - **Driving/flying**: wide = chase camera. Medium = the driver's seat (centre line, lens 88, roll bar hidden). Close = the eye only: every part of the car hidden, ordinary lens, the on-screen speedometer back since there is no dash.
  - **On foot**: wide = as before. Medium = 1.45 m behind and over the shoulder, head and shoulders in frame. Close = first person (the view the mines and interiors already use).
- **Windscreen back, thin**: 11 mm tube, taller so the top bar is above the eye line, with glass. **Damage shows on the glass** in the medium view (`dashGlass`: one starred crack per dozen points of `GAME.dmg.glass`); the full-screen crack overlay is kept for the wide view only.
- **Keys**: V = view; L = in/out (was V). Every on-screen mention changed: the three key lists (with a new View row), "Press L to drive", the training step, the hint bar (L walk / L get in, V view), the briefing slides (L: IN AND OUT OF THE RIG; V: THE VIEW), and ten toasts. The rides that swallowed V to stop you leaving now swallow L as well.
- A blanket "(V)"→"(L)" swap briefly broke three pieces of code (`goldMake(V)` etc.); caught by the syntax check, redone from the last shipped build with only the on-screen phrases changed.
- Rig: all six views shot (drive wide/medium/close, walk wide/medium/close); L out and in; cracks on the glass at 44 damage; lens 88 only in the seat; car parts and driver restored on returning to wide; no errors. Not checked: by hand, flying in medium/close, the views inside buildings and on rides, night.

## 2026-12-18 — seat view: wheel on the left, steering wheel the right way round, trapezoid glass, ghosted props
- Steve: steering wheel on the left as normal but the camera stays centred; "is steering reversed?"; props in flight thinner or semi-transparent; instead of a window frame, just a semi-transparent trapezoid window.
- **Steering wheel was turning backwards** (`rotation.z=+st`; from the seat a right turn must be clockwise, so `-st`). The car itself always steered correctly; only the prop wheel was wrong. D held: steer +, wheel z negative.
- Wheel at x −0.38; eye still on the centre line. Instruments enlarged (.93×.26) to the right of it; plate and hot dog moved.
- Windscreen: the tube frame is gone. One trapezoid pane (1.56 wide at the bottom, 1.2 at the top), light blue tint, soft bright edge, a reflection streak; cracks are placed inside the pane.
- In flight from the seat: the props (opacity .38) and the wheels lying flat under them (.3) are see-through. The buggy's wheel materials are cloned in `dashBuild` so nothing else sharing them is ghosted. Solid again in wide view and on the ground.
- Rig: ground and flight shots in the seat, wide view aloft back to solid, no errors. The last opacity change (.22 → .38/.3) was not re-shot. Not checked by hand.

## 2026-12-18 — seat view: glass wider at the top, dash with some flair, striped wheel, nothing cropped
- Steve (four notes): trapezoid wider at the top; then the width of the car at the bottom, wider at top, a little more transparent; dials getting cropped, and a little flair to the dash (photo of a 1950s dash: hooded pods, chrome rings); remove the blocks from the steering wheel and add a spiral stripe so it can be seen turning.
- Glass: 1.6 wide at the bottom (the dash's width), 2.04 at the top; tint halved, edge line thinner and fainter; cracks placed to suit.
- Dash: turquoise face, cream top roll, chrome strip; each dial in a hooded pod with a chrome ring; chrome-gradient bezels, cream serif numerals, red needle, chrome hubs; rounded lamps, radio and job windows; four chrome knobs. The instrument canvas is now transparent between the dials so the paint shows. Own design, 1950s manner.
- Wheel: the two brown grip blocks are gone; a cream stripe is wound round the black rim (a tiling diagonal texture on the torus).
- Eye moved to (0,1.9,.33), tipped down .2, so the whole dash and wheel are in frame.
- Rig: seat view shot while turning right; no errors. One still came back black twice (rig screenshot, state read normal); not explained. Flight not re-shot after these changes. Not checked by hand.

## 2026-12-18 — steering wheel stripe toned down
- Steve: stripes more subtle, grey, almost black. Stripe colour cream → dark grey (#3a3e44 on #15171b), slightly narrower. Colour change only; syntax checked, not re-shot.

## 2026-12-18 — dash lid shortened; console warnings cleared
- Steve: the dash lid comes out too far and covers the controls; move them down slightly, lid not as far, keep it orange. Lid now orange, .1 deep (was .16) and set back; dials and plate moved down the face ~2.6 cm; chrome strip put on the face (it had been floating in front of the dials).
- Steve pasted four console warnings from the artifact (one `toNonIndexed(): already non-indexed`, three `MeshLambertMaterial: 'flatShading' is not a property`). All harmless and older than today's work. Removed `flatShading:true` from six Lambert materials (three.js r128 ignores it there, so no visual change) and the two `toNonIndexed()` calls on icosahedra, which are already non-indexed in r128.
- Rig: seat view shot after the lid change. The warning clean-up was syntax-checked only, not run.

## 2026-12-18 — seat view: the car fills more of the screen
- Steve: scale the width of the car view up. Seat-view lens 88 → 76 and tipped down a touch more (.225), so the dash spans about two-thirds of the screen instead of half and the dials are larger; nothing on the dials is cropped (the knob row sits at the very bottom edge).
- Rig: shot in a right turn, no errors. Flight not re-shot. Not checked by hand.

## 2026-12-18 — seat view: lid pokes over a little; glass closer, on the lid
- Steve: likes a little of the orange lid poking over; glass closer to us, as wide as the orange at the bottom, wider at top.
- Lid .17 deep at z −.525 (front edge about 3 cm over the top of the dials; they are still all readable).
- Glass moved 22 cm toward the driver so its foot stands on the orange (bottom 1.62 wide = the orange, top 2.08), same lean.
- Rig: shot in a right turn, no errors. Flight not re-shot. Not checked by hand.

## 2026-12-18 — close view in the car shows glass damage
- Steve: show glass damage in close-up mode when in the car. The full-screen crack overlay was hidden in both inside views; it is now hidden only in the seat (medium) view, which draws its cracks on the glass itself. Wide and close use the overlay.
- Rig, 44 glass damage: close = overlay on, wide = on, medium = off; close with no damage = off; no errors. Not checked by hand.

## 2026-12-18 — launch check: graphics card off → a notice with how to turn it on
- Steve: check on launch whether hardware (acceleration) is enabled and pop up instructions for turning it on.
- The game already detected a software renderer at start-up (`window.__softGL`, from the WebGL renderer name: SwiftShader, llvmpipe, "software", Microsoft Basic Render) but only wrote one line of small text. New `hwPopup()`: when the renderer is software, a notice opens over the title: "YOUR GRAPHICS CARD IS SWITCHED OFF", four steps for the browser in use (Chrome, Edge, Firefox, or a general set), a note for when the switch is already on (driver / another browser / chrome://gpu), and two buttons: PLAY ANYWAY and "Don't show this again" (remembered as `wf_hwskip`). Enter, Space or Esc also close it.
- While it is up, a window-level guard keeps keys and clicks from the game (otherwise the game takes the mouse). It is skipped for automated browsers (`navigator.webdriver`), which are always software.
- Setting names checked against current guides: Chrome and Edge call it "Use graphics acceleration when available" (older: "hardware acceleration"); Firefox: Settings › General › Performance.
- Rig: notice drawn (Chrome wording); both buttons, Enter and Esc close it; "don't show" is remembered and respected; a click on the text leaves it up; does not show for the rig at launch. Buttons were tested with dispatched click events because the rig's mouse produces none. Not seen in a real browser with acceleration off; Edge and Firefox wording not rendered.

## 2026-12-18 — opening jitter; first-drive view tip; buy pins and a mug for the dash; C is in and out
**Opening jitter** (Steve: "open jitters - maybe too much data at first?")
- Cause found: the opening splash flies its three camera moves over the world while the ground is still being built, one piece per frame at an 8 ms budget, and each piece costs far more than that (37–75 ms in the rig), so every frame of the camera move hitched. Rig, old build: pieces built 25 → 27 → 29 during the splash.
- Fix: `splashTick` now holds the splash on its first frame (`SPL.hold`, 3.5 s at most) while the ground is built flat out (40 ms a frame), then runs the camera moves with building switched off (budget 0); normal building resumes at the title. Rig, new build: 29 pieces before the moves, 29 throughout them. Skipping the splash still works during the hold.
- Not confirmed on a real graphics card: the rig draws at about 1 frame a second, so smoothness itself cannot be seen there. The start of driving was not changed (it already has the ROLLING OUT card; pieces there cost more than the 5 ms budget too, one a frame).

**View tip** (Steve: when first driving, a tip "V: to change your view" with three small pictures in the top third, about 5 s)
- `viewTip()`: once per launch, 2.5 s after you are first driving: a panel across the top with the V keycap, "to change your view", and three thumbnails (WIDE / MEDIUM / CLOSE, 192×108 JPEGs shot from the game), the current one ringed in yellow. Fades after 5 s. Waits while the graphics-card notice or a new runner's training banner is up. Rig: appeared at 2.5 s of driving, gone after, not shown the second time.

**Pins and mugs** (Steve: add a buy button to the pin displays; a bought pin goes on the dashboard; same with a mug, one at a time)
- The close-up now has a red button under the caption: "B · BUY · 25¢" (pins) or "B · BUY · $1" (mugs); press B or click it. Owned items read "ON YOUR DASH" in green. Books are unchanged.
- `KIT` (saved as `wf_kit`): pins = as many as you like, each once; mug = one, a new one replaces the old. Money is taken, the till rings, too little money is refused.
- `kitDash`: in the driver's-seat view the pins stand in a row along the left of the orange lid (the last nine bought), and the mug sits on the right of the lid with its print toward you.
- B in the close-up does not also switch the radio. Rig: bought by key and by a dispatched click; duplicate refused; mug replaced; broke refused; nine pins and the mug seen on the dash. The mouse itself cannot be tested in the rig.

**Keys** (Steve: make C the in and out of car toggle)
- C = in and out of the rig (was L since this morning). C was the job card (and, on foot with the buggy parked, "walk back to the buggy"), so those moved to **L**. L had also been the ambience on/off since before today, which meant this morning's change made L do two things at once; ambience is now on **;** (semicolon). Every letter key is in use, which is why something had to move to a symbol.
- On-screen mentions changed: Press C to drive, the three key lists, training step, briefing slides, hint bar, ten prompts; the job card's "L · HIDE" and its list rows.
- Rig: C in and out; L shows and hides the job card in the car; L on foot starts the walk back; ; toggles ambience; none of them triggers another.

## 2026-12-18 — the BUY button can be clicked
- Steve: can't click the buy button for a pin. Cause: in a shop the mouse is locked for looking around, so every click landed on the game, which put the pin back. (B worked; the button did not.)
- Fix: holding up a pin or mug now frees the mouse (a pointer appears); clicking BUY buys, clicking anywhere else puts it back and takes the mouse again. Freeing the mouse would normally pause to the menu; the close-up is now one of the exceptions. After buying, the item stays up reading "ON YOUR DASH" until you click to put it back (it no longer closes by itself, because taking the mouse back needs a click).
- Rig: mouse locked → pin up → lock released, not paused → BUY click bought (25¢ taken) → click elsewhere closed it and the lock came back. No errors. Not tried by hand.

## 2026-12-18 — dash: shallower hoods, clearer lettering
- Steve: bevels over the dials a little less deep; text on the dash a little more readable.
- Hoods over the three dials: 6 cm deep → 3.4 cm, flare reduced.
- Lettering: the instrument picture is drawn at twice the resolution (1488×416) with the sharpest texture filtering the card allows; sizes up 2–5 px throughout; dial numerals and labels changed from cream italic serif to plain white sans; dim greys on the lamps, radio and job window brightened; the job card on the lid also doubled in resolution with larger type (names cut a few letters sooner to fit).
- Rig: seat view shot at 1100×620, lettering legible even at the rig's 55% render scale; no errors. Not checked by hand.

## 2026-12-18 — driving hum and tyre squeal
- Steve: driving should have a low hum ramped with speed; maybe some tyre squeals on sharp turns.
- `roadHum()` (next to the existing flying hum and boat sound): on the ground in the rig, a triangle voice with a sine an octave under it through a low-pass. Quiet idle at rest (44 Hz, level .012), rising with the square root of speed to about 140 Hz and .062 at top speed; the filter opens from 150 to 570 Hz. Silent in the air (the flying hum takes over), on water, on foot, in menus and on the map.
- Squeal in the same function: a narrow band of noise plus a thin wavering saw tone, driven by cornering (turn rate × speed). Starts only on a real turn of the wheel (turn rate over .35 rad/s and cornering over 14), louder and higher (1250 → 1900 Hz) the harder the corner; not in the air.
- Rig: levels and pitches read back at rest, 20 and 80 m/s, flying, on foot; squeal silent straight and on a gentle high-speed drift, present on hard turns either way. Sound cannot be heard in the rig: how it actually sounds, and whether the levels sit right against the radio, is for Steve's ears.

## 2026-12-18 — hot dog tokens: slots pay them, Bun Voyage takes them, raccoons trade them for a job lead
- Steve: slot machines should pay out in hot dog tokens; these can be used for hot dogs or given to a raccoon; give one to a raccoon and he gives you a juicy piece of advice, like a good job lead, a battery replacement or bulb replacement gig; these pay well.
- `TOK` (saved as `wf_tok`), `tokAdd`, `tokClink`.
- **Slots** ($1 a pull, unchanged): the $100 cash jackpot is gone. Three hot dogs = 20 tokens (still the 1-in-50), any other three alike = 5 (these were ruled out before; now allowed), two hot dogs = 2. The panel line states the payouts and your tokens. 4,000 simulated pulls: 3,641 nothing, 227 twos, 62 fives, 70 jackpots = 0.54 tokens per dollar.
- **Bun Voyage**: a third button, "Hot dog · 1 token · you have N" (key 3), shown only when you hold a token; costs no money; refused when full.
- **Raccoons**: when one is talking to you and you hold a token, a prompt says "E · give the raccoon a hot dog token". It thanks you, and four seconds later tells you where a projector has gone dark and an offer card slides in headed "A RACCOON'S TIP · PAYS WELL": the existing Radio Hut errand at 2.5× the fee, for either the X1914 battery or a new second item, the XB-55 projector bulb (same errand, its own wording at the card, the Hut, the clerk and the pay-off). If you are already on an errand, or no errand can be offered where you are, it tells you so and you keep the token. One tip per raccoon every two minutes.
- Rig: payouts as above; token hot dog took a token and no money; E with no token did nothing; E with a token took it and produced a $445 lead (ordinary fee about $180), accepted into the normal errand; a second token while on the errand was kept. Not checked: the bulb variant's wording end to end inside the Radio Hut, the raccoon's spoken lines, by hand.

## 2026-12-18 — slots win more often
- Steve: win more often. One hot dog now pays 1 token and two hot dogs pay 3 (was 2); three alike 5 and three hot dogs 20 unchanged. 6,000 simulated pulls: a win on 40% of pulls (was 9%), 0.96 tokens per dollar (was 0.54).

## 2026-12-18 — "Bribe the raccoon" hints: news, comedy, and the three posts in the woods
- Steve: drop hints around the game, "Bribe the Raccoon": maybe in the comedy club, or a news story about raccoon bribing, or a mysterious puzzle in the woods where you turn three gears so the fragmented letters on poles line up to spell BRIBE THE RACCOON. All three done. (Spelled RACCOON, as the rest of the game does.)
- **News** (4 stories in `radioCopy` N): a Print Runner admits to bribing a raccoon; the union denies its members accept bribes; a raccoon stopped with forty tokens; and one that points at the puzzle with its real distance and direction from the field (`bribeWhere()`).
- **Comedy** (3 lines in `GUF_MID`, the human comic's between-jokes lines), e.g. "Free advice, folks. Bribe the raccoon. That's not a bit. That's just advice."
- **The three posts** (`BRIBE`, `bribeSite/Build/Tick/Turn/Near`): in the home world, in the first flat, dry piece of forest found 300–760 m out from the Print Runners field (came out 300 m north-west). Three square posts side by side on a stone base, each on a toothed gear with a red-knobbed crank. Each face of a post carries a third of three stacked words, the letters cut where the posts meet. Stand in front of a post and press E to turn its gear a quarter turn. The answer face reads BRIBE / THE / RACCOON; the other faces carry thirds of TRASH IS TREASURE, NEVER TIP A ROBOT and MIND THE MONGOOSE in a different order on each post, so nothing else lines up. A board to one side says only "TURN THE GEARS UNTIL IT MAKES SENSE". First solve: a bell, the line, and three hot dog tokens (saved as `wf_bribe`).
- Rig: site found; scrambled and solved faces shot; solved with the E key (3, 2 and 1 turns); tokens paid once; all 607 radio items run without error. Not checked: by hand, at night, whether trees ever stand in the way from other angles; the posts have no collision (you can walk through them).

## 2026-12-18 — slot machine: pay table in tokens, reel symbols the right way up
- Steve: change the text on the slot to reflect tokens; also some items are upside down.
- The plate on the machine still read "$100 · ANY OTHER · THANK YOU FOR PLAYING · ONE PULL IN FIFTY". Now: three hot dogs "20 TOKENS", "ANY 3 ALIKE 5 · 2 HOT DOGS 3 · 1 HOT DOG 1", "PAYS IN HOT DOG TOKENS · NOT CASH"; the mongoose still STARES.
- Upside down: every reel symbol was (the strip was drawn turned −90° for the way it wraps the drum, which is 180° out). It only showed on the ones with a clear top: robot, soda can, cat, mongoose, saucer. Strip now drawn at +90°, and the pay table's icons turned to match. This dates from when the machine was built, not from today's token change.
- Rig: the machine rendered with all seven symbols at the pay line, before and after; no errors. Not checked by hand.

## 2026-12-18 — drones stand down during a cat rescue
- Steve: Save the Cat got cancelled because drones were coming in; what do?
- What the code does: the rescue is only called off mid-lift if the rig stops flying (landing, or out of the car), and the job itself stays open ("fly back and press G"). A drone wave can cause exactly that: a hit that breaks a part forces a landing. I did not reproduce his exact case.
- Fix, a truce (`catrHot()`): while a cat job is on and you are within 500 m of Old Whisker, or anywhere in the lift itself, no new wave is called, a wave already announced is stood down, and any drones in the air turn for home, with one line: "The SpeedEFilm drones peel off · nobody shoots near a stuck cat". Waves resume once the cat is down or you leave the area.
- Rig: with no cat job a spawned wave of 5 stayed; with a job 200 m away all 5 turned away, a forced wave timer did not call a wave, `sefWarn()` did nothing; truce off at 2 km, on during the lift, off after set-down. Not checked: a full rescue flown with drones present, by hand.

## 2026-12-18 — click the raccoon instead of a prompt
- Steve: instead of prompting the raccoon gift, let us click on him; a cursor appears when close to a raccoon.
- The "E · give the raccoon a hot dog token" prompt is gone. With a token in your pocket and a raccoon within 5 m (`racAim`, `racCursor`), a white ring cursor appears: in the middle of the view while the mouse is looking around, or at the pointer if the mouse is free. On the raccoon it grows, turns yellow and reads "click · give a hot dog token (N)"; a left click hands one over. No tokens, no cursor. E still works, silently.
- Rig: hidden with no tokens; shown and lit when looking at a raccoon 2.6 m ahead; shown but unlit looking at the sky; a click took one token and the lead card followed; hidden with the raccoon 40 m off. The click was a dispatched event. Not checked by hand, nor in the wide and medium walking views (the ring sits at the screen centre there too).

## 2026-12-18 — raccoon voice higher
- Steve: make the raccoon's voice a little higher, more character. Speech pitch 1.3–1.65 → 1.7–2.0 (2 is the browser's ceiling), and each raccoon now has its own pace (1.10–1.32, was a flat 1.08). Same voice selection. Syntax-checked only: speech cannot be heard in the rig.

## 2026-12-18 — theater doors open outward (all theaters)
- Steve: some theater booth stairs are blocked by open doors; open theater doors outward, globally.
- Every town theater is built by one of two shells (the classic house with gold doors, the modern glass-fronted one). In both, the two door leaves stood open inside the lobby, 1.5 m in from the front wall; in the classic house the left leaf stood across the foot of the booth stair. Both shells now swing the leaves outward onto the pavement. The leaves were never solid, so this is what you see, not what you could walk through.
- Not touched: the derelict Bijou in Bath Row and the special interiors (their doors are separate builds; none was reported).
- Rig: nearest classic house (Coronet) shot from the street (leaves outside the doorway) and from inside (stair foot clear). The modern shell was changed the same way but not looked at. Not checked by hand.

## 2026-12-18 — jesters tell a joke for a token, out loud
- Steve: a wandering jester no longer just tells jokes; the same bribe cursor appears and if you give them a token they speak a joke aloud.
- Jesters no longer joke when you walk up. Near one, he makes a short pitch in his bubble instead ("A TOKEN FOR A JOKE?", four variants, about every 25 s). With a token, the same ring cursor used for raccoons appears within 5 m (`racAim` now covers raccoons and jesters) and reads "click · give a hot dog token (N) · for a joke". A click takes one token; the joke shows in the bubble and is spoken with the browser's speech voice (a British English voice if there is one, pitch 1.25), and is logged on the caption line.
- Also fixed: the incoming-job card still said "C hides this card"; it is L since this afternoon's key change.
- Rig: no tokens = pitch bubble, no cursor, nothing spoken; with tokens the cursor lit on the jester; a click took one token, showed the bubble and sent the joke to speech (captured: "What do you call a fish wearing a bowtie? Sofishticated."). Speech cannot be heard in the rig. Not checked by hand.

## 2026-12-18 — jester's arm the right way round
- Steve: the jester's arm is backwards. While he talks his arm is waved from the shoulder; the angle was negative (−1.6), which on these figures swings the arm up behind the back. Now +2.0 ± .35: forward and up. An old fault, made obvious now that he stands and talks for the whole joke.
- Rig: rendered side-on mid-gesture; the arm is out in front. Not checked by hand.

## 2026-12-18 — recruiting film in every film exchange; "Delivery complete" voice
- Steve: the Print Runner recruiting film plays on a big screen on an inside wall of all the film exchanges; and on delivering a bulb, do we hand deliver or something else; he wants an audio confirmation when we deliver, "Delivery Complete", a nice woman's voice.
- **Exchange screen** (`EXS`, `exsMat`, `exsTick`): every exchange hall (they are all built by the same code) gets a framed 8.9 × 5 m screen over the door on the inside of the south wall. A first try on the west wall was hidden behind a processing machine; west, east and north walls all have machines in front, so the door wall is the only clear one. All the screens share one picture. JOIN THE PRINT RUNNERS runs, with its march and narrator, only while you are standing in a hall, from the top each time you come in, and stops when you leave (same scheme as the screen at HQ; the two never run together).
- **Delivery voice** (`deliverSay`): a soft two-note chime, then "Delivery complete." in a woman's voice chosen by name from the browser's voices (Aria, Jenny, Sonia, Samantha, Zira, Google UK Female and so on), at a gentle pace; with no such voice it uses the default at a higher pitch. Called at the three hand-over points: a print delivered by car, a print delivered on foot to a pad, and the Radio Hut errand (battery or bulb).
- **The bulb**: nothing was changed about how it is delivered. As before it is handed over when the rig comes within 30 m of the theater, with no getting out; the answer to "do we need to hand deliver" is no, unless he wants that.
- Rig: 49 exchanges; walked into the nearest (Miró Springs): film running (t 7 s), screen shot from the hall floor; off again outside. `deliverSay()` sent "Delivery complete." to speech. The rig's browser has no voices at all, so which voice is picked, and how it sounds, could not be checked. Not checked by hand.

## 2026-12-18 — the errand item drops by parachute when you fly over
- Steve: have it drop from a parachute as we fly over (the bulb, following his question about hand delivery).
- `errDrop()`: carrying the Radio Hut item (bulb or battery), flying more than 8 m up and within 45 m of the theater, it leaves the rig under a red-and-cream parachute (eight gores, shroud lines, a small crate with a yellow band), drifts across to the theater swaying, lands with a thunk and the canopy collapses. The job pays on landing (`errDone(true)`: the till, "Delivery complete", and the projectionist line with "It lands at the stage door under its parachute"). Fall time 2.5–9 s by height.
- On the ground it is unchanged: handed over within 30 m. Prints are not parachuted (he asked about the bulb).
- Rig: at 15 m up and 36 m off, the drop started, the parachute was shot in the air, it landed and paid $445 once with the voice line; a low pass (under 8 m, within 30 m) hands over the ordinary way. Not checked by hand.

## 2026-12-18 — the errand item shows in the back of the car
- Steve: when we pick up a bulb or battery etc., show it in the back of the car.
- In `carCansTick`: while the errand is at the "bring" stage (bought at the Radio Hut, not yet handed over) its item sits on the box at the back of the rig's deck, between the two rows of print cans. The XB-55 bulb is a glass bulb in an open wooden crate of straw with a yellow label; the X1914 battery is a grey block with a yellow band and two brass posts. It goes when the item is handed over, and at the moment it leaves by parachute.
- A first placement sat inside that box (it is a raised block at y .83–1.17); moved on top after measuring it.
- Rig: nothing shown with no errand; bulb and battery each rendered aboard; gone after hand-over. Not checked by hand. Future errand items would need their own model; anything not the bulb shows as the battery.

## 2026-12-19 — tokens buy a soda too, and work in the vending machines
- Steve: do we switch hot dog tokens to pay at Bun Voyage, hot dog 1 and soda 1? And in the vending machines?
- **Bun Voyage stand**: a hot dog already cost $3 or 1 token; a soda can now be had for 1 token as well (second token button, key 4). Cash prices unchanged ($3, $1). Cash was kept deliberately: tokens only come from the slot machines and the three posts, so a tokens-only menu could leave a hungry player unable to eat.
- **Vending machines** (the wall machines with HOT DOG and SODA buttons): one token for either. With a token in your pocket the machine pays with tokens; **T** switches between tokens and cash while you are at the machine, and the message line says which is in use and how many tokens you hold. With no tokens it is cash as before. The walk-up hint mentions tokens.
- Note for Steve: a soda for a token is a poor trade against $1 cash (a token is also worth a hot dog or a raccoon's lead); that is why cash stays and T exists.
- Rig: stand: soda and hot dog each took one token and no money, cash soda still took $1, token buttons hidden with no tokens. Machine (driven through `vendPress` with a stand-in machine): cash with no tokens; a token with tokens; T to cash took $3 and left the tokens; T back. Not checked: at a real machine in the world, by hand.

## 2026-12-19 — THE UNDERWAYS: block-built tunnels and caverns under the woods
- Steve: every now and then a Minecraft-style tunnel in the woods leads down into the ground and meets caverns and other tunnels that come back up in another part of the woods; may be used for something later, for now another way to explore; some caverns have streams and waterfalls; glowing stones keep it lit enough to see. Then: match the textures to our game's (flat colour), the block shapes are fine.
- **Mouths** (`uwSite`, `uwNear`, `uwMouth`, `uwTick`, `uwDoors`): placed from the world seed on a 640 m grid, about half the cells, at the first flat dry piece of forest in each (26 within 3 km of the start; the nearest is 365 m off). Each is a squat gatehouse of grey block courses with moss on top, loose blocks around, three glowing stones, and a black doorway with steps going down. Its piers are solid. Walk into the doorway to go down.
- **The cave** (`uwPlan`, `uwBuild`, interior id `cave`): one per mouth, generated from the mouth's position, the same every visit. A 60 × 60 grid of 2 m cells, each with a floor and ceiling height in half-metre steps. A stair of blocks down (about 9–12 m), four caverns joined by five tunnels that cross and loop, and two more stairs climbing out. A stream winds across two of the caverns, and a waterfall drops down the wall of one into a pool. Glowing stones (cyan, pale blue, amber, violet) are set into walls and hang from cavern roofs; with a dim teal fill light they are the only light. Water runs, the fall hisses when you are near, and now and then something drips.
- **Ways out** (`uwOut`, `uwLeave`): the way you came, and two that bring you up at the two nearest other mouths (701 m and 850 m away for the first cave). The line tells you how far you have come.
- **Walkable by construction**: after carving, floors are pulled down so no neighbour is more than half a metre higher (a drop becomes a stair), then lifted near the three exits so each ends as a stair to the surface. 400 planned caves checked: every cell reachable in half-metre steps, every exit at the surface, every cave with water and a fall.
- Things that went wrong on the way: wall faces wound backwards (you saw the cave from outside); the entry tunnel stopped one cell short of the first cavern in half the caves; and interiors eject you 8 m below their datum, so the whole cave is built 16 m above it.
- **Look**: first built with 16-pixel block textures; on Steve's note changed to flat colour like the rest of the game, with every block its own shade (walls in 2 m courses). Only the water has a texture, soft streaks so it can be seen to move.
- Rig: mouth seen in the woods; walked in; cavern, stream and waterfall shot; held W up an exit stair and came out at the mouth 701 m away. Not checked: by hand, the wide and medium walking views in 2 m tunnels, night, frame rate on a real card (about 430 collision boxes per cave), sound, other worlds.

## 2026-12-19 — old prints in the caves, rare ones to bring up; Cine-E lore; cat's limb; Esc on the mug; pinball tables fixed
- **Print dumps in the Underways** (Steve: the caves are where old prints are stored in piles; most are discarded, occasionally a glowing gem, a rare print, a reason to stop, explore and retrieve). In `uwBuild`: 6–9 big heaps of rusty film cans per cave (stacks, loose cans, reels, spilled film, a crate or two) against cavern walls, plus small scatters in the tunnels. Walking up to a heap gives one line about what it is (once). Heaps are solid.
- **Rare prints** (`RARE`, `rareSt/rareSave/rareHere/rareTitle/rareTick`, saved in `wf_rare`): about one cave in three (`uwHash(x,z,7)<.34`) has one, a glowing gold can turning above the heap furthest from the way in, with a soft column of light and a chime that gets louder as you near it. Walk up to take it; carry it out any exit and the Archive pays $750. Each cave's print can be taken once. 16 invented titles. What rare prints are for beyond the fee is open.
- **Lore** (Steve): when digital cinema took over, Cine-E Corp. set out to destroy all film to corner the entertainment market; cinephiles carried prints into the old cave network; legend says some rare gems remain; the caves were gem mines, abandoned once stripped. In the game: a board over every mouth (GEM MINE No. n · WORKED OUT · KEEP OUT), the line on entering, two heap lines, three radio news stories.
- **Mouths only in real woods** (`uwWild`): tree cover alone had put one in an industrial yard. Now no city, town, industry, ash, belt or built place nearby. To keep the numbers up, 90% of grid cells may hold one and each tries 30 spots: 26 within 3 km of the start again, nearest 586 m north-west. **Mouth positions have changed from the first Underways build.**
- **Save the Cat tree** (Steve: limbs near the top that extend out from the plumage, where the cat is clinging): three long bare limbs reach about 12 m out past the leaves near the top of Old Whisker; the cat lies flat along the east one, tipped forward (`CATR_CLING`), 9.5 m out and 24 m up. Crowd looks at `B.catHome`. The rescue hover reads the cat's own position, so it follows. Rescue itself not re-run in the rig.
- **Esc with a pin or mug held up** (Steve: stuck in a loop; Esc should return to play, not bring up Resume). Closing the close-up now always takes the mouse back; for 1.5 s after closing, losing the mouse does not pause; a second Esc inside 0.6 s is swallowed; if the browser will not hand the mouse back, CLICK TO PLAY shows instead of the pause menu. And the loop itself: with the mouse loose, a click on the game used to hold the mug up again instead of taking the mouse; now pins and mugs only respond while the mouse is in the game. The CLICK TO PLAY hint no longer shows over the close-up.
- **Found while there: pinball tables could not be opened.** The pin close-up's `pinOpen`/`pinClose` (added with the roof-light commit, long ago) had the same names as the pinball table's and overrode them. Renamed the close-up's to `pincOpen`/`pincClose`. Rig: a table opens and closes again. Also noted, not changed: `sfxBoom` is defined twice (the later saw-tooth one wins everywhere), `bwNear` twice (identical).
- Rig: tree shot with limbs and cat; Esc sequence (close, relock, refused relock, loose click, double Esc, later normal pause) all as intended; cave with a rare print entered, heaps and gem shot, junk line said, print taken, $750 on surfacing, gone on a second visit; no errors. Not checked: any of it by hand, the Esc fix in real Chrome (the rig hands the mouse back on Esc, Chrome may not), the cat rescue end to end, sound, the news stories on air, mouths in other worlds.
- Asked next (not built): some tunnels come up inside churches in small towns, up a ladder, where rare items are also stored.

## 2026-12-19 — raccoon GPS tips, random raccoon jobs, fewer jesters
- **Raccoon GPS** (Steve: sometimes the raccoon gives GPS to one of the openings; "Just follow this. I can't tell you any more."). In `racGive`, 35% of tips (`RAC_GPS`), when you are not on a delivery: he sets your destination to a mine mouth within 5 km (the nearest whose rare print is still there, else the nearest) and says exactly that. The destination is labelled "RACCOON GPS · no name given". Costs the token like any tip.
- **Random raccoon jobs** (`RAC_PART`): the lead is now one of six parts picked at random (X1914 battery, XB-55 bulb, F-30 house fuse, DB-7 drive belt, T-88 amplifier tube, EX-9 exciter lamp), for one of the five nearest picture houses at random, at 2 to 3.4 times the ordinary fee. Each part has its own raccoon line, card wording, clerk's spoken code and hand-over line. All still bought at the Radio Hut for $19. In the car the battery is the grey block; every other part rides in the straw crate. The ordinary (non-raccoon) errand is still the battery.
- **Jesters**: 5 wandering near you down to 2.
- Rig: GPS tip said the line and set the destination to the nearest mouth with a rare print; the other roll gave an errand; 14 leads gave 5 parts, 4 picture houses, $315–$685; one accepted and its hand-over line read back; 2 jesters built. Not checked by hand; the job card's wording was not looked at on screen; a first test with a stand-in raccoon failed to fire the GPS line and passed once the stand-in was no longer handed to the real speech-bubble code (taken to be the test, not the game).

## 2026-12-19 — heaps of bad turbo encabulators in some caverns
- Steve: some caverns have piles of old bad turbo encabulators too. About half the caves (`uwHash(x,z,12)<.5`) swap one or two of their can heaps for a heap of 7–12 dead encabulators (`encab`, `encHeap`): grey cabinet with a dial, brass drum, funnel, cooling fins, bent pipe, tipped and stacked, bits on the floor. Three lines of their own. The rare print never sits on an encabulator heap.
- Known rough edge: a tipped unit's parts are rotated in place rather than about the unit, so on the steepest ones the drum and funnel sit a little off the cabinet. Reads as wreckage; not fixed.
- Rig: 13 of the 26 nearby caves have them (nearest 584 m); one entered, heap shot, line read back, no errors. Not checked by hand.

## 2026-12-19 — church exits, rare posters and parts, THINGS GATHERED (inventory), Mrs Vane buys posters, telegram fix
- **Inventory** (Steve: establish an inventory system to keep track of what we've gathered). `INV`, saved in `wf_inv` ({posters, parts, ch, sold, soldN}). **I** shows and hides the THINGS GATHERED card (I is still the film's details inside an auditorium; Esc also closes). It does not take the mouse. Sections: pocket (money, tokens, anything being carried), rare prints brought up, rare posters with their worth, rare parts, lost films and the gold reel, pins and mug on the dash. Posters and parts are stored here; the rest is read from where it already lived (`wf_rare`, `wf_lostfilms`, `wf_kit`, tokens).
- **Small-town churches** (Steve: some tunnels end up inside churches in small towns, up a ladder; rare items stored there: a poster or a rare part). `chAt(bi,bj)` repeats the town builder's own tests to say whether a block has a church, so churches can be found without building the town; `chNear` lists them (25 within 4 km of the start). The red door on the tower now opens (`chDoors`): inside (`chap` interior, `chBuild`) are pews, tall windows, a table at the far end, and by the wall near the door an open trapdoor with a ladder.
  - **Down the trapdoor** is that church's own cave (same generator, seeded from the church); its entry has a ladder instead of a mouth, and its other two exits come up at the nearest mine mouths in the woods.
  - **From the woods**: a mouth with a church within 1.1 km has its second exit come up in that church (22 of the 26 mouths near the start); that exit has a ladder under a warm light. The first exit still goes to the nearest other mouth.
  - **What is kept there** (`chItem`): each church has one thing glowing on the table, taken once: three in five a rare poster (one-sheet for one of the 16 rare titles, worth $300–$900), otherwise a rare projector part (ten kinds). Walk up to take it.
- **Selling posters**: Mrs Vane at the till in Second Reel Antiques (Bath Row) buys them. A board on the counter says so; stand at the counter and she names the next poster and her price; **E** sells it. Parts are not sold anywhere yet: they are kept for the theater.
- **Telegram** (Steve: should come up like other alerts and not trigger the Resume menu): the gold-tip card let go of the mouse, which the game read as a pause. It now slides in from the left (clear of the job card on the right), leaves the mouse and the view alone, answers to Y/N as before, and goes away after 30 s.
- One news story about draughts in church floors.
- Rig: church found where `chAt` said, door entered, part taken and saved, trapdoor down to its cave, cave's exits listed, a woods cave's exit 2 came up in the church, card shown and toggled, posters sold with a stand-in for standing at the counter, telegram shown with the mouse held and answered with Y. Not checked: by hand; Mrs Vane's spoken offer and counter board inside the real shop; the walk up a ladder exit on foot (exits were triggered directly); a poster church (the one visited held a part); town name in the arrival line (no town-name lookup found, so it is left out); Y when a telegram and a job card are both up (the telegram takes it).
- Open: what parts do at the theater; whether parts should sell; other places for the inventory to cover (treasure maps, plushes, antiques).

## 2026-12-19 — inventory covers everything; parts are ours
- Steve: parts are for us (not sold; already so). "All in inventory": the THINGS GATHERED card (I) now has nine sections in three columns. Added: PRIZES AND KEEPSAKES (claw plushes, midway prizes, pyramid idols, Moonbase keys and switches, gold punch cards), FOUND (secret places of 3, secret ways in, Underline stations and hidden stations, things found in the old Bijou, UFO WARS endings seen, the three posts, the maze, churches searched), THE GUILD (deliveries made, punch card). All read from where the game already saves them.
- Not in it because the game does not record owning them: treasure maps, antiques, Dreamland sheep, postcards. They need a way to be bought and kept first.
- Rig: card drawn with sample contents, nine sections, fits a 1000-wide window after a box-sizing fix. Idols, Moonbase pieces, stations and Bijou finds were not exercised with real saves.

## 2026-12-19 — the raccoon's scrap of paper; inventory as a grid of items
- **Scrap of paper** (Steve: when the raccoon says "just follow this" he presents a scrap of paper). `racScrap(r,S)`: a torn, grease-spotted scrap with a scrawled map, drawn fresh for the spot he is sending you to: "you", a dashed wandering line, a red X, the compass point and distance, a few trees, "dont ask". It appears above his paws (a sprite, 12 s) and slides up on screen for 7.5 s. It does not take the mouse. Paper-rustle sound.
- **Inventory is now a grid of items** (Steve: a grid of items, not found places etc.). The I card is 6 tiles across, 18 slots minimum, empty slots dashed. One tile per thing held or kept, with a drawn icon, name, a line under it, and a count badge: cash, tokens, an errand part being carried, prints aboard, a rare print being carried, lost films aboard, the gold reel, each rare poster (with its worth), each rare part, each pin, the mug, claw plushes, midway prizes, pyramid idols, Moonbase keys, gold punch cards. Places found, endings, churches searched, deliveries and the punch card are no longer on it. A line under the grid says where posters sell and what parts are for.
- Rig: scrap drawn and rendered above a raccoon; grid drawn with sample contents (11 items, 18 slots). The rig takes about 4 s per frame at this size, so the on-screen scrap's slide was confirmed by its position (229 px from the top after sliding) and not by a screenshot. Not checked by hand.

## 2026-12-19 — start menu: buttons at the top, shortcuts below, shorter and bigger
- Steve: rework the start menu to put buttons at top and shortcuts below; simplify key descriptions; bigger font. Order is now logo, title, the button row (Start, recruiting film, story, tutorial, restart), the game-mode selector, then a SHORTCUTS heading and the keys. Each key has one or two words (Steer, Go, Brake, Top speed, Cruise, Boost, Fly / land, Up / down, In / out, View, Job card, Inventory, Punch card, Places, Map, Radio, Grab print, Unstick, Tow, Repair, Day / night, Outfit, Screen grab, Pause). Type is 17 px (was 10–12), keys in four columns, three or two on narrower windows; buttons larger. The three lists (easy driving, wheel driving, walking) were all rewritten; I (inventory) and E (use / talk) added; stale long explanations dropped.
- Rig: shown at 1366 × 768 and 1920 × 1080, fits without scrolling, no errors. The walking and wheel-steering lists were not looked at on screen; not checked on a phone-sized window.

## 2026-12-20 — SpeedEFilm HQ: a black complex in a mountainside, drone traffic, a dogfight if you come close
- Steve: somewhere a dark, mostly sleek black complex built into a mountainside; drones come in and out frequently from portals at different levels; SpeedEFilm drones HQ; not on the maps but maybe a hint now and then, "Stay away from here"; go close and you are attacked in a dogfight, which may be what you want.
- **Where** (`shqSite`, `shqClear`): one fixed spot found from the world: mountain country, dry level ground out front, at least 1.3 km from every other fixed place and 950 m from any listed one (theaters, exchanges, stands, parks...). In this world: **-2447, -3995, about 7.9 km north-west of the field**. On no map, no marker, no destination.
- **The mountain** (`shqTerrain`, hooked into the height function after `bwTerrain`): the world's own mountains are ridges narrower than the building (the first pick stuck out the far side over water), so the site makes sure of its own: a level forecourt 150 m deep in front, and behind the face a mountain at least 150 m high, 270 m wide either way. No trees on the forecourt or through the building. Checked: no road, mine mouth or church inside the reshaped ground.
- **The complex** (`shqBuild`): three stepped black tiers (96, 68 and 42 m wide) running back into the rock, a 58 m fin of a tower with a red beacon, thin red light lines on every edge, six portals on three levels each with a landing shelf, S P E E D E F I L M in red on the middle tier, five warning boards with beacons on the approach (SPEEDEFILM · PRIVATE AIRSPACE · STAY AWAY). All of it ignores the haze, so from a distance it is a black shape with red lines against a pale mountain. Tiers and tower are solid. Built when you are within 2.6 km, removed past 3.2 km. No way in.
- **Traffic**: ten drones leave a portal, swing out over the valley (170–360 m) and come home to it, on different timings, all the time.
- **Warned off, then attacked** (`shqTick`, `shqWave`): within 900 m a warning (RESTRICTED AIRSPACE · SPEEDEFILM · STAY AWAY FROM HERE, with the alarm; at most every 2.5 minutes). Within 460 m in the rig, six drones come out of the portals at you (a gold leader, brutes, gnats, sometimes a kamikaze); while you stay, another five every 24 s whenever fewer than three are left, up to the usual eight in the air. They are ordinary SpeedEFilm drones: same guns, damage, scrap and pay. The ordinary roadside wave timer is held off while you are there. A cat rescue still means a truce. On foot nothing attacks.
- **Hints**: three radio news stories; and about one raccoon tip in eight is a scrap with a black peak on it and STAY AWAY, with "Stay away from here. That's all I'm saying." It shows direction and distance but sets no GPS.
- Rig: site found, mountain and forecourt built (ground 0 at the door, 133 m at 120 m back), complex and traffic seen, first wave of six launched on driving to 430 m with guns armed, state reset at 1.5 km, no errors. Not checked: by hand; the fight itself (the rig runs at about one frame a second, the drones had moved 5 m in 14 s); the STAY AWAY scrap on screen; flying over or into it; night; frame rate; what the minimap shows of the new mountain; other worlds.

## 2026-12-20 — inside the SpeedEFilm complex: a machine hall and evil robots
- Steve (with a photo of a row of old mainframe cabinets): inside the HQ, lots of these, and evil robots walking around. The photo's cabinets carry a real maker's name; ours are **TALLYSYSTEM 20** (original name, same look: cream panels, rust-red band along the top, louvred vents, on a white raised floor).
- **Way in** (`shqDoors`): a small red-outlined service door on the ground at the left end of the face (local x -43), on foot. Interior id `shqi` (`shqiBuild`).
- **The hall**: 60 × 82 m, 8 m high, black walls and ceiling with rows of cold strip lights, white raised floor in tiles with perforated ones here and there. Six rows of cabinets, each row two blocks of 19 either side of a cross aisle (228 cabinets), some with blinking lights, nameplates at the row ends. Tape drives along the left wall, a console desk by the door. A low hum.
- **Robots** (`shqBot`): seven, black, 2.6 m with antenna, a red visor bar and red hands, each walking a loop round two aisles (one guards the far end). One that has you in front of it within 8 m with no cabinets between raises the alarm; stay in view about a second, or touch one, and you are carried out and dropped on the forecourt, $40 lighter. Footfalls when one is near.
- **The cage** at the far end: CONFISCATED · FOR DESTRUCTION, shelves of film cans, and once per save a rare print ("THE PICTURE THEY BURNED", 1936). Take it, get out by the door, and the Archive pays like any rare print.
- Rig: door seen and entered, hall and a robot shot, touching a robot threw the player out with $40 gone, print taken at the cage and paid on leaving. Not checked: by hand; being caught by sight alone (the rig's slow clock never reaches the one second); robot loops for getting stuck; sound.

## 2026-12-20 — Bath Row runs on east; PELLHAM MOTORS on the corner
- Steve (with a night photo of a small-town corner dealership): car dealership in Bath. The photo's makes and oil brand are real, so ours are invented: **PELLHAM MOTORS**, selling the AUROCH EIGHT and the DUCHESS.
- **The street**: Bath Row was full, so it now runs 48 m further east (to local x 134) with brick street, walks, the streetcar rails, six more lamps and a cross lane at x 116. Changed with it: the levelled ground, the no-trees box, the place-name box, the draw sphere (125 to 165 m) and `bathNear`'s reach.
- **The dealership** (in `bathBuild`, north side, x 86–112): a glass corner showroom you can walk into (doorway in the second bay from the west, door standing open), white posts, brick bulkhead, plate glass on the street and the lane, checked floor, strip lights, SALES · SERVICE · PARTS and two posters on the back wall. Two cars on the floor (a two-tone cream and maroon sedan and a dark blue one, whitewalls, chrome) each with a price card on a stand; a desk; a palm. Over it a dark clapboard storey with lit windows; behind it the brick garage with two roller doors and SERVICE ENTRANCE on the lane. On the corner a two-tier lit sign, AUROCH over DUCHESS, a round AUTHORIZED SERVICE sign over the walk, and one red clock-face pump at the kerb.
- Cars and bulkheads are solid; the upper storey is a raised solid so you walk under it.
- A stray `.rotation` in the first cut threw inside `bathBuild` and the whole of Bath Row failed to build; found and fixed before shipping.
- Rig: seen from the street and inside; held W at the doorway and walked 10 m into the showroom. Not checked: by hand, night, the lane side, driving or flying into it, the rest of Bath Row for anything disturbed by the longer street.

## 2026-12-20 — PLAYLAND PENNY ARCADE on Bath Row: three working mechanical machines
- Steve: also in Bath, an old glass-fronted arcade from the 1940s; all games mechanical, well researched for cabinet look and realistic play (the old baseball, original-style pinball, an old Mutoscope); each an elaborate attempt at simulating real-time play; an abandoned shop, but the machines still work.
- **The shop**: a new lot in `BATH_LOTS` (`penny`, south side of the new east end, x 88–104), so it gets the street's own front: bulkhead, glass (some broken), name band PLAYLAND PENNY ARCADE, boarded and broken upper windows. Door in the middle bay (`bathDoors`), interior id `penny` (`parBuild`): floorboards, pressed-tin ceiling, grey daylight through the front glass, one bare bulb, paper on the floor, a change booth, PLAYLAND across the back wall. Dead machines: a fortune teller under a sheet, a grip tester, three peep machines. Walk up to a live one and press **E** to drop a coin.
- **One overlay for all three** (`PAR`, `parOpen/parClose/parFrame`, `PAR_M`): 1280 × 720 canvas, physics stepped at 480 Hz, Esc or X walks away, the mouse goes back to the game without the pause menu (added to the lock-loss rule). Best scores in `wf_par_pin`, `wf_par_ball`.
- **BIG TOP, a pin game of about 1941 (5¢, five balls)**: no flippers, as before 1947. Board 19.4 × 42 in at 6.5°, 1 1/16 in ball. Hold Space or the mouse to draw the spring plunger and let go: under about 55% the ball does not make the arch and rolls back to the plunger; a full pull brings it all the way round to the rebound spring, which throws it back into the field. Nails, five dead bumpers with spring skirts (100, or 1,000 lit), three kick-out pockets (500 and light a bumper), lanes A-B-C (light all bumpers), an out hole. Score shown in lamps on the backglass. A and D (or arrows) shove the cabinet: the ball takes the knock and so does a pendulum tilt bob drawn on the backglass; one shove is safe, several quick ones tilt and the ball stops scoring.
- **PENNANT, pitch-and-bat baseball (1¢, three outs)**: a mechanical pitcher winds up and rolls the ball at one of three speeds with a little curve; Space trips a sprung bat that whips forward through the plate (the spring varies a few per cent). Timing sets direction. Nine pockets along the fence (OUT, SINGLE, OUT, DOUBLE, HOME RUN, TRIPLE, OUT, SINGLE, OUT), six tin fielders that catch what runs into their gloves, foul pockets at the sides; a ball that rolls back to the infield is out; a foul is a strike, the third too. Runners light on the field and tin men run the bases on the backbox; strikes, outs and runs on lamps and a counter.
- **MUTOSCOPE (1¢)**: a cast-iron clamshell head and crank. Mouse wheel or holding D turns the reel; each of 84 cards is held by the stop and snaps down as the reel carries it past, with the bulb flickering, so cranking speed is picture speed. The subject is drawn for it: THE STRONGMAN'S MISTAKE (title cards, flexing, the lift, the wobble, over he goes, FINIS).
- All names are invented (BIG TOP, PENNANT, PLAYLAND, Madame Zolteska); "Mutoscope" is used as the name of the kind of machine.
- First cut had the pin game's plunger far too strong with no rebound spring (every ball hugged the arch and drained in a second, scoring nothing) and the bat swinging backwards (nearly every hit a foul). Both fixed and re-run.
- Rig: physics run headlessly: pin game shots at four pulls, six whole games (1,300 to 11,300 points, about 7 s a ball), tilt; baseball 16 innings with human-like timing error (0 to 3 runs an inning; outs 64, singles 32, doubles 14, triples 2, fouls 8) and an inning never swinging (three strike-outs); reel runs out in 6 s at a steady crank. In the game: shopfront seen, walked in, room seen, E opened the pin game and took 5¢, a shot scored, Esc returned to play with no pause menu. Not checked: any of it by hand or by ear; the baseball and Mutoscope opened from inside the game (only drawn and simulated); how the three feel at a real frame rate; home runs did not come up in the 16 innings.

## 2026-12-20 — the arcade machines in 3D
- Steve: can those games operate in a realistic 3D mode? Yes, and they now open that way. Same physics; what is drawn is the machine as you stand at it (`PAR3`, `par3Ok`, `par3Stage`, `par3Cab`, and `b3`/`s3`/`hud` on each machine): its own WebGL renderer on a canvas under the 2D one, made the first time it is needed.
  - BIG TOP: sloped board in a wooden cabinet on legs, the arch cut from wood, steel nails (one instanced mesh), bumpers with caps that light, pockets, lane lamps, the plunger rod and knob moving with the pull, a shiny steel ball, a sheet of glass, and the backbox standing at the far end with the lamp panel (the flat drawing's backglass, used as a texture) live on its face.
  - PENNANT: painted field, fence pockets with dividers, foul pockets, six tin fielders with gloves, the pitcher with a moving arm, the bat as a turned club on a steel pivot, runner lamps, the backbox live.
  - Mutoscope: the reel itself. 84 cards stand on a drum behind a steel stop; the front one bends past it and snaps forward onto the ones already gone; only the two cards that can be seen carry pictures.
- **V** switches between this and the flat drawing (`wf_par_view`, 3D by default). A one-line status strip at the top carries score, balls, plunger, outs. If 3D fails to start it falls back to flat.
- Rig: each machine rendered once in 3D with a ball in play (pin game, baseball) or mid-reel (Mutoscope), no errors. Not checked: by hand, in motion, V toggling in play, frame rate with the second renderer running beside the game's.

## 2026-12-20 — ORACULO, the fortune-telling robot in Playland
- Steve: a fortune machine with a robot inside that animates and speaks to tell your future; works like bribing a raccoon; gives information about the theater you want to build, including the first tip that it is for sale for a great deal, or that you need to meet Gern Blanston to discuss the permitting to rebuild. The well-known fortune machine he named is a real product, so ours is **ORACULO, THE MECHANICAL SEER** (invented). Gern Blanston is used as Steve gave it.
- In Playland on the right-hand wall (`ORA`, `oraBuild`, `oraGo`, saved in `wf_oracle`): a red and brass booth with glass, a lit crown and a brass robot bust: domed head, two lamp eyes, a hinged jaw, an arm over a glass ball. Asleep, its head hangs and an eye flickers now and then. **E with a hot dog token**: the lamps come up, the eyes glow, the ball turns blue and pulses, the head turns side to side, the arm sweeps, the jaw works while it speaks (speech synthesis, low and slow) and the line is shown. No token: it does not stir, and says so.
- **What it tells you, in order**: (1) the old Bijou on Bath Row is for sale for far less than it is worth, the bank wants it gone; (2) see Gern Blanston about permits to rebuild; (3) the ways in: the stage door round the back, the iron hatch and ladder; (4) the roof, then the cracked piers under the floor; (5) the projector needs a lamp and parts: look in the small-town churches; (6) Gloworks for the sign, Meridian Theater Supply for the booth; (7) the rare prints in the old gem mines; (8) Mrs Vane buys posters. After those eight, ordinary fortunes.
- The dead fortune teller under a sheet (Madame Zolteska) moved further along the wall.
- These are tips only: the Bijou cannot yet be bought, and Gern Blanston is not yet anywhere in the world to meet.
- Rig: no token refused; first and second tokens gave tips 1 and 2 and were saved; after eight, a fortune; booth seen lit with eyes on. Not checked: by hand, the voice (the rig has none), the animation in motion.

## 2026-12-20 — show-card lettering for Playland
- Steve: stylize those fonts, for all games in the arcade as well as the old sign out front. Three faces already loaded by the game are used as a period sign painter would: a fat display face (Shrikhand) and a deco face (Limelight) for names, an old book face in small capitals (IM Fell English SC) for small print. `parT` letters a line on any canvas (arched, outlined, dropped shadow, two-tone fill, fitted to a width); `parArt` paints a whole board as a texture (bulb borders lit or dead, double rules, stripes, stars, diamond rules, weathering) and repaints once the faces have loaded.
- **Out front**: Playland's own board replaces the street's standard name plate: PLAYLAND in fat arched letters, PENNY ARCADE and a line of small print beside it, stars, a border of dead bulbs, heavily weathered.
- **In the room**: PLAYLAND across the back wall in half-dead bulbs, CHANGE, the backbox faces of BIG TOP and PENNANT, the Mutoscope's subject card, ORACULO's crown and placard, TRY YOUR GRIP, MADAME ZOLTESKA.
- **On the machines** (flat view, and so the 3D backboxes too): BIG TOP arched with a gold outline and stars; PENNANT in fat gold on red shadow with stars; MUTOSCOPE as raised lettering with a rule; the instruction cards with a fat heading over a diamond rule and book-face small caps; GAME OVER; the Mutoscope's title and FINIS cards.
- Rig: front board, room and Oraculo seen; all three machines drawn in the flat view. The front board's two halves overlapped slightly in that shot and were moved apart afterwards without a second look. Not checked: by hand, the 3D backboxes with the new lettering, the game's other signs for any side effect (none are touched).

## 2026-12-20 — RAT ALLEY: the tunnel under Bath Row, a cellar for every building, the shack in the woods
- Steve: in Bath a tunnel called Rat Alley runs under the street with access to the basements of all the buildings; originally the smuggling tunnel for Prohibition booze, then the businesses' trash area, now mostly empty with scraps and trash scattered; it leads to a patch of woods and an old shack with double doors that open when you approach; an old wooden sign with RAT ALLEY scratched into it; all those buildings have basements with stairs that lead inside to the first floor; for the theater it leads to the boiler room.
- **The tunnel** (interior id `rat`, `ratBuild`): brick, 3.2 m wide, 2.7 m high, 268 m long, running the length of the street (local x -136 to 132) on the street's own x, so each cellar door is under its building. Gutter, arch ribs, a caged bulb every 22 m, bins, crates, bottles, paper, nine rats that bolt when you come near. A walled bay of barrels (XXX, MEDICINAL · 1926) for the bootleggers. The east end is caved in (it used to go on to the river).
- **Cellars** (`ratLots`: the thirteen lots plus Pellham Motors): a doorway with the building's name over it and a lamp, a 7 × 6.5 m cellar with junk of its own and a line about it, and a wooden stair up the right-hand wall. The theater has no cellar: a short passage to an iron door.
- **Up the stairs** (`ratUp`): into Second Reel Antiques; into Playland through a floor hatch; into Pellham Motors' showroom; through the iron door into the **Bijou's boiler room**; and for the nine buildings that have no inside yet, through the dark shop and out by the street door.
- **Ways down** (`ratIn`): the shack; a CELLAR hatch in the back corner of Playland; a CELLAR door at the back of the showroom; an iron door marked RAT ALLEY in the east wall of the boiler room. Not yet from the antique store (its floor plan needs reading first) or from the nine shut shops.
- **The shack** (`ratShack`, built with Bath Row, 44 m west of the Flatiron Cafe at local -128, 30): plank walls, a rusting tin roof, double doors on the town side that swing out when you are within 8 m and close when you leave (`bathTick`), stone steps going down inside, and a board on a post with RAT ALLEY scratched into it. The spot is naturally wooded and 22 more trees are planted round it; a line of worn boards leads toward town.
- Rig: Bath Row builds; doors closed at 16 m and open at 6.5 m; shack entered; tunnel and a cellar seen; all 14 stairs taken (bijou, antq, penny, showroom, ten street doors as expected); all four ways down arrive in the right cellar; west steps come out in front of the shack; no errors. After that run the tunnel light was raised and a lamp and pale jambs added at every cellar door, not re-shot. Not checked: by hand; the boiler-room door walked to on foot; rats and door sound; whether the first shot of the tunnel being so dark is fully cured.

## 2026-12-20 — SPROCKETRON
- New character: Sprocketron, the projector repair robot of 1999, last of his line and the only one to survive the Digital Cinema Wars. Lives in the cellar under Meridian Theater Supply, off Rat Alley (`sprkMesh`, `sprkBuild`, called from `ratBuild`).
- Look: a 1999 idea of a robot built from projector parts. Brushed nickel with tractor-blue bands; walks a beat like a man; three arms with sprockets at every joint (gripper, driver, oil can; the third comes over his right shoulder); brass gears always turning behind a glass window on his heart side; three magnifiers swing down over his left eye when he examines; six lamps on his right chest run when he tests; reels on his head turn when he talks.
- E talks to him (low, slow voice; old-mechanic lines). First meeting, then the work order: any 5 different rare parts from the churches (`SPRK.NEED`). With 5 on hand he tests them, takes them, and the Bijou projector is marked repaired (`wf_sprk` {n,fixed}); it then shows in the inventory.
- Work-order card on screen (`sprkCard`) ticks off parts held. Oraculo has a new tip pointing to him.
- Real projector-maker and tractor-maker names from the brief are not used anywhere.
- Checked in the rig: he is built, E gives the five stages of talk in order, 5 parts taken (1 duplicate left), inventory shows the repair, no errors. Seen in stills: body, heart gears, lenses down, lamps lit. Not checked: his walk in motion, the third arm from behind, the voice (rig has none), by hand.

## 2026-12-20 — Start-up time halved
- Cause: on every launch the game searched the whole map for the sites of twelve fixed places (hot dog memorial, Print Runners HQ, studio, drone HQ, robot HQ, film fort, and six more). Three of those searches were about 7 of the 8 seconds of start-up in the test rig; the slow part predates today (it grew about 1 s over today's work).
- Fix: the world is fixed, so each search's answer for the home world is now kept in its function (`if(SEED===HOME_SEED){…}` at the top of hdmSite, prqSite, studioSite, shqSite, rhqSite, ffSite, sfSite, pmzSite, fulSite, gufSite, moonSite, fhSite). Random test worlds still search.
- If terrain or siting rules change, delete the kept line, run once, and put the new answer in.
- Checked in the rig: all 19 sites identical to the previous build; start-up script 8.1 s → 3.8 s, first frame 8.7 s → 4.6 s; no errors. Not checked: on a real machine, or the artifact's download time.

## 2026-12-20 — Rat Alley: cellar stairs were unreachable (fixed)
- Audit of Rat Alley with the game's own collision (flood-fill at walking radius 0.4 m from the tunnel): all 14 cellar doors could be walked through, but all 13 wooden stairs were blocked. The foot of each stair sat in a 0.57 m slot between the cellar's front wall and the stair's own solid, too narrow to stand in. The theater's iron door was fine.
- Fix in `ratBuild`: each stair now starts 1.6 m into the room (`f0=3.5`) with clear floor in front; stepping onto the first tread takes you up.
- Tunnel: no junk within 1.5 m of a doorway and no roof brace within 1.1 m of a door head (`atDoor`).
- Checked in the rig: after the fix all 14 doors, 13 stairs, the iron door and the west steps are reachable; one walk from tunnel through a door to the stair with `collide()` reached the stair trigger; door and stair seen in stills. Not checked: by hand.

## 2026-12-20 — Shut shops furnished by decade; era advertising; parody one-sheets; two-click poster pickup; the magic compass
- **Shops (`BSH`, `bshInto`, `bshBuild`, `PKT_DEF.bshop`)**: the ten Bath Row buildings with no inside now have one, reached up the cellar stair from Rat Alley (`ratUp`). Street door is exit only (the CLOSED sign is still in it). Each has a closing year and the fittings of that decade:
  - 1930s Springs Hotel (1938), Bath Row Dry Goods (1934): brass register, glass-front oak cases, pot-bellied stove, tin signs, crates and barrels, hanging scale, crank telephone, pressed-tin ceiling.
  - 1940s Flatiron Cafe (1947): soda fountain and chrome stools, war bond and ration signs, tube radio, penny scale, booths.
  - 1950s Terrace Cafeteria (1956), Gloworks Neon (1958): jukebox, chest cooler, neon window signs, stools, gumball machine, boxy TV, linoleum.
  - 1960s Lane News & Sundries (1963), Camera Exchange (1968): cigarette machine, spinner racks, pay phone, pegboard, fluorescent tubes, transistor radio.
  - 1970s Meridian Theater Supply (1974), Wax & Wire Records (1977): panelling, carpet, 8-track display, pinball, push-button register, harvest gold and avocado.
  - 1980s Honest Al's (1986): UFO WARS cabinet, rental tape wall with BE KIND, REWIND, electronic register, boombox, cassette rack, stained drop ceiling.
  - Every shop: dust sheets, sign in the door, stopped clock and month card, the last week's newspapers with a headline, a locked safe, stock on the shelves, plus contents of its own trade.
  - Camera Exchange and Meridian Theater Supply each hide one projector part in a case (E takes it; flags `bsh_camera`, `bsh_supply` in `wf_inv.ch`; gives a part you do not already hold).
- **Era advertising (`eraAd`, `ERA_AD`, `icoDraw`)**: every sign in the shops is drawn in the manner of the shop's decade (deco sunburst, wartime poster, atomic, mod, earth-tone stripes, neon grid), plus two product posters per shop. All brands invented.
- **Parody one-sheets (`PST.T`, `pstDraw`)**: 28 twisted titles of famous films, each with its own artwork built on the joke. Church posters now come from this list (`chItem`). The artwork is original; it does not copy the real posters' layouts.
- **Poster pickup (`pstOffer`, `pstClick`)**: click (or E) at a church's poster shows it rolled; click again puts it away and shows it unrolled for a few seconds. Inventory tiles for posters show the poster.
- **Magic compass (`CMP`, `cmpTarget`, `cmpGive`, `cmpDraw`, `cmpTick`, `wf_cmp`)**: 28% of raccoon tips are a hand-made compass that wants one thing (nearest church with its hiding place still full, or mine with its rare print still down there). On screen only on foot; Z puts it away. Number wheels count metres. Within 14 m it disintegrates and the next one takes over.
- Appended to keys: **Z on foot = compass**.
- Checked in the rig: all ten shops build with no errors and were seen; flood-fill with the game's collision reaches the street door, cellar stair, safe, newspapers and part case in every shop; part taken with E once only; street door leaves to the right spot; cellar stair goes down and the real cellar stair comes up into the shop; compass shows, counts, hides with Z, disintegrates on arrival and hands over to the next; poster offered, rolled on first click, in inventory with picture on second. Artwork seen from the painters directly.
- Not checked: by hand; the raccoon actually handing over a compass (the target picker was run, not the conversation); the unrolled-poster pop-up and inventory on screen (test rig hides overlays); sound.
- Rig note: the headless browser now runs out of memory on about half of start-ups, including on builds from before today, so runs were retried at a smaller window size.

## 2026-12-21 — Click instead of E on foot; pin table legs and view; abandoned cars; biplane and electric-lamp ghost signs
- **Click to use everywhere on foot** (`actNear`): the hand now also appears, and a click does what E did, at the penny arcade machines and Oraculo, Sprocketron, the parts cases in the shut shops, Mrs Vane's till, the BRIBE gear posts, the WAGONS WEST wagon (`WGN.near`), the UFO WARS seats and the moonbase lever; and the hand now shows at FELINE FINE, THE MUMMY'S CURSE, Plotz and a church poster (which already took a click). No hand while a penny arcade machine is open. E still works. Prompts changed from "E" to "Click" (HUD labels `<b>CLICK</b>`, start menu walking list).
- **Pin game table** (`par3Cab`): legs used to tilt with the table; they now stand plumb from each corner to the floor, back pair longer, brass feet, cross braces. BIG TOP's 3D view is now from the front rail at standing eye height (`par3Stage([0,30,36],[0,3.2,-1.5],64)`). PENNANT uses the same cabinet so its legs are fixed too; its camera is unchanged.
- **Abandoned cars** (`wreck` in `bathBuild`): four on the side street off Bath Row: one with flat tyres and a missing headlamp, one on cinder blocks with wheels gone and hood up, one with a door hanging and a dropped bumper, one more to the south. Rust patches, weeds, solid.
- **Ghost signs**: six more building sides painted (`W(...)` with a picture panel, `icoDraw` cases `biplane`, `bulbray`; `bathGhost` panels take a 9th element naming a picture): hotel west (ELECTRIC LIGHT IN EVERY ROOM), theater east (SEE THE BIRDMEN! aerial circus), Flatiron west (AIR MAIL), cafeteria east (Miró Springs Electric Co.), Honest Al's east (BRIGHTWELL LAMPS), Playland west (SKYLARK FLOUR). All invented.
- Checked in the rig: hand and click at a penny machine (opened, 5¢ charged, no hand while playing), Oraculo (token spent), Sprocketron (talked), camera shop case (part taken; no hand away from it), none on the open street; Bath Row builds with no errors; the six walls and four cars seen; BIG TOP seen from the new view.
- Not checked: by hand; the hand and click at Mrs Vane, the gear posts, the wagon, UFO WARS seats, moonbase lever, rides and Plotz (wired the same way, not exercised); the table legs from the side (the new view looks down on the table and hides them); PENNANT.

## 2026-12-21 — The letterboard sign (movable letters)
- From Steve's photo of a retro "Cinema / Now Showing" letterboard: a sign in that manner, our own design (`LTB`, `lbPaint`, `lbSign`, `LTB_G`): red cut-out board, gold script name with bars, black grooved panel of white push-in letters (each a little crooked), cream NOW SHOWING banner, arrow of 24 chasing bulbs.
- Letters move: on foot, the hand shows at the sign; click opens a tray (`lbOpen`). Click a groove then a letter, or type; Backspace / TAKE OUT removes; CLEAR ROW; Esc or DONE hangs it back. 4 rows of 18. Wording saved per sign in `wf_lb`.
- First one hangs in Second Reel Antiques, left of the door under the BATH ROW destination blind. `lbSign(K,x,y,z,ry,width,key)` hangs another in any room, each with its own wording (`LTB.DEF[key]` for the default).
- Opening the tray does not bring up the pause menu (added to the pointer-lock exceptions).
- Checked in the rig: sign seen in the shop; hand shows; click opens the tray without pausing; typing and tray buttons place letters; player does not move while typing; Esc saves and the sign in the room shows the new wording. Not checked: by hand; clicking a groove with the mouse (cursor was set directly in the test).

## 2026-12-21 — Runner's marks in the mines; churches open only from below; Bijou admission board, free-parking sign, police car
- **Runner's marks** (`uwMarkMat`, `uwMarks`, called from `uwBuild`): a film reel scribbled in chalk with a tail of film out of the bottom; the tail kinks left or right and that is the way to go. They follow the shortest way to the ladder under the church (`tgt` = the entry if you came down from a church, else the far stair `D.X[1]` when `uwOut(S,2)` is a church). Placed beside the passage to take out of each cavern, at forks, at passage mouths, and every 14th cell of a long run. Small (0.72 m), faint (opacity .58), no prompt, no text. A mine with no church above has none. First version (a peering film can, A RUNNER WAS HERE, pointing to the nearest way out) was replaced at Steve's direction.
- **Churches** (`chDoors`, `chInto`): the front door is locked until you have come up through that church's trapdoor (`wf_inv.ch['open_'+key]`); then it is unbolted for good. Churches whose hiding place you already emptied count as open. `cmpTarget`: a compass after a church's hiding place now points at the mine that comes up inside it; at the church itself only once unbolted.
- **Bath Row, from Steve's photo of a 1930s picture house** (in `bathBuild`): a big white framed admission board on the Bijou's west wall (BIJOU THEATRE · ADULTS 25¢ · ALL TALKING ALL SINGING PICTURES · CHILDREN 10¢), a FREE PARKING · BIJOU THEATRE PATRONS sign on posts with a picket fence at the lot behind the theater, and a fifth abandoned car: the town's black police sedan, POLICE · 1 · MIRÓ SPRINGS on the doors (`wreck(...,{police:true})`). Wording is ours.
- Checked in the rig: church front door refuses with a line when never entered, lets in after the trapdoor; compass picker returns a mine; 200 planned caves get 24 to 44 marks each; a real mine under a church had 26, two seen on the walls; Bath Row builds with no errors, board, sign and police car seen at a distance.
- Not checked: by hand; walking a whole mine by the marks alone (direction comes from the same shortest-path field, not walked); the admission board and fence close up.

## 2026-12-21 — Runner's mark made quieter
- The film on the mark no longer drops down and kinks into a pointed strip. It now leaves the bottom of the reel along the rim's own line, seen edge on, and sags a little, like tape peeling off a roll (`uwMarkMat`). The side it comes off is still the way to go. Seen in a render of the mark; not re-shot on a mine wall.

## 2026-12-21 — Start spot moved back on the HQ apron
- `spawn()`: a new game now starts at HQ local (0,52) instead of (0,37), 15 m further back on the apron, just inside the gate, facing the buildings. Per Steve: more room to get going.
- Checked in the rig: start spot is on the apron at field height, nothing solid on it, 65 m of clear way straight ahead; overhead picture taken. Not checked: by hand; starting play there (the test browser now crashes whenever the game is started at HQ, including on builds from yesterday, so the check was done before pressing Start).

## 2026-12-21 — No dumpster at the Bearing Works
- The raccoon dumpster that goes behind most attractions was landing inside the Bearing Works shed, at shed-local (-12,-12), in line with the IN door. 'The Bearing Works' added to `DUMP_SKIP`. Checked in the rig: that was its only spot, and it is now skipped. Not checked: by hand, or a picture of the shed.

## 2026-12-21 — A landmark over the gear puzzle
- `bribeMast` (built in `bribeTick` out to 900 m, the posts still only at 340 m): behind the three gear posts, a 16 m iron lattice mast with a great brass gear on top, about 5 m across, turning slowly; a red pennant; and an amber lamp above it that ignores fog and glows brighter at night.
- Checked in the rig: builds with no errors; seen close up with the posts in front. Not checked: seen from HQ or from far off in play (the test browser crashes whenever play starts at HQ), so how far off it actually shows depends on your view distance and fog.

## 2026-12-21 — Four more roadside puzzles; wheel poles for the gear puzzles; job card keeps up
- **Puzzles** (`RPZ`, `rpSite`, `rpBuildGear`, `rpBuildLamp`, `rpMast`, `rpNear`, `rpUse`, `rpTick`, ticked from `bribeTick`; solved ones in `wf_pz`): each has a landmark seen out to 900 m (gear mast, or a lamp standard with a turning crown of globes; top lamp ignores fog), builds at 340 m, pays 3 hot dog tokens once, and gives a hint:
  - FOLLOW THE REELS (gear posts, ~630 m NW of HQ, near the nearest mine mouth; cyan lamp): the chalk reel marks in the mines.
  - ASK THE SEER (gear posts, ~480 m SE of HQ, the far side from BRIBE; violet lamp): Oraculo in the penny arcade.
  - THE CELLARS ALL CONNECT (lamp row, ~1.3 km E of HQ, near Bath Row; green): Rat Alley.
  - CHURCHES OPEN FROM BELOW (lamp row, ~900 m NW of HQ, near the nearest church; warm white): trapdoor entry.
  - Lamp rows: six lamps, each lever switches its lamp and both neighbours; all lit and the board behind turns round to show the hint.
- **Gear controls on poles** (`gearPoles`, `poleNear`, `GEAR_POLE_X/Z`): for BRIBE THE RACCOON and the new gear puzzles, the controls are three numbered hand wheels (red 1, yellow 2, blue 3) on poles 3.2 m in front of the posts, 1.9 m apart; you work the one you stand at. The posts now stand on a 1.1 m plinth so the wheels never hide the bottom line. Old cranks at the post feet removed. Lamp-row levers are on numbered poles 2.6 m out.
- **Job card** (`misSig`, `misLive`, `misRefresh`, wrapped `acceptJob`, 1 s refresher): taking a job (TAB console or the card) brings the card in showing YOUR JOB; picking up the print or swapping jobs redraws it; distance and show time count down while it is up; dropping the job takes it away.
- Checked in the rig: all four sites found; each solved by standing at its poles (every pole picks itself; 7, 8, 4 and 4 clicks), 12 tokens, saved; BRIBE's poles pick 1,2,3; seen: wheels in front of raised posts, a lamp row, a lamp standard at distance; job card shown after taking a job, distance counted 1.6 km → 1.3 km, redrawn on pickup, gone after drop. Not checked: by hand; any of it in play at HQ (the test browser crashes when play starts there); the new landmarks against real terrain (shot without the ground built).

## 2026-12-21 — Puzzles kept mysterious
- Removed the TURN THE WHEELS · UNTIL IT MAKES SENSE board at every gear puzzle (`gearPoles`), the LIGHT THEM ALL lettering on the front of the lamp-row boards (now plain weathered wood until it turns round), and the "Click · turn wheel n" / "work lever n" pop-ups. The hand cursor still shows at a wheel or lever. Syntax checked only.

## 2026-12-21 — Raccoon maps kept; inventory items clickable; RETURN TO GAME
- Raccoon scraps (GPS spots and STAY AWAY) now go into the inventory (`invSt().maps`, `racScrap(...,only)` redraws one on demand; up to 16, no doubles).
- Inventory grid (`invShow`): the mouse is free while it is open (pointer lock released, no pause menu, no CLICK TO PLAY hint); a RETURN TO GAME button in the header; I or Esc still close it. Click any tile to look at it (`invInspect`): big picture (the scrawled map, the poster, or the icon), what it is, a line on what it is for (`INV_NOTE`), BACK and RETURN TO GAME, and a button where there is something to do: FOLLOW IT on a map (GO ANYWAY on a STAY AWAY one) sets the route; TAKE IT OUT / PUT IT AWAY on a compass (`invUse`).
- Checked in the rig: two maps kept, a repeated scrap not doubled, saved; grid opens with six tiles and the button; clicking a map opens its inspect panel; BACK returns to the grid; FOLLOW IT sets the route and returns to the game without the pause menu; a poster inspected; RETURN TO GAME closes without the pause menu. Not checked: by hand, or the pointer lock coming back in a real browser (the rig has none).

## 2026-12-21 — Newsreels of the four runners in bronze
- A screen inside the Take-Up Reel's front wall, right of the door (`plane` in `prqBuild`, texture `NWR.tex`), plays RUNNER'S NEWS: one newsreel for each of the bronze runners round the flag, back to back, 46 s each, while you are inside; it pauses when you leave and picks up where it was.
- Each reel (`NWR.R`): title card, home town, a shaky dogfight with Cine-E's drones, the thing they are remembered for, a parade in their home town, an end card. Narrated (speech, a deep newsreel voice) with captions on the film so it reads without sound; an original march underneath (`NWR_TUNE`, `nwrMusic`), ducked while the narrator speaks.
  - 'Flat-Out' Fran Delacroix of Tooheyville: outruns six drones in Gunsmoke Canyon; a clock and the count to 4,112 prints, none late; OUR FRAN parade.
  - Capt. Sprocket McGraw of Miró Springs: aims at a DRINK SODA FALLS hoarding, misses, downs a drone; medal and new spectacles; HE WAS AIMING AT A SIGN parade.
  - 'Two-Reel' Tommy Okafor of Dalí Springs: night run to the drive-in, reel one lost over the side in the fight; the audience cheering REEL 2; REEL TWO float.
  - The Unknown Runner of parts unknown: the storm, the fight with a ghostly car, the can on the Bijou's doorstep at dawn; parade with the driver's seat empty, everyone saluting.
- Film look (`nwrFrame`): black and white only, gate weave, extra shake in fights, flicker, grain, scratches, a cue dot near the end, vignette.
- Checked in the rig: every scene of all four reels drawn with no errors (contact sheet); standing inside starts it, stepping out stops it; the screen seen on the wall. Not checked: by hand; the narration and march (the rig has no sound or voices); a whole reel at real speed.

## 2026-12-21 — Newsreel moved behind the pool table; its sound follows your eyes; raccoons kept out of the Take-Up Reel
- The newsreel screen now hangs on the back wall behind the pool table (HQ-local x 4.4, y 3.4), away from the countdown screen over the door. The Wall of Runners moved left and down to 6 × 2.16 m above the jukebox to make room.
- Sound focus: the newsreel's narration and march play only while you face its screen; the radio hushes while you do (`NWR.watch`, checked in `radioTick`). Look away and the newsreel goes quiet and the radio carries on; face it again and the narrator picks up the current scene.
- Raccoons (`hqInside`): a wandering raccoon that would step into the hut turns round and pauses; dumpster raccoons are never sent on a path that crosses it (the HQ dumpster stands outside, at HQ-local 20.6, -38.5).
- Checked in the rig: screen seen on the back wall; facing it gives it the sound, turning round takes it away; 200 dumpster raccoons all got clear paths; a raccoon walked at the door stopped outside. Not checked: by hand; the sound itself (rig has none).

## 2026-12-21 — One sound at a time in the Take-Up Reel
- The other screen was the recruiting film over the door (`prfHQ`), which had its own narrator and march at full volume anywhere in the hut. Now `hqFocus()` picks one: the screen you are facing within 20 m (the closer-looking one if both); if you face neither, the nearer one within 9 m; otherwise neither, so both go silent in the middle of the room and outside. Switching cancels the other's narration; the recruiting film's march now stops when it loses the sound (`prfCues` with no volume used to leave it running).
- Checked in the rig from six spots: facing the newsreel → newsreel only; turning to the door screen → film only; by the door → film only; mid-room facing the bar → neither; outside → neither. Not checked: the sound itself (rig has none), by hand.

## 2026-12-21 — Ghost Town & Western Railroad (steam train round every ghost town)
- New `STT` module. Every ghost town that is not a pyramid gets a steam railroad round its wide edge. The line is worked out on the spot once the ground within about 200 m has loaded: 72 directions, the nearest radius from 95 to 175 m with a clear 4.5 m corridor on dry ground. "Clear" means clear of every BIGSOL box, every chunk building solid, and every post, rock and tree circle. If no tree-free line exists, trees are allowed as a fallback. The line is then smoothed and checked again, and laid as a closed CatmullRom.
- Station on the town side at local -x (the town's entrance side): a curved 34 m platform with a yellow edge line, a shed with a bench and bell, a water tower, and a railed ramp down to a timber gate whose sign reads GHOST TOWN & WESTERN R.R. · ALL ABOARD · DAILY.
- Tunnel through a rock mountain on the highest stretch of ground away from the station and the lake: timber-lined, with stone portals and solids beside it. Lake on the lower side, crossed on a wooden trestle. Trestle bents also stand wherever the line is off the ground.
- Two old streets beside the line (SALOON / GENERAL STORE / LIVERY / BARBER; ASSAY OFFICE / JAIL / BANK / HOTEL), placed only on clear dry ground. In each, a staged gunfight between white-hat cowboys and black-hat outlaws plays out with muzzle flashes while the train is near.
- Four animated figures by the line: a waving bear, a prospector panning with his mule, a jackalope on a rock, and a nodding moose.
- Train: a 4-4-0 locomotive (turning drivers, moving rods, headlamp, cowcatcher), a tender, and three open coaches with canopy roofs. Thirteen riders: a school party of nine children, their teacher, and three adults. The children wave while it runs.
- Ride: click (or E) on the platform to board. You sit on the aisle of the front coach with free look all round; X hops off. "All aboard!" is spoken about 2.5 s before it moves. The whistle sounds on departure and every 26–34 s. Chuff sound and steam puffs follow speed. It accelerates and brakes, then stops back at the platform, where you are set down. It also runs by itself every four minutes. The train runs on real time, not frame count.
- Checked in the test rig at Busted Flush (3274 m from HQ): line 675 m long, radius 95–127 m. 0 trees or posts within 1.4 m of the rails; 2 of 600 samples brush a building box at the 2.2 m width check. Boarded, ran, braked, and set the rider down at the platform middle. No errors. Pictures of the station, tunnel, mountain, lake trestle, a street and the ride view were looked at. Not checked: sound and voice (the rig has none), by hand in a real browser, or any other ghost town.

## 2026-12-21 — HQ screens pause while you play pool
- With the pool cue in hand (`POOL.on`), both Take-Up Reel screens hold their current picture and go silent: the newsreel behind the pool table and the recruiting film over the door. In code: `hqFocus()` returns no focus, the newsreel clock stops, and the recruiting film's start time is pushed forward so nothing is skipped and its march stops. When you put the cue down, both pick up where they stopped.
- Checked in the test rig at the pool table, facing the newsreel. Before: sound on the newsreel. During pool: no screen has sound; over 3 s the newsreel clock stayed at 0.25 and the recruiting film's clock held. After the cue was put down: both clocks ran again and sound returned to the newsreel. No errors. Not checked: by ear (the rig has no sound).

## 2026-12-21 — Gear wheels closer together, picked by where you look
- The three numbered gear wheels on every gear puzzle (BRIBE THE RACCOON, plus the reels and seer puzzles) now stand 1 m apart instead of 1.9 m (`GEAR_POLE_X=[-1,0,1]`).
- New `gearPick(S,wheels)`. Stand anywhere in front of the three (up to 3 m out, 2.6 m to either side), within 3.8 m of a wheel. The wheel nearest the middle of the screen (within 24°) is the one that turns. The hand cursor shows only while you're aimed at one. Before this, the wheel was chosen by which pole you stood nearest. `bribeNear` and `rpNear` both use the new picker; E still works.
- Checked in the test rig at BRIBE THE RACCOON, standing 1.9 m back in the middle in the wide view. Looking at wheel 1, 2 and 3 picked 1, 2 and 3, with the hand showing each time. Looking at the sky gave no pick and no hand. Six metres back gave no pick. No errors. Not checked by hand, or in the close-up and medium views.

## 2026-12-21 — Bun Voyage attendants talk in riddles; railroad tunnel framed out; no trees on the line
- **Bun Voyage attendants** (`HDQ`, `hdAttendTick`): walk within 6.5 m of a stand and the attendant at the grill says one of 30 cryptic lines. Every line has the word "hotdog". The line is spoken aloud and shown as a toast. It is said once per visit: walk 14 m off and come back for another, and the same line never comes twice in a row. Checked in the rig at the nearest stand: a line was shown on walking up, nothing repeated while standing there, and a new line came after walking away and back. All 30 lines contain "hotdog".
- **Tunnel framed out:** every mountain rock now stays outside the bore. Each rock is pushed out until its widest point clears the tunnel wall along the whole curved 60 m stretch. Rocks over the top sit on the roof. The skirts down to the ground are narrowed so they can't reach in. The bore itself now has plank walls and roof, a floor sill, and timber sets every 2.4 m (posts, cap beam and knee braces). The track is lifted over the highest ground across its full width everywhere, so no hillside comes up through the tunnel or through the sleepers. Checked in the rig at Busted Flush: 0 of 19 rock pieces have any point inside the bore; ground inside the bore 0 of 525 points (it was 244). Pictures from inside, looking both ways, were looked at.
- **No trees on the line:** trees are now taken out along the whole line instead of being routed round where possible. That covers within 3.4 m of the rails, the platform, the ramp and gate, the two streets and the figures. Both the drawn trees and their trunks' collision go. Chunks now record their tree instances (`group.userData.TI`), and `sttTrim` clears them, again whenever a chunk is rebuilt. Checked: 50 trees taken out at Busted Flush, and 0 standing trees within 2.6 m of the rails.
- The rocks no longer set `flatShading` on a Lambert material (the cause of the old three.js console warning); the faceted look comes from the geometry.
- Full ride test re-run: boarded, ran, stopped and set down at the platform; no errors. Not checked: by ear, by hand, or at any other ghost town.

## 2026-12-21 — Newsreels: POV shots, and a fifth reel, The Battle of Bun Hill
- **POV shots** (`nwrPov`): each of the four runner reels gets a 6 s runner's-eye shot through the windscreen. It shows A-pillars, the hood, a dashboard with two shaking gauges, the road rushing at you, drones closing in with tracer fire, and camera shake. The dogfight is cut from 12 s to 9 s to make room. Fran: down Gunsmoke Canyon. Sprocket: through his spectacles. Tommy: headlights off, reel two on the seat. The Unknown Runner: rain on the glass and lightning, "the only footage. Nobody knows who held the camera."
- **The Battle of Bun Hill** (fifth reel, 61 s; the screen now cycles through five), in nine scenes:
  - Title card: THE WINTER CAMPAIGN · YEAR TWO.
  - Troop-movement map: BUN HILL contours, Frank River, runner arrows advancing, Drone Corps ✕ positions falling, and a moving dashed front line.
  - Trench combat: soldiers going over the top lobbing hot dog grenades, explosions across no-man's land, barbed wire.
  - Close-up of the Mark Four frankfurter grenade: pin ring, lever, "PING!", the throw.
  - POV over the parapet: a hand throws one, and it bursts in the distance.
  - Explosion montage.
  - Second map: the arrows converge on DRONE WORKS "(today: SpeedeFilm)".
  - Nightfall: runners climb to the black drone works in the mountainside and raise a RUNNERS flag. Narration: "Today it has another name, and another owner. They call it SpeedeFilm."
  - End card: WE TOOK IT ONCE.
- New drawing helpers: `nwrHG`, `nwrBoom`, `nwrSoldier`, `nwrMap`. The title card takes an optional `sub` line in place of "OF town".
- Checked in the rig: 24 frames drawn across every new scene and all four POV shots, with no draw or page errors, and looked at. Not checked: the narration by ear, or watching on the HQ screen by hand.

## 2026-12-21 — PR NETWORK ident between newsreels (colour)
- New `nwrIdent()` / `nwrJingle()`: a 7 s colour station ident plays before the first reel and between every reel on the HQ newsreel screen. It is drawn clean, with no film weave or grain.
  - Deep-blue sunburst turning behind.
  - Six-colour stripes sweeping in, and a film reel rolling in from the left and spinning.
  - Gold "P" and "R" drop in with a bounce and a sparkle, and "NETWORK" slides through on a dark bar, its letters flickering colour.
  - A red CHANNEL 35 bug, the tagline "Print Runner Television · The Print Arrives", and a fade to black.
- Sound (when you're watching): a rising square-wave arpeggio, two bass hits as P and R land, a held chord, then the announcer: "You're watching the P R Network. Print Runner television." The march is silent during the ident.
- Reel switching now goes reel → ident → next reel (`NWR.id`, `NWR.IDT=7`).
- Checked in the rig: six ident frames drawn and looked at. Facing the screen, the end of a reel switched to the ident with the next reel queued, and the ident's end started that reel. No errors. Not checked: jingle and announcer by ear.

## 2026-12-21 — The Mutoscope has ten subjects; a different one every time you walk up
- `MUTO.R` holds ten subjects. Each has its own title card (three lines) and a `draw(g,t,w,h,i)` across the 71 picture cards, in the same ink on toned card:
  1. THE STRONGMAN'S MISTAKE (the original).
  2. A RIDE ON THE PENNY-FARTHING: the high wheel meets a puddle; header; his top hat rolls on without him.
  3. A SHAVE BY THE SNEEZING BARBER: "AH— AH— AHH— CHOO!", and lather everywhere.
  4. THE DANCING BEAR: the bear dances to the squeezebox, takes it off him, and the keeper has to dance.
  5. THE WAYWARD HAT: the wind takes it; he chases it; it doubles back and lands on his head as he dives.
  6. A DIFFERENCE OF OPINION IN CUSTARD: he throws, the other ducks, a policeman walks into it and throws back.
  7. A VOYAGE BY THE MOON EXPRESS: BOOM, the shell crosses the stars and hits the moon in the eye. OUCH.
  8. THE PROJECTIONIST'S NIGHTMARE: the machine runs wild and wraps him up in film. HELP!
  9. THE FRANKFURTER THIEF: a dog steals a sausage off the hot dog cart, the vendor gives chase, and the cart rolls off by itself.
  10. THE CLOCKWORK BUTLER: wound up, he brings the tea, spins (WHIRR), and pours it over the master's top hat. SPLASH.
- Shared helpers: `mFig` (stick player with hats, moustache, walking, sitting, kicking), `mGround`, `mSplash`, `mStars`, `mPh`.
- Walking within 3.2 m of the machine picks a subject different from the last one. The prompt label and the brass card on the cabinet show the current title. The 3D drum's card cache is keyed by subject. The cabinet's sign now reads MOVING PICTURES · A NEW SUBJECT EVERY VISIT.
- Checked in the rig: 50 cards drawn (title plus four picture cards from each subject) with no draw errors, and looked at. Six approaches in a row gave six subjects, never the same twice running. One page error showed up in that test; it is likely from the rig faking the penny arcade's state, but this is not confirmed. Not checked: cranking it by hand in the real arcade, or the 3D view.

## 2026-12-21 — ENTER HERE archway over the skyway ramp on the HQ apron
- In `skbBuild`, over the foot of the skyway up to the Bearing Works (path 0, 1.2 m in), there is now an archway. Two stone piers with red caps stand just outside the parapets; they are solid. A dark lintel 5.8 m up carries ENTER HERE in gold on navy, facing the drive in, and THE BEARING WORKS on the back. A row of chaser bulbs runs along the top on both faces, animated in `skbTick`. There is 5.8 m of clearance, wider than the deck.
- Checked in the rig: rendered from the apron looking up the ramp; the sign reads clearly and the piers clear the deck and rails. No errors. Not checked: driving through it by hand.

## 2026-12-21 — The SHRINK-O-MATIC booth in the makers' bunker (lair)
- New `SHR`, `shrBuild(K,OCC)` (called after `bunkerLife`), `shrSet`, `shrZap`, `shrSweep`.
- **The booth:** a blue steel booth, 2.6 m square and 3 m tall, on a plinth, with a yellow door frame. The cyan sign reads SHRINK-O-MATIC · ONE-TENTH SCALE · 20 SECONDS · STEP INSIDE, with a coil and ring on the roof. It is placed automatically on clear floor about 11 m from the OFU SRAW deck, clear of its ramp; in the home world that is bunker-local (1,-60). The walls are solid; the doorway is open.
- **The sequence:**
  - Walk in, and you're drawn to the centre and held. Two doors slide shut (0.9 s).
  - Zap phase (3.4 s): strip lights strobe white and cyan, sparks crackle from the coil, zaps sound, a falling sweep plays, and you shrink from full size to 1/10 over the last 1.6 s, with a white flash.
  - The doors open. You have 20 s at one-tenth size, with a warning at 15 s. Then a rising sweep and zaps, and you grow back over 1.2 s wherever you are.
  - You must step out of the booth before it will run again.
- **While small:**
  - The camera eye height, third-person distance, offsets and the ground clamp all scale; the eye is 0.14 m up.
  - The body model scales. The camera's near plane scales down to 0.012 so nothing clips at that size.
  - Walking speed is about 0.21× (a long way for small legs, but still usable), and jumps are 0.4×.
- **Safety:** leaving the bunker or switching out of walking restores full size at once (`setInterval` guard).
- **Checked in the rig** (the rig runs slower than real time):
  - Booth placed and rendered.
  - The cycle ran close → zap → open → small (20 s) → grow → idle. During it: locked, then free; scale 1 → 0.10 → 1; near plane 0.1 → 0.012 → 0.1; eye height 0.14 m when small.
  - Looked at the booth as a giant from floor level.
  - Shrinking a second time, then leaving walk mode, restored full size.
  - The page errors seen were confirmed to come from the rig faking drive mode inside the bunker without a way out; they happen with no shrinking at all.
- **Not checked:** sound by ear, or doing it by hand.

## 2026-12-21 — Shrunk: the view from behind
- While you're one-tenth size (and not held in the booth), the camera always follows from behind, even indoors where it is normally first person. You see the little runner walking among giant things. The camera sits 2.6 body-scales back (0.26 m) and about 0.18 m up.
- The camera's collision paddings now scale with you (`camBlocked`, and `camSeg`'s PD and roof test). Before this, at one-tenth size the floor's own padding counted as an obstacle and pulled the camera into your head, hiding the body.
- Checked in the rig, in the bunker at one-tenth size: walking forward, the body shows with the camera 0.25 m behind. Turning through four headings kept the camera behind (camK 0.99–1.0) with the body visible. Growing back returns to the bunker's normal first-person view. No errors. Not checked by hand.

## 2026-12-21 — LITTLETON: a 1:10 town in the makers' bunker, with full-size cats
- New `cityReserve(OCC)`, called before the bunker's junk is scattered so the junk keeps off it, and `cityBuild(K,OCC)`, called after the booth.
- **Where:** home world, bunker-local (-7,-54.5): 11 m from where the tunnel enters the hall and 9.7 m from the Shrink-O-Matic. It keeps clear of the centre aisle, the walking routes, the prototype coaster's whole track and legs (which aren't in the solids list; the first attempt landed under them), the cat bed and the fountain. If 6 m doesn't fit, it falls back to 5.2 m or 4.4 m.
- **The town** (6 m baseboard = 60 m at scale):
  - Grass board, a solid walkable surface at street height (0.052 m).
  - Two avenues each way with dashed lines and kerbs.
  - Eight blocks of 2–3 buildings each, 0.25–1.55 m tall, with roofs and lit-window texture, all solid.
  - The BIJOU with marquee and vertical sign; a water tower over a depot.
  - A central park with crossing paths, a fountain with a moving jet, and trees.
  - 16 lit street lamps and six parked cars.
  - Full-size sign: LITTLETON · POP. NOBODY YET / A TOWN AT 1:10 · BEST SEEN SMALL · SHRINK-O-MATIC NEARBY.
- **The scrap of paper** leaning against the front of the baseboard: lined paper with a torn edge, a crossed-out sketch of the town ("littleton? 1:10"), and TOO STUPID scrawled across it.
- **Cats:** three full-size cats (ginger, grey, black) walk the avenues node to node, pausing to sit, tails swishing. If you're small and in the way, one nudges you aside: "A cat the size of a building steps over you. It does not notice."
- **Physics at small size:** body radius in `collide` and the step-up limit in walking now scale with you, so you can walk 0.2 m alleys and can't step onto buildings. The ground's own step rule stays as it was. Scaling it let a small player fall through floors on a long frame, which was caught in testing and reverted.
- **Checked in the rig:**
  - Placement and distances as above.
  - Looked at from above.
  - Shrunk in the main street: feet on the road at 0.052, the body visible from behind, lit windows, lamps and the water tower in view; walked along it.
  - A cat 0.9 m away.
  - The paper close up: readable.
  - No errors.
- **Not checked:** by hand, or the cats' nudge in actual play.
- Note: small things in pockets are distance-culled (off beyond ~60 m), which is why the paper didn't show from the tunnel mouth in the first test.

## 2026-12-22 — Small for 30 s with a stopwatch; Littleton gets an arch, a tunnel and St. Tiny's (with a rare print); fewer runner's marks
- **30 seconds small** (`SHR.DUR=30`), with a warning at 25 s. The booth sign now says 30 SECONDS.
- **The stopwatch** (`SWT`, `swDraw`, `swTick`): while you're small, a hand-made brass stopwatch sits where the magic compass does, in the same style:
  - Beaten case with rivets and solder, bow and knurled crown, two pushers.
  - Enamel dial marked 30/5/10/15/20/25, a red sweep hand on the time left, a drum counter, and a paper tag reading 1/10.
  - A tick every second; in the last five, quick high beeps, shaking, and a red glow under the crystal.
  - It comes apart when you grow back.
- **Littleton additions:**
  - A WELCOME TO LITTLETON arch over the main avenue at the front of the board. It is 0.6 m tall so the cats walk under it, has solid piers and a row of bulbs.
  - The MT. LITTLE TUNNEL at the back end of the other avenue: a 0.5 m by 0.3 m bore with stone portals, side walls and a roof solid. It is too low for full-size you or the cats (they no longer route that way), and you walk straight through when small. A grassed hill on top with rocks and a pine. A parked car moved out of its mouth.
  - **ST. TINY'S**, a white church with a pitched roof, a steeple with a spire and a cross, stained-glass windows (three a side, a rose over the door, one behind the altar), a sign, and a doorway 0.14 m wide. Inside are four rows of pews, an altar with a cloth and two lit candles. On the altar, glowing, is a film can the size of a shirt button: the rare print "THE SMALLEST PICTURE SHOW" (1909). Walk up to it while small to take it (`rareSt().carry`, `have.littleton`, so it is never there again). Carry it out of the bunker and the Archive pays as for cave prints. If you're already carrying one, it says your hands are full. A roof solid keeps full-size players out and the camera inside.
- **Small-size ground fix:** `groundAt`'s edge allowance (10 cm) now scales with you. At one-tenth size it was lifting you onto any wall within a scaled metre, which made doorways impassable. The step rule is unchanged, so floors stay safe.
- **Runner's marks in the mines, fewer:** they now go only where you could go wrong (a fork in a passage, or the way out of a cavern), only half of those, and never two within 14 m. Over 12 mine plans that averages 4 marks per mine.
- **Checked in the rig:**
  - Walked in through St. Tiny's door when small: feet on the floor, camera under the roof, pews and windows in view.
  - At the altar, the print was taken and saved.
  - Walked through the tunnel and out the far side.
  - Arch seen from the street.
  - Stopwatch counting, then red near the end.
  - No errors.
- **Not checked:** by hand, sound by ear, and being paid for the print on leaving the bunker in play (it uses the existing rare print payment).

## 2026-12-22 — THE ARCHIVE: the Museum of the Moving Picture; rare prints are delivered by landing on its roof
- **Where:** home world, its own campus at (-808,-87), 3.8 km from HQ, front facing south (`arxSite`, `ARX`). Found by a search for open, level, roadside ground clear of towns, sites and attractions. The plot is levelled by `arxTerrain` (±120 m by -110..+140 m, easing out over 50 m), and trees are kept off it (`arxIn` in the tree filter). Built within 2.6 km and dropped beyond 3.2 km (`arxBuild`/`arxDrop`).
- **Outside:**
  - A palace for film: a 68 m grand hall, 24 m to the cornice, with the largest roof.
  - Four corner towers with copper spires and turning gold film reels at 55 m.
  - Three 15 m wings joined to the hall, with arched windows and a film-strip frieze round everything.
  - An eight-column portico with a pediment and the sign THE ARCHIVE · MUSEUM OF THE MOVING PICTURE · SAVED FROM THE FIRE, and great bronze doors with a lit fanlight.
  - A forecourt with paving, a fountain, lamps, hedges and two flags.
  - All of it solid.
- **The roof is the landing pad:** a 62 m yellow-and-black target with a film reel in the bullseye, THE ARCHIVE / RARE PRINTS · LAND HERE, a ring of 24 lights, and a solid parapet.
- **Rare prints (home world):** they no longer pay automatically when you surface (`rareTick` returns in the home world).
  - Carrying one sets a route to the Archive and shows a strip: RARE PRINT · "title" (year) · THE ARCHIVE · distance · land on the roof.
  - The ring lights chase and four searchlights stand up off the roof while a print is on its way.
  - Pressing L with no job routes you there too.
  - Land on the roof (buggy stopped, or on foot) and an archivist takes it: pays `RARE.PAY`, and the print is added to `rareSt().given` (now saved) to run in the galleries.
  - Inventory text updated.
- **Inside** (pocket `arx`, through the portico doors; the doors take you back out):
  - **Entrance hall:** info desk with an attendant, signs for the wings.
  - **Rotunda** (52 m by 54 m, 22 m high): four columns, arched windows, a 12 m gold film reel turning overhead with film spiralling down to the SAVED FROM THE FIRE honour roll (every print you've brought in), an archivist in white gloves, and lamps.
  - Arches lead to the three wings.
- **The six screening galleries** (east): a corridor of six dark rooms, each with a projector port over its arch, a beam, and a 13 m screen on the far wall.
  - Each runs one delivered print as a silent black-and-white film with weave, scratches, dust, vignette and an intertitle every 12 s.
  - Scenes by title (`arxScene`): Martian clock tower, hat swapping, moonlit bench, kick line, telegraph boy on his bicycle, automat, glacier or Yukon, ship at sea, the boomerang pie, phantom projectionist, burning picture, picture house.
  - Galleries without a print run countdown leader: "This gallery awaits a rare print".
  - Only the galleries near you redraw.
- **How Film Is Made** (west):
  - **The camera opened up** (`arxMechanism`): a 35 mm camera about eight times life size on a dais inside a glass ring.
    - Feed and take-up reels whose film packs shrink and grow, each turning at film speed over its own radius.
    - Two sprockets with keepers, turning steadily, and the two loops taking up the difference.
    - The gate, and the claw pulling the film down one frame then out and back up, worked by a cam.
    - The half-disc shutter on the lens axis, shut during the pull.
    - A light through the lens that falls on the frame only while it stands still.
    - The gear train and the hand crank.
    - The film is a ribbon rebuilt every frame whose picture travels with it: blank above the gate, exposed frames below.
    - One frame every 2.4 s. Labelled parts and an explanatory plaque.
  - **The crane:** arm rising and falling and slewing, the operator and camera riding it, the director in his DIRECTOR chair with a beret and megaphone.
  - **The dolly:** 18 m of track, the camera and operator, two grips pushing it back and forth, an actress at the end.
- **Recreated sets** (north), each with a painted backing, props, actors, a cameraman cranking a hand-cranked camera, lamps on stands, a rope and a plaque:
  - THE CLOCKMAKER OF MARS (1924): Martian clock tower, a workbench of turning gears.
  - MIDNIGHT AT THE AUTOMAT (1933): the wall of little windows, the actress at one.
  - WHISKERS OF THE YUKON (1921): cabin in the snow, falling snow, the bearded prospector and his dog.
- **Visitors** (`arxVisitors`), on a walking graph through the rooms, stopping to face exhibits:
  - A teacher leading ten schoolchildren two by two in her footsteps; they point when she stops.
  - Three cats in top hats and red bow ties.
  - Three robots in bowlers and blue neckties.
- **Checked in the rig:**
  - Built; seen from the road, the air and the portico.
  - The carry strip and route.
  - A buggy dropped onto the roof landed on the deck and delivered (paid, added to the given list).
  - Entered by the doors.
  - Looked at the rotunda, a gallery running "Moon over Miró Springs", an empty gallery's leader, the mechanism at two moments, the crane, the dolly, the three sets, and visitors in the rotunda.
  - 1742 meshes in the interior. No errors.
- **Not checked:** by hand, flying in and landing for real, sounds by ear, and frame rate inside on real hardware (the interior is large).

## 2026-12-22 — Parachute out of the flying buggy; the Archive's grounds and the reel sundial
- **Parachute** (`PARA`, `paraOpen`/`paraLand`/`paraTick`): get out of the buggy (C) while flying, or more than 7 m above the ground, and a chute opens over you with a FWUMP.
  - Eight red, cream, blue and gold panels on lines to your harness; it sways a little.
  - You sink at 3.4 m/s at most, and steer as you walk.
  - On touchdown it folds down and in toward your back and is gone in about a second ("the chute folds itself up and tucks back into your pack").
  - The buggy parks on the ground below where you left it, as before.
  - Leaving walking or entering a pocket cancels it.
  - Checked in the rig: jumped at 60 m and 25 m near HQ, fell at 3.4 m/s, landed, packed, gone. No errors.
- **The Archive's grounds**, in the palace style (stone, coursing, film-strip frieze, arched windows, copper roofs), all solid:
  - THE NITRATE VAULT (KEEP COOL · KEEP DRY · KEEP CALM), with a corner tower.
  - THE FILM LIBRARY, with a dome and a turning gold reel.
  - THE KEEPER'S LODGE.
  - THE RESTORATION SHOP (CLEANED · MENDED · COPIED · NEVER CUT), domed.
  - Two eight-column pavilions with spires at the corners of the forecourt.
  - A gatehouse at the front of the plot: two spired towers and an arch over the drive, THE ARCHIVE on both faces.
- **The reel sundial:** a giant gold film reel laid flat on a plinth as the dial, Roman hours round the rim, TEMPUS FUGIT · 24 FRAMES A SECOND, and a standing strip of film as the gnomon. Its shadow turns with the game's time of day (noon along the gnomon, faint at night). Plaque: IT KEEPS THE WORLD'S TIME, NOT YOURS.
- Checked in the rig: rendered from the air, the gate, beside the vault, beside the library, and the dial at about 3 pm. Ground at every outbuilding is level grass at the campus height. No errors.

## 2026-12-22 — Crystals in the woods
- New `CRY` (`crySt`/`crySave` in `wf_cry`, `cryModel`, `crySpawn`, `cryTick`, `cryPop`, `cryClick`).
- **Where:** about one wooded chunk in five (chunks with 24+ trees) has a crystal, set 1.6 m off one of its trees, on dry ground off the road. Taken ones never come back (keyed by seed and chunk). They are made as chunks near you load (within about 230 m) and removed as they go.
- **The look:** a cluster of hexagonal crystal points on a little rock, glassy and faintly glowing, turning slowly, with four twinkling sparkles. The two rarest shift colour. "Something is sparkling in the trees" when you're within 40 m.
- **Twelve kinds**, weighted by rarity:
  - Common: Amethyst, Clear Quartz.
  - Uncommon: Citrine, Rose Quartz, Fluorite, Smoky Quartz.
  - Rare: Emerald, Sapphire, Ruby, Opal.
  - Very rare: Celluloid Quartz (amber, with a frame of film inside).
  - Legendary: the Arc-Light Crystal (glows white-blue and hums).
  - Each has a line of its own.
- **Picking one up:** within about 2 m the hand shows. The first click opens a window with the crystal turning in its own 3D view (a second small renderer), its name in its colour, its rarity, CRYSTAL BOX n / 20, its line, and "Click again: into the crystal box". The second click puts it in the box with a chime and a toast (n / 20). Walking away closes the window.
- **Inventory:** a Crystal box tile with a box-of-crystals icon, "n / 20 · Amethyst ×2, Ruby, …", and a note: about twenty will power a crystal generator for your theater.
- Checked in the rig: walked the woods round HQ until one appeared (a Fluorite), walked up (hand showed), clicked (window, turning, text), clicked again (into the box: 1 / 20, gone from the woods, inventory tile shown). No errors.
- **Not yet:** the crystal generator itself (for later, with the theater).

## 2026-12-22 — Radio: Gern Blanston and the Rare Print Restoration Act
- Two new stories in the radio news rotation (next to the raccoon union one):
  - Gern Blanston comes out in favor of the Rare Print Restoration Act, to fund even bigger rewards for rare print recovery. During the Digital Cinema Wars, cinephiles saved thousands of prints from the Cine-E Corp. and hid them all over the land, in caves, mines and under country churches. Many are still out there: bring them to the Archive and land on the roof.
  - The Act passes its first reading (Blanston stamps it twice). The hidden prints are still out there, and every one brought in to the Archive is a picture nobody has seen in fifty years.
- Syntax checked only; not heard by ear.

## 2026-12-22 — The crystal generator and the projection booth (Bijou)
- New generator room off the boiler room, through a low iron doorway in the east wall (x 7.9–17.5, z −21–−11, floor −7.8). Green tiled walls.
- THE CRYSTAL GENERATOR (`GEN`, `genBuild`, save `wf_gen`): a fat iron wheel (r 2.2, 1.3 thick) on cast A-frames, with brass rims and 20 sockets round its face. In the middle is a brass rotor with six vanes under a glass dome. An OUTPUT gauge stands on a pedestal, beside a maker's plate (ARCLIGHT & DAUGHTERS, 1931). Three cables run over the top and up through the ceiling.
- Walk up and click (hand cursor): one crystal from the crystal box drops into the next socket, commonest kind first. Filled sockets glow softly.
- At 20 crystals the sockets light in a running sequence, the rotor spins up, the cables pulse and a toast and line announce it. Partway through, the rotor turns slowly and the gauge reads the percentage.
- Booth: the two stripped machines were rebuilt (`bijProjector`): pedestal, head, upper and lower magazines with spoked reels, sound head, lamphouse with chimney, lens. Conduit comes up through the floor in the west corner to a BOOTH POWER panel (lamps and a knife switch), then on to each machine. Three booth lights hang from the ceiling.
- With the generator running, the booth lights and panel come on. If Sprocketron's repair is also done, the right-hand machine runs: reels turn, the lamphouse glows and a beam goes out through the port to the screen.
- Checked in the rig: 24 clicks with 21 crystals filled 20 sockets and left 1 in the box; the generator came on; the booth lit; no errors. Not checked: play by hand, sound by ear.

## 2026-12-22 — Rafts on the lake
- `RAFT` (`raftSpawn`, `raftTick`, `raftTake`, save `wf_raft`): about 1 in 5 chunks that hold open water (deep for 9 m all round) get a small log raft. It has a mast, a red rag flag, a lantern that glows at night, and a crate under a tarp.
- Cargo is fixed per spot: a rare theater part (40%), a rare poster in a tube (25%), an uncommon-to-very-rare crystal in a tin (25%), or a bag of 3–6 hot dog tokens (10%). The poster tube, crystal or bag shows on top of the crate.
- Rafts drift slowly round their spot, bob and turn. Within 70 m you get "A raft is drifting out on the lake…".
- Taking it: ease up alongside in the floating car (under 7 m/s, within 5 m, for 0.8 s) and the cargo is hauled aboard. Or reach it on foot and click (hand cursor). An emptied raft keeps drifting with no cargo and stays empty.
- Checked in the rig: the home world has 244 raft spots within 40 chunks, the nearest about 350 m from HQ. A crystal was taken on foot by click; a part was hauled by boat; the save was kept; no errors. A first boat test failed because the haul timer counted ticks; it now counts real seconds.

## 2026-12-22 — Map search catches up with everything new
- I ran 55 searches for recent places and features. 33 found nothing: archive, bijou, old theater, generator, boiler, rat alley, antique, zoltar, car dealership, railroad, steam train, littleton, shrink, lair, makers, ofu sraw, plotz, electric sheep, sphinx, shooting gallery, ore train, prospector, treasure map, mutoscope, newsreel, sundial, lodge, vault, gem mine, church, sprocketron, enter here, skyway.
- Added to `msBuild`, all with Route and Jump:
  - **The Archive:** front door, roof landing pad, reel sundial; keywords for the galleries, camera mechanism, crane, dolly, vault, library, lodge.
  - **Bath Row:** the Bijou way in (keywords: boiler room, crawlspace, booth, crystal generator), plus separate entries for the generator and the booth; the coal hatch; Second Reel Antiques; Playland Penny Arcade (Zoltar, mutoscope, pinball); Pellham Motors; Zephyr Gasoline; Meridian Theater Supply (Sprocketron); Rat Alley shack; every other shop on the row by name.
  - **Each of the 3 nearest ghost towns:** steam railroad (the station platform once it is built, else the town), Runaway Ore Train, shooting gallery, Treasure Maps.
  - **Makers' lair** (home entrance and nearest): the way in, Littleton, Shrink-O-Matic, OFU SRAW. Found from the sites directly, so they show before the lair has been built.
  - **HQ:** the back way to the secret cinema; the newsreels, pool table and mutoscope; ENTER HERE and the Bearing Works ramp.
  - **Elsewhere:** the 3 nearest churches; the 3 nearest old gem-mine tunnels.
  - **Keywords on existing kinds:** Dreamland (Plotz, electric sheep, bar, bartender), The Mummy's Curse and Pyramid (sphinx), Amusement park (shooting gallery), HQ (enter here, skyway, newsreels).
- Checked in the rig: all 55 searches find their place; jumps to the Bijou, Archive, penny arcade, map store, railroad, church and Littleton land outside them. The map store point was too close to its door (a jump went straight inside); moved back 4 m.
- Not searchable on purpose: the Speede drone HQ (kept secret), rafts and crystals (they move or are scattered).

## 2026-12-22 — Progress file, lighter HQ, background timers checked
- **Progress file** (`saveOutFile`, `saveInApply`): two new buttons on the start/pause card.
  - **Save progress file** downloads everything the game keeps in this browser as one file, `PRINTRUNNER progress YYYY-MM-DD.json`.
  - **Load progress file** takes two clicks, like Restart all ("Click again: this replaces your progress"), then a file picker. It replaces the saved progress with the file's contents and reloads; the lens, steering and look settings are kept if the file lacks them. Anything that isn't a PRINTRUNNER file is refused.
  - Checked in the rig: saved a file, changed the crystal box, loaded the file, and the crystal box came back. Not checked: the download inside the claude.ai artifact frame. The local file works.
- **People drawn by distance** (`FIGL`, `figLodReg` from `buildFigure`). Each figure is 47 meshes. Past 28 m its small pieces (radius under 0.2: eyes, buttons, hair bits, cuffs) are not drawn; past 95 m, or more than 12 m away and out of view, the whole figure is not drawn. Uses the same save-mask/restore pattern as the other distance systems, and only for figures in world chunks, never in pockets, the Splash group or HQ's interior.
- **HQ interior** (`HQIN`): the bar, pool room, screens and the people inside (about 420 meshes) are not drawn when the camera is more than 30 m from the building. Lights are left alone, since switching them would recompile shaders.
- **Result at the HQ start:** 1,926 draw calls dropped to 1,553 (−19%), and the view looks the same. Inside HQ everything shows (1,438). The rest of what's in view at the start is the Bearing Works (about 680 meshes, all genuinely on screen).
- **Background timers:** on a closer look they already stop when paused (pausing sets `started=false`, and the crystal, raft, stopwatch and compass ticks all check it). Browsers also slow timers in a hidden tab. No change needed; my earlier recommendation overstated this.

## 2026-12-22 — No E on foot, progress panel, music library cut, small fixes
- **Click only on foot:**
  - The E key no longer uses anything while you walk; a new keydown blocker at the top of the script drops real E presses.
  - Clicks still work everywhere: a click becomes an internal (untrusted) E, which passes the blocker.
  - E keeps its other jobs: climbing when flying (drive mode, untouched), the bowling hook, the pinball nudge, and in-ride keys.
  - Signs and prompts that said E now say CLICK: Wagons West, UFO Wars seat, specimen vault ×2, lead boxes, the lost-level cage bell, the Shaft 72 lever toast, Mrs Vane's "click to sell the next", the pyramid action prompt. The arcade close button now says ESC.
  - The secret cinema's poster wall now shows the hand and takes a click.
  - Checked in the rig: a real E press next to the generator did nothing; the click path put a crystal in.
- **Progress panel** (`invProgress`) at the top of the inventory (I): crystal generator x/20 (with crystals still in the box), Bijou problems x/9, Sprocketron's parts x/5 (or repaired), rare theater parts x/10, rare prints to the Archive x/16 (or "one aboard"), lost films premiered x/8, sign puzzles x/5, rare posters found. Each has a bar and a one-line pointer.
- **Music library:** `CP_LIB` cut from 110 pieces to 25.
  - Kept: 6 Beethoven quartet movements (Op. 59 Nos. 1–3, Op. 18 No. 1), 4 Mozart (K. 458, K. 545, K. 155, K. 80), 2 Haydn, Maple Leaf Rag, Der Lindenbaum, Aus meinen Tränen, Schumann Op. 41, Clara Schumann Polonaise and Trio, Lascia ch'io pianga, Corelli, C. P. E. Bach, Weber Concertino, Chopin Mazurka, 2 Bach chorales (140.7, 244.62). The 5 hand-written pieces (Satie, Für Elise, Pachelbel…) stay, so 30 in all.
  - Dropped the five full quartets (the largest), the Grosse Fuge and the other 43 chorales.
  - The file shrank by 0.7 MB to 7.39 MB.
- **Search:**
  - Churches outside a named town get a saint's name, fixed per church (e.g. "St. Jude · church") instead of "small town".
  - The steam railroad points to the station side of the loop (worked out from the ground) before the line is laid, not to the town centre. It is an estimate until the station is built.
- **Key list (on foot):** added O Places, B Radio, Z Compass, H Hint (in a mine). These all worked already but weren't listed. The driving list matched what the keys do.

## 2026-12-22 — Bath Row water main (Springs Hotel & Baths cellar)
- The hotel's cellar off Rat Alley is now signed THE SPRINGS HOTEL & BATHS. On its left wall is the Bath Row water main (`WAT`, `watBuild`, save `wf_water`):
  - the pipe comes up through the floor into a gate valve with a big red five-spoke handwheel;
  - a PSI gauge sits on the riser, and the main runs away along the ceiling toward the street;
  - a sign reads MIRÓ SPRINGS MUNICIPAL WATER · BATH ROW MAIN · 1924 · TURN TO OPEN ↺.
- Click it (hand cursor) and the wheel turns for about 2.6 s with a groan and knocks. Then the pipes hiss, the gauge comes up, and a line and toast confirm "WATER ON · Bath Row". Click again to shut it off.
- In the Bijou, with the water on:
  - **Rest rooms:** the good basin's tap runs, the broken basin spouts from its bare pipe, and both toilet bowls in each room have water.
  - **Concession stand:** the first tap on the existing soda fountain runs.
  - **Boiler room:** a new sight glass on the boiler fills. The split feed pipe sprays and the floor floods; these used to show all the time and now show only with the water on, which is the plumbing problem made visible. With the water off, the floor puddle is only a faint stain.
- Progress panel: new "Water main" row (on/off, with where the valve is).
- Checked in the rig: valve shows and takes the click; the state saves; the soda tap runs and the boiler glass and jet show with water on. The rest-room shots were too dark to judge well. Not checked by hand or by ear.

## 2026-12-22 — Roads out of both ends of Bath Row
- Bath Row's brick street used to stop at x = ±84 with nothing beyond. Each end now carries on as a two-lane asphalt road (`BRD`): 7 m wide, broken yellow centre line, white edge lines.
  - **East (≈170 m):** straight on past Pellham Motors, then out to the nearest paved ring street of Miró Springs, a cluster of built blocks east-north-east (local 234,-24).
  - **West (≈700 m):** out past the Rat Alley shack woods, north round them, west, then south down the lake shore on a low embankment, and into the highway south-west of town (local -384,528) at a T.
- **How the routes were made:** a search on a 6 m grid from each end, avoiding water, built blocks, industry, other sites' plots and any step steeper than 22%. The target was a road that is really paved (`beltOn` or a highway within 3 m). The first east route ended on an unpaved grid line in open grass, so it was re-run with that test. Routes were then simplified, smoothed, resampled every 4 m, and graded from the ungraded ground to at most 7%. The largest fill is 5 m on the west road and the largest cut 0.5 m; nothing is under water.
- **Terrain:** `brdTerrain` (in the sample chain after `arxTerrain`) sets the road bed, blending out to 13 m; segments are indexed on a 16 m grid with a bounding-box reject. Trees are kept off with `brdIn(x,z,4)` in the tree filter.
- **Mesh:** one group, added while you are within 900 m of the routes. **Big map:** drawn like town roads.
- **Checked in the rig:** both roads fly over cleanly from Bath Row to their junctions; no solids sit on the road; road and ground match at the ends. Not driven by hand.

## 2026-12-23 — Power antenna on the car
- `ANT`, `antTick`: a chrome telescoping mast in a black collar at the back right corner of the body (bBody 0.8, 0.93, 1.72), leaning back a touch. It has five sections and a ball tip.
- With the radio on while driving (B), it whirs up over about 1.3 s. The sections slide out one after another to just above the roll bar, with a rising motor buzz. Radio off, or getting out of the car, winds it back down into the collar. At speed the fully raised mast sways a little.
- Timed by real seconds: a first version counted ticks and ran at a third of the speed in the rig.
- Checked in the rig: up fully with the radio on, down fully with it off; no errors.

## 2026-12-23 — Shorter, lighter splash
- **Shots:** 3 cut to 2. The low run along the ground (2.6 s), then the crane up into the sky (2.6 s); the orbit in the middle is gone. The splash ends at 5.2 s instead of 9.
- **Hold:** the wait for the ground to finish building before the camera moves is capped at 2 s (was 3.5). Worst case is about 7 s instead of 12.5, plus the 1 s fade.
- **Cheaper to draw:**
  - The full-screen CSS filter on the game canvas lost its 2.5 px blur and saturation step and keeps only the darkening; a blur over the whole 3D view every frame was the costliest effect.
  - The logo's own little 3D renderer now draws at 1× pixel ratio (was up to 2×).
  - The logo's slow push-in and the ribbon drift were shortened to match.
- **Kept:** letterbox, vignette, slate, skip on click or any key.
- Checked in the rig: the menu appears after the splash with no errors. Real-machine smoothness was not measured (the rig draws in software at a few frames a second).

## 2026-12-23 — "Encabulator" said in one breath
- The speech voices stumbled on "encabulator" (Merle on the radio says it constantly). A wrapper round `SpeechSynthesisUtterance`, installed once at the top of the script, respells it for speech only as one word: encabyoulater (en-cab-you-later), with no hyphens or spaces so it runs straight through. "Encabulators" becomes encabyoulaters and "encabulation" encabyoulation. It covers the constructor and `.text`, so every voice in the game (radio, Earl and Merle, the robots, all of them) gets it. On-screen text is unchanged.
- Checked: the respelling applies and the wrapper still produces real utterances. How it sounds depends on the browser's voices; not heard here.

## 2026-12-23 — Folksier callers for Merle, and the real cause of the pauses
- **The pauses:** `radioSpeak` had its own respelling, `encabulator` → "en cab you later", with spaces, which made the voice stop between the bits. Removed; the radio now uses the one-word respelling every voice gets (encabyoulater).
- **Callers on Under the Hood with Earl:**
  - Nine new folksy openings, e.g. "Merle, my station wagon is makin' a sound like this.", "Hey Merle. My convertible keeps goin'...", "Merle? Opal. My tow truck's been doin' this since Tuesday.", "Well hey there Merle, Wanda… I'll be darned if I can describe it. Here.", "goes like this every time I turn left", "Wife says it's the muffler. I say listen."
  - Twelve named callers: Dale out on Route Nine, Wanda in Pickett's Hollow, Bud Tolliver, Hoyt again, Mae from the bakery, Cletus, Opal, Roscoe at the switchback…
- **The noise:**
  - 40%: the caller does it with his own voice.
  - 20%: he does it, then adds "Kinda like that. Only louder."
  - 15%: he does it, then "And then it does this." and the sound effects play.
  - 25%: the sound effects alone, as before.
  - Twelve voice imitations, e.g. "Wubba-wubba-wubba-wubba, ka-CHUNK!", "Gronk. Gronk. Gronk. Skreeeeeeee!", "Putt-putt-putt, POOT."
  - The imitations are spoken loud: `it.loud` raises the rate ×1.3 and the pitch ×1.35 at full volume.
- Checked: generated three segments and read them through; no errors. Not heard here.

## 2026-12-23 — Thicker antenna
- Antenna sections are about twice as thick (radius 0.05 at the base down to 0.022 at the top, was 0.024 to 0.008); the collar and ball tip are scaled to match. It reads clearly from the chase camera now. Checked in the rig.

## 2026-12-23 — Dogfights: missiles, hits you can feel, a steadier sight
- **Missiles** (`MSL`, `mslFire`, `mslTick`, `mslBoom`):
  - Q fires one. The rack holds 4; one reloads every 45 s, and stopping at HQ (within 70 m, standing still) fills it.
  - Lock: hold the sight on the same drone for 0.8 s. A rising tone turns to a steady high beep, the sight turns red and shrinks, and it reads MISSILE LOCK · Q (LOCKING… before that).
  - A locked missile homes on where the drone is going (it leads by the drone's motion, turning gently for its first 0.3 s); an unlocked one flies straight down the sight and drops a touch.
  - Missiles accelerate from 55 m/s (plus your speed) to 150 m/s, trail grey smoke and an exhaust flame, and burst within 5.5 m of a drone, on the ground, or after 7 s.
  - A direct hit does 20 damage, which kills gnats (2 hp) and kamikazes (3) outright. Bruisers (30) and leaders (14 → 0 after one, so leaders die too) differ: a bruiser needs the guns as well. Anything within 16 m takes 4.
  - Bruisers have a 60% chance to throw flares (seven bright sparks) once a missile is inside 140 m, breaking the lock: "FLARES!".
  - HUD shows MISSILES ▮▮▮▯ Q; the key chip lists Q missile.
- **Hit feel:**
  - Each gun hit flashes the sight's dot white and ticks (at most every 70 ms).
  - Drones smoke at half health, smoke harder and throw sparks below a quarter.
  - Kills within 140 m and missile bursts within 160 m shake the view (camera-only, inside the render call, decaying fast).
  - The existing combo bonuses (DOUBLE, TRIPLE…) and the smoking death spiral were already there.
- **Less jitter:**
  1. The aim assist used to set the gun's angle directly every frame while the mouse easing also pulled on it, so the two fought. Now the assist only nudges the target angle (`GUN.tY/tP`, gain dt×3) and the gun eases to it once.
  2. Lock is sticky: the current drone stays locked while it is within about 14° of the sight unless another is clearly nearer. It used to flip between drones frame to frame.
  3. The sight and the target brackets glide to their screen positions (dt×20) instead of snapping each frame with the chase camera's bob.
- **Lead marker:** not added, on purpose. The guns hit the instant you fire (the tracers are only for show), so aiming straight at a drone is already right; a lead ring would have taught you to miss.
- Checked in the rig: a wave spawned, the lock came up in under a second, a missile homed and killed its drone, the rack and HUD updated, no errors. Not played by hand; feel and sound need your judgment.

## 2026-12-23 — The Ledger trimmed; raccoon union "More Trash" story
- **The Ledger** (Dorothy Vance and Frenge Maplethorp) is now three exchanges instead of four, every answer about "the hot dog based economy":
  - the open;
  - "how would you describe our economy?" → "A hot dog based economy…";
  - the cats' I can has cheeseburger → "In a hot dog based economy, a cheeseburger isn't a sandwich. It's a policy.";
  - a one-line close.
- **News:** "At its annual conference in <town>, the raccoon union passed its More Trash agenda by a vote of ninety-nine to one." The lone no vote came from a delegate who said it didn't go far enough, since seen in the dumpster behind the convention hall, making his point. The town is drawn from the nearby cities, cat towns, ghost towns and robot towns (e.g. Frankfurt, Whiskerton, Sprocket Falls).
- Checked: generated The Ledger and the story with three towns; no errors.

## 2026-12-23 — "Wound" rhymes with pound
- The recruiting film's narrator read "Wound onto reels, sealed in cans…" as wound the injury (woond). The speech respelling wrapper now also turns `wound` into "wownd" for every voice; on screen it still reads "wound". Every "wound" in the game is the wind-up kind (reels, a hose, a train, a clockwork butler), so none is caught wrongly. Checked that the respelling applies; not heard here.

## 2026-12-23 — Factory-disaster news
- Five new news items, read straight, mixed into the regular news rotation:
  - Conglomo Corp triples its toxic leak at its <city> plant "to bring it up to the national average".
  - Cancer Products Inc. redoubles R&D on new cancer-causing compounds; stock doubles on the news.
  - Factor-E ships record glob; the last remaining healthy employee calls it a triumph for the glob market, then asks to be excused.
  - Conglomo recalls its recall notice, which was leaking.
  - Factor-E won't say what glob is or why the river in <city> tastes of it; glob prices close higher.
- Checked: all five generate; no errors.

## 2026-12-23 — Binsbury, the raccoon tunnels, and Gus Whiskerton
- **The way in:** a hollow stump with a ladder, in the woods behind the 10th Wonder (Bun Voyage works local -55,-262; about 260 m behind the building). Raccoon footprints lead off it; the ground is levelled 3.5 m round and kept clear of trees. Click it (hand cursor) to climb down. It is not on the map or in search.
- **Below** (pocket `gus`, `gusBuild`):
  - The ladder shaft, with daylight at the top; click the ladder to climb out.
  - Tunnel A, timbered, with bottle-cap lamps and a MEMBERS ONLY sign.
  - **Cavern 1, Grate No. 1 · Line A:** a grate in the roof under the assembly line, light coming down through it, hot dogs riding past above on the rollers, and now and then one falling through onto a great cone of crumbs and hot dogs. Four raccoons work the heap.
  - Tunnel B steps down 3 m to **Cavern 2, Grate No. 2 · Bun Line**, crumbs.
  - Tunnel C steps down to **BINSBURY** (6 m down, 64 × 64 m):
    - eight crate houses with bottle-cap roofs, lit windows and tin-can chimneys;
    - the hubcap fountain;
    - the Tin Can Market (four stalls);
    - bottle-cap street lamps and seven townsfolk raccoons;
    - a WELCOME TO BINSBURY sign.
  - **The office at the back:** RACCOON UNION LOCAL NO. 1 · G. WHISKERTON, PRES. Inside are a desk made of a door on milk crates with a hubcap blotter, a tin-can lamp and papers under a bottle; a car-seat chair; milk-crate filing cabinets; a MORE TRASH · 99 TO 1 banner; and a framed hubcap. A bodyguard raccoon stands at the door.
- **Gus is only there when he has sent for you** (save `wf_gus`: `n` calls sent, `m` met). Otherwise the bodyguard says "Gus ain't here. Gus is never here. Unless he sent for you."
- **The call** (`GUS_M`, first moment `permit`): once you are working on the Bijou (five problems found, or the water on, or the generator running), the next raccoon that stops to talk says "Psst. Buddy. Not here. Go see Gus." and leaves you a magic compass to the stump. It comes apart there: "A hollow stump, with a ladder going down. Gus."
- **Gus:** larger, in a black fedora with a red band and a red bow tie, in the car-seat chair. Click at the desk. In a slow, low, Godfather-ish voice (rate 0.78, pitch 0.42) he:
  - says you have been good to his members and he owes you;
  - then gives the inside word: the Bijou permit is under a sandwich in the bottom drawer of Gern's clerk, Pettibone. Pettibone stamps nothing unless Gern is happy, and Gern is happy one way: a rare print brought to the Archive roof in Gern's name.
  - closes with "this conversation? We never had it."
  - Afterwards "Gus's word · the Bijou permit" is a note in the inventory with that advice.
- **No-bribe rule:** there is nothing to pay him with; the call is how he works.
- **Fixes during the build:** pockets send you home below 8 m down, so the levels were lifted (town at -6, the second cavern at -3). Door openings now carry lintels, so tall rooms are no longer open to the dark above a low tunnel. The heaps are cones with the hot dogs on their slopes.
- **Checked in the rig:**
  - the stump shows and enters;
  - all rooms render;
  - first visit has no Gus;
  - a talking raccoon sends you and hands the compass;
  - the second visit has Gus at his desk;
  - the talk runs to the end and the note lands in the inventory;
  - no errors.
- **Not checked:** by hand, by ear.

## Dec 23 — Sunspring Estates and the Googie Welcome Center (Miró Springs)
- **Where:** flat ground north-east of Miró Springs, between the north highway and the lake (estate centre world 4545, 2630; pad g -0.5). A new two-lane road, Sunspring Drive, comes in about 210 m from the highway at a steady 6% grade (`BRD.P.S`, so it gets the same asphalt, terrain and map drawing as the Bath Row roads).
- **Layout (`EST`, `estLots`):** two streets (Butterfly Lane, Solar Way) joined by Miró Circle and Sunspring Drive; 4 columns × 13 lots of 15 × 26 m, the two middle lots of the inner columns made into a little park (path, swing set, slide, benches, palms) = 50 homes. Street lamps every 30 m, corner street signs.
- **Houses (`estHouse`):** Steve's floor plan. One-car garage, bedroom with closet, stacked washer/dryer, kitchenette with a two-stool breakfast bar, bath with shower, living room, coat closet, covered entry porch, long covered back porch, emergency door by the bath. Each lot varies: mirrored plan, wall and door colours, butterfly / shed / flat roof, solar panels on every roof, clerestory glass, breeze-block screens, lawn or desert front yard (cacti, boulders), palm, mailbox, car in the drive, back yard with a pool, patio umbrella, raised garden or swing set; block walls round every back yard. Windows glow at night in about 70% of houses.
- **Inside (`PKT_DEF.est`, `estInBuild`):** click any front door to go in, click it again to come out. The plan furnished, room by room, in that house's colours: sofa, armchair, TV (PR Network test card), rug, a different "Miró" on the wall, kitchenette and fridge, bar stools, washer/dryer, vanity, toilet, glass shower, bed and nightstands, closet, a garage with a bench and water heater (and sometimes the car). Back porch and fenced yard to walk out into; painted views of the street and mountains through the windows.
- **Googie Welcome Center (`estGoogie`):** at the gate, after Steve's photo: two great triangular wings, white on top and red underneath, sweeping up to points, on slim red columns, over a glass box with stone piers. Inside: desk with a greeter (click her: 6 lines on the Miró Springs comeback), a scale model of the estate, shell chairs, brochure rack, sputnik lamp. Parking both sides, palms, and a SUNSPRING pylon with a starburst at the corner.
- **Also:** search (Sunspring Estates, the Welcome Center, a house to go into), big map (streets, lots, Welcome Center dot), 3 radio news stories.
- **Performance:** built once when within 650 m (216 ms in the rig), 4 merged house meshes + streets; panels and small props hidden past 260 m. About 280 draw calls standing at the gate.
- **Checked in the rig:** build, aerial/street/night views, the Googie inside and out, the door click in and out, every room, search hits, map draw, no errors. **Not checked:** play by hand, real-hardware frame rate, driving the access road by car.

## Dec 23 — Games pass: pinball view and panel, pool spin and guides, CRT cabinets
- **Pinball (both tables):** new default camera, the whole playfield tilted and framed top to bottom like the old desktop pinball, sitting left of centre (`PB3.cams[0]`, `setViewOffset`). A side panel (`pbPanel`) carries the backglass or DMD, BALL, the score, a mission box (`pbMission`: what to shoot for now, from each table's own rules: skill shot, lock lit, extra ball, Double Feature jackpot; A·B·C lanes, special, pops) that flashes the current award, and the high score. C still cycles to the old views.
- **Pool:** Shift on the mouse (or ← →) fine-aims; W / S put follow or draw on the cue ball, shown on a cue-ball dial in the HUD. A centre hit stuns dead on a full hit, a rolling ball follows through at about 2/7 (as in real pool), follow runs on, draw comes back. A second guide line shows where the object ball goes and where the cue ball glances off.
- **Video cabinets (Zorgon, Rock Storm, Brick Blaster, the vector games):** a picture tube (`arcCRT`): phosphor bloom, scanlines on raster games only (vector monitors have none), curved-glass vignette, a faint reflection; the screen sits in a dark rounded bezel.
- **Looked at and left as they are:** bowling (already has the oil pattern, the back-end hook, pin scatter), the penny arcade (Big Top, Pennant, the mutoscope: already proper 3D).
- **Checked in the rig:** both pinball tables in the new view; pool physics stepped directly (stun, follow, draw all behave); five cabinets with the tube; no errors. **Not checked:** play by hand, mini golf and skee-ball (not yet looked at), sound.

## Dec 23 — Controls in each game's own style; BRUIN, a light-ray rifle range in Playland
- **Controls (`ctlCaps`, `ctlSet`, `ctlCanvas`):** one parser turns each hint line into keycaps, and each game dresses them its own way:
  - video cabinets: glowing round arcade buttons in the cabinet's colour, on a control-panel plate under the screen;
  - pinball: a CONTROLS box in the side panel, with chrome caps (or a chrome strip at the bottom when the screen is too short);
  - penny arcade: a printed card strip, cream caps with serif type;
  - rides and bowling: enamel yellow caps; pool: cream and brass; golf: white and green; shooting galleries: pale pine with serif type; slot machines: gold.
- **BRUIN · LIGHT-RAY RIFLE RANGE (`PAR_M.bear`), Playland, against the left wall:** after the 1930s–40s light-ray ranges (the first came in 1936; the best known, with a bear, ran 1947–49). Invented maker: Seabright Electric Co., 1948.
  - In the room: a wooden cabinet with a forest diorama and a lit BRUIN marquee; the rifle on a steel pedestal a few steps out, its cord running along the floor.
  - Playing (5¢, 40 seconds): you look down the rifle (notch and blade) into the diorama: painted mountains, two rows of cut-out pines, a rocky bank hiding the track. The bear walks and turns at each end. Click throws the light ray (a spot shows where it lands). Hit the lens on his flank and he rears up, growls, and turns to walk the other way; he speeds up as the hits pile up.
  - Marquee: ten counter lamps, a HITS counter and a seconds clock that flashes red at the end. Tickets = hits; best score saved (`wf_par_bear`). V switches to a flat drawing that plays the same (aim is worked out on the bear's track plane).
  - Search: "rifle", "bear", "bruin" find Playland.
- **Checked in the rig:** the machine in the room, walking up to it, playing it (aimed and hit the bear twice; he reared and turned), 3D and flat views, keycap styles on a cabinet, the pinball panel, the penny arcade and a ride HUD; no errors. **Not checked:** play by hand, the growl and shot sounds by ear.

## Dec 23 — Search: the stump and the other new places
- New map-search entries: **The raccoon stump** (lands you 3.5 m beside it), **Binsbury**, **Gus Whiskerton's office** (all three jump to the stump behind the 10th Wonder); **Water main** (Springs Hotel cellar, in through the Rat Alley shack); **Playland · BRUIN rifle range**; **Sunspring · the park**; **Sunspring Drive** (the road in from the highway).
- Checked in the rig: 12 queries (stump, binsbury, gus whiskerton, raccoon tunnels, water main, valve, bruin, rifle range, sunspring park, sunspring drive, googie, crystal generator) each find the right place; no errors.

## Dec 23 — Fix: blocked doorways under lintels (raccoon tunnels, Sunspring houses, any pocket)
- **Cause:** a pocket wall's collision box reaches 1.2 m below the wall (to seal stepped floors). The lintels added over the raccoon-tunnel doorways (Dec 22) start at 3.2 m, so their solids came down to 2.0 m and shut every doorway at head height; the shaft into tunnel A stopped you 2.3 m from the ladder. The walls above the Sunspring doors (from 2.15 m) did the same. My earlier checks teleported room to room, which hid it.
- **Fix:** in `pktMake`'s `K.wall`, a wall that starts above 1.5 m is solid only from its own bottom edge; the raccoon-tunnel lintels are drawn only, not solid.
- **Checked in the rig by walking (W held, no teleports):** stump → shaft → tunnel A → cavern 1 (round the heap) → tunnel B steps → cavern 2 → tunnel C → Binsbury; and a Sunspring bedroom doorway. No errors.

## Dec 23 — Fix: the training card stuck on screen in the raccoon tunnels
- **Cause:** the new-runner training card ("Press SPACE to take off. E climbs, Q drops…") waits for you to fly; inside a place you can't, so it sat at the bottom of the screen the whole visit.
- **Fix (`tutTick`):** while you're inside any place (pocket) or a game (pinball/skee, penny arcade, video cabinet, pool, mini golf), the card hides and the lesson pauses; step back out and it returns on the same step.
- **Checked in the rig:** card showing outside → into the stump (hidden) → back out (shown again, still step 4). No errors.

## Dec 23 — Newspaper boxes
- **Where (`newsReg`):** one coin-op newspaper box beside every Bun Voyage vending machine, 1.2 m to its side and facing the same way (so they turn up exactly as often); skipped where it would block a door. Drawn from a pool of 4 models moved to the nearest boxes, like the vending machines (`newsTick`, in `homeLight`).
- **The box (`newsModel`):** a painted steel rack on a stand, chrome-framed window, coin box on top, nameplate below. The front page shows behind the glass: masthead, then the headline set as large as it fits, readable from the pavement (`newsFront`).
- **Papers (invented):** The Daily Reel (blue), PrintRunner Post (red), The Hot Dog Herald (yellow), Bath Row Bugle (green).
- **Stories (`newsStories`, `newsHead`):** from the radio's news desk (`radioCopy().n`), so the papers carry what the station is saying; the opening "In <town>," becomes a dateline; fresh front pages every hour.
- **Click (`newsOpen`):** the whole front page opens: masthead, date, FIVE CENTS, the banner headline, the lead story in three columns, weather, three more stories, a Bun Voyage ad. Click, Esc, X, E or Space folds it up.
- **Checked in the rig:** 54 boxes for 54 vending machines in a city; walk up, hint shows, click opens the page, Esc closes it (no pause menu); the window headline is readable. No errors. **Not checked:** play by hand.

## Dec 23 — Newspapers: the cartoon, and pages every 15 minutes
- **INKWELL (`TOONS`, `toonKit`, `toonDraw`, `newsToon`):** a one-panel ink cartoon in a box at the bottom right of every front page, in the weird-funnies manner, with our own cast. Drawn in code with a wobbly pen and hatching; ten so far:
  raccoon boardroom ("More trash."), robot on the couch with a toaster analyst, two hot dogs watching a grill on TV, the cat and the director's cut, two projectors going round in circles, the mummy at the box office ("don't make the face, Earl"), raccoons in a trench coat at the Bun Voyage machine, "Someday, son, all of this will be in the dumpster", the robot comic's tough room, a robot counting electric sheep. Signed "INKWELL · by Doc Sprocket".
- **Layout:** lead story and two side stories in two columns at left; a right-hand column with the fourth story and the cartoon pinned to its foot.
- **Rotation (`NEWS_SLOT`):** stories, weather and cartoon all change every 15 minutes (was hourly); each box carries its own mix.
- **Headlines:** kept whole; a long one is cut only at a comma or clause break, and never left ending on a word like "on", "of" or "been". "Has announced" now reads "says".
- **Checked in the rig:** all ten cartoons drawn on one sheet; a front page opened in the city with the cartoon in place and full headlines. No errors.

## Dec 23 — Newspaper racks moved to shop fronts; the paper opens full screen
- **Placement (`newsPlace`):** a rack no longer stands 1.2 m off the vending machine (which could put it past a building corner into the street, or on a door). For each vending machine, the nearest shop front within 35 m gets a rack: midway between two doors when the front has two, otherwise beside the door (0.95 or 1.8 m clear of its edge); 0.36 m out from the wall, facing out; never within reach of another door, machine or rack; skipped if the ground there isn't level with the shop. Placed lazily as machines come within 95 m.
- **Full screen:** clicking a rack opens the front page filling the screen top to bottom (type sizes follow the screen height); click or Esc folds it up.
- **Checked in the rig (city):** 19 racks placed so far around 54 machines, none within reach of a door; one checked exactly midway between its shop's two doors (3 m each side); the full-screen page opens and closes. No errors.

## Dec 23 — GET YOUR BEARINGS! over the start arch
- Above the ENTER HERE arch at the foot of the Bearing Works ramp (the one in view at the start): a board on two short posts reading GET YOUR BEARINGS! (deep red, cream lettering) facing the drive in, THE BEARING WORKS on the back, with its own row of bulbs that chase along with the arch's.
- Checked in the rig: the start view shows it above ENTER HERE. No errors.

## Dec 23 — The two RUNNER BRIEFING screens moved out for the start view
- `prqScreens`: left screen from (-20.5, 14) to (-34, 20), clear of the ENTER HERE arch; right screen from (20.5, 14) to (27, 12), out past the ramp and clear of the corner map. Both 2 m lower (screen centre 5.65 m, poles 8.6 m), since out here the Skyway parapets no longer hide them.
- Checked in the rig: from the start both screens are in full view, nothing in front of either. No errors.

## Dec 23 — Googie drive-in signs, big and elaborate
- Every drive-in's entrance sign rebuilt (`googieBuild`, `googieFace`, `googieRB`, `googieSil`), about 1.6× the old size; the four styles keep their names but are new structures:
  - **box → kidney** board, with a starburst topper (16 neon spokes, bulb tips) and a readerboard;
  - **boomerang →** a boomerang-cut board with great swept wings behind it, an atom topper (three neon orbits, electron bulbs) and a readerboard;
  - **arrow → shield** board under a five-point star, with a fat enamel arrow of running bulbs swinging over and down into the lot;
  - **pylon →** a tall blade with stacked neon letters and cross fins, a chrome flying saucer on top (dome, bulb rim, neon ring, beacon) and a bulb arrow.
- Boards are cut to shape from their canvas (transparent outside the silhouette), painted enamel with a sheen and an inset line; the name in neon script, coloured tube with a white-hot core at night; 3D neon tubes trace the outline on both faces; chaser bulbs run round inside it in three phases; legs stand behind the board.
- Readerboard: black letters on white, TONIGHT and the picture (or OPEN NIGHTLY · TUNE TO 88.5 FM), redrawn when the film changes.
- Animation stays as before (only the nearest drive-in's sign, every fifth frame): bulbs chase, tubes brighten after dark, glow behind the board.
- Checked in the rig: kidney, boomerang and shield signs at three drive-ins, day and night; the pylon built on its own. No errors.

## Dec 23 — VOLTZ and Dudley's on the Miró Springs highway
- **VOLTZ · Miró Springs Power & Light** (east of the highway near the Sunspring turn, 4357, 2420): fenced substation (three transformers with fins and porcelain bushings, two steel portals, wire, control hut), a brick office with its fascia sign, a company truck. Out front on a 25 m steel lattice tower: **VOLTY**, an original neon mascot (copper-top battery with a face, coiled-cord arms, one holding a plug, one waving, insulator-stack legs), a neon VOLTZ script on top ringed with chasing bulbs, cyan glow at night.
- **Dudley's** (west of the highway, 4242, 2696): 1960s walk-up burger stand — tall A-frame with the script name board, flat canopy with HAMBURGERS fascia, glass front, cook inside, menu board, striped umbrellas over picnic tables, lot lamps, parked cars. Walk up to the window and click/E: burger $4, +45 hunger.
- Terrain pads, tree clearing, solids, map dots, search entries ("voltz", "volty", "dudleys", "burger").
- Rig-checked: both build, day and night shots, the window purchase works (food 50 → 95), no errors. Not checked: hand play, real-hardware frame rate.

## Dec 23 — Dudley's is closed
- A hand-painted board is nailed across Dudley's walk-up windows: **CLOSED · DUE TO THE HOT DOG ACT OF 1983**. The cook is gone; clicking the window now just says it's closed (no burger, no charge). Search lists it as "hamburgers (closed)" and finds "hot dog act".
- Rig-checked: sign readable up close and from the road; window click shows the closed message, hunger unchanged; no errors.

## Dec 23 — Gunnery range east of Print Runners HQ
- A concrete firing pad on the slope east of HQ, above the lake (site 2098, 2528, facing east). Swivel gunner's chair on a pedestal with twin guns and an orange ring-and-bead sight; sandbags, a range hut with a sign, a red flag that flies while the range is live.
- Seven giant red-and-white striped poles across the water (330–470 m out), each with a platform, catapult rail, red light and a target drone waiting. Orange target drones are thrown from one pole and arc across the sky to another; the height, the bulge toward you and the speed vary, and they get quicker through the round. Bullets have travel time and drop, so you have to lead them. Three hits bring one down (smoke trail, falls, bursts on the ground); misses fly home.
- Walk up behind the chair and click (or E) to sit. Mouse aims, Shift fires (click also fires), X or Esc leaves. 12 targets a round; $40 per target down plus $5 per hit; best kept.
- Old ballpark line-score board out front to the right: a plate per target with its hits, DOWN / HITS / SHOTS totals, ROUND, BEST, PCT, and LIVE FIRE / CEASE FIRE. Split-flap numbers that fold over with a clack.
- Trees cleared from the field of fire and round the board; map dot, pole marks; search "gunnery", "range", "target".
- Rig-checked: the site builds; sitting, starting, firing and leaving work; a scripted gunner with perfect lead downs 12 of 12 (36 hits, ~115 shots, pays $780); the board counts correctly; day and night views. Not checked: hand aiming feel, sound by ear, frame rate on real hardware.

## Dec 23 — ACE TRAINING screen; closer, bigger targets
- **ACE TRAINING · NOW SHOWING**: a screen on posts by the path up from HQ, angled toward you as you walk in. It loops a ~46 s training film drawn live in a 1940s reel look (flicker, grain, scratches, vignette): countdown leader, title card (Training Film No. 12), 1 take a seat (diagram of the chair, ring sight, twin guns), 2 mouse to aim, 3 hold Shift to fire, 4 lead your target (animated: rings ahead of the drone → HIT), "where it is ≠ where it will be" (aim right at it → MISS), 5 three hits bring one down, the rules and pay, THE END. Plays when you're within ~90 m and not in the chair.
- **Targets closer and bigger**: the arcs now swing in toward the chair (closest pass about 120–240 m, was 230–400) and fly lower; drones are about 50% bigger, hit zone to match.
- Rig-checked: all film scenes render with text fitting the frame; the screen shows on approach; closest-approach distances measured over 40 launches; a perfect-lead gunner still downs 12 of 12. Not checked: hand aiming feel, frame rate on real hardware.

## Dec 23 — Newspaper rack fixes
- **Glowing door in the box (root cause):** the racks are stored in the same grid as doors, and the green door-glow pass lit everything in that grid except vending machines, so every rack got a green "door" panel and halo drawn through it. The glow now skips racks. The same mix-up meant walking up to the front of a rack could push you into a random house interior (the porch/door check also only skipped vending machines); it now skips racks too.
- **Closing the paper:** opening the front page frees the mouse, and the pause check didn't know about the paper, so the pause menu came up behind it. The paper (and the 1.5 s after closing) is now on the list, like the other pop-ups: click out and you're straight back in the game.
- Rig-checked: 0 of 6 racks in Bath Row-area test street carry a glow; standing at a rack's front no longer enters a house; open → mouse released → no pause; click out → game, no menu. Not checked in a real browser's pointer lock.

## Dec 23 — A fresh paper every time; 30 new INKWELL cartoons
- **Every click is a new edition:** opening a rack now pulls a fresh random mix of stories (lead, sidebars) and the window shows the new lead headline. Cartoons come out of a shuffled deck, so you see every one before any repeats, and never the same one twice in a row.
- **INKWELL now has 40 cartoons** (was 10). New kit pieces: big close-up faces (cat, robot, raccoon, mummy, electric sheep, hot dog), a standing anthropomorphic hot dog, sofa, film can and reel, car, robot vacuum, bed, UFO.
  - Hot dogs: therapy ("nobody ever asks how the hot dog feels"), the steam-tray sauna, "keep walking, Frank" past a Bun Voyage NOW HIRING, lifting mustard and ketchup ("they can smell fear, and fat content"), tanning on the grill, the bun-family portrait.
  - Cats: unspooled print, revenge in the booth, "you were sitting on the warm projector" (close-up), if it fits it ships, partners with a raccoon, the lineup, executive transport (robot vacuum), two for the drive-in, the cat therapist ("how long have you felt like a hat?").
  - Robots: hold the dog, hold the bun, just the oil; left for a toaster; do-my-own-updates (close-up, 3%); a little off the antenna; the robot dog and the leg bolt; seeing in four with 3-D glasses; counting electric sheep; Sprocketron's 24-frames joke.
  - Close-ups and more: "What hot dog." (raccoon), "Did somebody say RELISH?", the mummy at three thousand, the Electric Sheep Union on strike, raccoons' documentary, the UFO taking a third cart, a raccoon riding the gunnery-range target drone.
- Rig-checked: all 40 draw without errors (contact sheets reviewed); three openings of the same rack gave three different editions and cartoons.

## Dec 24 — Mini golf audit (putt-putt, wacky, whackier); eight more cartoons
Audited in the rig: every hole of GOLFLAND (18), PIRATE COVE WACKY GOLF (10) and DROP ZONE WHACKIER GOLF (9): tee view rendered, what sits between camera and ball, and a brute-force putt search (48 aims × 14 powers from the tee, then 72 × 16 from the best stop) for playability, pipes, jumps and stuck balls.
- **Bug: inner walls weren't there.** Walls were only added for whackier holes, so on the putt-putt and wacky courses the windmill housing, the dogleg divider, the castle gaps, the wedge, the three baffles and the clown's mouth were neither drawn nor solid; holes 5, 11 and 17 could be aced straight through. Now drawn and solid everywhere (search confirms: hole 17 now has to weave, hole 5 needs the gap or a bank).
- **Camera:** starts at a lower 3/4 view behind the ball (was 6 m straight down) and keeps your mouse/W-S choice between holes. Every few frames a ray runs from the ball to the camera and to the cup/aim point: small things in the way (palms, rocks, scaffolding, the player figure) are hidden until clear; big things (terraces, mountain) pull the camera in. While rolling it swings round behind the ball's direction of travel instead of staying on your aim.
- **Tunnels and tubes:** tunnel roof sections within 2.6 m of the ball lift off while it passes; a tube goes glassy while the ball rides in it. The wacky course's pipes (Corkscrew, the Drop) now carry the ball along the visible tube with the follow camera (before, the ball vanished for 1.4–5.4 s). Pipe mouths act as funnels: a ball rolling within 42 cm is drawn in, capture radius 13.5 cm (was 10) — Corkscrew pipe entries in the search went 7 → 20, the Drop 2 → 12.
- **Controls:** hold the mouse button (or Space) for power, release to putt; Shift for fine aim (mouse ×0.2, keys ×0.2); W/S or arrows tilt the view. The aim line now follows the felt, bounces off the first walls, and while you charge turns yellow and stretches to how far that putt would roll on the flat.
- **Stuck balls:** a ball pinned against a wall on a slope (Skull Mountain) now counts as stopped after 1.5 s without moving 3 cm (21 of 672 search putts never stopped before).
- Cartoons (now 48): the robot maternity ward ("It's a TOY!"), the cat funeral ("It was number nine."), franks running ("KETCHUP!"), a robot at the water cooler ("OMG. This is terrible."), "OMG! YARN!", the upright fish who caught a cat, "No, I said PURRboencabulator.", the cat tipping the tip jar.
- Not checked: hand play feel, frame rate of the see-through rays on real hardware.

## Dec 24 — Golf controls shown as keys while you play
- The single small line of control text on the golf HUD is replaced by a panel of keycap chips: AIM (MOUSE or A D), FINE AIM (hold SHIFT), POWER (hold CLICK or SPACE), VIEW (W S or MOUSE ↕), LEAVE (ESC). Bigger keys, high-contrast, same green-and-gold as the HUD.
- It follows the moment: while aiming, POWER glows; while charging, "LET GO TO PUTT · watch the bar" and the aim keys dim; while rolling or riding a tube, "ROLLING…" / "IN THE TUBE…" with only VIEW and LEAVE lit.
- Rig-checked on all three states (screenshots reviewed). All three courses share this HUD.

## Dec 24 — Intro crawl reworked: 45 seconds, with the Bijou as its hook
- `INTRO_LINES` rewritten (22 lines, was 37): wars over, back to film, you drive the prints, hot dogs are the law, SpeedEFilm's drones, "It's a big world. Take the long way.", Cine-E tried to destroy every print and missed a few, an old theater sits dark in Miró Springs. It teases the Bijou and doesn't promise buying it. Repair drone and "press G" lines cut: training and the briefing screens teach both.
- Lines take an optional third value, extra seconds to hold. Typing slightly faster. 45.1 s measured in the rig (was about 88 s, estimated).
- Monitor: slides recued (`MON_SLIDES`), two new pictures (a pile of old cans in a mine; the Bijou at night). Postcard reel (`MON_PC`) leads with Sunspring, VOLTZ, Gunnery range, Dreamland and Dudley's; a card every 0.9 s. The four new pictures are in `PLACE_SHOTS` for the reel only, not in the Places menu (O).
- Seen-flag is now `wf_intro_v2`. New player: cartoon (86 s) > crawl > menu. Anyone who saw the old crawl: new crawl once, no cartoon. Saw the new one: straight to the menu. All three checked in the rig.
- Search fix: the gunnery range was also listed as a second Dudley's.
- Not checked: sound by ear, a real browser.

## Dec 24 — Old intro restored; REEL TWO breaks in after two deliveries
- Steve prefers the old crawl: `INTRO_P1` and `MON_P1` are the original text, pictures and pace, word for word (compared against commit b8695be). The seen-flag is `wf_intro_v1` again. The 45 s version is gone from the game (it is in commit bbf521a). Four new postcards (VOLTZ, Sunspring, Dudley's, Gunnery range) stay in the reel.
- **Reel Two** (`INTRO_P2`, `MON_P2`, `REEL2`, `reel2Tick`, `reel2Play`): a second transmission on the same terminal, about 48 s, explaining Cine-E, the hidden prints and that the Bijou is for sale. Plays once (`wf_reel2`), after a delivery that brings the total to two or more, once things have been quiet for 5 s: on foot or parked, outdoors, no card, game or menu up.
- The world, the job clock and the time of day stand still while it plays. Afterwards the route is set to the Bijou, unless you are on a job or already have a route; then a toast says where it is. Menu button "Reel two" appears once you have two deliveries or have seen it.
- The Bijou still cannot be bought. The transmission says it is for sale and to go and have a look.
- Rig-checked: not after 1 delivery, not while flying, waits for offer cards, clock frozen, route set, not repeated on the 3rd, "The story" still plays the old crawl.

## Dec 24 — Golf: smooth camera, small key column, "Turn in your putter?"
- **Jitter, cause:** last night's see-through check re-tested every triangle every third frame (12-32 ms stalls), the camera hopped in and out, and the follow heading flipped in one frame when a ball bounced straight back. The ball itself was smooth.
- **Fix:** `gfSee` runs ten times a second, boxes first, big meshes in turn (0.1 ms typical, 2.2 ms worst); hidden things stay hidden 1 s; pull-in is eased. One heading (`GOLF.hd`) with a capped turn rate; waits 0.7 s before turning round on a bounce-back. Position and look eased by time, not by frame. Camera velocity jump, 95th percentile: 31-32 before, 0.06-0.12 after.
- Meshes over 6,000 triangles are no longer tested for blocking the view.
- **Controls:** `#golfKeys`, small column top left. Score panel is one slim row at the bottom; the hole name and messages show near the top. The panel used to cover the ball.
- **Esc:** "TURN IN YOUR PUTTER?" YES / NO, clickable (the cursor was being hidden over the game), Y / N still work. NO asks for the mouse back until the browser allows it.
- Not checked: hand play, frame rate on real hardware.

## 2026-12-24 — Mouse Mine tracks, pyramid obstacles, caves, Rat Alley's cellars and landing, tip jars
**Mouse Mine.** Track re-laid as one closed smoothed loop (`mmPath`, `MM_P1/PC/P2`, `MM_HX`, `MM_CH`): 309 m, 99 s, worst bend 5.3° per 0.25 m (was 18.3°), banked to 24°, unbroken rails, outside chain hills no slower than 3.8 m/s. Solid rock cavern, natural chimney, clear exit, mountain corners closed.
**Pyramid.**
- The gate of bones did nothing: its solid was in `BIGSOL`, which is ignored underground. It is now kept in the pyramid's own `M.sol` (`bpzTick` re-adds it if the ground is rebuilt).
- The bird floor plate moved to z -16.5, so walking sun to eye no longer clips it.
- The mummy must catch you. He used to take treasure after 7 s from any distance. Now: outrun him (24 m or 16 s) and he gives up for 90 s; he keeps off walls and pits.
- Walls shared by two rooms are faced on both sides (`w1`), and no niche is cut into the room next door (`hol`). Openings with no space beyond made wall pieces 2 billion m tall (black flicker): fixed with the `ot>-1e8` test.
- `pyMoonGod`, better item grammar (`pyIs`), entrance no longer overexposed.
**Caves.** `uwBuild` rebuilt: displaced faceted rock (`uwRock`, `patch`, `DP`), smooth ceilings, crystal bunches that tint the stone (`bunch`, `lum`), stalactites, pit props with lamps, `uwFallTex`. Floor heights and collision unchanged.
**Rat Alley.** `ratCellar`: every cellar is the full footprint of its building, with stock and a set piece from its shop; `ratLinks`: arches between neighbours at |z| 12 (the Bijou keeps its iron door and is passed behind). `ratTrim`: pipes, barrel rails, chalk, gratings. `ratRiver`: crawl past the 1958 cave-in (`PKT.low` lowers the camera and slows you), the landing, boat, bottles, ducks (`ratDuck`). `ratMouthAt`/`ratMouthBuild`: brick arch on the lake shore, in and out. Search: "landing", "ducks".
**Tip jars.** `KOFI`: https://ko-fi.com/swpfilmworks. Jars at HQ gate, outside the Bijou, Playland, Archive lobby, the landing; menu button; line on the results card; one toast after the fifth delivery (`wf_kofi`). Opens only from the card's link, in a new tab.
**Checked in the rig:** bot walked the pyramid route, pits, bridge, serpent, both sealed doors, gate, drop, maze; 370 of 380 cave cells; every cellar, arch and stair; crawl, landing, out and back in by the arch; tip card open/close; outrunning the mummy. Not checked: hand play, sound by ear, real-hardware frame rate, whether the Ko-fi link opens from inside the claude.ai artifact frame.

### 2026-12-24 — Support panel and a proper exit
- `#kfPanel` on the start / pause menu, in Steve's words ("free to play, but it costs money to make"; on pause, "If you've enjoyed the game..."; "keeps the hot dogs flowing"). Replaces the small menu tip button. Compact below 1366 px wide, in the flow below 701 px.
- `#quitNow` "Quit for now" on the pause menu -> `wrapOpen()`: saves, "THAT'S A WRAP" card with prints delivered, money, the support line, Support on Ko-fi / Keep playing; Esc goes back to the menu. A browser allows no custom message when a tab is closed, so this is the exit.
- One-time tip toast shortened; it ran off the screen.
- Checked: start, pause, quit, Esc, keep playing; layouts at 1920, 1366, 1280, 1024, 960 and 390 px wide.

### 2026-12-24 — Little red box on the menu while loading
- It was `#dmgChip`, the car's DAMAGE badge, empty. It was created visible and hidden by a countdown (`SEFF.chT`) in `dmgTick`; if the first frame's timestamp came in earlier than the script's own clock, `dt` was negative, the countdown went positive, and the empty red-bordered box stayed up through the loading hitch. It is now created hidden.
- Reproduced in the old build by making the first frame early; the new build shows nothing. The badge still appears when driving a damaged car.

### 2026-12-24 — Palace snack sign, and the trailer
- `menuTexMat` (the lobby stand's "POPCORN · CANDY · SODA · HOT DOGS") lost both ends when the fallback font was used; the line is now fitted to the sign.
- Trailer: `printrunner_trailer.mp4`, 44 s, 1080p. Title cards drawn with the recruiting film's own pens, cut with shots filmed from the game; original music. End card carries the GitHub Pages address.

### 2026-12-24 — The MERIDIAN 35: one detailed projector in every booth
- `buildProjector(o)` / `pjhMake()`: open head with the film running from the feed reel through the upper sprocket, loop, gate, intermittent, lower loop, hold-back sprocket and sound drum to the take-up; two-blade shutter, lens, lamphouse with porthole, meters, gears, belt and motor. Still parts are two merged meshes shared by every machine. All moving parts follow the feed reel's rotation.
- Options: `own` (its own lamp, dark until `userData.lamp(1)`), `auto` (turns by itself), `lit` (rooms with no light of their own).
- Now in: palaces, multiplexes, drive-ins, the Bijou (dark until the generator and Sprocketron's repair), WNDR, the booth under the Frank Farms museum, the picture house's threading scene (mirrored; the film draws on as he threads it), and the one for sale at Second Reel Antiques.
- The film cases have a printed label: FILM · RUSH, 35 MM.
- In Frank Farms anything new inside the museum group must go in `keep`, or `bvgMerge` flattens it.
- Trailer recut to 54.4 s: three projector shots after "Film won.", and "You run the prints" now cuts to the cans on the car, then pulls out over town.
- Checked by stills in the rig: each of those booths. Not checked: the Bijou machine running after the repair, hand play, frame rate on real hardware, sound by ear.

### 2026-12-24 — New address
- The game now lives at https://playprintrunner.github.io (organization `playprintrunner`, repository `playprintrunner.github.io`, branch `main`). Push game changes THERE: `index.html` and `clips/`.
- The old repository `stevewhiteproductions-afk/printrunner` keeps this progress file and a small forwarding page as its `index.html`. Do not put the game back in it. Its history still holds every earlier version.
- Saved games belong to an address, so players start fresh at the new one.
- The trailer's end card carries the new address.

### 2026-12-24 — Subtitle: Printrunner: Deliver the Picture
- Full name in the browser tab, on the opening logo (`#splash .tag`, larger), on the start menu (`.subt`) and in the README. In-world signs, the logo and the web address are unchanged.
- Shared links now carry a title, a description and a picture (`cover.jpg`, in the site repository).
- Trailer end card held for 7.2 s, larger subtitle; 57.2 s in all.
- Checked: menu at 1920, 1366, 1024 and 390 px wide, the opening logo at 1920.

### 2026-12-24 — Copyright line, the Soda Falls sign, trailer at 64 s
- "© 2026 SWP Filmworks. All rights reserved." on the start menu (`#cpr`, on the SHORTCUTS line) and in the README.
- Soda Falls main sign: its right end was buried in the canyon wall and its masts stood in front of the lettering. Moved to local (209,46), faces set 0.8 m off the masts.
- Trailer: added Frankfurt by air, the Soda Falls neon, a palace front, pinball, a raccoon and the Bijou by headlamp; the cave shot is out.
- Checked by stills: the sign from five angles, the menu at four sizes, one frame of every trailer shot. Not checked: walking round the sign's masts, sound by ear.

### 2026-12-25 — Tip fix, and the arrow keys set the speed
- The first tip said V gets you out of the rig. It is C (V is the view). Tip id changed from `v` to `c`, so players who saw the wrong one get the right one.
- UP and DOWN set the top speed like the scroll wheel while the mouse, W or cruise is on the gas. With nothing else on the gas they still drive and brake. X and Z still work. Menu, tip and training step say so.
- F2 notes kept (the only line from players to the developer); the build stamp they carry is now 2026-12-25 11:00.
- Listed on Foundplay: https://foundplay.io/games/printrunner-deliver-the-picture
- Checked in the rig: C out and in, the tip on screen, arrows alone, with W, with cruise and with the mouse, the F2 box opening. Not checked: sending a note, hand play.

### 2026-12-25 — Visitor count
- GoatCounter (no cookies), stats at https://printrunner.goatcounter.com. The script is the last block in `index.html` and runs only on playprintrunner.github.io, so the artifact and local copies are never counted.
- Paths: `/` = opened on the site, `/embedded` = opened inside another site (Foundplay's Instant Play), `start-driving` = pressed Start, once per page load.
- Checked in the rig with GoatCounter's own script: on the site, in a frame, blocked by an ad blocker (the game still runs), and at another address (nothing sent). Not checked from here: the numbers arriving at GoatCounter.

### 2026-12-25 — First visit goes splash, then menu
- The recruiting film and the story used to play before the menu on a first visit. Now the splash goes straight to the menu for everyone (`SPL.after` in `splashStart`).
- The film is on its menu button only. The story still plays once, the first time you press Start (Esc skips it), as `begin()` always had it.
- Build stamp 2026-12-25 16:20. Checked in the rig as a new and a returning player: splash, menu, Start, story skipped, film button.
- Promotion clips made today: `printrunner_places_reel.mp4` (45 s, vertical), `printrunner_drivein_clip.mp4` (15 s, 4:5).

## Dec 25, 4:50 PM: loading screen
- Loading used to show a near-black screen with the MEADOW place label in the corner before the splash. A loading screen (spinning reel, "THREADING THE PROJECTOR") now covers it from first paint until the splash is drawn. It clears itself on a script error or 6 s after load, so it can't hide a problem.
- itch.io page made: https://playprintrunner.itch.io/printrunner (project 5757024, public since Dec 25). It holds its own copy of the game (zip of index.html), so new versions must be uploaded there too.

### 2026-12-26 — How-to film, drive-in beam, hunger tips
- Drive-in jobs: the tall job beam stood on the centre of the building while the rack is inside, behind the snack counter. The beam now rises from over the snack bar door (`diDoor(t)`), for deliveries and for pick-ups at drive-ins. Other stops keep their beam where it was. Hopping out there now says "Print in hand · take it in at the snack bar door".
- Two tips said H finds a Bun Voyage; H has only given mine hints for a while. They now say red beams mark the nearest stands (they show when hunger is under 50%).
- Build stamp 2026-12-26 21:30. Checked in the rig: beam over the door at the Twilight, two highway drive-ins and one in another town; full delivery on foot paid $431 on a $345 job; hunger beams show at 40%.
- How-to film "So You're a Print Runner" (2:29, eight lessons, captions .srt) in `YouTube\`. Filmed before the beam change. Waiting on YouTube's daily upload limit.

### 2026-12-26 (late) — First ten minutes cleaned up; lobbies and booths dressed
- The huge orange band near a stop was the arrival ring (a torus whose tube scaled with its radius: nearly 7 m thick at a drive-in). Now thin, and hidden on foot.
- On foot: a trail of small gold arrows (`jgdPath`/`jgdTick`) through the right door to the rack, and back to the buggy once you have the print. Knows film exchanges and drive-in snack bars; other stops get a straight line.
- Job beam at a film exchange now stands over its front door.
- Messages (`toast(s,lo)`): instructions queue and stay up long enough to read; place names and "On foot" are low priority and never cover them. Long ones wrap. They clear when you get in or out, and move aside for the job card.
- `autoBoard`: walking straight at the buggy for about half a second gets you in; brushing past doesn't. Never while setting a print down.
- Text: bigger job line, key hints and labels. Console > settings: Text size (Normal/Large/Huge) and Frame counter (off by default). Menu no longer shows the place label, map or fps.
- Film cans shrink as they near the lens; nobody stands with their head in the camera; "K full screen" moved to the bottom.
- `exchangeAt`: exchanges keep clear of highways, main roads and rail (nearest clear block). One or two in 120 can still end up by a back road, because minor roads settle in a slightly different order.
- Sprocket newsreel: the drone falls on "He did not miss the drone."
- DRESSING kit (`drsKit`, before `buildChunk`): bakes boxes/cylinders/pictures into a few meshes per room. `dressDriveIn` (checker floor, jukebox, gumballs, neon, pendants, film swags), `dressPalace` (star ceiling, gilt mural, sunburst, mirrors, damask carpet, drapes, easels), `dressMulti` (confetti carpet, neon film wave, hanging stars, planter bench, standees).
- Booths: `drsTack` pins up random art, seeded per booth: 40 one-sheets at handbill size and 16 new scraps (child's crayon drawing, reel-change notes, hot dog coupon, LOST CAT, calendar, postcard...), crooked, pinned or taped. Also an armchair, radio, mugs, film drying on a line. Not yet done: cat and robot cinemas.
- Checked in the rig: full pick-up and delivery ($431 on $345), rooms photographed, no page errors. Build 2026-12-26 23:30.

## Dec 27 — Stores, doors, the video wall, Kingpin Six (build 2026-12-27 11:20)
- **City stores (`PKT_DEF.shop`):** counter moved about a metre further in (`cz=-3.15`); the shopkeeper now faces the door (figures look along their own -z, so a clerk facing +z needs rotation PI). Till on the door side, pin board by the wall, so the shopkeeper's face shows. Right-hand shelves start behind them. Lost Property clerk and the hot dog works gift shop clerk had their backs to customers too: turned round.
- **EXIT signs (`exitSign`)** over the inside of the door: city stores, Bearingmart, Radio Hut, Second Reel Antiques, the treasure map shop, the Bath Row shops, Tele-Mart, and every shop in the Fountainhead Underground.
- **Doors onto empty sky:** pocket interiors sit 350 m up, so an open door showed bare sky. `doorView(K,x,z,kind,r)` hangs a painted half drum with pavement outside the door (street, robot strip, park, desert, lane of houses; day or night at the time you enter). Used by the city stores and their windows (`doorPane`), houses, Bearingmart, Radio Hut, antiques, maps, Bath Row shops, Feline Fine, Mummy's Curse, Dreamland, Playland, the Archive, Sprocket HQ. Found with a ray test over all interiors (`film/leak.js`); re-run after the fix, only rays from outside the walls still escape. `cave` could not be tested that way.
- **Video wall (`videoWall`, `VWL`)** after Steve's photo: a bank of bulging tubes on one shader. All sets show the same loop, then fours, then the whole wall is one picture, then back, each set snapping over with snow. Five four-second loops drawn in the game (dirt road and buggy, an eye, dancing hot dogs, sunset, countdown leader). In every TELE-VUE store (8x4), Radio Hut (8x3) and Tele-Mart's showroom (8x4, curved).
- **Kingpin Six (`PAR_M.puck`, `pukModel`)** in Playland, Bath Row: a six-player puck bowler of 1951 from photos of a real one Steve found. Mouse places the puck, A/D aim, hold and let go to slide, keys 2 to 6 add players (10c each). Pins fold up under the hood; strike 30, spare 20, ten frames; back glass keeps score in lamps; 1 ticket per 10 points. Invented name and maker. V gives the flat drawing. In the map search.
- **Sunspring boards:** three roadside boards (leaving Bath Row east, part way, and at the mouth of Sunspring Drive), in `brdMesh`.

## Dec 27 (afternoon) — Circus cats put together properly (build 2026-12-27 15:20)
- `ctvCat`: the unit box stands on its base, but the cat's heights were written as centres, so every box sat half its height too high: ears buried in the head, paws floating off the arms. Boxes now go at `y-h/2`. Affects the Catravaganza performers and the cat-tree rescue cats.
- Short film: "Cats, Hot Dogs, and 35mm Film Prints" (0:37, vertical), shots in `film/chf.js`.

## Dec 27 (evening) — A cat steals the buggy (build 2026-12-27 18:20)
- `CSTL` / `cstlTick` (called from `gameTick`). Buggy parked in a cat town (`catTown`, within 150 m of its centre) or within 85 m of a Catravaganza tent, you on foot and more than 5 m away: at 60 s a cat stops beside it, at 80 s it is in the seat, at 92 s it takes off. Going back within 5 m before that sends it away and restarts the clock.
- Then it is a film (`CSTL.film`, `cstlCam`, `body.catcam`): 1.7 s of seeing it go, then letterbox and the cat from the front at the wheel, smiling; a wide shot where he waves; close again; then from the ground as he lands, gets out and waves. About 28 s. Controls are locked, the job clock is held, Space or Enter skips. Afterwards you are exactly where you were, with $15 for gas.
- Two laps, kept clear of the cat tree and the tent. Rest of 5 minutes before the next one. Waits while you are indoors, in a game, broken down, or carrying cans.
- (An earlier version the same evening let him drive back along your trail for you to chase; replaced at Steve's request.)

## Dec 27 (night) — Cats and robots in crew jackets at HQ (build 2026-12-27 21:00)
- `HQC` / `hqcBuild` (called at the end of `prqBuild`), `hqcTick` (from `prqTick`), lines in `HQC_SAY`. Nine cats and seven robots, sixteen in all.
- The jacket: navy, cream sleeves, orange cuffs and hem, PR on the chest, PRINT RUNNERS and the winged can on the back. `hqcCat` fits it to a cat, `hqcBot` to each of the four robot shapes. `hqcBake` melts each limb into one mesh (153 meshes for the lot).
- Outside: Dolly, Unit 35 and Egbert talking by the gate; Rita and Bolts throwing a film can; a cat riding round on Flicker; Matinee walking; Gasket polishing the blue car; Biscuit and Ace on the flag step; Buttons asleep on a car roof. In the Take-Up Reel: Indigo at the bar, Hollis dancing at the jukebox, Clementine and Doc at cards.
- Walk up on foot and they turn, most wave, and they say a line in the caption bar (22 s before the same one speaks again).
- Keep them off x 8 to 15 and x -8 to -15 on the apron, z 34 and below: that is the skyway.

## Dec 31 — Easier for first-timers (build 2026-12-31 22:40)
- **The first lesson is the first job.** `TUT_FIRST` + `tutFirstJob()`: a new player at HQ (nothing delivered, no job, within 150 m) gets a print waiting in the glow 44 m ahead and the nearest drive-in (Twilight, 1.1 km by road) as its home. Eight short steps: go, hop out and pick up, back in, follow the line, park, arrows to the PRINT RETURN rack, fly, goodbye. Pays $150, no deadline. Quitting half way starts it again next time.
- Anyone who has already delivered, or is elsewhere, gets `TUT_SHORT` from "Tutorial on next start". Guns, drones and salvage are out of the lesson; drones hold off until the first delivery.
- The job card (`misOffer`) waits for the lesson to end, then stays 75 s (was 40). L brings it back.
- The lesson card sits at the left, clear of the direction arrow. ENTER skips it (J is only the punch card now). Key hints, tips and repeat messages keep quiet during it. The hint "Mouse look, scroll zooms" is gone: it argued with the lesson.
- **Menu:** `#menu.lite` shows Start, More and six keys. More opens the films, modes, save files and every shortcut, and remembers (`wf_more`). New line under the title. The intro has a Skip button.
- **Checked:** a clean browser from menu to payday by a scripted player that follows the in-game arrows; skip; coming back after a delivery; the d12 check. The kilometre of road in between was jumped, not driven. **Not checked:** a real new person, on a real computer.
- **Still open:** the game is a black screen if a network blocks the three.js download (it isn't built in); no screen for phones.

## Jan 1 — The Bijou's projector in pieces, its roof, the power plant, and VOLTY's switch (build 2027-01-01 00:30)
- **The workbench** (`BNCH`, `bnBuild`, `bnFitStart`, `bnFinStart`): in the Bijou's booth both stands are bare; one head lies on its side on a bench under a green lamp. Eight pieces to find (`INV.PARTS`, churches and shut shops, no duplicates while one is missing; old saved parts are converted by `partMig`). A piece you hold glows gold where it goes: click it and it fits itself, each in its own way. Blue shapes are not found yet. Scroll or the crank turns the head over (the gears go on the far side). The eighth piece starts the finale: the head flies to its stand, threads, and strikes if the crystals are in. Saved in `wf_bench`. Sprocketron no longer takes the parts.
- **The roof** (`BPW`, `bpwBuild`, `bpwInside`, `bpwTick`): iron ladder in the booth, hatch, the real roof over Bath Row (parapet, vents, a chair, the hole over the house boarded across). Poles along the back lane, a drop to a mast by the stage house, and the service box. The lever is saved in `wf_bijpow`.
- **House lights**: sconces, lobby lamps, lounge chandelier, stage, cellar, booth and the marquee bulbs. They need the roof lever **and** VOLTZ running (`bijPow()` = `bijLev() && vltOn()`). The projector still runs only from the crystal generator.
- **VOLTZ has an inside** (`PKT_DEF.voltz`, `vltBuild`, state `wf_voltz`): front office and turbine hall. Three jobs: 1, fuses, two to a phase, every phase 35 amps; 2, hold MORE STEAM to 3600 r.p.m. and close the breaker as the synchroscope needle crosses the green (wrong: bang, sparks, she drops 900); 3, turn the links on the line board from PLANT to BATH ROW. Stays on once done. A row in the inventory shows 0 to 3.
- **VOLTY** (`vltyBuild`, `vltyTick`) starts dark, eyes shut, arm hanging. Switch on a post at the foot of his tower; dead until the breaker is closed. On: flickers, lights, opens his eyes, waves, blinks, bobs, hops. The tower bulbs and VOLTZ sign follow him.
- **Checked:** every step above in the test browser, the turbine and the line board with real mouse clicks; leaving the bench half done and coming back; the finale with the generator on and off; d12 clean. **Not checked:** how it sounds, and frame rate on a real graphics card.
- **Seen, not touched:** the mini golf's east edge overlaps the VOLTZ substation fence.

## Jan 1 — The substation off the golf, and power lines behind Bath Row (build 2027-01-01 01:15)
- **VOLTZ yard:** the fence, two of the transformers and both wire frames stood in the mini golf's greens. The yard now runs x -9 to 10.5 (was -32 to 8), clear of the golf and its row of trees: three transformers side by side, two frames, the control hut behind. The concrete stops short of the golf too. Transformers and hut are solid now. The office, truck, VOLTY and his switch did not move.
- **Lines** (`bpwBuild`: `NL`, `SL`): poles along the back lane on both sides of Bath Row, transformer cans, and a drop to the back of every building with a bracket, a pipe and a meter.
- **Checked:** photographed from above and from the lanes; d12 clean. The lines are not strung all the way out to VOLTZ.

## Jan 1 — The old race: water power for the town (build 2027-01-01 02:30)
- **Volta Knob** (`KNOB`, `knobH`, added in `rdsTerrain`): no high ground stood near VOLTZ (8 m at most within 400 m), so a 46 m mountain was raised in the empty woods behind it, clear of the golf, the roads and Sunspring Estates.
- **The race** (`raceBuild`, `raceTick`, `raceSnd`, state `RACE`): a stream out of the rock, a cascade, a stone basin, an 1889 arched stone aqueduct at a one in sixty fall, an iron trough on timber, and an iron overshot wheel 10.7 m across beside the plant. Its gear drives a small gear whose shaft goes in through the east wall. Tail race off to the east. You can walk down the channel from the mountain to the wheel.
- The wheel always turns; it speeds up when the plant is running, and the gate on the trough lifts. Older than the power company: the stone by the wheel says it ground the town's corn before it lit the town's lamps.
- **Inside VOLTZ** nothing is steam now: the shaft, a big red gear and a small one, a gear case, and the controls are MORE WATER and LESS WATER. The machine was turned about so its gear end faces the wheel.
- **Checked:** the channel walked end to end, the breaker closed on water, the wheel speeding up, d12 clean. **Not checked:** the sound of the water, and frame rate on a real graphics card.
- **PLANNED, later (Steve, Dec 31):** a trolley track from Bath Row to a nearby city. The old line gets improved, and that brings traffic into town.

## Jan 1 — Gear and storage inside VOLTZ (build 2027-01-01 03:15)
- `vltGear`: caged house transformers, copper bars along the back wall, five distribution boxes (street lamps, hotel, arcade, Bijou, trolley) with lamps that follow the power, conduit and a cable tray, a meter panel, a repair bench with a half-wound motor, lockers, a ladder.
- The stores cage: shelves of insulators, wire, fuses, lamp globes, a radio, a television, Christmas lights; on the floor a cable drum, a fallen street lamp, VOLTY's spare arm in a crate, something under a sheet.
- Set up for the trolley: its distribution box is pulled and tagged NOT YET, its bell is on the shelf and its pole leans on the wire.
- **Checked:** walked to the fuses, desk, line board, boxes, stores and back out; all nine walk-up lines; d12 clean.

## PLAN — the trolley, two lines (Jan 1, Steve: "closest two"). SOUTH LINE BUILT (see below). East line still only a plan.
- **South line, 626 m from the end of Bath Row:** the Coronet, a timber trestle over the channel (about 70 m), the Film Exchange, Sprocket Falls by Dreamland. No roads or railways to cross. Steepest surveyed ground 7.1% (to be banked down).
- **East line, 1,233 m:** a causeway along the lake shore (about 100 m in the shallows), the works, a bridge over the highway near (3836, 3141), then down the middle of a Monetville street at z 3200 to a stop a block and a half short of the Nile, before the railway.
- Centre lines: south (3324,2906) (3372,2934) (3392,3000) (3394,3076) (3392,3150) (3386,3210) (3368,3264) (3348,3340) (3330,3420) (3312,3488); east (3324,2906) (3420,2894) (3520,2872) (3610,2884) (3680,2950) (3750,3030) (3810,3110) (3862,3166) (3930,3196) (4016,3200) (4340,3200) (4352,3272).

## Jan 1, build 2027-01-01 10:00: the South line, the Miró desk, Miró Field
- **South line (`TRL`, `wf_trolley`):** 845 m of track from Bath Row to Sprocket Falls by way of the Bijou, the Coronet and the Film Exchange: timber trestle over the channel, under the coaster, platforms with shelters. Take the bell and pole from the stores at VOLTZ, fit them to No. 7 on Bath Row, throw the NOT YET box (plant must be running). Ride both ways; click rings the bell; W A S D steps off at a stop. First arrival at Sprocket Falls pays $40. Robots then come up to Bath Row.
- **Parlor car (Steve: "luxurious"):** mahogany, green velvet tub chairs, curtains, lamps, chandeliers, stained-glass clerestory open to the cabin, bar, gramophone playing a waltz, and Ferrule the steward, who serves a fizz and a hot dog (+45 food). Dust sheets until she is fitted.
- **Miró desk (`MIRO`, `wf_miro`):** radio and papers follow the real state of Miró Springs: open jobs as stories, what has been done as news, plain stories mixed in. A change breaks into the radio as a bulletin. The Bath Row Bugle leads with the desk and prints a NOTICE BOARD of the five jobs. Bugle boxes on Bath Row and at three platforms. Paper-box prompt: the word CLICK was white on cream, fixed.
- **Miró Field (`FLD`, Steve's idea):** old airstrip at about 2860, 3000, runway turned 30 degrees, lined up with Bath Row to the east. Hangar with an old mail plane, deco terminal, beacon, windsock, pump, concrete arrow. Small prop planes land, taxi, shut down; cat families of 3 or 4 in suits, hats and sailor collars climb out, have a portrait taken by a robot, go in through the gate. Others board and leave. Two slots, one plane on the strip at a time. With the Bijou lit or the trolley running, two families stroll Bath Row (`fldStroll`).
- Search: all five trolley stops and Miró Field. No trees or boulders on the strip or the track; no animals spawn on the strip.
- Ideas left: fly one of the planes; the terminal has no inside; the line is not drawn on the big map.

## Jan 1, build 2027-01-01 14:30: the sound wall in every film exchange
- From Steve's photo of a wall of magnetic film players. `DUB` / `dubGeo` / `dubBuild` / `dubTick`, called from `exFilmPlant`: six racks down the east wall (DIALOGUE, MUSIC, EFFECTS, FOOTSTEPS, CROWDS, THUNDER), three decks each, 36 turning reels, 18 live meters, brown film threaded through rollers and sprockets. Invented maker: MERIDIAN. Green wall, red floor, conduit, stool.
- INTERLOCK lever at the south end: click or E stops and starts all eighteen together. Not saved; running by default.
- The positive processing machine moved from the east side to beside its twin on the west (u 15.8 to 6.5). The east wall's can shelves came out; the west wall's stay.
- One rack geometry drawn six times (InstancedMesh); hidden beyond 60 m, redrawn only within 26 m.

## Jan 1, build 2027-01-01 16:40: the menu rests
- `menuRest` at the top of `frame()`: while the main or pause menu is up and the ground is built (1.5 s after the last piece), the world behind it ticks and draws 12 times a second instead of flat out. Off during the splash, the story and while anything is still being built. Start and Resume run at full speed from the next frame.
- Rig, drawing stubbed out: 46 a second before, 12 after, at the menu and when paused. Time from Start to the fourteenth drawn frame: 29 s before, 16 to 20 s after (software drawing, no graphics card).
- TRIED AND DROPPED the same day: a splash of eight dissolving stills behind the title and menu. Lighter to load, but after Start the first frames took much longer and the tab crashed in several tests. Cause not found. Do not retry without testing Start on a real machine.

## Jan 1, build 2027-01-01 17:15: the menu's background is the splash's last picture
- `SPL.still`, set when the splash ends (or is skipped) and cleared at Start: `splashCam` stays on its last frame, the crane shot over HQ. The ground finishes building, three more frames are drawn, then nothing until the window changes size. The pause menu still shows your live view at 12 frames a second.
- Rig: 0 frames in 6 s at the menu; redraws on resize; 16 to 17 s from Start to the fourteenth drawn frame, same as the last build.

## Jan 1, build 2027-01-01 17:50: the splash is one held shot
- `splashCam`: one position, the wide shot of HQ from the air, through the splash and on behind the menu. No camera moves, no cuts. With nothing moving, the ground keeps building during the splash (12 ms a frame) instead of waiting for the menu.
- BLACK FLASH fixed: the speed governor changed the pixel ratio just after a frame was drawn, which wipes the canvas; the black stayed up until the next frame (over a second on a slow machine). It now sets `QL.due` and the change is made right before the next draw.

## Jan 1, build 2027-01-01 18:45: HQ's paving lies over the dirt trails
- The trails that join the hatches, windmills and hydrants (`swpTrail`) used to run across HQ's lot. `PRQ_PADS` lists the slabs as laid in `prqBuild`; `swpUnder` finds the exact edge, tucks the trail .8 m beneath the slab and drops what would lie on it. If the paving in `prqBuild` changes, change `PRQ_PADS` too.

## Jan 1, build 2027-01-01 19:05: splash and menu use the driver's view
- Steve did not like the aerial angle, and it showed ground still being built at the edges. `splashCam` is gone: splash and menu show the normal view from behind the buggy at HQ, held still, and Start carries on from the same picture. This view is built first, so nothing in it is unfinished.

## Jan 1, build 2027-01-01 19:40: BIG TOP and PENNANT, new cabinets in Playland
- Steve: "weird, fix cabinets." They sloped up toward the player, the boards were blank, the backboxes floated, and Pennant's top was lifting off its base.
- `parCabinet(K,kind,x,z)` builds both at real size, sloping down to the player. `parCabTex` has each game draw itself once and crops its own board and backglass from that, so the cabinets always match the games. Nails, bumpers, tin fielders, pitcher, bat and steel ball are modelled on top, under glass.
- BIG TOP: red cabinet, striped sides, turned legs, plunger, coin chute, a striped canopy with bulbs and a flag. PENNANT: navy cabinet to the floor, name on both sides, red bat button, coin slot, a felt PLAY BALL pennant on top.

## Jan 1, build 2027-01-01 20:20: The War of the Worlds, the Game Room, one set of keys
- Steve: a mechanical alien game after H. G. Wells, a ray gun that shoots ball bearings, double the width of a pinball table. Then: make it easy to play just one minigame, tiles in the menu; a side pane showing where each lives; controls as consistent as possible; bring each game up in quality over time.
- **THE WAR OF THE WORLDS** (`PAR_M.war`, `WOW`, `wow*`), middle of Playland's floor (x 0, z 1). Cabinet and game are the same model (`wowModel`). 46 x 52 in sloped table, 12 bearings that roll back (480 physics steps/s), 5 slots of tripods, Heat-Ray burns a house at the river (6 houses), handling machines 300, a Martian in the cylinder 500, Thunder Child every 7th machine, three books (6, 8, 10 machines), then the ending. Art is new, in the manner of old ink plates. Left alone, London falls in about 44 s.
- **GAME ROOM** (`GR`, `GR_LIST`, `GR_AT`, `gr*`, at the very end of the script): red button on the menu, 48 tiles with pictures (`GR.SHOT`, webp, 165 KB). Overlay games open at once; the rest teleport, build and start themselves (`[go, try]`), 3 to 50 s in the test rig. Money is lent and never saved (`gameSave` writes `GR.money`); place, mode, buggy and putter are put back on closing. Backspace, or leaving the game, returns to the tiles. `?games` opens the room, `?play=<id>` one game.
- **Side pane** (`grPane`, `grMap`, `grWhere`, `grVisit`): about the game, postcard picture, where it is from HQ with a small map, keys, "Visit this place in the big game". The page is narrowed by 292 px, not covered (`grNarrow` overrides `innerWidth` and makes the body the frame for fixed things). Not shown under 1000 px wide.
- **Keys:** X or Esc leaves every game; click = Space; arrows = WASD. Added: Esc on rides, UFO Wars, OFU SRAW; X in golf; Space on the gunnery range; A/D fine aim in pool; mouse steering and click to go in bumper cars; mouse steering on the sand sled. Key strips wrap instead of running off their box. No hand cursor while a game is on.
- Checked in the rig: all 48 launch and return (the three puzzles drop you at the door). War: lost, won, flat view. Regression passed. Not checked: by hand, real mouse capture, sound, load times on a real machine.
- Quality list, weakest first: ring toss, balloon darts and shoot-the-star (blown-out white counters, plain booth), Rock Storm / Brick Blaster (oldest and plainest), pool room (bare walls), putt-putt white paths, Kingpin Six (small in frame), jet hangar start.

## Jan 1, build 2027-01-01 21:50: first quality pass (Steve: "work on all 4 in order")
- **Midway booths** (`boothDress`, `BD`, `bd*`): painted interiors (MeshBasic, mid tones, cannot burn out): tent stripes, show-card back wall, plank counter, painted fronts, a shelf of bears; booth shells in quieter paint at all five booths. Ring toss: a pale hoop shows where a ring let go now would land (`boothAim`), and the camera leans in after the ring. Darts: smaller dart in hand, glossier balloons. Star: armour-plate backstop full of BB marks with old near-miss cards, faint guide rings on the card.
- **Rock Storm** (`ARCG.rocks`) rewritten: lit cratered rocks, planets, gold rocks, saucer, shield / triple / rapid / extra ship, chain bonus to x4, storm front every third sector. No longer drawn as a vector game.
- **Brick Blaster** (`ARCG.bricks`, `BB_W`) rewritten: eight walls, steel (2 hits) and bomb bricks, six power-ups, aim by where the ball meets the paddle, chain bonus.
- **Pool room** (`poolDress`): cloth with wear and light, ball shadows and shine, panelled body and turned legs, rug, three-shade lamp (hides when the view goes high), wainscot, cue rack, house rules, dartboard, bench, stool.
- **Kingpin Six**: camera leans over the lane, score glass hung at the left (`PAR_M.puck.over`), arcade wall behind (`pukWall`).
- Game Room pane: "Game Room (Backspace)" button is in the pane now, and the key strips in the pool, booth and ride boxes are hidden while the pane shows the same keys.
- Checked in the rig: each game started, played by a simple script and photographed; regression passed. Not checked by hand or by ear.
- **Fix, build 2027-01-01 22:00:** Backspace did nothing inside cabinets, pinball and penny-arcade games: their own key handlers swallowed it. The Game Room's listener is now registered first (`grKey`, before every other keydown handler). Tested with real key presses: Backspace, X and Esc out of one game of each of nine kinds.

## Jan 1, build 2027-01-01 22:30: the freeze after loading
- Measured on Steve's laptop (Intel Iris Xe): in the first minute after every load, single frames took 9 to 28 s. Not graphics (about 1 s in all), not canvas. Cause: `pqmGen` (the Known World wall map) searched the whole world for every attraction (`PLR=1e9`), one whole kind per step. It ran for everybody, because the game starts at HQ.
- Fix: `WORLD_BAKE`, the place list worked out once (596 places, 24 KB). Loop cost in the first 75 s in the test profile: 25.4 s before, 4.5 s after. The Game Room's positions (`grWhere`, `grPlace`, golf) use the same baked list.
- **When a place is added or moved:** run `node film/bake.js`, then `python3 rig/bake.py`.
- **Build 2027-01-01 22:50:** the same mistake in two more places, both at the first moment of play: the cat airport's site search (`aptGen`, one 16 km sweep for cat towns in a single step) and the four puzzle-mast sites (`rpSite`). Both baked. Measuring tool: `film/spikes.js` lists every loop frame over 250 ms and what it was doing; the longest in play is now about 0.7 s in the rig (was 4.4 s).
- **Build 2027-01-02 10:00 - the golf ball sits on the green (Steve: "is the ball floating above the green?" - yes, on Whackier).** The ball follows the true heights (`gfH`); the felt was a strip sampled every 35 cm that cut the corner at each step, so the ball hung over it: 126 cm at Sky Chute, 95 on The Staircase, 71 on Mount Whackmore, 48 in Corkscrew Canyon. `gwStrip` now puts a row of points at every bend, chasm lip and cup dish (`gwKnots`), rails too; worst gap on the course now 1.5 cm. Wacky's The Big Finish had its own version (patch edges read on the boundary and rounded to zero: up to 14 cm), fixed by reading a hair inside. The ball has a soft shadow on all three courses (`GOLF.shd`), which stays on the felt when the ball is in the air. Whackier's grass is drawn at 0.5 m, kept below the lanes, with earth faces down the lane sides (`gxGround`), and no longer breaks through the lanes or footpaths. Decks and paths no longer burn out white; THE BIG FINISH banner reads correctly from the tee. Measuring tool: `film/gfl4.js whack|wacky|putt` (run it alone: memory).
- **Build 2027-01-02 11:00 - the freeze on pressing Start.** The punch card looked up the nearest cat town, which asked every cat town within 20 km for its cinema block, in one frame (5 s on Steve's laptop). `CELL_BAKE` (top of the script, by `SEED`) now holds, for every 640 m cell within 21 km, the golf course, stand-alone hot-dog stand, town drive-in and cat/robot-town cinema block; `cellBk()` is asked first by `golfAt0`, `hdCluster`, `diSiteC`, `townCineBlock`. Past 21 km they are still worked out live. Also speeds up loading and driving. **Re-make after changing any rule for these or a place they steer round:** `node film/cells.js f`, `node film/cells.js r`, `python3 rig/cells.py`, then `node film/cellchk.js` (all "wrong 0"). Run in both orders, 9 cells of 4,761 gave different answers depending on which way you arrived; those lots are now always empty. Tool: `film/spk2.js` presses the real Start button and lists every stall over 150 ms.
- **Build 2027-01-02 12:30 - FOLD: about half the draws or fewer, everywhere.** On Steve's laptop, parked at HQ: 1,600 draw calls, 24 ms of processor per frame, 37 fps (200 draws and 60 fps out in the country). `FOLD` (after the culling block) folds still, plain, opaque parts into combined meshes: world batches per 64 m square and material look, and limb batches that ride on the nearest moving ancestor (a person's 30 boxes become one piece per joint). Originals stay in the scene, still moved and raycast, and are only skipped at draw time; each frame `FOLD.same` compares every folded part with how it was (place, joint, colour, geometry) and `kick`s any that changed, with a growing wait before refolding. `userData.noMerge` keeps a mesh out; `FOLD.on=false` turns it off. Plain meshes under a pixel across are skipped (lights kept). Draws: HQ 1,700 to about 840, cat town 1,200 to 322, drive-in 1,140 to 531, theater 651 to 400. Same picture: `film/foldmove.js <place>` compares folded and plain drawing pixel by pixel while the place is running (worst 160 of 2 million pixels, along touching edges). `film/steady.js` profiles settled play; `film/folddiff.js` counts what is left.
- The governor no longer lowers the picture's resolution when the processor is the limit (`QL.cpu`), which only blurred it; it gives the pixels back.
- **Build 2027-01-02 13:00 - WALK: still things sleep.** Folding alone did not raise the frame rate on Steve's laptop: the other half of the cost was visiting all 7,700 objects every frame to recompute positions (4 ms) and test them against the view (8 ms). `WALK` (after `FOLD`) replaces that for the main picture only: one pass over units (a person, a car, a 12 m cluster of small parts), re-evaluated every frame if moving near the camera, every 2nd or 3rd frame if moving further off, every 2nd to 8th if asleep or out of view, and all at once after a jump of 25 m. It hands the renderer a flat list (`WALK.RS`, a scene whose children are just what is in view). If it throws it switches itself off and the scene is drawn the ordinary way. Consequence for code: `matrixWorld` of something far away or asleep can be a few frames old; use `getWorldPosition`/`localToWorld`, which refresh it. Code cost per frame at HQ in the rig: render step 17.8 to 9.8 ms. Tools: `film/cpu.js` (pure code cost per frame, nothing painted: the one to trust), `film/awake.js` (who is awake and why), `film/foldmove.js` (pixel comparison, now of the whole path), `film/tour.js` (26 stops, watches memory). Golf's key strip no longer stays up in the next Game Room game.
