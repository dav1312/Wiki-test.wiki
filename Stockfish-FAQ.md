## Download Stockfish

_Note: Stockfish is a **command line program**. You may want to use it in your own UCI-compatible [chess GUI](#download-a-chess-gui)._

### Official

#### Latest release

* https://stockfishchess.org/download/

#### Latest development builds

1. [Log in to Github](https://github.com/login/)
2. Navigate our [Actions](https://github.com/official-stockfish/Stockfish/actions?query=branch%3Amaster+event%3Apush+is%3Asuccess)
3. Click on the first workflow run
4. Scroll to the bottom of the page
5. Select the corresponding binary

_Note: You may also try [[compiling from source]] the [latest commit](https://github.com/official-stockfish/Stockfish/commit/master)._

### Unofficial

#### Latest development builds

* https://abrok.eu/stockfish/

### Choosing a binary

#### BMI2

* **Intel**: 4th Gen and newer.
* **AMD**: Zen 3 and newer.

#### AVX2

* **AMD**: Zen, Zen+ and Zen 2.

---

## Download a Chess GUI

A chess graphical user interface allows you to interact with the engine in a user friendly way.

Popular GUIs are:

* Free:
  * [Arena](http://www.playwitharena.de/)
  * [BanksiaGUI](https://banksiagui.com/download/)
  * [Cutechess](https://github.com/cutechess/cutechess/releases)
  * [Nibbler](https://github.com/rooklift/nibbler/releases)
  * [Scid vs. PC](https://scidvspc.sourceforge.net/#toc3)
  * [Lucas Chess](https://lucaschess.pythonanywhere.com/downloads)

* Paid:
  * [Chessbase](https://chessbase.com/)

_Note: If you don't want to download a GUI, you can also use some of the available online interfaces. Keep in mind that you might not get the latest version of Stockfish and settings might be limited._

* Online:
  * [Lichess analysis](https://lichess.org/analysis)
  * [Chess.com analysis](https://www.chess.com/analysis)

---

## Play against Stockfish

**TODO**

---

## Analyze with Stockfish

**TODO**

---

## Optimal settings

To get the best possible evaluation or the strongest move for a given position, the key thing is to let Stockfish analyze long enough, using a recent release (or development version), properly selected for the CPU architecture.

The following settings are important as well:

#### Threads

tl;dr: Maximum - 1 or 2 threads.

Set the number of threads to the maximum available, possibly leaving 1 or 2 threads free for other tasks. SMT or Hyper-threading is beneficial, so normally the number of threads available is twice the number of cores available. Consumer hardware typically has at least 4-8 threads, Stockfish supports hundreds of threads.

#### Hash

tl;dr: Maximum - 1 or 2GiB.

Set the hash to nearly the maximum amount of memory (RAM) available, leaving some memory free for other tasks. The Hash can be any value, not just powers of two. The value is specified in MiB, and typical consumer hardware will have GiB of RAM. For a system with 8GiB of RAM one could use 6000 as a reasonable value for the Hash.

#### MultiPV

tl;dr: 1.

A higher value weakens the quality of the best move computed, as resources are used to compute other moves.

---

## Stockfish crashed

Stockfish may crash if fed incorrect fens, or fens with illegal positions. Full validation code is complex to write, and there is no established mechanism to communicate such an error back to the GUI.

On the other hand, the GUI must carefully check fens. If you find a GUI through which you can crash Stockfish or any other engine, then by all means report it to that GUI's developers.

---

## Contribute to Stockfish

New commits to stockfish can mostly be categorised in 2 categories:
* Non functional changes
* Functional changes

### Non functional changes

Changes that don't change the search behaviour, for example:
1. Code cleanups
2. Comments
3. New commands

### Functional changes

These change the search behaviour and lead to a different search tree.  
Every functional patch (commit) has to be verified by [Fishtest](https://tests.stockfishchess.org/tests), our testing framework.

You can follow the steps described in our Fishtest wiki, to create your first test.  
https://github.com/glinscott/fishtest/wiki/Creating-my-first-test
