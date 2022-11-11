# Testing the code

Upon running the main class, I am greeted by the first output:

![image](https://user-images.githubusercontent.com/114222358/201329485-b2c665a1-3d31-4ae3-aafe-6eebdb4f6257.png)

I filled in the spots so put down The Chapeltown Rag as the song name and then Slipknot as the artist. On the annotations of Main I mentioned how the InputReader class was able to stop users from putting in letters when the program was asking for an integer. I can show that now by putting in letters

![image](https://user-images.githubusercontent.com/114222358/201329776-91b5e2c8-1769-4b33-8883-2782bc91aeb1.png)

As you can see, the terminal came out with an output stating that what they entered was not valid and looped the input again. This will loop again and again until the user puts in an integer

![image](https://user-images.githubusercontent.com/114222358/201329928-41fc9d35-9aa9-4584-a5e6-50b99cec3ff7.png)

Of course when the user does the right thing and puts an integer down, the program will continue as normal.

![image](https://user-images.githubusercontent.com/114222358/201330237-513caed6-0a9a-47df-9aa0-af4a659a23ef.png)

The program is able to count the number of songs in the playlist by using the "sizeOfMiXtape" method pulled from the MiXtape class. The program then lists everything down in the playlist as is expected.

Next is the program asking the user if they want to delete anything from the playlist. First off I want to test if it will delete an song off the playlist. I decide I want to remove Everlong by Foo Fighters off the playlist so I shall do that by entering 4 into the terminal. This again uses InputReader which will loop if the user puts in the wrong data type. I have already tested this however so there's no need to do it again. I type in 4 and it deletes Everlong as seen below

![image](https://user-images.githubusercontent.com/114222358/201331445-a8422671-fc62-4bd7-a765-e96881a1f6dc.png)

The other option was to skip the step by entering in another number. So by doing so, the program will not delete anything

![image](https://user-images.githubusercontent.com/114222358/201331628-b3ceda9b-88d2-4f29-b3d1-6d49878bc594.png)

The program even lets me know I've skipped it as well as seen by "Deletion skipped!"

Next up is for the program to display songs over a selected amount of plays. The program will ask the user to input an integer again. When they do, the program will filter all of the songs that are equal to or greater than the amount they entered. So for this test I shall put in 50. There are 6 songs that have a playcount over 50 so I am expecting 6 songs to show up here. Lets have a check:

![image](https://user-images.githubusercontent.com/114222358/201332234-7e910b60-72b3-4d84-a550-5c8badeb5232.png)

Success! Only six songs have displayed in the output. 

After this, the program ends, giving the user a farewell message.

# Evaluation

To recap what this program did over the course of the test it:

-Was able to accept a user input to the name of a music track, name of an artist and the number of plays
-It was able to list and print out the playlist
-It was able to delete a song based on user input
-It was able to display a number of songs over a number of plays as specified by the user.

As it was able to do all of this, this means that the program was able to meet the specifications of the CW1 assignment

**What could be improved?**

One of the things I wish I could've done in time was build a functioning menu. If you take a look at past versions of the program, you could see that I did attempt to do a menu.

As an FYI. You may have noticed that I deleted a past version of the folder. The reason for this was due to an error with VSC I had when I was trying to push a commit from another device I was working on this program from. Thankfully Github didn't erase this entirely and the folder and its contents are still able to be viewed!

When I was making the menu, I quickly noticed that the IF statements were not working for some bizarre reason. Originally the menu looked a bit like this: 
![image](https://user-images.githubusercontent.com/114222358/201333501-91a7967d-11f9-424d-b41c-974015d7fe42.png)

So the user had the choice to enter in a number and the program would take them to that option. However when I was testing out the other options I noticed that it kept going to option 1 straight away and then instead of ending the program, it would continue to the next method in order they appeared in the code.

I attempted to change the data type to a String instead of a Integer however that made no difference. I thought it might've been something silly such as indentations however nothing I tried work so in the end I had to cut my losses and give up on making the menu.

It was only until I gave feedback on what I did, I learnt that I could've instead made the menu into a loop and instead of using IF statements I could've used Switch statements. I unfortunately had no time to implement these when I learned of this however it was a valuable learning experience and I'll make sure I shall implement Switches and For loops into future projects



