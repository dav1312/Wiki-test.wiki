_Full UCI protocol description at http://wbec-ridderkerk.nl/html/UCIProtocol.html_

## Standard commands

### `quit`

Quit the program as soon as possible.

### `uci`

Tell engine to use the uci (universal chess interface).  
This will be sent once, by a GUI, as a first command after program boot to tell the engine to switch to uci mode.  
After receiving the uci command the engine will identify itself with the `id` command and send the `option` commands to tell the GUI which engine settings the engine supports.  
After that the engine will send `uciok` to acknowledge the uci mode.  
If no uciok is sent within a certain time period, the engine task will be killed by the GUI.

<details>
  <summary>Example</summary>

  ```text
  uci
  id name Stockfish 15
  id author the Stockfish developers (see AUTHORS file)

  option name Debug Log File type string default
  option name Threads type spin default 1 min 1 max 512
  option name Hash type spin default 16 min 1 max 33554432
  option name Clear Hash type button
  option name Ponder type check default false
  option name MultiPV type spin default 1 min 1 max 500
  option name Skill Level type spin default 20 min 0 max 20
  option name Move Overhead type spin default 10 min 0 max 5000
  option name Slow Mover type spin default 100 min 10 max 1000
  option name nodestime type spin default 0 min 0 max 10000
  option name UCI_Chess960 type check default false
  option name UCI_AnalyseMode type check default false
  option name UCI_LimitStrength type check default false
  option name UCI_Elo type spin default 1350 min 1350 max 2850
  option name UCI_ShowWDL type check default false
  option name SyzygyPath type string default <empty>
  option name SyzygyProbeDepth type spin default 1 min 1 max 100
  option name Syzygy50MoveRule type check default true
  option name SyzygyProbeLimit type spin default 7 min 0 max 7
  option name Use NNUE type check default true
  option name EvalFile type string default nn-6877cd24400e.nnue
  uciok
  ```
</details>

### `setoption`

Usage: `setoption name <id> [value <x>]`  

This is sent to the engine when the user wants to change the internal parameters of the engine. For the `button` type no value is needed.  
One string will be sent for each parameter and this will only be sent when the engine is waiting.  

Examples:
```
setoption name Threads value 6
setoption name SyzygyPath value C:\Chess\tb\tb345;C:\Chess\tb\wdl6;C:\Chess\tb\wdl7
setoption name UCI_ShowWDL value true
setoption name Clear Hash
```

List of options:

  * `Threads` `type spin default 1 min 1 max 512`  
    The number of CPU threads used for searching a position. For best performance, set this equal to the number of CPU cores available.

  * `Hash` `type spin default 16 min 1 max 33554432`  
    The size of the hash table in MB. It is recommended to set Hash after setting Threads.

  * `Clear Hash` `type button`  
    Clear the hash table.

  * `Ponder` `type check default false`  
    Let Stockfish ponder its next move while the opponent is thinking.

  * `MultiPV` `type spin default 1 min 1 max 500`  
    Output the N best lines (principal variations, PVs) when searching.
    Leave at 1 for best performance.

  * `Use NNUE` `type check default true`  
    Toggle between the NNUE and classical evaluation functions. If set to "true", the network parameters must be available to load from file (see also EvalFile), if they are not embedded in the binary.

  * `EvalFile` `type string default nn-[SHA256 first 12 digits].nnue`  
    The name of the file of the NNUE evaluation parameters. Depending on the GUI the filename might have to include the full path to the folder/directory that contains the file. Other locations, such as the directory that contains the binary and the working directory, are also searched.

  * `UCI_AnalyseMode` `type check default false`  
    An option handled by your GUI.

  * `UCI_Chess960` `type check default false`  
    An option handled by your GUI. If true, Stockfish will play Chess960.

  * `UCI_ShowWDL` `type check default false`  
    If enabled, show approximate WDL statistics as part of the engine output.
    These WDL numbers model expected game outcomes for a given evaluation and game ply for engine self-play at fishtest LTC conditions (60+0.6s per game).

  * `UCI_LimitStrength` `type check default false`  
    Enable weaker play aiming for an Elo rating as set by UCI_Elo. This option overrides Skill Level.

  * `UCI_Elo` `type spin default 1350 min 1350 max 2850`  
    If enabled by UCI_LimitStrength, aim for an engine strength of the given Elo.
    This Elo rating has been calibrated at a time control of 60s+0.6s and anchored to CCRL 40/4.

  * `Skill Level` `type spin default 20 min 0 max 20`  
    Lower the Skill Level in order to make Stockfish play weaker (see also UCI_LimitStrength).
    Internally, MultiPV is enabled, and with a certain probability depending on the Skill Level a weaker move will be played.

  * `SyzygyPath` `type string default <empty>`  
    Path to the folders/directories storing the Syzygy tablebase files. Multiple directories are to be separated by ";" on Windows and by ":" on Unix-based operating systems. Do not use spaces around the ";" or ":".

    Example: `C:\tablebases\wdl345;C:\tablebases\wdl6;D:\tablebases\dtz345;D:\tablebases\dtz6`

    It is recommended to store .rtbw files on an SSD. There is no loss in storing the .rtbz files on a regular HDD. It is recommended to verify all md5 checksums of the downloaded tablebase files (`md5sum -c checksum.md5`) as corruption will lead to engine crashes.

  * `SyzygyProbeDepth` `type spin default 1 min 1 max 100`  
    Minimum remaining search depth for which a position is probed. Set this option to a higher value to probe less aggressively if you experience too much slowdown (in terms of nps) due to tablebase probing.

  * `Syzygy50MoveRule` `type check default true`  
    Disable to let fifty-move rule draws detected by Syzygy tablebase probes count as wins or losses. This is useful for ICCF correspondence games.

  * `SyzygyProbeLimit` `type spin default 7 min 0 max 7`  
    Limit Syzygy tablebase probing to positions with at most this many pieces left (including kings and pawns).

  * `Move Overhead` `type spin default 10 min 0 max 5000`  
    Assume a time delay of x ms due to network and GUI overheads. This is useful to avoid losses on time in those cases.

  * `Slow Mover` `type spin default 100 min 10 max 1000`  
    Lower values will make Stockfish take less time in games, higher values will make it think longer.

  * `nodestime` `type spin default 0 min 0 max 10000`  
    Tells the engine to use nodes searched instead of wall time to account for elapsed time. Useful for engine testing.

  * `Debug Log File` `type string default`  
    Write all communication to and from the engine into a text file.

