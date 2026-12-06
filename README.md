# Ghost vs Pac-Man

A Python implementation of a ghost-controlled Pac-Man game using Pygame.

## Game Description

In this version of Pac-Man, you play as the ghost trying to catch the AI-controlled Pac-Man. The goal is to catch Pac-Man before he clears the maze.

## Features Implemented

1. **Classic Maze Layout**: Fixed maze with proper walls and paths like classic Pac-Man
2. **Central Spawn Area**: Ghost spawns in a central box, Pac-Man spawns just outside
3. Multiple Ghosts: Four ghosts (Blinky, Pinky, Inky, Clyde) with different colors
4. Power Pellets: Special pellets that make ghosts edible for 5 seconds
5. Pathfinding AI: Ghosts use A* pathfinding to navigate the maze properly
6. Game Mechanics:
   - Score tracking
   - Timer (300 seconds)
   - Win/lose conditions
   - Ghost respawning

## Controls

- Arrow keys or WASD: Move your ghost
- Enter: Start game
- R: Restart game
- S (on the game-over screen): Save the replay
- M, or a click on the speaker button at the bottom right: Mute / unmute sound
- Q or Esc: Quit

Beside the speaker button a counter shows how far you are through the run of
games in hand, as "Run 12/30": games you have finished out of the 30 a run
is made of (`PACMAN_BATCH_GAMES` to change that). A game given up half-way
with R does not count. The count carries on the next time you open the game;
once the run is complete, click the counter to start the next one at 0.

## Sound

The game makes its own arcade-style effects (pellet chomps, the power-pellet
wobble, a ghost being eaten, the start, and a different ending for each
result). They are synthesised in code when the game starts - there are no
sound files. Set the environment variable `PACMAN_SOUND=0` to switch them off,
or `PACMAN_SOUND_VOLUME` (0 to 1, default 0.6) to change how loud they are.

## Pac-Man AI switches

Pac-Man's behaviour can be adjusted with environment variables set before
the game starts. None of them changes a rule of the game - only how he decides.

- `PACMAN_PLANNER` (default 1): the whole-game planner. Your ghost is faster
  than Pac-Man, so a ghost that simply runs him down always wins in the end
  unless he eats it: each power pellet, eaten with the ghost on his heels,
  sends it back to the house and buys him time. Once Pac-Man has seen your
  ghost make 40 moves in a row exactly as a plain chaser would
  (`PACMAN_PLANNER_TRUST_RUN`), he stops deciding one move at a time and
  plans the whole rest of the game - every pellet, with the four power
  pellets held back for the moments the ghost is close enough to be eaten.
  He checks the plan against the game at every move and plans again when a
  ghost does something he did not expect. One move a chaser would not make
  and he goes back to deciding move by move (and then needs 80 such moves
  before he believes it again), so against a ghost that cuts him off or
  seals him in he plays as he did before.
  The planning runs in a second process so the game does not stutter; if
  that process cannot start, he simply plays without it. Set
  `PACMAN_PLANNER=0` to switch the planner off.
  Measured in simulated games against a saved ghost that only chases
  (`claude_plus`), with Pac-Man not told how it moves: he cleared the maze
  in 78 of 208 games (37.5%), against 0 of the same 208 without the planner.
  Against the saved ghosts that play more like a person the planner stays
  off and the results are unchanged.
- `PACMAN_CLOUD` (default 1): the cloud of likely ghosts, for when your ghost
  is not playing as a plain chaser. A person's ghost cannot be forecast as
  one line: in your recorded games the best single guess at where your ghost
  will be is within 2 tiles 78% of the time after 4 of its moves and only
  44% after 12. What can be had honestly is the odds of each way you might
  go - from what is on screen now and two moves earlier, and from timing
  (you turn round about 2-3 ghost moves after Pac-Man does). Of eight ghosts
  drawn from those odds, yours is within 2 tiles of at least one 96%, 87%
  and 81% of the time after 4, 8 and 12 moves.
  So after each of his moves a second process runs every line of play open
  to him for his next 12 moves against 16 such ghosts (`PACMAN_CLOUD_K`,
  `PACMAN_CLOUD_DEPTH`) and the classic ghosts' expected moves. At his next
  decision each way open is marked down by the share of the 16 that catch
  him down it (`PACMAN_CLOUD_WEIGHT`, default 1200). He still decides move
  by move as before; the marks are one more thing he weighs. It does not
  read your keys - only what is on screen.
  The odds come from `player_ghost_versions/timed_odds_lite.json`, fitted to
  your recorded games. Without that file, or if the second process cannot
  start, he plays as before. Set `PACMAN_CLOUD=0` to switch it off.
  Measured over 300 simulated games each, with the odds fitted on other
  games than the stand-in's: against a stand-in that turns, hesitates and
  doubles back at your own rates, 62.7% -> 66.6% of the maze eaten and
  caught after 79 s instead of 66 s (on a second set of 300 games: 59.3% ->
  64.6%, 74 s instead of 60 s); against a sharper "pouncing" ghost 54.3% ->
  57.4%; against the older stand-in no change (61.1% -> 61.4%). He still
  hardly ever clears the maze against any of them. Letting the search steer
  him directly, in place of marking his own choices, was tried first and was
  10 points worse.
