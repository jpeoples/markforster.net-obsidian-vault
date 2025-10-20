---
id: forumpost869348
title: "AutofocusAHK - A Quick'n'Dirty AF application"
date: 2009-08-21 1:57
author: Andreas Hofmann
url: http://markforster.squarespace.com/forum/post/869348
---

# AutofocusAHK - A Quick'n'Dirty AF application

**Author:** Andreas Hofmann
**Created:** 2009-08-21 1:57
**Last Activity:** 2010-09-20 16:46

---

## Original Post

*2009-08-21 1:57*

Hello everyone,  
  
today I decided to write yet another Autofocus application. I wanted something that was quick, unobtrusive and portable. If you work a lot with keyboard shortcuts, this might be for you.  
  
Here is Version 0.1: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK.exe](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK.exe)  
  
Just download it and save it anywhere on your hard drive. I can run from usb drives, too. All tasks will be saved in a text file in the same directory, so it's 100% portable and leaves no traces elsewhere.  
  
Okay, here's how to use it. It's probably different from anything you used so far for Autofocus. ^_^  
  
Start the application, and you get a tray icon that says "af". Right-clicking this gives you a very small menu: About/Help and Exit. About/Help shows an about box with all keyboard shortcuts, Exit closes the application.  
  
Here are the shortcuts:  
  
CapsLock + a : Pops up a window where you can enter a new task, which will be added to the end of the list  
  
CapsLock + d : Shows the current task and asks you if it feels ready to be done. Click yes to start working on it. Click no to go to the next task. Clicking cancel or pressing Esc just closes the window again.   
If you've worked on something for a while, press CapsLock+d again and it will tell you what you've been working on and whether you want to re-add the task to the end of the list. Yes re-adds, no doesn't, cancel let's you work on the task a little longer.  
  
CapsLock + c: Shows the current task.  
  
CapsLock + s: Shows the next 30 tasks  
  
Note that I use CapsLock for Hotkeys, because I don't have any use for it. If you use CapsLock for anything, you currently can only change the hotkeys in the source and compile it yourself.  
  
The source can be found here: [http://github.com/andreashofmann/AutofocusAHK/tree/master](http://github.com/andreashofmann/AutofocusAHK/tree/master)  
  
Note that version 0.1 lacks forward mode and review mode so far, all you can do is add, do, re-add, and move through the list in reverse mode. But when the next version is ready (tomorrow), you can just copy it over the old one and continue with the same list.

---

## Reply by Silvia

*2009-08-21 4:12*

This is what you call the the effect of  laziness in past days?

---

## Reply by Joseph

*2009-08-21 6:08*

AF Forum cheat sheet:  
  
Andreas Hoffman: writes programs and captains the HMS Autofocus.cc website. Also just finished his thesis.  
  
Andreas E: was feeling lazy. May or may not write programs too (I don't know). May or may not have just completed a thesis (I don't know).  
  
But, I've seen a few posts that seem to confuse the two men. And, if neither of them are aware of the confusion, then how confusing a comment that confuses them must seem! (I.e. Someone told Andreas E. that he deserves to feel lazy after writing his thesis, and Silvia, you just asked Andreas Hoffman about laziness).  
  
: )  
  
Who's on first -- What's on second -- Idunno is on third!  
-Joseph

---

## Reply by Andreas Hofmann

*2009-08-21 8:34*

Well, to be fair, like Andreas E. I was pretty lazy lately, though for different reasons. :-)  
  
There isn't even a contradiction between being lazy and writing this application, version 0.1 came into existance only yesterday and took only 3:49 hours so far. (I'm using a time tracker for all my programming activities.) Since I did not not accomplish much beside it yesterday, I still had a lot of idle time.

---

## Reply by Andreas Hofmann

*2009-08-21 8:45*

Roadmap:  
- Add morning routine which does the putting on notice/review  
- Hotkey to show tasks on notice for review  
- Implement review mode  
- Automatically add "Change to review mode" to list after there exist tasks that are on review  
- Make hotkeys and page size configurable through ini file  
- Implement forward mode  
- Automatically add "Change to forward mode" to list after there are 2+ pages  
- Better GUI - Switch the message boxes with real windows to get rid of the windows default sound effect  
- Better GUI - nicer List viewer  
- Ultimately: if at all possible, synchronization with autofocus.cc  
  
Highest priority is to keep the app lightweight and portable (usable from a usb thumb drive).

---

