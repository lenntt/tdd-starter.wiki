## Goal
Build a console application that echoes the reverse of what you input through the console. 

## Description
Even though it seems a silly application, ohce knows a thing or two.

1. When you start ohce, it greets you differently depending on the current time, but only in Spanish:
    - Between 20 and 6 hours, ohce will greet you saying: `¡Buenas noches < your name >!`
    - Between 6 and 12 hours, ohce will greet you saying: `¡Buenos días < your name >!`
    - Between 12 and 20 hours, ohce will greet you saying: `¡Buenas tardes < your name >!`
2. When you introduce a palindrome, ohce likes it and after reverse-echoing it, it adds `¡Bonita palabra!`
3. ohce knows when to stop, you just have to write Stop! and it'll answer `Adios <your name>` and end.
 

## Example output
This is an example of using ohce during the morning:

```bash
$ ohce Robbert
> ¡Buenos días Robbert!
$ hola
> aloh
$ otto
> otto
> ¡Bonita palabra!
$ stop
> pots
$ Stop!
> Adios Robbert
```


## Some hints
- Testing or mocking stdin/stdout using your unit test framework is (most probably) hard, can you lift the write/exit/input behaviour outside your function you are testing? (using testing doubles, is fine as well)
- How can you take control over your 'system time' inside your test?