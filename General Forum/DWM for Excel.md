---
id: forumpost1023623
title: "DWM for Excel"
date: 2010-02-24 10:39
author: Walter
url: http://markforster.squarespace.com/forum/post/1023623
---

# DWM for Excel

**Author:** Walter
**Created:** 2010-02-24 10:39
**Last Activity:** 2010-03-18 19:36

---

## Original Post

*2010-02-24 10:39*

Hi,  
  
For people who like Excel, as with AF, I prepared an Excel file with some vba scripting.  
It's very simple to use.  
  
Features:  
  
- There are 3 worksheets: Open Tasks, Closed Tasks and Expired Tasks.   
- Tasks that are about to expire (last day) are displayed in red.  
- Expiration dates are grouped with automatic separation lines.  
- Tasks are automatically moved to "Expired Tasks" when needed.  
- There's a "category" column. It can be used, for example, for contexts. Tasks can then be filtered by this value. This is the part that requires a little more testing.  
  
There are 4 shortcuts:  
  
CTRL-Shift-N: Positions the cursor on an empty line at the end of the list. The cursor can also be positioned manually. After entering the description, the dates are automatically set and the list is re-sorted.  
  
CTRL-Shift-C: Marks a task as done (moves it to "Closed Tasks"). The closing date is saved in an additional column.  
  
CTRL-Shift-R: Reenters a task. It works different depending on which worksheet is active.   
  - When in "Open Tasks", its expiration will be modified to today+7.   
  - When in "Closed Tasks", the item will be returned to "Open Tasks".  
  - When in "Expired Tasks" the item will also be reactivated, but its date will be set to today+one month.  
  
CTRL-Shift-S: Resorts the list (usually there's no need for this, it's done automatically)  
  