- `PACMAN_CLOUD_ROOM` (default 2): pincers. Against a person he is seldom
  run down by one ghost: a classic ghost pushes him along and your ghost
  closes the other way out. Taken apart, 79 of 99 simulated catches came
  from two sides at once, and the cloud above only saw them once they were
  inside its 12 moves: 8 moves before the end his best way already lost
  half the cloud or more in 61% of the catches, while 20 moves before it
  that way still looked nearly free in 79%. What does show it coming is his
  room: the tiles he would reach before any ghost that is out, each at its
  own speed. In your recorded games (11,338 of his decisions, 43 games) he
  was caught within his next 20 moves 1-2% of the time with 40 tiles of room
  or more, 6% with 20-29, 32% with 10-14, 55% with 5-9 and 87% with under 5
  - whatever the distance to your ghost, which on its own says almost
  nothing. So every line of the cloud's search now also carries the danger
  of where it leaves him: for each of the 16 ghosts still after him, the
  chance above for the room he would have there against it and the classic
  ghosts. A way's mark is the share caught on the way plus twice that.
  Set `PACMAN_CLOUD_ROOM=0` to switch it off.
  Measured on the same simulated games with and without it: against the
  stand-in that plays like you, 66.3% -> 69.2% of the maze eaten and caught
  after 85 s instead of 79 s (281 games); with other weights on the room the
  gain was 1.3 to 2.7 points, so call it about 2. Against the "pouncing"
  ghost and the older stand-in it changed nothing (-0.6 and -0.5 points,
  300 games each). He still does not clear the maze.
- `PACMAN_CLOUD_LEARN` (default 1): learning from the games you play. The
  odds file is a picture of how you played when it was fitted, and people
  change - your own style did, between your first 98 recorded games and the
  later ones. After every game you play, the moves your ghost made in it
  move the weights of the odds a little (the same sum as fitting the file
  again with that game added, with the games it was fitted on counting half:
  `PACMAN_CLOUD_LEARN_TRUST`). What has been learned is kept in
  `player_ghost_versions/timed_odds_learned.json`; delete that file to go
  back to the odds as fitted, or set `PACMAN_CLOUD_LEARN=0` to stop learning.
  Measured on your recorded games, in the order you played them: odds fitted
  on the first 98 games only, read over the 71 later ones, were surprised by
  your moves at a rate (log-loss) of 0.2755 without learning and 0.2672 with
  it - 0.2692 against 0.2821 over the last third - where odds fitted on both
  periods score 0.2631. So about two thirds of what a stale picture loses
  comes back, most of it after twenty-odd games. With odds that are already
  up to date it changes nothing (0.2636 against 0.2631), and in 100 simulated
  games it made no difference to how he played (69.0% against 69.5%).
  Changing the odds within a game, after every move, was measured too and
  does nothing (0.2627 to 0.2691 against 0.2631, however it was done): one
  game does not hold enough of your moves to learn from. So nothing changes
  in the middle of a game; each new game starts with what the last one
  taught.
