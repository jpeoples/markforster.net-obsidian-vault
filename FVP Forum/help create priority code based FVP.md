---
id: fv-forumpost2553212
title: "help create priority code based FVP"
date: 2015-11-7 18:24
author: Christopher
url: http://markforster.squarespace.com/fv-forum/post/2553212
---

# help create priority code based FVP

**Author:** Christopher
**Created:** 2015-11-7 18:24
**Last Activity:** 2015-11-17 5:52

---

## Original Post

*2015-11-7 18:24*

Like most (sic) todo list apps, the one I would like to use is not really up to the task of maintaining an autofocus style list. It sorts the list of tasks automatically by all sorts of wierd criteria such as by priority code or in alphabetical order (explain me the thinking behind that one). Yes, you know Outlook.  
  
Now, I simply maintain the positition that I want to use such a tool for doing FVP, which is the most best ever time managament system known to humanity.  
  
I am aware that some just number the tasks and sort by alphabeth, but this would only be a second rate solution, since I'd prefer to keep task names intact.  
  
How could I use the priority codes (0,1,2,3) to implement a FVP algorithm?  
  
Ideas, however tangentiala and incomplete welcome!  
  
Please brainstorm with me.

---

## Reply by Seraphim

*2015-11-8 16:08*

If I were doing FVP in Outlook tasks (as you seem to be trying to do), I'd sort by Modified Date, and set all tasks to Normal priority.  Then I'd set priority to High to indicate dotted items.  I think that's what I did when I was doing FV in Outlook and see no reason why it wouldn't work for FVP.  
  
Also, it's easy to set a different font style for the High items, so it's easier to see them when scanning the list.

---

## Reply by vegheadjones

*2015-11-8 23:37*

Hi, I tried that Seraphim a while back but marking it high pritority means you modified it and moved the item to the bottom.  
  
Now I use start dates and sort by it, which works very well.

---

## Reply by Seraphim

*2015-11-9 3:54*

Yeah, come to think of it, I think I was using Created Date or Start Date or Due Date.   I don't have that View any more -- I think it disappeared after an upgrade or reinstall or something.

---

## Reply by Will

*2015-11-9 12:36*

Sort by date created (possibly descending order, if you like to see the latest at the top...), show categories and set the quick click to mark selected tasks. Simple as that.   
  
It only gets difficult if you want to share with another device.  
  
Then again, I use a moleskine cahier and a pen. I do use the task list to capture tasks from mail quickly, and refer to these with a (T) in the cahier so I know where to go for detail.  
  
Hope this helps.  
  
Will

---

## Reply by vegheadjones

*2015-11-9 15:14*

Created date makes it more difficult if you want to cross off and reenter at the bottom and you have notes and so on in the task that you do not want to lose by literally crossing it off and reentering  it. That's why I move the start date to get it to the bottom of the list.

---

## Reply by Will

*2015-11-9 23:34*

Vegheadjones,  
  
I can see that. It's a bit weird that a copied task copies the created date as well as the content. How do you keep track of which tasks to review when you've moved the completed task?  
  
Cheers,  
  
Will

---

## Reply by Christopher

*2015-11-12 0:10*

Thanks for your enthusiasm guys, but I have to say I did not make myself clear. What I meant was I am on the search of a way to incorporate all four priority codes (0, 1, 2, 3) into the system.  
  
The thought of using only two of them (in the manner suggested above) does not please me. Of course it is an utter valid way to fo FVP and I use a similar approach at this point in time.  
  
But what would really give me the kicks would be a "translation" of teh FVP algorithm into a list that is sorted by priority and uses either 3 or 4 different priority codes.  
  
Again, I am glad for any pointers, because I am full aware that my request is borderline crazy.   
  
But I sooo would like to have this going...

---

## Reply by Seraphim

*2015-11-12 18:01*

Let me restate what I think you are asking.     
  
You have an existing tool that you like, and it allows you to set a priority for each task.  The priority values are 0, 1, 2, or 3.   You want to use this tool to implement the FVP algorithm.  
  
Is that an accurate restatement?  
  
Maybe you could do something like this.   Use priority=1 for all tasks by default, and set priority=0 instead of dotting the task.   Don't use priority=2 or priority=3.  
  
If you really want the prioritization granularity of four different levels, then you could do this:  
1. Set priority=3 as your default for all new tasks.  
2. Scan all these priority=3 items as per normal FVP rules, but instead of dotting tasks, set priority=2.     
3. When you reach the end of the list, apply a filter that shows only the tasks with priority=2.   
4. Scan this smaller list as per normal FVP rules, but instead of dotting tasks, set priority=1.     
5. When you reach the end of the list, apply a filter that shows only the tasks with priority=1.   
6. Scan this smaller list as per normal FVP rules, but instead of dotting tasks, set priority=0.     
7. Treat the priority=0 items as your dotted list.  Ignore everything else.     
8. Repeat from (5) when all your priority=0 items are completed.  
9. Repeat from (3) when all your priority=1 items are completed.  
10. Repeat from (1) when all your priority=2 items are completed.  
  
Personally, I wouldn't recommend this, because   
(1) it's too complicated  
(2) managing new tasks is difficult:  If you put all new tasks as priority=3, then new tasks get far too little attention (urgent interruptions are neglected).  If you put all new tasks as priority=0 so they appear on your current focus list, then new tasks get far too much attention vs older tasks.  If you choose to set all new tasks as 1 or 2, you still get the same problems, just not as severe.  If you assess and set the priority for new tasks as they arrive, it takes too much work unless you have really clear criteria for what 0, 1, 2, and 3 actually mean (such as 0=now, 1=today, 2=this week, 3=this month; or something like that), and firmly adhere to those criteria.   I played with something like this using OneNote and could never find a good solution to this.   "Dot" or "no dot" seemed to work a lot better.  
  
But come to think of it, this is similar to what I've been trying to do by setting a scope for the week and focusing on those tasks before moving on to any earlier tasks.   I'll keep exploring this.  
  
Any other ideas out there?

---

## Reply by Will

*2015-11-16 10:27*

You could use the priority codes to flag the selected tasks, in increasing order of importance. This would keep your selection lists short, which might or might not be a good thing.  
  
Again, complicated and not particularly helpful.  
  
Without understanding why you want to use this particular field, it's hard to advise.

---

## Reply by Christopher

*2015-11-17 5:52*

Seraphim: "You have an existing tool that you like, and it allows you to set a priority for each task. The priority values are 0, 1, 2, or 3. You want to use this tool to implement the FVP algorithm."  
  
Yes, except that for the aesthetic reason of elegance I want to use all four priority codes. Or at least the three numbered ones.   
  
A system that just uses 1-2 priority is easily possible, as pointed out above.  
  
This is just a bonus-round. Can I get the perfect system (FVP) running with the classic todo app which provides those classic priorities.  
  
----  
  
The best I could come up for now is to use the priorities as a mechanism to weed out the list.   
  
Each new task starts with priority zero. Every day each task gets promoted. Before that I kill the leftover priority three tasks.  
  
The downside to that is, that if I scan each task anyway I might just weed the list out directly. OTOH this gives me a nice DWMness to it.  
  
But preferably I just use FVP as it is and just squeeze it into the priority codes somehow.  
  
----  
  
Seraphim, your idea sound like the right type of thing. Problem though is, that This wouldn't work with the few items I have. I remember we had that exchange way back in another thread about how many tasks we have in our AF lists. My problem is NOT too many tasks. That curse was lifted up from me. You, on the other hand...

---
