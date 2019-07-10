# **Creating A Window**

* We have to start by defining the following

`#define OLC_PGE_APPLICATION`

* After this , we may proceed to include all of the items that you are willing to include .
This requires to include the olcPixelGameEngine.h .

After this , proceed to creating a class

`class Example : public olc::PixelGameEngine`

* Okay , what does this do ? We created a class , with the name of Example , which is going to link our class to the **PixelGameEngine** , therefore everything that is in the **olcPixelGameEngine** . Like in every program , everything happens inside a window , so we link the class to the **olcPixelGameEngine** for it to create the graphics inside the window .

* Now we need to override to functions , those are the **OnUserCreate()** and the **OnUserUpdate** .