- `PACMAN_CLOUD_CLASSIC` (default `alone`): the classic ghosts' own luck. At
  every junction a classic ghost takes a way at random 30% of the time, and
  the search above gives each of them one fixed line. When there is no
  player's ghost to follow - yours is standing still (the idle-ghost rule
  below), or a test is run with the classic ghosts alone - each of the
  worlds now has its own four classic ghosts as well, moved by the game's
  own rule with their own luck, and the search looks 28 moves ahead instead
  of 12 (`PACMAN_CLOUD_DEPTH_ALONE`). Until now he played without the cloud
  while your ghost stood still (`PACMAN_CLOUD_IDLE=0` brings that back).
  Two repairs came with it. He used to ignore the marks until a power pellet
  had run out and took scared ghosts to stand still, so one that had
  wandered up beside him stepped onto him the moment the power ended
  (`PACMAN_CLOUD_POWER`). And the search did not know that the last pellet
  ends the game: with two pellets beside him he could turn away because of
  what might come after them (`PACMAN_CLOUD_WIN`).
  And a last chance: a game that runs out of clock is lost like any other,
  so for the last 45 seconds (`PACMAN_CLOUD_LASTCHANCE_MS`) he goes for the
  pellets by the marks and the nearest pellet, even past a ghost standing
  guard over them.
  Measured over 300 simulated games each, on the same games: against the
  classic ghosts alone he cleared 87.3% before and 94.3% now; against a
  ghost nobody steers (it walks out and stands by the house door all game)
  63.3% before and 86.0% now. With your ghost moving, only the two repairs
  apply and the results are the same as before (-0.3 and +0.3 points of maze
  against the two stand-ins): this does not make him better against you.
  Giving the classic ghosts their own luck while a person's ghost is moving
  too was tried and did not help (69.2% -> 67.5% of the maze), which is why
  it is kept to the cases above. A rule that sent him straight for the last
  ten pellets was tried and lost more games than it saved
  (`PACMAN_CLOUD_FINISH`, off), and so was a fixed opening walk to the top
  left (better against one stand-in, worse against the other).
- `PACMAN_FORCED_MOVES` (default 12) and `PACMAN_CLOUD_K_ALONE` (default 32):
  two more things for the same case - no player's ghost to follow, because
  yours is standing still or a test is run with the classic ghosts alone.
  The cloud samples the classic ghosts' luck, and a trap that needs two of
  them each to take one particular turn is in few of its worlds or none. So
  at every decision he now also asks the opposite question, exactly: down
  which of the ways open to me could the ghosts force a catch within my next
  12 moves, whatever I did after that, if each of them took whichever turn
  suited them? It is a search over his moves and theirs, each on its own
  clock, and takes about a millisecond. A way that is forced while another
  is not is marked down heavily; when every way is forced, or none, it says
  nothing. And the cloud has 32 worlds there instead of 16, so a way that
  loses in one world in twenty is less often taken for safe; on the real
  clock the search still fits its thinking time (about 100 of 150 ms).
  Measured against the classic ghosts alone over 900 simulated games on
  three sets of seeds, the same games each time: 94.1% cleared before, 95.9%
  with the forced-catch search, 96.7% with 32 worlds, 97.3% with both (49
  games won that had been lost, 20 the other way). Against a ghost nobody
  steers, 86.0% before and 88.0% now over 300 games, which is the same
  within what 300 games can tell.
  With your ghost moving neither is used, and those games are played move
  for move as before: this does not make him better against you. The
  forced-catch search was tried there three ways - your ghost free to go
  any way, your ghost taking the shortest way to him, and your ghost left
  out of the search - and he ate 2 to 4 points less of the maze each time.
  Left out, the classic ghosts caught him far less often (83 games in 300
  down to 21) and your ghost that much more (212 up to 279): he dodged them
  into you. `PACMAN_FORCED_MOVES=0` and `PACMAN_CLOUD_K_ALONE=16` bring back
  the play before.
- `PACMAN_SURE_KILL` (default 1): the certain kill. While a power pellet is
  working, your ghost walks at about two thirds of his speed, so each step he
  takes towards it closes the gap whatever it does. When the power time left
  only just covers that gap he goes and eats it, as late as that is still
  certain so the pellets on the way are eaten first (`PACMAN_SURE_KILL_SLACK_MS`,
  default 1400). Eaten, your ghost sits in the house for 3 seconds. In 109
  power pellets he ate in your recorded games your ghost was eaten after 30
  of them; in simulation this rule takes that to about 70-75% and adds
  about 1 point of maze eaten against the stand-in for you and 2 against a
  sharper "pouncing" ghost (800 games each). It changes nothing about the
  rules of the game. Set `PACMAN_SURE_KILL=0` to switch it off.
- `PACMAN_HOLD_FACTOR` (default 2): the idle-ghost rule. When your ghost has
  stood on one tile although free to move, Pac-Man assumes it will stay there
  about twice as long again (at most 8 seconds) and plans around it. It applies
  after 0.6 seconds for a ghost that has not left the house and after 3 seconds
  for one standing still outside. Without it, a ghost that never moved won
  almost every game by stalemate. Set `PACMAN_HOLD_FACTOR=0` to switch it off.