This is how it looks:  
[http://i153.photobucket.com/albums/s238/walrez/Misc/DWM.jpg](http://i153.photobucket.com/albums/s238/walrez/Misc/DWM.jpg)  
  
... and this is the download link:  
[http://www.4shared.com/file/228708616/a79d311d/DWM.html](http://www.4shared.com/file/228708616/a79d311d/DWM.html)  
  
Be aware that It's beta-ish, though it seems to work ok.  
  
Walter

---

## Reply by vegheadjones

*2010-02-24 14:49*

Hi Walter,  
  
Your spreadsheet is very elegant. I've been happily doing DWM in Excel as well, my sheets are much uglier than yours, but works for me. Here are a few things I've been doing, in case you or anyone else are interested.  
  
I have a column for link which goes to either the filename or url of what the task relates to. I made a macro that inserts it automatically.  
  
I have start and stop times that I use to both track my progress and note where I left off on the list. I made a macro that inserts current time and then pastes it as a value so it does not keep updating.  
  
I have another column for "days left", today's date - the expire date. It's more meaningful to me than some far away date.   
  
And  when I resechdule a task I do not delete the previous iteration but rather mark it as complete-- this way I keep track on my progress with said task.  
  
And (now you see what I mean when I say mine sheet is ugly) I have another column for Current Initative, which I use when needed.

---

## Reply by moises

*2010-02-24 15:49*

I am almost ready to abandon paper. Thus far, it's a toss-up between Excel and Outlook (2003). This, Walter, is pushing me closer to Excel, since I've had .pst file problems in the past. This looks quite nice. Thanks, from someone who doesn't know VBA.

---

## Reply by moises

*2010-02-24 17:03*

Walter,  
  
I like this a lot.  
  
Suggestions:  
  
A. Important  
  
CTRL-Shift-R  
-When in "Open Tasks"  
  
I would like to see a copy of the reentered task moved to the "Closed Tasks" sheet. It helps remind me that I've already done that task, and the date that I last did it. Sometimes, I will do the same task a number of times each day. And I would like a record of it.  
  
B. Important  
  
I use Excel 2003. When I do CTRL-F for Find. The results of searches in the Description field on the Open Tasks worksheet are inconsistent. I will find some strings and others I will not find. I cannot yet determine what differentiates the cases where it works from those where it does not work. But, obviously, losing the search capability would be a very bad thing.  
  
  
C. Trivial  
Is there any way you can give me the option of using the barbaric date format: m/d?  
  
Thanks.

---

## Reply by Walter

*2010-02-25 13:28*

Hi,  
I'm working on some of the changes. I'll let you know.  
Thanks,  
Walter

---

## Reply by moises

*2010-02-25 17:40*

Walter,  
  
Thanks. Yesterday I migrated from paper to your Excel version. I am enjoying it. There's no going back to paper for me. I put your file in my xlstart folder so it opens up each morning when I open Excel.  
  
It almost makes me want to learn vba. But, since I don't know any programming at all, there's probably better things I could be doing.  
  
I had a great deal of trepidation about leaving paper, though prior to AF I was always electronic. I used to do DIT in Excel as well.   
  
What I have found is that none of my concerns about leaving paper have materialized. There have been a lot of upsides going from paper to Excel and, so far, no downsides at all.  
  
Here are some upsides:  
  
*completed tasks no longer clutter the open tasks list, leading to  
*fewer lines to scan  
*my physical desktop used to have 2 large spiral-bound notebooks (I was in transition from one book to another), now that they're gone there is a huge amount of extra workspace, while having the open Excel file doesn't clutter my computer screen at all  
*automagical dating and sorting  
*no need to keep rewriting recurrent tasks  
*no need to scan empty, or mostly empty, pages

---

## Reply by vegheadjones

*2010-02-25 18:15*

Hi Moises,  
  
I don't know any vba either but FYI Excel has a macro recorder that will record your mouse clicks/keyboarding and make a macro out of it. It's how I have done all my macros which have worked well for me thus far. If you are using Excel 07 the recorder is on the "developer" ribbon.

---

## Reply by moises

*2010-02-26 21:40*

Hi veghead,  
  
I am quite comfortable with the macro recorder, but, the stuff that Walter's doing appears goes way beyond anything I know how to do with the macro recorder. I actually viewed some Microsoft stuff on VBA, which looks quite intriguing. And, perhaps, I wouldn't actually have to learn that much VBA, since all I would really need to do would be to modify Walter's code.

---

## Reply by sabre23t

*2010-02-27 9:48*

<< perhaps, I wouldn't actually have to learn that much VBA, since all I would really need to do would be to modify Walter's code >>  
That's how I learn all my new languages. Get working source code nearest to what I want done. Then incrementally modify it to what I want it to do. Along the way learning just enough of the new language syntax to do my modifications. ;-)

---

## Reply by Walter

*2010-02-27 16:25*

Hi, moises  
Here's an updated version:  
[http://www.4shared.com/file/230942205/7ff49017/DWM.html](http://www.4shared.com/file/230942205/7ff49017/DWM.html)  
  
It adds a row to "Closed Tasks" even when you are re-entering.  
  
To change the date format, you'll have to edit one line of vba code.  
On Excel, press ALT-F11. This will take you to the vba editor. It'll look like this:  
  
[http://i153.photobucket.com/albums/s238/walrez/Misc/DWMvba-1.jpg](http://i153.photobucket.com/albums/s238/walrez/Misc/DWMvba-1.jpg)  
  
On the left side of the screen, you'll see a tree, similar to Windows Explorer's. Double click on DWM (marked with a red arrow). You'll see the code on the right side. A second arrow points to the line you have to change, from "dd/mm" to "mm/dd".  
Close the vba editor, save the file, and you're done.  
  
Welcome to the world of vba ;-)  
  
My code in this case is a little "dirty", but there's a fair amount of remarks to understand what's going on.  
  
If I have to post newer versions of the file, you'll have to make this change again, so I'd save the instructions.  
  
Walter

---

## Reply by Walter

*2010-02-27 16:26*

I forgot. There's a new shortcut. CTRL-Shift-D: Deletes the current task.

---

## Reply by moises

*2010-02-27 20:33*

Walter,  
  
You are awesome! Thanks. I will install this when I get to work Monday morning.

---

## Reply by moises

*2010-03-2 14:48*

This new version is a joy to work with. I much prefer this to using paper.   
  
The only remaining issue is that the search function is not consistent. I think your code puts an asterisk in the search function. Even when I type in a new string, the search does not work consistently.  
  
Regardless of this search issue, I am sticking with DWM in Excel. Thanks again, Walter.

---

## Reply by moises

*2010-03-2 15:05*

I found out what the problem is with search. It only succeeds if I search for all of the characters in the cell. If I search for only part of the string, it will not find it.  
  
For example, if the cell has the followiing: "read Mark Forster blog", and I search "Mark", nothing will be found. Likewise, if I search "Forster" or "blog", nothing will be found. If I search for the entire contents of the cell, "read Mark Forster blog" then it will be found.  
  
And this is happening in all Excel files.  
  
Is the script doing this? My memory was that in the past, in Excel, I could do a find and replace, for example, replacing "blog" with "post" and Excel would successfully change "read Mark Forster blog" to "read Mark Forster post". Now, Excel cannot do that.

---

## Reply by Walter

*2010-03-2 15:54*

Hi Moises,  
  
In the search window, there's and "Options" button.  
If you press it, you'll see a checkbox "Match entire cell contents", which is marked by default.  
Unmarking it should solve your problem.  
Please let me know.  
  
Walter

---

## Reply by moises

*2010-03-2 17:25*

Hi Walter,  
  
Yes. That fixed it. I think your script is marking the checkbox and entering the asterisk.  
  
No matter. Everything works like a charm now.  
  
I know Mark won't accept donations. Do you?  
  
Thanks,  
  
moises

---

## Reply by Walter

*2010-03-2 19:24*

:-)  
  
I'm happy that it works for you.  
I'll check the checkbox and *.  
  
Walter

---

## Reply by Walter

*2010-03-4 17:07*

Hi Moses,  
  
Here's the fix.  
[http://rapidshare.com/files/358902785/DWM.xls](http://rapidshare.com/files/358902785/DWM.xls)  
  
Don't forget to backup your current file before updating.  
  
Regards,  
Walter

---

## Reply by Cilla

*2010-03-4 22:18*

Walter,   
  
This excel DWM is really great, I have tried all the paper versions of AF and DWM, but couldn't keep up with them. But with the excel, I find that it is a joy to work in it, and I can stay on track.   
  
Thanks so much!  
  
Cilla

---

## Reply by moises

*2010-03-5 15:13*

Walter,  
  
I am glad to see that I am not the only one appreciating your powerful creation.  
  
I know that once people start an implementation, they are reluctant to switch platforms. But, I would much rather be using your application than Outlook. Yours has the advantage of being faster for filtering and sorting. Furthermore, if there ever is the need to renumber (i.e., redate) the items, it can be done in a few seconds with a global "find and replace" in Excel.  
  
I know some people are just using regular Excel. But your application makes it so much easier by: automatically creating the week and month expiration dates, automatically changing the color of items that are going to expire in the next day, automatically creating a separation between days of expiration, automatically moving expired items off the list, and automatically documenting all completed items.  
  
It's great. Thanks.

---

## Reply by Chris Cooper

*2010-03-6 10:17*

This is terrific, Walter - thanks.   
  
Is there any way of preventing the annoying warning that the file contains macros, which appears every time I open it?  
  
Chris

---

## Reply by Mike

*2010-03-6 12:00*

Yeah, you can.  It is somewhere in the preferences.  You can set security to allow macros without warning.  But be careful, that could get you in trouble with someone who produces a spreadsheet who is not as trustworthy as Walter.  ;-)

---

## Reply by Chris Cooperocation

*2010-03-6 15:56*

I've just discovered the solution to my problem - at least where Windows 7 Starter, running on my mini-laptop, is concerned. Seems that in Excel Options you define a folder as a Trusted Location; anything opened from there doesn't get the macro warning.   
  
I just found this while sitting in my library's coffee shop. When I get home, I'll find out what the equivalent is on Win XP.  
  
Chris

---

## Reply by Walter

*2010-03-6 16:31*

I'm really glad that it's useful for some of you.  
  
Right from AF1 Excel works very good with Mark's methods.  
  
I'm open to hear (small:-) suggestions.

---

## Reply by moises

*2010-03-7 12:06*

I've never programmed before. Now, thanks to Walter, I have.   
  
I didn't want to ask Walter to do this, since I made a tweak that runs contrary to the rules. And Walter had to jump through a few hoops to make his application follow the rules. Programming my tweak made the script much simpler.  
  
At work I almost never work weekends. So, I don't want DWM to create weekend expiration dates. I changed Walter's app so that the expiration date is 28 days from the date of creation of a new task.  
  
This took me about 2 hours of searching on the web and fiddling around. I now realize that it would have taken Walter about 30 seconds. But that's fine. Walter has convinced me that it really is worth learning some VBA. Thanks, again.  
  
(I have not tested my changes very much. I am assuming that I have not created too many bugs. ;) )

---

## Reply by moises

*2010-03-7 12:19*

Something that I've noticed using Walter's app is that there really is some truth to Mcluhan's apothegm "The medium is the message."  
  
DWM in Excel is a totally different animal than on paper, even though the rules are the same. Digitally, it flows much, much faster, so the entire experience is transformed.   
  
And, yes, I agree with Walter that all of Mark's systems work well with Excel. Until the AFs came along, I was doing DIT in Excel.

---

## Reply by Walter

*2010-03-7 17:40*

Hi moises,  
  
Indeed, I programmed the date calculation exactly as specified in the instructions (same day number, one month after today).  
Glad to hear that you're getting to know vba.  
  
There's something I forgot to tell:  
  
The "Created" column contains not only the creation date, but also the time (including seconds). It's not displayed, but if you position the cursor on a cell you'll see it's value on the formula bar.  
  
The purpose of this value is to act as a "key", a unique identification for each task.  
Then, when you reenter a task, even if you alter the text, this value is kept.  
  
In the "Closed Tasks" worksheet, you can then sort by this column, and see how you worked on every task over the time.  
  
I hope I was clear enough :-)  
  