## Reply by Andreas Hofmann

*2009-08-21 9:17*

Here is the file format of Tasks.txt:  
  
Every line looks like this:  
{Task description}{Tab}{Metadata}  
  
Task description is what is shown to you in the application. I can contain anything except tabs.  
  
Metadata contains mainly timestamps. Each timestamp has a preceding letter that indicates what it represents.  
  
Example:  
Implement review mode	A20090821100628  
  
The A stands for "added". When the task is done, a new timestamp is added with a "D". When a task is put on notice, it's marked with "N" (but without a timestamp). Once it's on review, it gets a timestamp with "R". The timestamp in the metadata are separated by spaces, there is only one tab in the line, the one between description and metadata.  
  
So this is the life cycle of a task:  
  
1) Axxx -> Added  
2) Axxx Dyyy -> Done before being put on notice  
3) Axxx N -> On notice  
4) Axxx N Dyyy -> Done after being put on notice  
5) Axxx N Ryyy -> Put on review  
6) Axxx N Ryyy Dzzz -> Re-added in review mode

---

## Reply by acedia

*2009-08-21 13:42*

Re: "AF Forum cheat sheet:" - if  AndreasE and Andreas Hoffmann were one and the same person, that person would have to be some kind of superman!  As it is, they are BOTH treasured members of this forum!  Lazy or not, their contributions have been invaluable to me.  
  
(Get well soon, AndreasE!)  
  
acedia

---

## Reply by Joseph

*2009-08-21 14:44*

acedia,  
  
Yes, I agree. I look forward to both of their posts.   
  
--Joseph

---

## Reply by Andreas Hofmann

*2009-08-21 15:56*

Thank you.  
  
The master branch now contains the code for the morning routine. Every day a user-defined time, tasks that are on notice and unactioned are dismissed, then the next block of unactioned tasks is put on notice. When AutofocusAHK is started for the first time, it creates a configuration file, which looks like this so far:  
  
[ReviewMode]  
LastRoutine=20090821  
StartRoutineAt=6  
  
LastRoutine is the date the last routine ran, this value is updated automatically every day. StartRoutineAt is the time at which you want the morning routine to take place. It can be a value from 0 to 23. Default is 6 in the morning. Depending on when your day starts, you may want to change this. If the app is not running at that time, the morning routine will run immediately when it's started.  
  
Now I need to implement the review mode itself, then I will release version 0.2.

---

## Reply by Silvia

*2009-08-21 16:26*

Joseph,   
thanks! I post late at night and got confused.  
  
Andreas   
Loved the application! Really.

---

## Reply by Andreas Hofmann

*2009-08-22 14:24*

Version 0.2 is out: [http://github.com/andreashofmann/AutofocusAHK/downloads](http://github.com/andreashofmann/AutofocusAHK/downloads)  
  
You can always just download AutofocusAHK.exe and it will be the most recent version.  
  
Version 0.2 brings a basic review mode, automatic "change to review mode" task handling and the morning routine.  
  
I'll be in Munich the next three days, so version 0.3 will probably be released after that.

---

## Reply by Andreas Hofmann

*2009-08-22 20:48*

Okay, version 0.3 is out, but no forward mode yet. Instead I added an automatic daily backup system.   
  
Here are the ini file settings:  
  
[General]  
DoBackups=1  
BackupsToKeep=10  
  
DoBackups - 1: Do daily automatic backups (saved in sub folder "Backups"), 0: don't do backups  
  
BackupsToKeep - Number of backups that should be kept. Default value is 10.

---

## Reply by Andreas Hofmann

*2009-08-22 21:49*

Version 0.4. Special version for Silvia. ;-)  
  
Autostart. It now asks you if you want it to start with windows. Can later be changed by pressing Capslock+1.

---

## Reply by Andreas Hofmann

*2009-08-22 21:52*

I found that when I downloaded "AutofocusAHK.exe" from github, it was still version 0.1 instead of 0.4 - must be a caching problem somewhere. So until I find a better way, just download [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.4.exe](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.4.exe) and rename it to "AutofocusAHK.exe" before copying it over the old version.

---

## Reply by Andreas Hofmann

*2009-08-23 7:59*

Version 0.5: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.5.exe](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.5.exe)  
  
Really the last update before Munich (train goes in 30 minutes). Hotkeys are now configurable via ini file.

---

## Reply by And

*2009-08-23 21:28*

how about a non-Windows-friendly version? ;)

