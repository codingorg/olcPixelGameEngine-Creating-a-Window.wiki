# **Creating A Window**

* We have to start by defining the following

`#define OLC_PGE_APPLICATION`

*This imports the **OLC_PGE_APPLICATION** , which gives us the permission , to create anything that the **olcPixelGameEngine** includes .

* Okay , the next step requires you to find the **olcConsoleGameEngine.h** file , copy it and paste it into the folder in which your **.cpp** is saved . 

* After , we may proceed to include all of the items that you are willing to include .
This requires to include the **olcPixelGameEngine.h** .

After this , proceed to creating a class

`class Example : public olc::PixelGameEngine`

* Okay , what does this do ? We created a class , with the name of Example , which has a colon , which is going to link our class to the **PixelGameEngine** , therefore everything that is in the **olcPixelGameEngine** is imported into the window .

* Now we need to override to functions , those are the **OnUserCreate()** and the **OnUserUpdate** .