Walter

---

## Reply by vikram

*2010-03-8 9:54*

Hi Walter,  
Many thanks for the Excel solution.  
I was using a todo-list software, and was creating folders in it for each date - but that was messy.  
  
The flat look is clean, and best of all - its simple and super fast  
  
Many thanks  
Vikram

---

## Reply by moises

*2010-03-8 16:08*

Walter,  
  
Thanks for telling us about this. Now I have another project. I am going to figure out how to format the "Closed" column on the "Closed" tab so I can see the date and time completed.

---

## Reply by vegheadjones

*2010-03-8 16:11*

Hi Walter,  
  
I am trying out your spreadsheet today-- I have been sing Excel for DWM since the beginning but because I don't know vba, my sheet became to large in memory and ugly. Yours is great!  
  
I have one request-- I added a column for links since one of the advantages to an electronic version is jhaving the ability to link to files and webpages, but when your sheet sorts it does not sort my column. Any way to fix that?

---

## Reply by moises

*2010-03-8 16:19*

veghead,  
  
I am glad to see you joining the fun!  
I often enter data in column E and it always sorts.   
Generally, I have been putting my links in the Category column. But that shouldn't make a difference. I use Excel 2003. What version are you using?

---

## Reply by vegheadjones

*2010-03-8 16:24*

