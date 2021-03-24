There are a few "structures" used with the hope to keep the code organized. The most important are 
```cpp
    struct ELECTRON 
    {
        int  Pix_ID;
        int  time;
    };

    struct Pixel_Info 
    {
        int  X_Pix;
        int  Y_Pix;
        int ID;
        std::vector<int>  time;
        std::vector<int>  RESET;
        std::vector<int>  TSLR;
    };
```
here `ELECTRON` is the first object which holds all of the "real" electrons which are sorted via Pix_ID, this is done in `ROOTFileManager`.
`Pixel_Info' is used in `PixelResponse` where the electrons are chuncked up into individual pixels, and when the reset function is called the reset relevant parts of the struct are filled. 