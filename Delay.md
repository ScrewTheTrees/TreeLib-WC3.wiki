# Delay

Delay is a framework where you can queue a function to execute after a delay, and repeat it a few times if you want to.

Just like with most system in this library, you need to perform Delay.getInstance() to get the actual api instance and starting the framework.

##addDelay
**(f: Function, delaySeconds: number, repeats: number = 1)**

The function **f** being the function you want to execute, lambda is probably what you want.

**delaySeconds** is the delay before it happens, with a 0.01 precision.

**repeats** how many times to run it in total, defaults to 1 (run once)

## Example
`addDelay(() => {dostuff()}, 5, 2)` //dostuff after 5 seconds and then do it again 5 seconds after that.