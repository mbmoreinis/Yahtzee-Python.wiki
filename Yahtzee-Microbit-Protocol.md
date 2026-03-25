# Yahtzee Microbit Protocol

## Scroll Challenge
While it would be easy to scroll messages and stop them with a button click to select the displayed value, Microbits does not store what's showing as a value. Instead of scrolling a message string, we need to break up the string into characters and scroll each character, so that the "currently scrolling" character can be separately tracked. 

## Console Log Version
Here's what the I/O stream looks like now: 
```
2, 4, 1, 3, 2
Reroll how many 0-5? 1
Reroll which 1 of 1 (1-5)? 5
2, 4, 1, 3, 3
Reroll how many 0-5? 1
Reroll which 1 of 1 (1-5)? 5
2, 4, 1, 3, 1
Score categories are: 
1:ones, 2:twos, 3:threes, 4:fours, 5:fives, 6:sixes, 7:3 of a kind, 8:sm straight, 9:lg straight, 10:full house, 11:4 of a kind, 12:yahtzee, 13:chance.
 Score in which category? 8
You scored 30 for sm straight
Your total is 32 with 2 of 13 hands played.
```
## Inputs
So we need to support numeral inputs 1-6 until it is scoring time, when we go up to 13. 
The easiest input method is to scroll through numbers interrupted by button a, which stores the current number as the response. 

## Outputs
This is where it gets complicated. Long scrolls will slow the game down. 
Vocabulary to handle: 
* **Hand**: 2, 4, 1, 3, 2 - this is initially a scroll of numerals, will soon be a scroll of die faces. Ideally, begin with Roll number, e.g. R 2:13 
* **Reroll Prompt**: Reroll how many 0-5?  - Simplify as RR? followed by 1..2..3..4..5..1..2..3..4..5 
* **Reroll Which Prompt**: Reroll which [dice] 1 of 1 (1-5)? - simplify RW? followed by 1..2..3..4..5..1..2..3..4..5 
* **Score Categories Prompt**: Score categories are:  1:ones, 2:twos, 3:threes, 4:fours, 5:fives, 6:sixes, 7:3 of a kind, 8:sm straight, 9:lg straight, 10:full house, 11:4 of a kind, 12:yahtzee, 13:chance. Score in which category? - simplify as SC? then scroll through as follows: 1  2  3  4  5  6  3K SS LS FH 4K YZ CH and keep scrolling until Button A.  Then show choices using hexadecimal code for single character selection, so 1 2 3 4 5 6 7 8 9 A B C D.
* ** Confirm Choice** State score category selected and offer Y & N Prompts.  Attempt to score if Y, else ask again. 
* ** Test Choice** Display check or X based on binary tests (is it a Full House?)
* **Score Report**: You scored 30 for sm straight. Your total is 32 with 2 of 13 hands played.  Simplify as SS = 30 ST = 32 HP 2:13 then pause and wait for button A.  


## Alternative
We could only scroll while button A was pressed, and on release store the last value.  Not sure how that helps ... 