Excel 2007. I have column e as the Created column, right?

---

## Reply by vegheadjones

*2010-03-8 16:25*

Ah sorry, I added a new column after expires that calculates the days left--I like seeing whole numbers instead of dates so my column e is now your column f :)

---

## Reply by moises

*2010-03-8 18:14*

veghead,  
  
You are right. Walter's app only brings the date from E over, not F. Unfortunately, my "VBA for Dummies" book doesn't arrive for 2 more days. Sorry.  :(

---

## Reply by Walter

*2010-03-8 19:23*

Hi!  
  
What you are trying to do is actually simple.  
The procedure that sort tasks is called... mh... SortTasks.  
  
Look for this statement:   
  
  ' Sort tasks by expiration date + creation date  
  objWS.Range("A1:E" & lngLastRow).Sort _  
        Key1:=Range(strExpirationColumnLetter & "2"), Order1:=xlAscending, _  
        Key2:=Range(strCreationColumnLetter & "2"), Order2:=xlAscending, _  
        Header:=xlYes, OrderCustom:=1, MatchCase:=False, Orientation:=xlTopToBottom  
  
You then replace  
  
  objWS.Range("A1:E" & lngLastRow).Sort  
  
with  
  
  objWS.Range("A1:F" & lngLastRow).Sort  
  
Actually, you could specify Z or whatever letter you want, and it'll work as well.  
  
I can do it myself if you wish, but I see that our code is getting dangerously branched ;-)

---

## Reply by moises

*2010-03-9 12:59*

I am finding that DWM with Walter's app is really a different animal than DWM with paper. With the latter, I had to use two large books (because I was at the end of one book and the start of a new one). It was bulky and clumsy. Walter's app makes it lightning-fast. It was too easy to change focus with paper, and not write it down first, because that would have involved endless page turning. With Walter's app, there's no excuse for not writing it down first. Everything is accessible with the keyboard shortcuts. I can search for anything or add anything new almost instantaneously.  
  
By the way. Thanks for the code. I expanded the sortable columns.

---

## Reply by Walter

*2010-03-9 13:19*

Should we unify our code somehow?  
  
If any of us makes an improvement it could be difficult to integrate, otherwise.

