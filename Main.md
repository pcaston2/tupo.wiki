#Main
This is the primary [[phase]]. It drives the [[simulator]].

[[Initialize]]

for (turn = 1 to 25)

  for (swap = 0 to 1)
  * [[Turn Start]]

  * [[Process BGEs]]

  * [[Process Cards]]

  * [[End Turn]]

  * [[Swap Fields]]

  end swap

end turn
