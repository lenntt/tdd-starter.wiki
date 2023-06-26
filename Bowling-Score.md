Write a program to score a game of Ten-Pin Bowling.

Input: list of numbers, each number representing a throw (ball) in a bowling game
Output: integer total game score

The scoring rules:

Each game, or "line" of bowling, includes ten "frames" (turns) for the bowler.
In each frame, the bowler gets up to two tries to knock down all ten pins.

If the first ball in a frame knocks down all ten pins, this is called a "strike". The frame is over. The score for the frame is ten plus the total of the pins knocked down in the next two balls.

If the second ball in a frame knocks down all ten pins,  this is called a "spare". The frame is over. The score for the frame is ten plus the number of pins knocked down in the next ball.

If, after both balls, there is still at least one of the ten pins standing the score for that frame is simply the total number of pins knocked down in those two balls.

If you get a spare in the last (10th) frame you get one more bonus ball.
If you get a strike in the last (10th)  frame you get two more bonus balls.

These bonus throws are taken as part of the same turn.  If a bonus ball knocks down all the pins, the process does not repeat. The bonus balls are only used to calculate the score of the final frame.

The game score is the total of all frame scores.


## Extra 

Feel free to experiment with this: https://www.bowlinggenius.com/ 

Examples
```
score([0,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0]) -> 0
score([1,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0, 0,0]) -> 1
(hint: keep this one for last ;))
score([10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10]) -> 300
```

## Extended exercise: real SUT

URL SUT:  https://tdd-bowling-alcckkju2q-ez.a.run.app/

(this URL only tends to be UP during trainings - it is a running instance of: https://github.com/xebiaquality/tdd-bowling)

One request returns a full game, but in chunks using [Server sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events). The chunks are sent with a small delay of a few hundred ms, every chunk represents the throw of a ball.

The exercise is to implement a program that prints the live score (including intermediate score while the game has not ended) to the console. Incomplete frames can be scored as if the remaining throws were 0.

A response may look like:
```
data: {"state":"next","pins":9}

data: {"state":"next","pins":0}

data: {"state":"next","pins":1}

data: {"state":"next","pins":0}

data: {"state":"next","pins":6}

data: {"state":"next","pins":3}

data: {"state":"next","pins":0}

data: {"state":"next","pins":10}

data: {"state":"next","pins":6}

data: {"state":"next","pins":3}

data: {"state":"next","pins":0}

data: {"state":"next","pins":10}

data: {"state":"next","pins":0}

data: {"state":"next","pins":6}

data: {"state":"next","pins":8}

data: {"state":"next","pins":2}

data: {"state":"next","pins":6}

data: {"state":"next","pins":1}

data: {"state":"next","pins":3}

data: {"state":"end","pins":6}
```

A way of thinking about mock, boundaries and Testability (Controllabillity, Observability) 

![image](https://github.com/lenntt/tdd-starter/assets/9061205/8c604b67-d70b-427c-97f9-f625e928a73f)
