# Loops Intro

## Reassign variable values

1. x = 1, y = 2
2. x = 1, y = 1
3. The 2 is "lost" when `y` gets assigned the value of `x`

| code      | x   | y         |
| --------- | --- | --------- |
| let x = 1 | 1   | undefined |
| let y = 2 | 1   | 2         |
| y = x     | 1   | 1         |
| x = y     | 1   | 1         |

4. x = 1, y = 2
5. x = 2, y = 1
6. The purpose of `z` is to remember the initial value of `y` so that
   we can safely replace `y` without losing it.

| code      | x   | y         | z         |
| --------- | --- | --------- | --------- |
| let x = 1 | 1   | undefined | undefined |
| let y = 2 | 1   | 2         | undefined |
| let z = y | 1   | 2         | 2         |
| y = x     | 1   | 1         | 2         |
| x = z     | 2   | 1         | 2         |

7. A variable is a pointer to a memory address. A value is the thing stored a
   that memory address.
8. x = 1
9. 5

## Read looping code

10. No, because it has 70% chance of heads and 30% chance of tails.
11. No, because each loop execution will randomly flip either heads or tails,
    so it is up to chance whether the loop runs once, or twice, or infinitely.
12. The loop will stop when tails is flipped.

13. No, because when `i=3`, the condition `i<3` is no longer true.
14. It will run 3 times: when `i=0,1,2`
15. -
    1. Yes: `i` is now incremented _before_ the print, so it will print `1,2,3`
    2. No, the loop will still run 3 times.
16. -

    1. Change the initial value: `let i = 1`
    2. Change the condition: `i < 2`
    3. Change the afterthought: `i += 2`

17. We would get stuck in an infinite loop printing "Loading..."
18. The intended behavior of the code is to reach "Done!", but that will never happen,
    which is why we consider the infinite loop an error in the code.
19. Add `i+=1` in the body of the loop.

20.

```js
let i = 5;
while (i > 0) {
  console.log(i);
  i--;
}
console.log("Done!");
```

21. No, because when `i=0`, the condition `i>0` is no longer true.

22. `result` is declared before the body of the loop, and we can "look out" to find it in
    the outer scope.
23. `i` starts at 1 and will stop at `n`, going up by 1 each time. The condition `i <= n`
    is used to control when the loop stops.
24. The value of `result` is multiplied by the value of `i` in each iteration of the loop.
25. `factorial(0)` returns 1 because the loop never runs: `1 <= 0` evaluates to false.