---

## Reply by Silvia

*2009-08-24 4:39*

Thanks, Andreas! I will use it for tasks to be done on-line. It just happened that I forgot to use it today...but I also forgot to look at my notebook! Ok, today is Sunday, but I really miss AF when I don't use it.

---

## Reply by Andreas Hofmann

*2009-08-25 17:54*

And:  
  
Unfortunately, AHK is Windows-only. When I'm finished with AutofocusAHK and autofocus.cc, my third (and probably last) Autofocus application will be AutofocusJ, written in Java and thus cross-platform.  
  
Btw, back from Munich, version 0.6 with forward mode later today (if everything works out as planned).

---

## Reply by Andreas Hofmann

*2009-08-25 21:55*

Here is version 0.6: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.6.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.6.zip)  
  
I switched to zipped format so you don't need to rename the exe file after download (because of the caching problem described above). Just unpack/copy over the old version.  
  
Forward mode is now there, so it's implementing the complete revised system. The task "Change to forward mode" is added automatically once there are three full pages. You can change the number of tasks per page via the ini file.

---

## Reply by Andreas Hofmann

*2009-08-27 22:26*

And version 0.7 is out: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.7.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.7.zip)  
  
New user interface for adding and doing (real windows instead of message boxes, gets rid of that annoying beeps and allows custom layout).  
  
And (perhaps) the big one: a status window while you're working on a task with a timer. The time you worked on a task is saved when it's marked as done.

---

## Reply by Andreas Hofmann

*2009-08-28 18:11*

Version 0.8: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.8.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.8.zip)  
  
Some minor fixes, and the new feature this time is HTML export. Just press CapsLock+e.

---

## Reply by Silvia

*2009-08-31 18:10*

The timer: excellent. Html export: nicely done!  
Very simple, handy.  
: )   
Silvia

---

## Reply by Derek D

*2009-08-31 23:04*

Wow - great stuff Andreas - I LOVE this! - would it be too much to ask for PPC / Windows Mobile version?

---

## Reply by JD

*2009-09-1 5:37*

Thanks Andreas! Its so easy to run this neat and nifty program. I'm using together with my paper RAF. Time will tell whether it bumps out the paper, but I will let my intuition decide that one :)

---

## Reply by Mike

*2009-09-1 12:05*

Andreas,  
  
Color me dumb, but where does this store the task list across a shutdown?  When I came up my few test tasks were gonzo.  I see in the ini file that DoBackups=1 so it should be backing up.

---

## Reply by Andreas Hofmann

*2009-09-1 14:06*

Mike:  
  
It stores everything where you saved the executable. The tasks are saved in the file Tasks.txt in the same directory, the Backups are saved in a Backups subdirectory.  
  
It's supposed to be portable, that's the reason for it to save everything in the same directory as the executable. But it could be a problem if you're running Vista or 7 and copied the executable in a directory which it does not have the rights to write to, for example the program files directory. Since you have an ini file, that does not seem to be the case with you. Do you have a Tasks.txt file?

---

## Reply by Mike

*2009-09-2 0:16*

Andreas,  
  
I don't know what happened.  Now I have the tasks.txt file.  I'm running Vista so I'm pretty used to odd things happening.  It could be that it had something to do with where FireFox placed it when I downloaded it.  
  
But all is well now ;-)  Thanks.

---

## Reply by Andreas Hofmann

*2009-09-2 8:18*

Mike:  
  
Well, if it works now. ;-)  
  
I skipped Vista, went straight from XP to Windows 7 yesterday. So far AutofocusAHK works under 7 just as well as it did under XP. Except I don't like the look of the timer window ...

---

## Reply by Andreas Hofmann

*2009-09-3 1:06*

Okay, I discovered a potential issue with Vista and 7 -  If the window that has focus has elevated privileges (runs as Administrator), the AutofocusAHK shortcuts won't work. There is not much I can do about it.  
  
One solution is to run AutofocusAHK as Administrator by rightclicking the exe file and selecting "Run As Administrator". But that doesn't fix Autostart.  
  
Another option would be to disable UAC, which would fix autostart, but I don't recommend it.  
  
The pragmatic solution is to accept that the shortcuts don't work if you're in a window with admin rights. Just click once onto the taskbar and the shortcut will work again.  
  
Normally I don't like applications that need admin rights, but I don't think it's possible so have global hotkeys that work on elevated rights windows if the don't have elevated rights themselves.

