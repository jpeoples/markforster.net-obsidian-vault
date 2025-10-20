---
id: forumpost1039562
title: "Tricks to go paper Autofocus in digital world"
date: 2010-03-12 9:41
author: George
url: http://markforster.squarespace.com/forum/post/1039562
---

# Tricks to go paper Autofocus in digital world

**Author:** George
**Created:** 2010-03-12 9:41
**Last Activity:** 2010-03-15 15:39

---

## Original Post

*2010-03-12 9:41*

Hello fellow Autofocus users!  
  
I'm one of those coming from digital implementations of Autofocus to paper version.  
As Mark once put it "the meditative effect of the paper" is indeed here!  
  
Here are few tricks I used to smoothen my transmission:  
1. Erasable pen.  
2. Short ID for Outlook messages.  
3. Short ID for web pages/gmail messages.  
  
  
1. Erasable pen.  
  
I always wanted my written text to be editable (a bit like electronic version). After long trial-and-error I found this product to do just what I need – Pilot Frixion:  
  
[http://www.jetpens.com/product_info.php/products_id/2115](http://www.jetpens.com/product_info.php/products_id/2115)  
  
I use black ink version since its more contrast.  
It was really great help for me to be able to correct/edit my notes/task description without creating any dirt/mess! Highly recommended.  
  
  
2. Short ID for Outlook messages.  
  
Now I still have pretty much electronic stuff to deal with, especially in the office. We use Outlook e-mail client so I created the following VBA script to “tag” any e-mail to make it easily searchable:  
  
Sub CreateID()  
  
Outlook.ActiveExplorer.Selection.Item(1).Subject = "" + Hex(Now + Timer) + ": " +Outlook.ActiveExplorer.Selection.Item(1).Subject  
  
Outlook.ActiveExplorer.Selection.Item(1).Save  
  
End Sub  
  
This macro adds random “tag” in the beginning of the selected message. I linked this script to a button on the Outlook toolbar. (see here how to assign macro to button: [http://peltiertech.com/WordPress/how-to-assign-a-macro-to-a-toolbar-or-menu/](http://peltiertech.com/WordPress/how-to-assign-a-macro-to-a-toolbar-or-menu/) ; here is how to persuade Outlook not to give you warnings on potential risk when you start the macro: [http://www.outlookcode.com/d/tips/vbamacro.htm](http://www.outlookcode.com/d/tips/vbamacro.htm)  )  
  
So I just select the e-mail in Outlook which I want to associate with my paper Autofocus task, press my macro button. The e-mail adds the unique ID to the e-mail subject line. I write down ID into my paper Autofocus task and from now on I am able to quickly retrieve the e-mail by searching for written ID in Outlook global search. Real time-and-sanity-saver!  
  
  
3. Short ID for web pages/gmail messages.  
  
For web-pages and especially for my gmail web messages I use URL-shortening service to get short ID which I could easily write down and then type back to retrieve the original URL quickly. There are plenty of URL-shortening services, but I eventually settled on [http://www.u.nu](http://www.u.nu) .  See “Why u.nu is the 1-4-u” section on their site to explain you the benefits of this particular service.  
  
  
These are the tricks which allow me so far to enjoy the delightful meditative effect of the paper version in our digital world.  
  
Are there other refugees from digital world here? How do you handle the transition?  
  
Cheers  
George

---

## Reply by JD

*2010-03-12 13:53*

George: Your post has amazing timing. I was a happy-camper in the digital world, and had a really nice set up for DWM in my favourite software (MLO). Or so I thought...some intuitive feeling brought me back to paper, perhaps it *is* the meditative effect Mark talks about.  
  
I really wanted digital to work, because so much of life revolves around it, and DWM seemed particularly suited for a software set up. Paper makes it difficult to "link" to the digital material we accumulate for action. In that sense, your outlook vba code is manna from heaven. I am struggling with flags, and converting emails to outlook tasks, and all sorts of messy cross referencing to my paper. This is ultra simple and neat! Love it and thank you very much for sharing.

---

## Reply by George

*2010-03-12 20:50*

Hello JD  
  
You are welcome indeed!  
  
Now my life somehow seems under control finally. I know it sounds weird - but paper setup indeed has some physical feeling of control.  
  
Regarding outlook - I use Calendar as "Tickler" - appointments and reminders on tasks which now could be started. I use "follow up date" functionality for Outlook e-mail to put this e-mail on hold until I receive a reply (I label e-mails in "Sent" to follow-up and make sure it would be plied by the recipient).  
  
I also use Outlook tasks if there is something which could not be started rught now and there is no e-mail associated with the subject.  
  
I use Outlook calendar view mostly - I show both calendar and follow-up e-mails / tasks in one window - works nice in Outlook 2007.  
  
Also there is another great trick I picked up from Mark and applied to my Outlook - I COMPLETELY DISABLED ANY INDICATION OF THE INCOMING E-MAILS !  
  
This is very important and I could not stress it more: I do not want to be interrupted by new e-mail during my batch processing.   
I made the following setup:  
- sound notification for incoming e-mail - disabled  
- small popup notification for incoming e-mail - disabled  
- rule configured for all incoming e-mail - it gets marked as read and moved to "Deferred inbox" folder.  
  
Every morning I open "Deferred inbox" folder and copy all received e-mails to normal "Inbox" folder. Then I close "Deferred inbox" and do not open it until next morning!  
  
I process the mail received yesterday in one batch as Mark recommends in his book and I'm not interrupted by replies/new incoming e-mails. In fact I have no idea if I receive new mail during the day at all!  My scope of work is fixed and I see the whole amount of e-mails to process and I know there would not be any more e-mails today. This alone skyrocketed my productivity!   
  
Kinda cool, eh? Lots of fun!  
  
Cheers  
George

---

## Reply by JD

*2010-03-15 15:39*

Hi George: Deferred Inbox - That's wicked! I implemented it right away, and am really enjoying batch processing my emails now. Thanks for the tip.  
  
For ticklers, I still use my favourite program MLO, but appointments go into Outlook that syncs with my BB.

---
