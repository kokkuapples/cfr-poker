# Counterfactual Regret Minimization for Poker

Personal implementation of Counterfactual Regret Minimization (CFR) and its variants in Python to approximate Nash equilibrium strategies in imperfect-information games.

## Algorithms

**Vanilla CFR** ([Regret Minimization in Games with Incomplete Information](https://poker.cs.ualberta.ca/publications/NIPS07-cfr.pdf)): each iteration traverses the full Kuhn Poker game tree, evaluating every action against the current strategy. At each information set, counterfactual regrets measure how much better each action would have been than the current strategy, weighted by the opponent's and chance reach probabilities. The strategy is then updated through regret matching, assigning probabilities proportional to positive cumulative regrets. 

**Monte Carlo CFR (Outcome Sampling)**: for more complex games with larger trees, traversing the full game tree may be infeasible. MCCFR variants differ in their sampling strategies. Outcome sampling follows a single path from the root to a terminal node per iteration.

**Monte Carlo CFR (External Sampling)**: another sampling strategy is to sample chance nodes and the opponent's actions while exhaustively exploring all the others. For implementation details and theoretical properties of MCCFR, see [Monte Carlo Sampling for Regret Minimization in Extensive Games](https://mlanctot.info/files/papers/nips09mccfr.pdf).

A very good paper to get a good overview over CFR is the following: [An Introduction to Counterfactual Regret Minimization](https://modelai.gettysburg.edu/2019/deepstack/Resources/All/ICRM.pdf?utm_source=chatgpt.com).

## Poker Variants

**Kuhn Poker**: a simplified version of poker. The game has only 12 information sets, making it a convenient test case for Vanilla CFR. Below is a graphical representation of the game in extensive form.

![Kuhn Poker game tree](images/game_tree.jpg)

In two-player zero-sum games, the average strategies approach a Nash equilibrium. As an example, after 10,000 iterations, the implementation of Vanilla CFR produces the following output:

```text
Results of Vanilla CFR on Kuhn Poker after 10000 iterations

Average utility of Player 0: -0.0555
Value of alpha: 0.2078

  J: Bet (Call)   0.2078 | Check (Fold) 0.7922
  Q: Bet (Call)   0.0003 | Check (Fold) 0.9997
  K: Bet (Call)   0.6126 | Check (Fold) 0.3874
Jcb: Bet (Call)      0.0 | Check (Fold) 1.0
Qcb: Bet (Call)   0.5508 | Check (Fold) 0.4492
Kcb: Bet (Call)   0.9999 | Check (Fold) 0.0001

 Jc: Bet (Call)   0.3345 | Check (Fold) 0.6655
 Qc: Bet (Call)   0.0004 | Check (Fold) 0.9996
 Kc: Bet (Call)      1.0 | Check (Fold) 0.0001
 Jb: Bet (Call)   0.0001 | Check (Fold) 1.0
 Qb: Bet (Call)   0.3393 | Check (Fold) 0.6607
 Kb: Bet (Call)      1.0 | Check (Fold) 0.0001
```
The plot compares the three algorithms on Kuhn Poker by showing exploitability against the number of nodes visited during training. Lower values indicate strategies closer to equilibrium

![Kuhn Poker Exploitability](images/kuhn_poker_exploitability.png)

**Leduc Poker**: a simplified version of poker with two betting rounds and a public card. The [RLCard documentation](https://rlcard.org/games.html#leduc-hold-em) describes the rules as follows:

> Leduc Hold’em is a smaller version of Limit Texas Hold’em (first introduced in Bayes’ Bluff: Opponent Modeling in Poker). The deck consists only two pairs of King, Queen and Jack, six cards in total. Each game is fixed with two players, two rounds, two-bet maximum and raise amounts of 2 and 4 in the first and second round. In the first round, each player puts 1 unit in the pot and is dealt one card, then starts betting. In the second round, one public card is revealed first, then the players bet again. Finally, the player whose hand has the same rank as the public card is the winner. If neither, then the one with higher rank wins. Other rules such as ‘fold’ can refer to Limit Texas hold’em.

To get a better idea of the game, the figure below shows part of the Leduc Poker game tree 

![Leduc Poker Game Tree](images/leduc_tree.png)
Source: Keigo Habara, Ellen H. Fukuda, and Nobuo Yamashita (2023), [Figure 5: Leduc Hold’em game tree](https://www.researchgate.net/figure/Leduc-Holdem-game-tree_fig3_369379375). 

The implementation of Leduc Poker in OpenSpiel has 936 information sets, compared with 12 in Kuhn Poker. A full tree traversal is still feasible for Vanilla CFR. To compare the different algorithms the exploitability against the number of nodes visited is used. Furthermore, exploitability vs training time is considered

![Leduc Poker Exploitability](images/leduc_poker_exploitability.png)
