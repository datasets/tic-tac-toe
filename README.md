<a className="gh-badge" href="https://datahub.io/core/tic-tac-toe"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

X, which moves first, wins 626 of the 958 possible end-of-game boards, about two in three, and four in five of those where it holds the centre square. O wins 316 and 16 are draws. The data lists every possible final board in noughts and crosses, square by square, with whether X won; it is a classic test for machine-learning methods that must learn an exact rule.

This is a frozen snapshot and is no longer updated: the UCI source is a fixed benchmark dataset that does not change.

## Data

This dataset was found on [UCI - Tic-Tac-Toe Endgame Data set](https://archive.ics.uci.edu/dataset/101/tic+tac+toe+endgame)

This database encodes the complete set of possible board configurations at the end of tic-tac-toe games, where "x" is assumed to have played first. The target concept is "win for x" (i.e., true when "x" has one of 8 possible ways to create a "three-in-a-row"). 

Interestingly, this raw database gives a stripped-down decision tree algorithm (e.g., ID3) fits. However, the rule-based CN2 algorithm, the simple IB1 instance-based learning algorithm, and the CITRE feature-constructing decision tree algorithm perform well on it.

### Attribute information

* TL : top left square {"{x,o,b}"}
* TM : top middle square {"{x,o,b}"}
* TR : top right square {"{x,o,b}"}
* ML : middle left square {"{x,o,b}"}
* MM : middle middle square {"{x,o,b}"}
* MR : middle right square {"{x,o,b}"}
* BL : bottom left square {"{x,o,b}"}
* BM : bottom middle square {"{x,o,b}"}
* BR : bottom right square {"{x,o,b}"}
* class : 
    * true: x won
    * false: x did not win (o won or the game was drawn)
    
Values are:
* x : x player
* o : o player
* b : blank field

Data is located in directory `data`

`data/tic-tac-toe.csv`

## Preparation

This script should be run using Python 3.

Scripts are in directory `scripts`

`scripts/main.py`

## License
This data is licensed by the UCI Machine Learning Repository under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Credit: Aha, D. (1991), Tic-Tac-Toe Endgame, https://archive.ics.uci.edu/dataset/101/tic+tac+toe+endgame.
