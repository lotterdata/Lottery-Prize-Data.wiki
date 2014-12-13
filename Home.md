Welcome to the Lottery-Prize-Data wiki! 

Lottery players tend to select the numbers they play in non-random ways. For example, they choose family birthdays, make patterns on the play slip number grid, and choose 7 disproportionately. Unfortunately, data on players' selections are not generally available. However, we can get some insight by looking at the prize amounts from parimutuel lotteries, because when the lottery draws popular numbers the prize amount are small since many people have entered the drawing with those numbers. This repository provides data for modeling prizes as a function of the selected numbers.

WARNING: Some of these data sets exhibit anomalies resulting from idiosyncratic game rules, as well as changes to these rules. Be sure to do some exploratory data analysis before jumping into your modeling.

Each data file is in csv format.
The title gives the jurisdiction and the game parameters.
For example, "nj_5of40.csv" is the file containing data from the New Jersey lottery game
where 5 of the numbers 1 through 40 are selected.
Each data file will contain the draw date (plus time of day if needed to avoid amibiguity),
the winning numbers, and the prize amount for at least one prize level.

Contents:

nj_5of40.csv covers New Jersey's Cash 5 game from 2013/10/10 to 2014/09/13.
During this period the winning numbers were chosen from the integers 1 to 40.
prize_3 is the prize for matching 3 numbers.
prize_4 is the prize for matching 4 numbers.

nj_5of43.csv covers New Jersey's Cash 5 game from 2014/09/14 to 2014/11/29.
During this period the winning numbers were chosen from the integers 1 to 43.
prize_3 is the prize for matching 3 numbers.
prize_4 is the prize for matching 4 numbers.

pa_5of43.csv covers Pennsylvania's Cash 5 game from 2012/01/01 to 2014/11/23.
During this period the winning numbers were chosen from the integers 1 to 43.
prize_3 is the prize for matching 3 numbers.
prize_4 is the prize for matching 4 numbers.

tx_5of37.csv covers Texas's Cash 5 game from 2012/01/01 to 2014/11/22.
During this period the winning numbers were chosen from the integers 1 to 37.
prize_3 is the prize for matching 3 numbers.
prize_4 is the prize for matching 4 numbers.

tn_5of35_1of5.csv covers Tennessee Cash from 2010/10/04 to 2014/12/05.
During this period 5 winning numbers were chosen from the integers 1 to 35, plus an additional number from 1 to 5.
prize_4_1 is the prize for matching 4 plus the bonus number.
prize_4_0 is the prize for matching 4 but not the bonus number.
prize_3_1 is the prize for matching 3 plus the bonus number.
prize_3_0 is the prize for matching 3 but not the bonus number.