### `position`

Usage: `position [fen <fenstring> | startpos ]  moves <move1> .... <movei>`

Set up the position described in fenstring.  
If the game was played from the start position the string `startpos` must be sent.  
_Note: If this position is from a different game than the last position sent to the engine, the GUI should have sent a `ucinewgame` in between._

Examples:
```
position startpos
position fen rnbqkbnr/pppppppp/8/8/6P1/8/PPPPPP1P/RNBQKBNR b KQkq - 0 1
position fen rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1 moves g2g4 d7d5 f1g2 c8g4 c2c4
```

### `ucinewgame`

This is sent to the engine when the next search (started with `position` and `go`) will be from a different game. This can be a new game the engine should play or a new game it should analyse but also the next position from a testsuite with positions only.  
If the GUI hasn't sent a `ucinewgame` before the first `position` command, the engine won't expect any further `ucinewgame` commands as the GUI is probably not supporting the `ucinewgame` command.  
So the engine will not rely on this command even though all new GUIs should support it.  
As the engine's reaction to `ucinewgame` can take some time the GUI should always send `isready` after `ucinewgame` to wait for the engine to finish its operation. The engine will respond with `readyok`.

### `isready`

This is used to synchronize the engine with the GUI.  
When the GUI has sent a command or multiple commands that can take some time to complete, this command can be used to wait for the engine to be ready again or to ping the engine to find out if it is still alive.  
e.g. this should be sent after setting the path to the tablebases as this can take some time.  
This command is also required once, before the engine is asked to do any searching, to wait for the engine to finish initializing.  
This command will always be answered with `readyok` and can be sent also when the engine is calculating in which case the engine will also immediately answer with `readyok` without stopping the search.

### `go`

Start calculating on the current position set up with the `position` command.  
There are a number of parameters that can follow this command and all will be sent in the same string.  
If one parameter is not sent its value will be interpreted as it would not influence the search.  

Parameters:

  * `searchmoves <move1> .... <movei>`  
    Restrict search to these moves only.  
    Example: After `position startpos` and `go infinite searchmoves e2e4 d2d4` the engine will only search the two moves e2e4 and d2d4 in the initial position.

  * `ponder`  
    Start searching in pondering mode. Do not exit the search in ponder mode, even if it's mate!  
    This means that the last move sent in in the position string is the ponder move.  
    The engine can do what it wants to do, but after a `ponderhit` command it should execute the suggested move to ponder on.  
    This means that the ponder move sent by the GUI can be interpreted as a recommendation about which move to ponder.  
    However, if the engine decides to ponder on a different move, it should not display any mainlines as they are likely to be misinterpreted by the GUI because the GUI expects the engine to ponder on the suggested move.

  * `wtime <x>`  
    White has x ms left on the clock.

  * `btime <x>`  
    Black has x ms left on the clock.

  * `winc <x>`  
    White increment per move in ms if x > 0.

  * `binc <x>`  
    Black increment per move in ms if x > 0.

  * `movestogo <x>`  
    There are x moves to the next time control  
    _Note: this will only be sent if x > 0, if you don't get this and get the wtime and btime it's sudden death._

  * `depth <x>`  
    Search x plies only.

  * `nodes <x>`  
    Search x nodes only.

  * `mate <x>`  
    Search for a mate in x moves.

  * `movetime <x>`  
    Search exactly x ms.

  * `infinite`  
    Search until the `stop` command. Do not exit the search without being told so in this mode!

  * `perft <x>`  
    A debugging function to walk the move generation tree of strictly legal moves to count all the leaf nodes of a certain depth.

