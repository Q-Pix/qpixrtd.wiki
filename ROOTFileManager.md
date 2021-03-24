To keep it brief the majority of this file is to read and write to the ROOT file. If you are here for that you should really talk to johnny...

However if you are here for the electron production this might be insightful. There are two main function here relevant to the electron production 

```c++
Modified_Box
Get_Event
```
The `Modified_Box` is used to account for the recombination that happens at a given dE/dX, this follows a model given here https://arxiv.org/pdf/1306.1712.pdf. 

`Get_Event` is far more complicated since it fully handles making the electrons. However, the code is straight forward and well commented, so id suggest looking at the source code for the details. Globally the function gets the pre and post G4 step points and produces N evenly spaced electrons (where the N is decided by the hit energy and W value). Such electrons are then diffused according to their drift time. All of this is dependent on electric field which is assumed to be 500V/cm. 