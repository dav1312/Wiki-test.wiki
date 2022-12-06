## Download Stockfish

_Note: Stockfish is a **command line program**. You may want to use it in your own UCI-compatible chess GUI._

### Official

#### Latest release

* https://stockfishchess.org/download/

#### Latest development builds

1. [Log in to Github](https://github.com/login/)
2. Navigate our [Actions](https://github.com/official-stockfish/Stockfish/actions?query=branch%3Amaster+event%3Apush+is%3Asuccess)
3. Click on the first workflow run
4. Scroll to the bottom of the page
5. Select the corresponding binary

### Unofficial

#### Latest development builds

* https://abrok.eu/stockfish/

_Note: You can also [compile from source]() the [latest commit](https://github.com/official-stockfish/Stockfish/commit/master)._ **TODO**: Compile from source wiki page

### Choosing a binary

#### BMI2

* **Intel**: 4th Gen and newer.
* **AMD**: Zen 3 and newer.

#### AVX2

* **AMD**: Zen, Zen+ and Zen 2.

If you are still unsure, download all binaries and run the [bench](../wiki/Commands#bench) command.

---

## Download a Chess GUI

**TODO**

---

## Play against Stockfish

**TODO**

---

## Analyze with Stockfish

**TODO**

---

## Optimal settings

#### Threads
**TODO**

#### Hash
**TODO**

#### MultiPV
**TODO**

---

## Stockfish crashed

Stockfish may crash if fed incorrect fens, or fens with illegal positions. Full validation code is complex to write, and there is no established mechanism to communicate such an error back to the GUI.

On the other hand, the GUI must carefully check fens. If you find a GUI through which you can crash Stockfish or any other engine, then by all means report it to that GUI's developers.

---

## Cluster version

There is a branch developed with a MPI cluster implementation of Stockfish, allowing stockfish to run on clusters of compute nodes connected with a high-speed network. See https://github.com/official-stockfish/Stockfish/pull/1571 for some discussion of the initial implementation and https://github.com/official-stockfish/Stockfish/pull/1931 for some early performance results.

Feedback on this branch is welcome! Here are some git commands for people interested to test this MPI/Cluster idea:

1. If you don't have the cluster branch yet on your local git repository, you can download the latest state of the `official-stockfish/cluster` branch (See also https://github.com/official-stockfish/Stockfish/tree/cluster), then switch to it with the following commands:
```bash
git fetch official cluster:cluster
git checkout -f cluster
```

2. After switching to the cluster branch as above, see the README.md for detailed instructions on how to compile and run the branch. TL;DR:
```bash
make clean
make -j ARCH=x86-64-modern COMPILER=mpic++ build
mpirun -np 4 ./stockfish bench
```

---

## Common terms

### General terms

#### Threads

Also known as "CPUs". **TODO**

#### Hash

Also known as "memory". **TODO**

#### Depth

Counter of [iterative deepening](#iterative-deepening) loop. Regardless of the name, there is no simple connection to depth.

#### Selective depth

Also known as "seldepth", is the depth of the deepest principal variation line in the search.

#### Multiple PVs

Also known as "MultiPV", "number of lines" or "multiple lines". **TODO**

#### Tablebase

**TODO**

#### Transposition Table

Also known as "TT". **TODO**

#### Lazy Symmetric Multiprocessing

Also known as "Lazy SMP", is the idea of executing the search function on N many threads and share the hash table. This allows for faster filling of the hash table, resulting in a faster and wider search.

#### Iterative deepening

The idea of performing consecutive searches at higher depths each time.

### Principal Variation Search

#### Principal Variation

Also known as "PV". **TODO**

#### Pruning

The idea of ignoring certain parts of the search tree in order to reduce the amount of time it takes to execute a search.

##### Null Move Pruning

**TODO**

##### Futility Pruning

**TODO**

##### Late Move Pruning

**TODO**

#### Extensions

**TODO**

##### Singular Extensions

**TODO**

##### Check Extensions

**TODO**

#### Move Ordering

In order to maximize the efficiency of alpha-beta search, we optimally want to try the best moves first.

#### Quiescence Search

Also known as "qSearch". **TODO**

### Evaluation

#### Handcrafted Evaluation

##### Handcrafted Evaluation

###### Handcrafted Evaluation

####### Handcrafted Evaluation

Also known as "classic", "classical" or "HCE". **TODO**

#### Efficiently Updatable Neural Network

Also known as "NNUE". **TODO**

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