### `stop`

Stop calculating as soon as possible

### `ponderhit`

The user has played the expected move.  
This will be sent if the engine was told to ponder on the same move the user has played.  
The engine will continue searching but switch from pondering to normal search.

---

## Non-standard commands

### `bench`

Performs a standard benchmark using various options. The signature of a version (standard node count) is obtained using all defaults.

Usage: `bench [ttSize] [threads] [limit] [fenFile] [limitType] [evalType]`

_Note: All parameters are optional._

| Parameter   |  Type  |  Default  | Values                                           | Meaning                          |
|-------------|:------:|:---------:|--------------------------------------------------|----------------------------------|
| `ttSize`    | number |    `16`   |                                                  | Hash value                       |
| `threads`   | number |    `1`    |                                                  | Number of threads                |
| `limit`     | number |    `13`   |                                                  | The limit of `limitType`         |
| `fenFile`   | string | `default` | `default`, `current` or `[file path]`            | The positions used for the bench |
| `limitType` | string |  `depth`  | `depth`, `perft`, `nodes`, `movetime` or `eval`. | The type of limit                |
| `evalType`  | string |  `mixed`  | `mixed`, `classical` or `nnue`                   | The evaluation used              |

### `d`

Display the current position, with ASCII art and FEN.

<details>
  <summary>Example</summary>

  ```text
  d

  +---+---+---+---+---+---+---+---+
  | r | n | b | q | k | b | n | r | 8
  +---+---+---+---+---+---+---+---+
  | p | p | p | p | p | p | p | p | 7
  +---+---+---+---+---+---+---+---+
  |   |   |   |   |   |   |   |   | 6
  +---+---+---+---+---+---+---+---+
  |   |   |   |   |   |   |   |   | 5
  +---+---+---+---+---+---+---+---+
  |   |   |   |   |   |   |   |   | 4
  +---+---+---+---+---+---+---+---+
  |   |   |   |   |   |   |   |   | 3
  +---+---+---+---+---+---+---+---+
  | P | P | P | P | P | P | P | P | 2
  +---+---+---+---+---+---+---+---+
  | R | N | B | Q | K | B | N | R | 1
  +---+---+---+---+---+---+---+---+
    a   b   c   d   e   f   g   h

  Fen: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1
  Key: 8F8F01D4562F59FB
  Checkers:
  ```
</details>

### `eval`

Display the static evaluation of the current position.