---

## Reply by Andreas Hofmann

*2009-09-4 22:26*

Version 0.8.5: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.8.5.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.8.5.zip)  
  
- The add task window now has it's own thread. So you can now Add Tasks without other windows (like the review mode window) disappearing.  
- Improved review mode - New GUI instead of message box. This means you can now answer the questioen "Do you want to re-add this task?" with yes/not now/never instead of just yes/no.  
- Status window now has a proper border in Vista/7  
- New show tasks list GUI  
- Removed "show current task" (CapsLock+c) and "show tasks on notice" (CapsLock+n), tasks on notice are now shown with the next tasks (CapsLock+s)

---

## Reply by Mike

*2009-09-16 16:54*

Hi Andreas,  
  
Thank you for a really neat app.  Worked with it the last few days and pretty much weaned off pen and paper for desk based activities ~ mainly to the simplicity of re-entering repeating and "little and oftem taks"  
  
A few thoughts for things I'd find useful ~ in no special order.  
  
1) Search  
2) Pick a task from the list Cap S  
3) Enter a done task  
4) Amend (re-word) task on re-enter  
5) Alarm or prompt for future dated tasks.  
  
I haven't quite worked out how the review and reverse modes are working, and I would love to see AF4 implemented  
  
Easy to ask I know.  
  
Thanks again.  
  
Cheers  
  
Mike

---

## Reply by sabre23t

*2009-09-17 2:03*

>> I haven't quite worked out how the review and reverse modes are working, and I would love to see AF4 implemented <<  
  
I've also tried using AFAHK for AF4, even though it implements AF3/RAF. Would love to try it again, when AH got the time to implement AF4 on it.   
  
In mean time I'm using Google Doc Spreadsheet to implement the AF4 list, that can be as portable, accessible from any web device including mobiles. Using its "auto color rules" and cut&paste, I find it's as fast as writing the list in paper notebook. But it's not as automated as AFAHK nor as rigorous rules enforcement.  ;-)

---

## Reply by Charles

*2009-09-20 22:39*

Woud be great to have this for mac os x... :D

---

## Reply by Andreas Hofmann

*2009-11-17 1:42*

Version 0.9 is on its way. The code is more complex now that you can choose which system you want (get the current source release to test it with AF1-3), so I expect there will be some bugs. If you find anything, please use the issue tracker here: [http://github.com/andreashofmann/AutofocusAHK/issues](http://github.com/andreashofmann/AutofocusAHK/issues)  
  
You can also use it for requests. ;-)

---

## Reply by Andreas Hofmann

*2009-11-17 20:03*

Okay, here is 0.9: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.zip)  
  
The important new shortcut is CapsLock+p, which lets you choose which system to use.  
  
AF4 support is not complete yet, every seems to work except tasks that are marked for review are *not* reviewed when you get to them the next time. I will implement that as soon as possible. A workaround for the moment  is to switch back to AF3 and enter review mode manually.

---

## Reply by Andreas Hofmann

*2009-11-21 14:05*

Version 0.9.1: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.1.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.1.zip)  
  
This release adds automatic review to AF4 mode. This means AF4 is now complete and the default system (in version 0.9, AF3 was still default).

---

## Reply by Silvia

*2009-11-21 14:21*

Well done!!!

---

## Reply by mit

*2009-11-22 3:25*

Andreas:  
  
I do thank you because your AutofocusAHK gave me a lot of ideas when I started writing the csvAF4 (and I would not have written it if you had released 0.9 a week earlier).  I tried the newest version and got two questions for now:  
  
1. The dialog title bar says "Open List - Closed List - AF4" when I choose "Work" function.  How can I take this?  
2. When do tasks get into Closed List from Open List?  According to the original instruction, if no items stands out in the Closed List, the tasks will get highlighed (on-notice status) and Open List items will become Closed List items.  However, this didn't happen when I began with a new task list and keep clicking "no."  
  
I also used the AF1 mode, which reminded me of the excitement (and sometimes fearness) I felt back in January.  I was really afraid of dismissal those days.

---

## Reply by Andreas Hofmann

*2009-11-22 9:18*

Silvia:  
  
Thanks!  
  
mit:  
  
"The dialog title bar says "Open List - Closed List - AF4" when I choose "Work" function."  
  
