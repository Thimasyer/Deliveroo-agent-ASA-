# Building the BDI architecture

## Agent Control Loop Version 7

1.
2.  B := B0;
3.  I := I0;
4.  while true do
5.      get next percept p;
6.      B := brf(B, p);
7.      D := options(B, I);
8.      I := filter(B, D, I);
9.      π := plan(B, I);
10.     while not (empty(π)
                or succeeded(I, B)
                or impossible(I, B)) do
11.         α := hd(π);
12.         execute(α);
13.         π := tail(π);
14.         get next percept p;
15.         B := brf(B, p);
16.         if reconsider(I, B) then
17.             D := options(B, I);
18.             I := filter(B, D, I);
19.         end-if
20.         if not sound(π, I, B) then
21.             π := plan(B, I)
22.         end-if
23.     end-while
24. end-while


## Function architecture

### 