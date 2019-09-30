Welcome to the p1-mastermind design!

https://plantuml-editor.kkeisuke.com/
![](https://plantuml-server.kkeisuke.app/svg/VLDDJyCm3BtdL-JO8Rhz0OI6u3Ya2GwSJMDDaTAaYbrD2FZlvADRawxYwEVdvsSxsHE3vx4teZD095-167slhVeMKWu6lfgD-1LJzXqxZtmCAFgOB-FcwDtW25KEDx7Sum0UcusK8G9Bvq2BYRFNZ4auwzQbKHcOiH-OaafAfi8JyY4uhFcpv5EgeXcu49zT_waji7OsPpLzQ6kdMaq75rY-7BMe40Bjs0V4E5zleY3DwoZ0CFbk9y4WiFFQ1Ke7fXiDCBuXZOQR5OFrWXORMdJq22gDq3dBeCDmoUMz36Hz4Qjp4I7a9XjOxEBQBsTZ2nLQn3CewE64L9XRR37SvYLohq4koAfYVbZohcqVgwTpawplAqH9bck4EfQkv9INh8JSxAEwzWqajzl_v9RCl3jHmccgwG6L-CDFgzpPjYisLcbh9iGAc6URZEpHgl33_m00.svg)
```
@startuml
class Mastermind{
  play()
}

class SecretPlayer{
  SecretPlayer(ProposedPlayer)
  prepare()  
  answer()
  write()
}
class ProposedPlayer{
  attempts
  propose()
  getLastProposedPlayer()
  writeAttemps()
  writeProposedCombinations()
  isWinner()
  isLooser()
}

class Combination

enum Color

class SecretCombination{
  SecretCombination() // aleatorio
  calculateResult(ProposedCombination)
  write()
}

class ProposedCombination{
  read()
  contains(Color, position)
  contains(Color)
  set(Result)
  isWinner()
}

class Result{
  deads
  damages
  write()
  isWinner()
  getDeads()
  getDamages()
}


Mastermind *--> SecretPlayer
Mastermind *--> ProposedPlayer

SecretPlayer --> ProposedPlayer

ProposedPlayer o--> ProposedCombination
SecretPlayer o--> SecretCombination

SecretCombination ..> ProposedCombination
SecretCombination ..> Result
Combination *--> Color

Combination <|-down- SecretCombination
Combination <|-down- ProposedCombination

ProposedCombination o--> Result
@enduml
```