Oops, my mistake. That means you're in the open list. When you're in the closed list, the title says "Pass x - Closed List - AF4". Seems I replaced only the "Pass x" part with "Open List" instead of "Pass x - Closed List". I'll fix it. Btw, when you haven't taken any action on a pass of the closed list, the tilte says "Pass x(!)" to remind you that the closed list will be dismissed if you don't do something.  
  
"When do tasks get into Closed List from Open List? According to the original instruction, if no items stands out in the Closed List, the tasks will get highlighed (on-notice status) and Open List items will become Closed List items. However, this didn't happen when I began with a new task list and keep clicking 'no.'"  
  
The thing is, at the beginning there is no closed list, only an open list. That's why no dismissal happened for you when you kept clicking no, because the open list does not get dismissed. At some point, the first open list must be declared closed. The instructions are not specific as to when exactly that should happen. I decided to do it when the list contained enough items to fill a "page". So it depends on what ItemsPerPage in the ini file is set to (default is 15). When you start the application and you have more items  than this, the list becomes closed.  
  
Perhaps I should add a trigger to the "add task" routine so it can happen without restarting the application in case someone never restarts it (computer always on or only in stand-by).  
  
"I also used the AF1 mode, which reminded me of the excitement (and sometimes fearness) I felt back in January. I was really afraid of dismissal those days."  
  
It's funny we can now take a nostalgic look back to the "good old Autofocus days", isn't it. Time flows like a river. ;-)

---

## Reply by Andreas Hofmann

*2009-11-22 9:20*

"So it depends on what ItemsPerPage in the ini file is set to (default is 15)."  
  
Argh, my memory did not serve me well here. The variable is TasksPerPage and default is 20.

---

## Reply by Andreas Hofmann

*2009-11-22 11:22*

And yet another version: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.1.1.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.1.1.zip)  
  
This just fixes the two issues mit brought up: The window title for the open list in AF4, and the first closing of the list now works without restarting the application. Sorry for the long number, I didn't want to jump to 0.9.2 just yet, since I'm aiming for a "feature complete" 1.0 release.

---

## Reply by sabre23t

*2009-11-22 14:54*

Thanks Andreas,  
AutofocusAHK v0.9.1.1 works okay in my testing so far. However, as usual some comments ...  
(1) AFAHK cache the Tasks.txt in memory it seems. If you edit the Tasks.txt file it won't reread the file. You have kill AFAHK process, and restart AFAHK to make it reread the modified Tasks.txt.  
(2) Can you have AFAHK option to reread Tasks.txt and/or AFAHK option to exit?  
(3) When re-adding an item, can you allow editing the title? Default to editing the title. Notice that in MF's demo he tends to renumber items that he readds.  
  
regards,  
sabre23t =^.^=

---

## Reply by Andreas Hofmann

*2009-11-22 16:10*

sabre23t:  
  
"(1) AFAHK cache the Tasks.txt in memory it seems. If you edit the Tasks.txt file it won't reread the file. You have kill AFAHK process, and restart AFAHK to make it reread the modified Tasks.txt."  
  
You don't have to kill the process, just rightclick the tray icon and select "Exit".  
  
(2) Can you have AFAHK option to reread Tasks.txt and/or AFAHK option to exit?  
  
I'll have AFAHK monitor the tasks file and reload it if it detects a change. Just need to make sure it ignores its own changes. Exit option exists, see above.  
  
(3) When re-adding an item, can you allow editing the title? Default to editing the title. Notice that in MF's demo he tends to renumber items that he readds.  
  
I'll think about something. For now, you can press CapsLock+a when asked if you want to re-add, enter a new description and answer "no" afterwards.

---

## Reply by mit

*2009-11-22 22:43*

Andreas:  
  
I saw the issues fixed in the latest version (0.9.1.1).  Now let me bring up two more.  
  
> The instructions are not specific as to when exactly  
> that should happen.  
  
Mark has specified.  The original AF4 instruction says as follows:  
  
1) Draw up your list of things to do with one task per line.  
2) Draw a line at the end of the list. Everything before this line is known as the Backlog.  
  
My take is that the first task set should be treated as Closed List items.  The difference between the way you do and the original instruction doesn't seem to be a problem if a task list has been established already.  But it might confuse new users who are familar with the original instruction.  
  
> So it depends on what ItemsPerPage in the ini file is set to.  
  
AF4 are not page-dependent like AF2 and RAF Reverse Mode (while AF1 and RAF Forward Mode are).  If the way you do doesn't affect the AF4 work flow thereafter, that's fine though.  
  
