This is where the reset magic happens, and contains 4 main functions. 
```cpp
ID_Decoder
Pixelize_Event
Reset
Reset_Fast
```
`ID_Decoder` is used to decode the pixel id into its X and Y pixel number. 
`Pixelize_Event` takes the `ELECTRON` structure and chunks it up to per pixel information which is held in `Pixel_Info`, this function also sorts the electrons in time which is revelant for the resets. The reset functions take this object and loop over each pixel to determine when it resets.

The reset functions start off by initializing some variables and then loop over the pixels that were hit 
```cpp
// loop over each pixel that was hit
for (int i = 0; i < Pixels_Hit_Len; i++)
``` 

The time is tracked via `current_time` which is set to zero before the pixel loop above. each pixel is then integrated over the full buffer time with 
```cpp
while (current_time <= Qpix_params->Buffer_time)
{
    // setting the "time"
    current_time += Qpix_params->Sample_time;
```
and the `current_time` is indexed in steps of `Sample_time`.

For each time step the charge is integrated via 
```cpp
// main loop to add electrons to the counter
if ( current_time > pix_time && pix_dex < pix_size)
{   // this adds the electrons that are in the step
    while( current_time > pix_time )
    {
        trk_id_holder.push_back(Pix_info[i].Trk_ID[pix_dex]);
        charge += 1;
        pix_dex += 1;
        if (pix_dex >= pix_size){break; }
        pix_time = Pix_info[i].time[pix_dex];
    }
}
```
here `pix_time` is the electron time, so the condition `current_time > pix_time` checks you are still in the current time step and `pix_dex < pix_size` check you have not went over the number of electrons in the pixel. after the _if_ statement the while loop integrates the electrons that are in the step, and when `pix_time` is large enough it breaks out of both loops.


Once the time step has passed it is then checked for a reset
```cpp
if ( charge >= Qpix_params->Reset )
{
    TSLR.push_back(current_time - tslr_);
    tslr_ = current_time;

    RESET.push_back( current_time );
    charge -= Qpix_params->Reset
``` 
If the charge is enough then the value are stored in the appropriate vectors, and the reset charge is subtracted from the charge on the pixel. 


The "fast" version of this function operates in the same way. However instead of looping over the fill buffer time it instead looks a microsecond before the first and after the last electron. This greatly reduces the running time since most of the time there is not an event you are just adding the noise which is small. 
