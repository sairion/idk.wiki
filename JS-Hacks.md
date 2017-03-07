bitwise hacks, etc.
-> https://gist.github.com/sairion/4c75dad962120d6a00dd70300ba9fb6d

### Get 0,1,2,3 by random

`Math.random()*4&3` -> RANDOM_NUMBER (AND) 11 의 결과로 0~0.25~0.5~1 의 구간이 {0,1,2,3} 으로 나뉘어지게됨.