Hope these would help.

---

## Reply by Andreas Hofmann

*2009-11-23 5:37*

mit:  
  
Seems I misinterpreted the rules here. What I meant by "not specific" was that there was no rule that said "close the list after x tasks", I searched for something to tell me when to close the first list based on the contents of the list. But I think I understand now that I don't need that, I should close the list based on the *behaviour* of the user. You mean I should close the list the first time a user opens the "work" window after creating a new list, right?

---

## Reply by Andreas Hofmann

*2009-11-23 7:53*

Another day, another release (and an awesome one, if I dare say so): [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.zip)  
  
These new features make this update worthwile:  
  
- A newly starte AF4 list now gets closed when the work window is opened the first time. (thanks mit)  
  
- Added notes field (thanks sabre23t)  
  
- Added rephrasing of tasks on re-add (okay, everyone was waiting for this)  
  
- Improved HTML export: Multiple export files per day possible, Current task is bold, and most important: Filters to show/hide tasks that are unactioned, done and/or on review (Javascript required)

---

## Reply by Andreas Hofmann

*2009-11-23 7:57*

Before someone asks, it is intentional that you cannot edit the notes while choosing which task to do. Following the little and often principle, changing the notes of an task is an action, so you have to work on the task to be able to change the notes. ;-)

---

## Reply by Andreas Hofmann

*2009-11-23 8:13*

Er, well, that was quick: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.1.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.1.zip)  
  
I made the mistake of assigning the shortcut alt+n to both the "notes" and the "no" button in the work, done and review windows. Kind of broke keyboard navigation. It's fixed now.  
  
While I was at it I added two quick hotkeys for sabre23t: CapsLock+r reloads the application, CapsLock+q quits the application.

---

## Reply by mit

*2009-11-23 13:45*

Andreas:  
  
Yes, that's correct.  You made a good update!

---

## Reply by Silvia

*2009-11-25 1:53*

"- Added rephrasing of tasks on re-add (okay, everyone was waiting for this)"  
Yes, you are right!!  I was lazy to rewrite them.

---

## Reply by Andreas Hofmann

*2009-11-25 14:52*

For those who asked for something like this for Linux or Mac OS, it does work with Wine.  
  
I just tried it on my Ubuntu box. Here's a screenshot: [http://dl.dropbox.com/u/1008673/AutofocusAHK-Linux.png](http://dl.dropbox.com/u/1008673/AutofocusAHK-Linux.png)  
  
Only drawback: Wine does not support the hotkeys, so you have to use the tray icon menu (it's on the top toolbar on the screenshot, leftmost icon of those on the right side).  
  
I haven't tested this, but it's probably the same for Mac OS

---

## Reply by rjh18

*2009-11-27 15:10*

Hi Andreas,  
   Great work!  One caveat.  Is it possible to see the active and non active lists seperately.  I am having trouble distinguishing which action is on what list.  Also are items for review available to see in a list as well.  Thanks and keep up the great work.  
  
                  Ralph

---

## Reply by Andreas

*2009-11-27 19:47*

rjh18:  
  
If you press CapsLock+e, a html export is created and displayed. It has separate headers for closed and open list, and you can also show done/reviewed tasks with the buttons at the top. For those buttons to show up and work, your browser needs to have Javascript enabled.

---

## Reply by rjh18

*2009-11-30 0:47*

Thanks.  One more thought.  It looks as though you are recording the amount of time spent on each task.  Any possibility of seeing this in a report?  Tks again for all your hard work!

---

## Reply by rjh18

*2009-12-11 14:45*

Is this thread still active?

---

## Reply by Andreas Hofmann

*2009-12-13 0:48*

Hi, unfortunately there will always be time periods when I'm away from the forum, depending on what life has in store for me in the real world. I'll try to publish an update tomorrow that displays the time spent as a column in the html export.

---

## Reply by Steve in Mexico

*2009-12-13 22:46*

Could you put up a list of the shortcut keys?  I'm very impressed.  
  
Also, now my "caps lock" key doesn't work.  I imagine this is unavoidable, right?  
  
Steve

---

## Reply by Andreas Hofmann

*2009-12-13 23:49*

Published version 0.9.2.2: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.2.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.2.zip)  
  
- Confirmation before reloading task list  
- Added time column to HTML export  
- CapsLock doesn't get blocked if no hotkeys use it.  
  
  
Steve:  
  
