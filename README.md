# comp 163 assignment 5


Why you chose each loop type for each challenge
I used a while loop for the Collatz sequence because the number keeps changing and we don’t know in advance how many steps it will take to reach 1. A for loop was best for the prime check and the multiplication table since we needed to go through a fixed range of numbers. Each loop type matches the nature of the problem: while for unknown repetition, for for known ranges.

The Collatz solution takes a starting number, applies the rules (odd → 3n+1, even → n/2), and repeats until reaching 1 while counting the steps and saving the sequence. The prime check tests divisibility by numbers up to the input, stopping at the first divisor found. Finally, the multiplication table prints a formatted grid using nested for loops that multiply row and column values.



Used some AI from chatgpt to help with logic errors in deciding if the number is prime. Also used chatgpt help with multiplication table in fiding logic errors.