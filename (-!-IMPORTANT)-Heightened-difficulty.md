The "heightened difficulty" in this program is based upon the logic in which it looks for all the position of the opponent's marks and gives an appropriate(pre-determined) position to mark (only after it determines that there is no chance for to win in this move). This makes it somewhat less random based but also increases the chances when the logic might not be able to place at (or locate) an empty position.

The code for this logic is:
```
int cpuaix(int sym)
{
    if(sym==1&&square[1][1]=='5')
        return 4;
    else if(sym==1)
        return 6*random(2)+2*random(2);
    else if(sym==-1)
    {
        if(square[0][0]=='X'||square[0][2]=='X'||square[2][0]=='X'||square[2][2]=='X')
        {
            if(square[1][1]=='5')
                return 4;
        }
        return 6*random(2)+2*random(2);
    }
}
```
The logic is described below:
  * if CPU is playing as nought and the middle square((2,2) if seen as a matrix) is empty then place mark at (2,2)
  * if CPU is playing as nought and the middle square is not empty then place mark at these places(if empty): 
    (1,1), (1,3), (3,1), or (3,3).
  * if CPU is playing as cross:
    - if (1,1), or (1,3), or (3,1), or (3,3) is marked as cross and the (2,2) is empty then mark at (2,2).
    - else mark either (1,1), or (1,3), or (3,1), or (3,3).
Since this logic is somewhat dependent on random(all for to avoid random in the same place!), the program might go to an infinite loop, mostly if there are >3 places left.
Close (X) the program and restart if this happens.
If this problem occurs frequently(and makes you frustrated), avoid it altogether by disabling it before starting the game.

This issue might get fixed *sometime later*.