The standard shortcuts are:  
  
  CapsLock + a: Add a task  
  CapsLock + s: Show the next tasks and tasks on notice for review  
  CapsLock + d: Start/Stop Working  
  CapsLock + e: Export list to HTML  
  CapsLock + p: Show preferences  
  CapsLock + r: Reload the tasks list from Tasks.txt  
  CapsLock + q: Quit the application  
  
You can also find these in the README.txt file and in the about box (double click the tray icon or right-click and select "About/Help".  
  
I used CapsLock as a modifier for hotkeys because not many people use it (at least not intentionally). ALL CAPS TEXT SUCKS ;-)  
  
Unfortunately, using CapsLock in its normal function is not possible when it's used as a modifier key. But I changed release 0.9.2.2 so that CapsLock doesn't get blocked if you don't use it as a modifier.  
  
To change the hotkey, open the file Autofocus.ini, which contains this section:  
  
[HotKeys]  
HKAddTask=CapsLock & a  
HKWork=CapsLock & d  
HKShowNextTasks=CapsLock & s  
HKExport=CapsLock & e  
HKPreferences=CapsLock & p  
HKReload=CapsLock & r  
HKQuit=CapsLock & q  
  
You can assign your own hotkeys here. If no hotkey uses CapsLock, it will function as usual. The rules for defining hotkeys can be found here: [http://www.autohotkey.com/docs/Hotkeys.htm](http://www.autohotkey.com/docs/Hotkeys.htm) and in the README.txt file.  
  
For example, the line   
  
HKAddTask=^+a  
  
would mean that you add tasks by pressing Str+Shift+a instead of CapsLock+a.  
  
If you want the default hotkey back, you can just delete the whole hotkeys section from the ini file. You need to reload the application to apply changes in the ini file.

---

## Reply by Andreas Hofmann

*2009-12-13 23:57*

"Str+Shift+a" should be "Ctrl+Shift+a".

---

## Reply by Steve in Mexico

*2009-12-14 18:22*

Thanks, Andreas.  This was very hellpful.  AND I DON"T LIKE ALL CAPS MESSAGES EITHER!

---

## Reply by Silvia

*2009-12-15 2:03*

Andreas,  
Will try it right now!  : )

---

## Reply by Paul

*2010-01-16 21:12*

The more I use this program, the more impressed I am.  It makes working Autofocus so easy.  All you need to do is decide whether to do the task it's presenting you.  It takes care of the rules for you.  If you want the bigger picture, you press Caps Lock  E and it gives you a complete list to look at.  And whatever program you happen to be working on, you can simply press the hot key Caps Lock and A together to add a new task.  It's a very small and unintrusive program.  
  
Furthermore, when I had a problem with it, I posted it to the forum and Andreas answered within a couple of hours telling me how to solve it.  That's great service ... for free!  
  
I know it probably sounds as though I'm affiliated with Andreas somehow, but honestly I'm not.  I just think it's a great application!

---

## Reply by Isa

*2010-01-21 14:10*

Andreas,  
  
Nice program. Just wanted to suggest a feature...IIt would be useful to have the option to show (but not edit) the notes linked to a particular task while working on a task

---

## Reply by Andreas Hofmann

*2010-01-29 17:07*

Isa:  
  
Sorry for the delay, here is version 0.9.2.3: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.3.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.3.zip)  
  
You can now view (and edit) task notes while you're working on a task.  
  
The forum is moving fast at the moment, so this thread is bound to move to the bottom quickly, so I suggest to make feature requests in my issue tracker, I'm less likely to miss them there.

---

## Reply by vegheadjones

*2010-01-29 21:09*

Hi,  
  
After migrated from paper to Excel, and giving up on my homebrewed method, I am eagar to give this a spin.  
  
Andreas: Is there a way I can import my tasks as a text file into Autofocus AHK?

---

## Reply by Andreas Hofmann

*2010-01-29 22:16*

vegheadjones:  
  
Well, it has no excel import. But you can save to csv format, then you have a text file. If you send me some sample data (say three lines from that file, an unactioned, done and dismissed task, you can replace the actual task description with nonsense for privacy reasons) to andreas@autofocus.cc, I can write a small converter for you. If privacy is no concern, you can of course send me your whole list and I'll convert it for you.  
  
Alternatively just copy all unactioned tasks you want to keep in a text file, on task per line, call it Tasks.txt and save it in the same directory. You won't have the added date column, but otherwise it should work fine.

