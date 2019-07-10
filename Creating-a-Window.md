# Creating A Window


* So , every program has a start . Usually this is creating a window . The window is everything in a program . Whenever you open Youtube on the phone , or any mobile , console , PC application , a window appears . Now you will create a window . So , to start , you have to type in this 

`#define OLC_PGE_APPLICATION`

*This imports the **OLC_PGE_APPLICATION** , which gives us the permission , to create anything that the **olcPixelGameEngine** includes .

* Make sure you downloaded the olcPixelGameEngine . Okay , the next step requires you to find the **olcConsoleGameEngine.h** file , copy it and paste it into the folder in which your **Project** is saved . Make sure the **.cpp** file is in the folder , or your program will say the **olcPixelGameEngine** file is having problems loading in . Follow my instructions to ensure you are doing the right thing . 

* After , we may proceed to include all of the items that you are willing to include .
This requires to include the **olcPixelGameEngine.h** .

After this , proceed to creating a class

`class Example : public olc::PixelGameEngine`

* Okay , what does this do ? We created a class , with the name of Example , which has a colon , which is going to link our class to the **PixelGameEngine** , therefore everything that is in the **olcPixelGameEngine** is imported into the window .

* Now we need to override to functions , those are the **OnUserCreate()** and the **OnUserUpdate** .