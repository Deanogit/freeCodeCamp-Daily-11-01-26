## Golf Score Evaluator

A Simple scoring utility that translates a golfer's performance (strokes vs par) into traditional golf terminology.

### The Scoring Logic

The function evaluates the relationship between Par (expected number of strokes) and Strokes (the actual number taken). I uses a sequence of conditional checks to categorize the performance.

    1. The Ace: The "Hole in One!" check is prioritized first, as it overrides all other score relations.

    2. Relative Performance: The remaining logic calculates the difference between strokes and par:

        - Under Par: Eagle (-2) and Birdie (-1).
        - Par (0).
        - Over Par: Bogey (+1) and Double Bogey(+2).

### Implementation

```JavaScript

function golfScore(par, strokes) {
  // Special case: Hole in one always wins
  if (strokes === 1) return 'Hole in one!';

  // Calculate the difference
  const score = strokes - par;

  if (score === -2) return 'Eagle';
  if (score === -1) return 'Birdie';
  if (score === 0)  return 'Par';
  if (score === 1)  return 'Bogey';
  if (score === 2)  return 'Double bogey';

}
```

### What I Learned

1. Conditional Priority
   I learned that certain conditions must come first. Since "Hole in one" can technically occur on a Par 5, Par 4 or a Par 3, checking for `strokes === 1` first is faster.

2. Relative Comparison
   I practiced using the difference between two variables to determine a category. This is a common pattern in gaming and data analysis where the absolute numbers matter less than the "gap" between the actual and the target.

3. Clean Code with Early Returns
   By returning a string immediately inside each `if` block, I avoided needing complex `else if` chains or nested logic. This makes the function's "exit points" very clear and easy to debug.