---

## Reply by vegheadjones

*2010-01-29 23:40*

Thanks Andreas! I manually entered everything (which really did not take long) and am enjoying your program. I have one question and one feature request:  
  
Question: After I exit the program and reopen (for a new day of work) where does it start-- Does it leave off where I left off?  
  
Request-- It would be great to have a way to hide thetimer bar until I am ready to access it again. On sometasks it is good to see how much time I am spending on it, but not all tasks. :)

---

## Reply by Andreas Hofmann

*2010-01-30 0:00*

vegheadjones:  
  
«Question: After I exit the program and reopen (for a new day of work) where does it start-- Does it leave off where I left off?»  
  
Currently, it just starts at the top of the list. I practically never restart, but I'll change this soon.  
  
«Request-- It would be great to have a way to hide thetimer bar until I am ready to access it again. On sometasks it is good to see how much time I am spending on it, but not all tasks. :)»  
  
I'll add a hotkey for hiding/showing the status window.

---

## Reply by vegheadjones

*2010-01-31 15:59*

Thanks Andreas. I am using the app on both my home and work computer (using dropbox to sync, which works great) and I think it is important to follow Mark's rule to start where you left off, so I really look forward to that being implemented.  
  
After two days of working off your program, I can say it is a elegant and efficient way to work. Thanks ver much for it (and of course for Mark for AF4, and the soon to be DIT2).

---

## Reply by Rebecca

*2010-02-1 14:25*

Andreas,  
  
I'm so sorry to post this here, but couldn't seem to find your website.  Anyway, I had tried your Autofocus program a while back, but wound up deciding to stick with paper.  I thought I deleted the program, but it loads everytime I turn the computer on and is starting to generate error messages.  I probably created a problem by incompletely deleting it.  But I can't figure out where the rest of it is. If there's anyway you could help me to remove it from my computer, I'd be most grateful.  My email is rmyoungesq at gmail dot com, if you want to email me directly.  Thank you so much.  
  
Rebecca

---

## Reply by Andreas Hofmann

*2010-02-1 14:48*

Rebecca:  
  
The program is pretty much just the one exe file and some text files in the same directory, so if you removed that, the program is gone completely. What you still have is a link in your windows startup folder to my application, generated when you checked "Start AutofocusAHK with windows" in the preferences. So the error message you get is because windows wants to start my application, but can't find it because you deleted it.   
  
To get rid of the error messages, just open your start menu, go to "All Programs" (or just "Programs", depending on your windows version) and find the folder "Startup". There should be a shortcut called "AutofocusAHK". Right-click it and select delete. That should be it.

---

## Reply by Andreas Hofmann

*2010-02-2 13:22*

vegheadjones:  
  
Though you seem to have moved back to excel, I implemented the changes you wanted: [http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.4.zip](http://cloud.github.com/downloads/andreashofmann/AutofocusAHK/AutofocusAHK-0.9.2.4.zip)  
  
- It now remembers were you were in the list versus always starting from the beginning (in AF1 and AF4)  
  
- To permanently hide the status window, just hold down the shift key. You'll notice the "Hide for 30s" button changing to just "Hide". Click it to hide the status window forever. To continue, you must press CaspLock+d.

---

## Reply by vegheadjones

*2010-02-2 14:46*

Thanks so much Andreas!  
  
Yes I did move back to Excel for DIT1 experimentation. I am liking it so far, so we'll see.  
  
I am sure you will implement a DIT2 mode once the rules have been finalized...

---

## Reply by Andreas Hofmann

*2010-02-2 15:26*

vegheadjones:  
  
«I am sure you will implement a DIT2 mode once the rules have been finalized...»  
  
I'm not wating that long, I'm implementing it right now. AutofocusAHK 0.9.3 will have it. Though I'm sticking with AF5, it does feel more like Autofocus than DIT, especially in the digital implementation. Mark himself said in the comments of the name searching blog post that he thinks "Autofocus" is the best name for the new system.  
  
On another note, since this thread is getting rather long, I'll start a new thread for the 0.9.3 release. I think I'll make a new thread for every introduction of a bigger new feature (0.9.4, 0.9.5, ... , 1.0) and add small releases (0.9.3.1, 0.9.3.2, ...) to the threads of their corresponding big release.

---

## Reply by Alan Baljeu

*2010-09-20 16:46*

Looks like you need to lock this one Mark.  SlabePalcleta is too persisent :-/

---