---

## Reply by Seraphim

*2010-03-9 20:57*

This is not Excel-related, but I am also finding that my electronic version of DWM is much faster and nimbler than the paper-based version.  I am doing it in Outlook 2007, with a macro or two to help expedite resetting the due dates to Today+7 or Today+1M as needed.  I really like it.  
  
I didn't have this experience with the AF variants.  Paper was better for those.    
  
Maybe it's working now, because pre-AF I was always prone to tweaking the system.  Now I just couldn't care less about tweaking the system -- I am so happy it just *works* so well.

---

## Reply by moises

*2010-03-9 22:09*

Walter,  
  
It sounds like a good idea. How many columns do people need to have sort?

---

## Reply by moises

*2010-03-12 13:40*

Walter,  
  
Another request:  
  
Currently, if I try to print the Open Tasks tab, all the blank lines are counted as active. I have to manually set the pages to print. Could you get it to print only the pages with nonblank lines?

---

## Reply by Walter

*2010-03-14 11:55*

Hi moises,  
  
Are you talking about setting the print area?  
  
What do you mean by blank lines? At the end of the list?  
  
Walter

---

## Reply by moises

*2010-03-14 14:41*

Hi Walter,  
  
Yes, I was talking about setting the print area. I would want it to keep going down column A until it reaches a blank cell. The bottom of the print area would be the bottommost nonblank cell. The rightmost end of the print area would be column F? Do others use more than 2 extra columns?

---

## Reply by Walter

*2010-03-14 19:31*

Hi,  
  
Doesn't CTRL-A do what you need? Then, on the print dialog you can mark "Selection".

---

## Reply by moises

*2010-03-14 21:32*

Yes! That will work.   
  
I was accustomed to just hitting Print, and I was getting 70 page print jobs. I'll just develop a new habit.

---

## Reply by JD

*2010-03-15 1:41*

<<easy to change focus with paper, and not write it down first, because that would have involved endless page turning.>>  
  
Moises: as you no doubt know, writing down a task involves having 2 pages in focus - the month (for new tasks) and the week (for re-entered or recurring tasks). Why do you say it involves endless page turning?  
  
Sorry if I changed the focus of this thread a little, just wondering...

---

## Reply by Walter

*2010-03-15 9:52*

Hi,  
  
I've uploaded a new version with a nice new feature.  
  
I'm still testing it, but it seems to work fine. Anyway, you should back up your original one in a safe place, then copy the tasks to the new file.  
  