<details>
  <summary>Example with NNUE enabled</summary>

  ```text
  eval
  info string NNUE evaluation using nn-ad9b42354671.nnue enabled

  Contributing terms for the classical eval:
  +------------+-------------+-------------+-------------+
  |    Term    |    White    |    Black    |    Total    |
  |            |   MG    EG  |   MG    EG  |   MG    EG  |
  +------------+-------------+-------------+-------------+
  |   Material |  ----  ---- |  ----  ---- |  0.00  0.00 |
  |  Imbalance |  ----  ---- |  ----  ---- |  0.00  0.00 |
  |      Pawns |  0.13 -0.02 |  0.13 -0.02 |  0.00  0.00 |
  |    Knights | -0.02 -0.11 | -0.02 -0.11 |  0.00  0.00 |
  |    Bishops | -0.00 -0.21 | -0.00 -0.21 |  0.00  0.00 |
  |      Rooks | -0.15 -0.04 | -0.15 -0.04 |  0.00  0.00 |
  |     Queens |  0.00  0.00 |  0.00  0.00 |  0.00  0.00 |
  |   Mobility | -0.50 -0.66 | -0.50 -0.66 |  0.00  0.00 |
  |King safety |  0.53 -0.06 |  0.53 -0.06 |  0.00  0.00 |
  |    Threats |  0.00  0.00 |  0.00  0.00 |  0.00  0.00 |
  |     Passed |  0.00  0.00 |  0.00  0.00 |  0.00  0.00 |
  |      Space |  0.23  0.00 |  0.23  0.00 |  0.00  0.00 |
  |   Winnable |  ----  ---- |  ----  ---- |  0.00  0.00 |
  +------------+-------------+-------------+-------------+
  |      Total |  ----  ---- |  ----  ---- |  0.00  0.00 |
  +------------+-------------+-------------+-------------+

  NNUE derived piece values:
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |   r   |   n   |   b   |   q   |   k   |   b   |   n   |   r   |
  | -7.30 | -5.60 | -6.37 | -8.54 |       | -6.39 | -5.49 | -7.67 |
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |   p   |   p   |   p   |   p   |   p   |   p   |   p   |   p   |
  | -0.71 | -1.13 | -1.04 | -1.11 | -1.18 | -1.47 | -1.18 | -0.62 |
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |       |       |       |       |       |       |       |       |
  |       |       |       |       |       |       |       |       |
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
  | +0.66 | +0.99 | +0.92 | +1.03 | +1.08 | +1.33 | +1.16 | +0.40 |
  +-------+-------+-------+-------+-------+-------+-------+-------+
  |   R   |   N   |   B   |   Q   |   K   |   B   |   N   |   R   |
  | +5.50 | +4.25 | +4.46 | +5.87 |       | +4.78 | +4.22 | +5.68 |
  +-------+-------+-------+-------+-------+-------+-------+-------+

  NNUE network contributions (White to move)
  +------------+------------+------------+------------+
  |   Bucket   |  Material  | Positional |   Total    |
  |            |   (PSQT)   |  (Layers)  |            |
  +------------+------------+------------+------------+
  |  0         |     0.00   |  +  1.25   |  +  1.25   |
  |  1         |     0.00   |  +  0.17   |  +  0.17   |
  |  2         |     0.00   |  +  0.09   |  +  0.09   |
  |  3         |     0.00   |  +  0.42   |  +  0.42   |
  |  4         |     0.00   |  +  0.35   |  +  0.35   |
  |  5         |     0.00   |  +  0.32   |  +  0.32   |
  |  6         |     0.00   |  +  0.33   |  +  0.33   |
  |  7         |     0.00   |  +  0.19   |  +  0.19   | <-- this bucket is used
  +------------+------------+------------+------------+


  Classical evaluation   +0.00 (white side)
  NNUE evaluation        +0.19 (white side)
  Final evaluation       +0.25 (white side) [with scaled NNUE, hybrid, ...]
  ```
</details>

<details>
  <summary>Example with NNUE disabled</summary>

  ```
  setoption name Use NNUE value false
  eval
  info string classical evaluation enabled

  Contributing terms for the classical eval:
  +------------+-------------+-------------+-------------+
  |    Term    |    White    |    Black    |    Total    |
  |            |   MG    EG  |   MG    EG  |   MG    EG  |
  +------------+-------------+-------------+-------------+
  |   Material |  ----  ---- |  ----  ---- |  0.00  0.00 |
  |  Imbalance |  ----  ---- |  ----  ---- |  0.00  0.00 |
  |      Pawns |  0.13 -0.02 |  0.13 -0.02 |  0.00  0.00 |
  |    Knights | -0.02 -0.11 | -0.02 -0.11 |  0.00  0.00 |
  |    Bishops | -0.00 -0.21 | -0.00 -0.21 |  0.00  0.00 |
  |      Rooks | -0.15 -0.04 | -0.15 -0.04 |  0.00  0.00 |
  |     Queens |  0.00  0.00 |  0.00  0.00 |  0.00  0.00 |
  |   Mobility | -0.50 -0.66 | -0.50 -0.66 |  0.00  0.00 |
  |King safety |  0.53 -0.06 |  0.53 -0.06 |  0.00  0.00 |
  |    Threats |  0.00  0.00 |  0.00  0.00 |  0.00  0.00 |
  |     Passed |  0.00  0.00 |  0.00  0.00 |  0.00  0.00 |
  |      Space |  0.23  0.00 |  0.23  0.00 |  0.00  0.00 |
  |   Winnable |  ----  ---- |  ----  ---- |  0.00  0.00 |
  +------------+-------------+-------------+-------------+
  |      Total |  ----  ---- |  ----  ---- |  0.00  0.00 |
  +------------+-------------+-------------+-------------+

  Classical evaluation   +0.00 (white side)
  Final evaluation       +0.00 (white side)
  ```
</details>

### `compiler`

Give information about the compiler and environment used for building a binary.

### `export_net [filename]`

Exports the currently loaded network to a file.
If the currently loaded network is the embedded network and the filename is not specified then the network is saved to the file matching the name of the embedded network, as defined in evaluate.h.
If the currently loaded network is not the embedded network (some net set through the UCI setoption) then the filename parameter is required and the network is saved into that file.

### `flip`

Flips the side to move.
