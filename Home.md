## Welcome to the Q_PIX_RTD wiki!

Here lets quickly walk through the `EXAMPLE` and point to where relevant code lives.

After the includes and clocking (so we know how long it takes) we get into the actual RTD setups. The first thing is to set up the random generator, with a given seed, then generate the noise vector. The noise vector is used so we can call the generator less. 

```cpp
// changing the seed for the random numbergenerator and generating the noise vector 
constexpr std::uint64_t Seed = 777;
Qpix::Random_Set_Seed(Seed);
std::vector<double> Gaussian_Noise = Qpix::Make_Gaussian_Noise(0, (int) 1e7);
```

Te next step is to set up the input and output files. These can be hard coded but then need to be recompiled when they are changed. The implementation below has them as command line arguments e.g. `./EXAMPLE IN_FILE.ROOT OUT_FILE.ROOT`. 
```cpp
// In and out files
std::string file_in = argv[1];
std::string file_out = argv[2];
```

Now we move on to setting up the "Qpix Paramaters", this includes the diffusion, velocity, dead time, charge loss etc. See `Structures.h` for more. 
```cpp
// Qpix paramaters 
Qpix::Qpix_Paramaters * Qpix_params = new Qpix::Qpix_Paramaters();
set_Qpix_Paramaters(Qpix_params);
print_Qpix_Paramaters(Qpix_params);
```

Now we set up the files. For redundancy the input file is completely copied into the output file, this is done so the raw G4 files never become corrupted (at least that is the goal). After the file is copied the "meta data" is added, which is just the Qpix Paramaters we just set up. Then the number of events in the file is determined and we can now move on to reading the file. 
```cpp
// root file manager
int number_entries = -1;
Qpix::ROOTFileManager rfm = Qpix::ROOTFileManager(file_in, file_out);
rfm.AddMetadata(Qpix_params);  // add parameters to metadata
number_entries = rfm.NumberEntries();
rfm.EventReset();
```


Now we loop over the events!

The first thing is to define the vector of ELECTRON and produce the "real" electrons with `Get_Event` (see ROOTFileManager for more details).
```cpp
std::vector<Qpix::ELECTRON> hit_e;
// turn the Geant4 hits into electrons
rfm.Get_Event( evt, Qpix_params, hit_e);
```

Now with the "real" electrons made we start the `Pixel_Functions` class, the vector of `Pixel_Info`, and then run `Pixelize_Event` which groups the electrons by pixel (see PixelResponse for more details).
```cpp
Qpix::Pixel_Functions PixFunc = Qpix::Pixel_Functions();
std::vector<Qpix::Pixel_Info> Pixel;
// Pixelize the electrons 
PixFunc.Pixelize_Event( hit_e, Pixel );
```

Now with the electrons grouped by pixel the reset function is called (see PixelResponse for more details).
```cpp
// the reset function
PixFunc.Reset(Qpix_params, Gaussian_Noise, Pixel);
```

After each event the pixel info is stored into the root tree, the event is cleared and we go back around!
```cpp
rfm.AddEvent( Pixel );
rfm.EventFill();
rfm.EventReset();
```

Once the events have been looped over the new root file is saved.
```cpp
// save and close
rfm.Save();
```