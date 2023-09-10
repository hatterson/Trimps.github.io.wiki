## Removing variance from imports

Currently world based imports and randimps are generated randomly based on the enemySeed for a given run. enemySeed is randomized at the start of each portal. Given natural variances in randomness, this can result in a wide distribution of awarded imports and randimp awarding the benefit of a random import further exacerbates this. A typical run to the current endgame (~350+ U2) can result in up to a +/- 100 variance in the amount of each import encountered over the run. Given the exponential nature of Whipimp and Magnimp, and especially Tauntimp after expanding Tauntimp is purchased, this can have a dramatic effect on the relative strength of your Trimps at the end of a run.

This leads to metagame strategies such as running multiple tabs of the game and picking the best one near the end of the run to maximize the chances of completing a tough challenge.

To resolve abuse of this metagame strategy, this change removes the percentage based chance from imports and instead generates a fixed number of them per zone that works out to the same long term average. Imports still generate in an average of 3-4% of cells (depending on upgrades), randimps still generate in 2% of cells, etc. however those generations are guaranteed per zone as opposed to relying on randomness to hit a long term average.

This proposed process works by generating a list of "special" enemies that need to be placed in each zone. Currently that is imports, skeletimps, randimps, and mutimps/hulking mutimps. Once the full list of those needing to be added are generated, each one is randomly assigned to an eligible cell. Remaining cells are then filled with random flavor enemies. Additionally, a new randimp seed has been added to cycle through the rewards of each import to prevent multi-tab strategies from having a benefit there.

This change also slightly modifies skeletimps so that they will always be present on a zone once the required time has passed. Previously, there was only roughly a 0.62% chance a skeletimp would not be generated when eligible so the change should have a negligible (virtually unnoticeable) positive impact on the frequency at which players encounter skeletimps.

In sum, this change removes the benefit of multi-tab shenanigans while still maintaining the random feel of the grid.