[http://rapidshare.com/files/363577929/DWM.xls](http://rapidshare.com/files/363577929/DWM.xls)  
  
moises: I added the shortcut CTRL-Shift-P for printing the whole list.  
  
There's a new shortcut: CTRL-Shift-W, where "W" is for "work on task".  
  
It will display a stopwatch, and when you complete the task, it will include the invested time in the "Closed Tasks" list.   
  
If you reenter tasks, you will be able to sum the total invested time between sessions.  
  
Please let me know if you find any problems (it's a beta!)  
  
Walter

---

## Reply by moises

*2010-03-15 15:53*

Walter,  
  
This looks amazing! But I get "runtime error (9): subscript out of range" when I work on task and then try to complete or reenter it.  
  
JD wrote: "Why do you say it involves endless page turning?"  
  
Thanks for the question!   
My office environment can sometimes be rather fast-paced. So, I like to have in front of me the task that I am currently working on. When I get interrupted I sometimes lose track of what it is I am doing. I also need to have ready access to today plus 7 days and today plus 1 month, so that as I think of stuff still to be done, I can enter it. Furthermore, since I review my lists so frequently, I know that there is a task that I want to do next that is behind the one I just finished. So, with paper, I spent a lot of time flipping through the pages.   
  
If I was spending long periods of time on each item, I might have a different experience altogether. But I am often switching from one thing to another rather rapidly. I found that Excel works quite well for this.

---

## Reply by JD

*2010-03-16 0:29*

Walter: any chance you could host your file elsewhere? My ISP uses a proxy server, which rapidshare does not seem to like.  
  
Moises: I see your point of view entirely and thanks for your detailed response. Those were some of the reasons I liked electronic myself. I suspect however, that my environment is not as rapidfire as yours, at least not on most days. I have the one week and one month flagged out so entries are manageable that way..   
  
At the moment, if I really need to work on something urgent, I enter it at the one month mark, even if it repeats itself elsewhere. I jump from my current task, after re-entering if necessary, to the urgent task at the one month mark. After the "immediacy" is over, I re-commence at the beginning. I cross off the repetitive task if I come across it. Sometimes, urgencies force me to stay on the one month page as tasks come in rapidfire and are entered at the end of the list.

---

## Reply by moises

*2010-03-16 1:04*

Walter,  
  
It seems to work fine at home with Vista. At work I have XP. I'll try to download it again at work tomorrow, just to confirm.

---

## Reply by JD

*2010-03-16 5:32*

Walter: Got a work around for the download, please ignore my earlier request (if you haven't already :)  ). And thank you for very generously sharing your work here.

---

## Reply by JD

*2010-03-16 5:48*

<< "runtime error (9): subscript out of range" >>  
  
Moises: I am not sure if you are still getting this error... I ran the de-bugger when I got the same error and it appeared to come on if you changed the name of the file to something other than the original "DWM". The error disappeared when I changed it back to the original.  
  
I suppose you could change the code to reflect your new file name, but I'm not a code expert, so did the above instead. Hope that helps in some way.

---

## Reply by Walter

*2010-03-16 12:27*

Hi!  
  
JD is right. The file name is important, because if you have more than one Excel file open, it needs to know where to go back when you press "Complete".  
  
Frankly, I programmed this feature just for fun (since I'm not so much into statistics), but I find myself using it more and more. I'm amazed to find out how much time I invest in things that seemed to go on only for a couple of minutes.  
  
Hope you enjoy it,  
Walter

---

## Reply by moises

*2010-03-16 19:58*

JD and Walter,  
  
That was the problem! Thanks for the solution.  
  
moises

---

## Reply by moises

*2010-03-17 12:42*

Everything works well, except sometimes, when I switch applications, I get runtime error 1004: "Method 'OnTime' of object '_Applicaton' failed"  
  
The script stops at "Stop the time, and hide the window"  
  
I am still using it despite the bugs.

---

## Reply by Walter

*2010-03-17 14:41*

Hi,  
  
This version should fix the problem you mention:  
  
[http://rs924.rapidshare.com/files/364574276/DWM.xls](http://rs924.rapidshare.com/files/364574276/DWM.xls)  
  
Please let me know if it does (or not).  
  
Regards,  
Walter

---

## Reply by moises

*2010-03-17 18:48*

Walter,  
  
The runtime error seems to be fixed. I still get the watch stopping, when I switch to one of my applications. But that's a minor issue.  
  
Another minor issue. Can you change the format on the Stopwatch to the same hh:mm:ss format that you use in the "invested" column F on Closed Tasks?  
  
And thanks again for everything you've done on this.

---

## Reply by Walter

*2010-03-18 8:11*

Hi Moises,  
  
I kind of suspected that some kind of problem could arise.  :-(  
Excel doesn't have a proper timer.  
  
Can you point me to the kind of situation when this happens?  
Is it a specific application that causes it?  
  
In any case, if things aren't stable, I have a simpler, less fancy option:  
I can simply save the starting time, and when you press CTRL-Shift-C or R, calculate the difference. That wouldn't show the progress, though. You could only know how much you worked when you finish.

---

## Reply by moises

*2010-03-18 15:43*

Walter,  
  
The stopwatch seems to fail only when I use a "terminal server" application. I don't mind at all, since it seems to be good with everything else.  
  
But here's another thing I just discovered about the stopwatch.  
  
Let's say that I am in cell A23, with the description "Task1". I turn on the stopwatch for this task and the message box is titled "Task1." While I am doing Task1, I realize that I need to enter another task. So, I go to my first empty cell, which is A35 and enter "Task2". And this cell A35 remains selected.   
  
After I complete Task1 I hit the "complete" button on the "Task1" stopwatch box. What happens next is that Task2, not Task1, is moved from the Open to the Closed tab.

---

## Reply by moises

*2010-03-18 19:36*

I like your less fancy option. Right now, I put a semicolon (;) next to the active task in column H. (I use column G for extra notes and things.)  
  
This way, if I need to move around the sheet, while I am working, I can always get back to the selected task with a search for the semicolon, or go to column H and do End-up arrow.  
  
When we hit CTRL-shift-W, make the selected cell have yellow fill and put a semicolon (or some other character) in column H. Then, proceed using your "less fancy option."  
  
On the Closed Tasks tab, Column E, I would like to see the time the tasks were closed be the default format. Again, it's just a minor thing.

---
