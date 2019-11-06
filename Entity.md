Entity is the heart of soul of this framework, it was originally designed to be used with a custom projectile/skillshot framework but repurposed for general use.

It's used by most step logic frameworks in treelib, and you can use it for anything, as long as you do it right.

it forces you to implement a **step()** function, where the logic loop your entity need is executed.

it provides a **_timerDelay**  that you can change to increase/decrease how often it executes (minimum 0.01) and only two decimals, defaults to 0.01.

In order to clean it up from execution you need to call **remove()**, on the entity. This will also free it from anywhere that isnt your code.