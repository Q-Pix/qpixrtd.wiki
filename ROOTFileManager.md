To keep it brief the majority of this file is to read and write to the ROOT file. If you are here for that you should really talk to johnny...

However if you are here for the electron production this might be insightful. There are two main function here relevant to the electron production 

```c++
Modified_Box
Get_Event
```
The `Modified_Box` is used to account for the recombination that happens at a given dE/dX, this follows a model given here https://arxiv.org/pdf/1306.1712.pdf. 

Get_Event is far more complicated since it fully handles making the electrons. 