- `PACMAN_HOLD_SHUFFLE` (default 1): a ghost stepping back and forth between
  two neighbouring tiles for 3 seconds counts as standing still for the rule
  above, and Pac-Man keeps off both tiles. Set `PACMAN_HOLD_SHUFFLE=0` to
  switch it off.
- `PACMAN_IDLE_STATIC_MS` (default 10000) and `PACMAN_IDLE_STATIC_WORST`
  (default 1): a ghost left alone for the whole game. If you never touch the
  keys, your ghost walks out and stands by the house door, which is how the
  game is watched with only the classic ghosts playing. He cleared 88% of
  those games against 97% with no player's ghost at all, and all of the
  difference was in the last ten pellets: 63 seconds to finish them against
  19. They lie just above the door, and he went on treating the ghost
  standing there as a chaser about to pounce, circling until a classic ghost
  caught him or the clock ran out. Now a ghost that has stood still for 10
  seconds although free to move is played as a ghost nobody is driving -
  deadly to walk onto, not a chaser - until the moment it moves again. He
  still keeps in hand the moves he would need if it did pounce (the
  worst-case check stays on against it): without that, a ghost that parks
  and then pounces beat him easily (26% of games cleared against 46%
  before, 300 games against a ghost that stands still until he is close and
  then chases without a mistake); with it, 269 of 600 against 276 before.
  Wider tests since say the rule still costs him a little against a ghost
  that only pretends: 692 of 1,500 games against 741 before (about 3
  points) against ghosts that pounce from nearer or further off, or that
  stand and play by turns, and 193 of 600 against 181 (the same) against
  one that does not stir at all until it pounces. That check is also why he
  is slow to finish beside an idle ghost: without it he cleared 286 of 300
  against 281 and nearly a minute sooner, but every way tried of loosening
  it gave a pretending ghost far more than it gained, so it stays on.
  Against a ghost nobody steers, over 600 simulated games
  on two sets of seeds, the same games each time: 528 cleared before
  (88.0%), 558 now (93.0%), and 2 games ran out of clock where 8 had. He is
  not quicker for it. With your ghost moving, and with no player's ghost,
  the games are played move for move as before. `PACMAN_IDLE_STATIC_MS=0`
  switches it off.
- `PACMAN_LASTCHANCE_GHOST_TILE` (default 1): a mistake put right. In the
  last 45 seconds of the clock he plays by a simpler rule (the safest way
  towards the nearest pellet), and that rule had nothing against stepping
  onto a tile a ghost is standing on. With your ghost standing idle between
  him and the last pellets he sometimes walked straight onto it (5 of 900
  such games). That step now counts as a certain catch.

## Requirements

- Python 3.x
- Pygame (install with `pip install pygame`)

## How to Play

1. Run the game with `python Ghost_Pacman.py`
2. Press Enter or a movement key to start
3. Pac-Man gets a 3 second head start. Your ghost then walks out of the ghost
   house by itself, and from there you steer it with the arrow keys or WASD.
   A direction you press is remembered until the next turn where it is
   possible, so you can press it just before a corner.
4. Your four ally ghosts (Blinky, Pinky, Inky, Clyde) leave the house one at a
   time over the next few seconds and hunt Pac-Man on their own
5. Catch Pac-Man - touch him with your ghost, or help an ally ghost do it -
   before he eats every pellet
6. When Pac-Man eats a power pellet every ghost turns blue for 5 seconds:
   keep away from him until it wears off, or he eats your ghost and sends it
   back to the house
7. When the game ends, press R to play again or S to save the replay

## Game Rules

- If a ghost catches Pac-Man, the ghost team (you) wins
- If Pac-Man eats every pellet, Pac-Man wins - that is his only way to win
- There is no score and no clock to run down
- Eating a power pellet makes ghosts edible for 5 seconds
- An eaten ghost goes back to the ghost house and waits 3 seconds before it can leave again
- Backstop: a game that reaches 5 minutes with neither result ends as a stalemate, which counts as a ghost win

## Technical Details

- Maze layout uses classic Pac-Man design with proper walls
- Ghosts have their own AI with pathfinding capabilities
- All ghosts start in the center area (like classic game)
- No double lanes without walls like in original implementation
- Pathfinding algorithm prevents ghosts from getting stuck in corners
- Central spawn area with ghost in box, Pac-Man just outside

The game is now much closer to a classic Pac-Man experience while maintaining the unique twist of playing as the ghost.
