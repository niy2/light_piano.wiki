## What is a FSM

FSM stands for finite-state machine, which is an abstract machine that can be in exactly one of a finite number of states at any given time. It's like a framework of the project.

## How did I build it

After list all stuff I need to do by order, a states diagram was formed.
All states are listed as "t" or "s", stands for whether it's transitional (run only once), or it's stable (stays for a while waiting for next command)

a. ask user to choose a model (t):arrow_down:  | .                              |.
----------------------------------|------------------------------------|------------------------
b. waiting for users' input (s)      1::arrow_down:      2::arrow_lower_right:| .                             |.
c. entering free play model (t) :arrow_down:   |d. entering learning (t):arrow_down:|.
i. run freePlay function (s)_reset->a_    |e. waiting user to pick song (s)1::arrow_down: 2::arrow_lower_right:|.
   .                         |f. start learn Ode to Joy (t):arrow_down:|g. start learn Edelweiss (t):arrow_down:
.|x. call learn Ode to joy function (s)_->a_|y. call learn Edelweiss function (s)_->a_

Print instructions only in (t) states, otherwise they will keep on showing up.

