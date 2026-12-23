---
title: "Cel Rebuilt"
author: "Anicetus"
description: "The tiny yet mighty, sturdy and swift 3D printer designed and optimized to run at tremendous speeds - redesigned from the ground up to be totally parametric and to replace flaws in the original design."
created_at: "2026-11-13"
---

# November 14, 2026: Ordered new parts for the rebuild, began frame + z-axis

Today (well, yesterday) I started work on rebuilding the Anicept Cel. My original design + build had many flaws, which I'll be addressing and fixing as I completely revamp the design to be parametric, to look nicer, and, ofc, to function better. So far I've remade the frame–I spent a lot of time sketching the 4040 alum. extrusions that I maybe shouldn't have... constraining the whole thing turned out to be more complex than I'd thought it'd be. Oh well, it's done now. I've also started remaking the Z axis, which is probably the area that needs the most reworking. I'm creating a proper gear belt tensioning system (which the last desperately needed) to make installation way easier, and I'm making the motor box waaaay better looking by cutting down on its unnecessary bulk. Here's what I've got so far:

![](https://fabricate.hackclub-assets.com/7e48e375a3c88e524a8951a6369435ea63461a66989d08e19d8118a5fe29fb6a/image-png/image.png)

![](https://fabricate.hackclub-assets.com/33f8eb1d727bdc70e0e0d5b8f3b33b41b359edc3b5ce36edfa589f2756137866/image-png/image.png)

I took a lot of inspiration from kevinakasam's belted ender 3 design in terms of the motor box, but I do still, of course, plan to make it entirely my own. As an aside:

![](https://fabricate.hackclub-assets.com/d514c3f79287acb53eb2d9a57c2a63383f21e34bd7bf495636770e9a145b88e0/image-png/image.png)

i hate you, aliexpress

**Total time spent: 2h**

# November 19, 2026: A bunch of Z axis redesign work

Over the past few days (retroactive journaling my beloved) I've been continuing a ton of work on the z axis, and like absolutely locking in to almost complete the bottom motor base thingy. I first moved it to be at a 45-degree angle, so that the motor can tension downwards and away from the pulley, rather than sideways to do basically nothing like the previous design did. I setup a 10mm motion range and modeled belts for the tensioned and lax positions to see exactly where it needs to be put to have a range from about 190mm belt to 210mm belt. I had to tweak the dimensions of what I did last time somewhat and move the motor backwards, but it should be fine; the modeled motors are longer than the ones I actually have, but I'm still making sure the design supports these larger kinds. I took measurements from the previous design to see how much room is between the big 80T gear and where the belts connect to the x axis for two reasons: first, to see how much vertical space I have to accommodate the motor having downward travel room, and second, to shorten the main Z belt length. I want to shorten this so that I'm able to use the belts I've already cut in a traditional wrap-around locking style; here's my old design:
![](https://fabricate.hackclub-assets.com/dcae620fe876848e8be3829d8fd251a63c60b438a00263f03814fff0f6d31218/image-png/image.png)
And what I'm going for this time:
![](https://fabricate.hackclub-assets.com/c5b4e4ef433565bceacdb9875ba21fe6406ff297ce24cd46e1d33e39013f1447/image-png/image.png)
(Images from https://drmrehorst.blogspot.com/2018/12/another-interesting-3d-printer-failure.html)

The second image, of course, requires more belt length than the first. That's why moving the bottom pulley up is essential, and I was very pleased to find it can be moved over 30mm upwards! Since it's a two-way belt path, that's a total of 60mm of belt saved, or 30mm extra length on each end that goes into the clamping block. This, coupled with the probable shortening of the belt via the top pulley moving downwards, will make the Z axis way sturdier and more sound.

![](https://fabricate.hackclub-assets.com/3b9956a9aeebd105acb29d8819f2ce7112444ec27a0fee2d271d2872f33f57ef/image-png/image.png)

![](https://fabricate.hackclub-assets.com/e16fa172525a549804bc1e139b5925d1b3e919e355187e61d86d91d2528ffb59/image-png/image.png)

Anyways, I next began to mount the motor. Again, leaving a 10mm tensioning distance, I made a block that mounts onto the bottom extrusion and has a screw hole at the back for the M5 bolt that pulls the tensioning "hat" on the stepper motor. I made sure the screw had enough room to stick inside the tensioner when fully tight, but also to reach the nut when fully released.

![](https://fabricate.hackclub-assets.com/b1ae27e9df73b6ac226faac0544586e967ca4aeeceb4c6e45756e3fd3185e787/image-png/image.png)

![](https://fabricate.hackclub-assets.com/624dcfa4fd32425877c12c02d20ef46af4deed5edf5a6539383fe60eaa5b429d/image-png/image.png)

I gave the pulley system a mount of its own (to be attached to the neighboring extrusion and to the motor's mount), making sure to add tolerances between all the 3d printed parts and the pulleys themselves—something I neglected before.

![](https://fabricate.hackclub-assets.com/b909c3d563afc61dd2e0ff1541f33e6fd7511821130eff693b97c36b9efd71da/image-png/image.png)

![](https://fabricate.hackclub-assets.com/2d4087a64971a125859a32260ebb8925fa4a7385464a1e0d208d23b3d1970ac6/image-png/image.png)

Finally, I added a shroud to the whole shebang, complete with lil holes to align the pulley bearing setup and to access the tightening/guide screws on the motor mount.

![](https://fabricate.hackclub-assets.com/a35f642a2bc3cd2793cf73341d2082a1fb9fc089e9daef8f69aeb90ded97ba67/image-png/image.png)

So far, I haven't added anything to connect the 3D-printed parts together (excepting the screws for the motor's hat), so that's definitely something I'll have to do soon. I'll probably also add some decoration to the flat face on the side, and I'll almost definitely make the access holes on the shroud way smaller (I just used predefined lines from the 6mm screw head holes). It's really coming together!!

**Total time spent: 3h 30m**

# November 21, 2026: almost done with z axis motor block!

today i did exactly what i said i would! first i added decoration to the flat side face:

![](https://fabricate.hackclub-assets.com/c059a65424b417433d8e4e1df1d383e920d6ee607e0ec8246bd82d754ce0211d/image-png/image.png)

this was surprisingly difficult, as i'm not really used to filling in blank area like this, and i wasn't sure what design to make. at first i thought a stripey design would be cool, (it wasn't), and then i tried a concentric-style "ripple" pattern... but it looked like the twitter logo. so i decided to go basic and just wrap "anicept" with a funky shape. if it works, it works

next i made screw spots to mount the main motor piece:

![](https://fabricate.hackclub-assets.com/f6c7d26c173a92d668d2f6b9179119465bbc1accc6cedd445b3e7a27c66a3048/image-png/image.png)

as you can see, it screws onto the extrusion in four places, including directly bolting into the tapped end. I also added "teardrop" thingies to make sure that the screws fit easily and with plenty of tolerance.

I then added screws for the motor shroud, positioned on the inside of the sliding thingy: (when not tensioned, they're easily accessible)

![](https://fabricate.hackclub-assets.com/29df1fa0f3adad7dfcbed8cacef2fdb8c6a415b966cf1be61a2063ca39b299b9/image-png/image.png)

![](https://fabricate.hackclub-assets.com/4f1b8727866fb2b3f45cd71d4c05c8a61c0dcd6869dfe2a104ae8194be6d154b/image-png/image.png)

these were the only spots that I found for screws, but I think it'll be enough, since the shroud won't bear hardly any force—the tension from the gear reduction will counter the tension of the z axis belt, if anything.

my next order of business was mounting the gear reduction holder. I'm not actually sure whether I'll connect this piece to the main body... ehhh i probably will somehow.... but anyways I'm planning to use two m5's and two sliding t-nuts to connect it to the vertical extrusion. I haven't modeled this yet, but I did pave the way for it by figuring out what it's gonna look like.

![](https://fabricate.hackclub-assets.com/9ec7a561604ab744e8c884de627a2610183a5fa61648de7139354db1c8261aaa/image-png/image.png)

I'm planning to extend a lil bit off of that flat surface (don't worry, that's not the flat surface for printing on) outwards for those two m5 screws, so that i can install the thing up high on that extrusion, mount the whole gear reduction setup (except for the shroud), and then drag the whole thing down, tighten the m5's, and connect it to the already-mounted main body (which has the motor already in place). then I'll add the shroud and tension the motor, and voila, 'tis assembled

idk i'll figure out how ima attach the main body and the pulley holder soon; I figure I'll probably be moving the main body's bottom middle mounting screw over a bit to allow room for installing heat set inserts and such

**Total time spent: 3h**

# November 22, 2026: finished z motor block :yay:

today i finished up the z axis motor block thingy! first i changed the pulley reduction holder thingy to extend outwards and have a lil attachment screw:

![](https://fabricate.hackclub-assets.com/093526c283852196194a8a4473b9d3a559faf4952775de6b24fe6c1d4ce0d991/image-png/image.png)

![](https://fabricate.hackclub-assets.com/ee53a722fe58d64874a721eebbcc75dd6e08cece915621ce8245e61733580971/image-png/image.png)

and then i added some mounts onto the extrusion, making sure the screws are accessible from the back even with the motor in place.

![](https://fabricate.hackclub-assets.com/52d8d81a68921ff4232300d8e2a69023feaaa6a8b66ad486a29798d50feda39b/image-png/image.png)

I then added screws for everything:

![](https://fabricate.hackclub-assets.com/022177595a80a95419cb1317eb86804f24c9dd11c203c72b57ed46bcfcdcf499/image-png/image.png)

![](https://fabricate.hackclub-assets.com/1c32eaabb2d3d9b2eaf42d4b402c2ba2783aee4de257713eb22f8eab4b91e76e/image-png/image.png)

![](https://fabricate.hackclub-assets.com/6cf0b2592cd44e7748793de5479e01e7259289062c3481a98874a4e4c5878c2d/image-png/image.png)

and i mirrored it onto the other side! I had to rigid group the mirrored side though, because fusion doesn't mirror constraints and i don't wanna remake em all

![](https://fabricate.hackclub-assets.com/3699d984ea24c5af17e9f31d4fdc3efb74bb69bfae60cd50f465991258105c66/image-png/image.png)

next I experimented with the animation feature to try and make an assembly video, but it was pretty tedious moving each component around and organizing the times and whatnot. I may do it in the future, but not right now... it was really good to learn how it works though! it's pretty simple

![](https://fabricate.hackclub-assets.com/87dbcf03b5f5ac8c19b65cc092934fc91020ac10abfd0798a481666effcc1f1c/image-png/image.png)

![](https://fabricate.hackclub-assets.com/b6a26e381e59dc786848012d93381267d0217af2e7c582705deb69dae097f119/image-png/image.png)

**Total time spent: 2h 24m**

# November 29, 2026: completed z axis

i've finished the z axis! that just means making the lil top pulley holders. i'll let the pictures speak for themselves:

![](https://fabricate.hackclub-assets.com/096a565eb234a7ee5706fdfa48a6cb5a2e2b3a867afae448b06558c6f8cdac6a/image-png/image.png)

![](https://fabricate.hackclub-assets.com/a04a2a37b533fa624bed24e140e537797eecd2896255dd4473491e9628b8de4b/image-png/image.png)

![](https://fabricate.hackclub-assets.com/146dab08a9a557cfbbea0cff9781505007ba542481f3bf925dca51e0fd96433f/image-png/image.png)

![](https://fabricate.hackclub-assets.com/8165816e5c624d73d55246222b02e6cfe3a6681a9182a699c902d94b7ac52aa1/image-png/image.png)

![](https://fabricate.hackclub-assets.com/b15428310b948a62a6f8edfba6929a9d07a3e4520d744298a957a774563ca8ba/image-png/image.png)

![](https://fabricate.hackclub-assets.com/93894bb3fe287193f0abc8ab14d7d307319cfd9ae860197594fce1750db4bede/image-png/image.png)

so how are these different from the old versions? first of all, they're quite a bit lower down, thus closer to the bottom motor blocks, making the entire z axis setup require much less belt length. not much about the actual tensioning is much different, though; the max theoretical movement range is slightly larger, from 6 to 8mm. additionally, I fixed an issue where somehow the belt was rubbing against the walls, bending it slightly; however, most of the changes are aesthetic. everything is a lot rounder and more chamfered, giving it both extra strength and obvious coolness >:D

it also uses two m3 screws + t-nuts instead of one m5 to hold it to the crossbar on which it's mounted (along with the long m5 bolt that goes through the crossbar to the extrusion below it), hopefully not impacting its rigidity, while reducing the number of m5 screws needed in favor of my plethora of m3x12 countersunks.

oh yeah, the tensioning block also uses an m5 nut (like the z motor blocks do) for tensioning rather than a heat set insert, making it waay stronger, not to mention easier to assemble. the only drawback here is that a nut is 4mm thick, while an insert is 8mm thick; thus the tensioning screw has half the nut to possibly hold, which partially decreases its maximum tensioning range. I don't think there'll be an issue, though, as the previous design had way more than enough range, and the new one has optimizations to counter the lessened range.

yippee! maybe printhead time now????????? :fear:

**Total time spent: 2h 30m**

# December 6, 2026: working on x axis

ok welp retroactive journaling time

a few days ago i decided to start working on the x-axis next, since it connects directly to the z axis and impacts the printhead and y axis. naturally, I first made the lil thingies that connect the x to the z:

<img width="1027" height="690" alt="image" src="https://github.com/user-attachments/assets/9cd2c575-a2bb-4906-9746-518a1fb50aab" />

<img width="619" height="636" alt="image" src="https://github.com/user-attachments/assets/5b43f8b3-a324-452a-9ba3-e396ebb7d71c" />

the belt wraps around those two little pegs from either side, with the teeth looping back around to mesh together and lock it in place. infinitely better than the last design. the end cap (seen in the first img) is held on by two screws--but wait, where do those screws go????? actually, those pegs are hollow: the flat face in front is only 0.3mm thick, and is a "sacrificial layer"; when 3d printing, it lets the part stick more wholly to the bed, but can be easily punctured with a screwdriver for assembly. I used the same tactic here:

<img width="1052" height="696" alt="image" src="https://github.com/user-attachments/assets/0ff2bc55-40e7-47fa-b10a-0f4c22abce27" />

<img width="1027" height="815" alt="image" src="https://github.com/user-attachments/assets/9cf95be5-981c-4371-bf68-302b5a614d32" />

these two little slots are for M3 nuts. they slide in and the long screws from before grab onto them. I'm planning to use M3x30s for this, so that the bolt can protrude through the length of the part and give it some more stability. but to stick so far in, it has to go past the nuts; thus a floating hole is required. floating holes are problematic since they normally require supports, but support generation and removal from that small hole can be really difficult. and so, instead of printing a hole on thin air, it's smarter to print a single layer of a full bridge, and then printing the hole on top of it. then it can, again, be punctured when it's assembled.

anyways, I next made the thingy that connects the linear rails to the Z axis:

<img width="1471" height="824" alt="image" src="https://github.com/user-attachments/assets/913f9951-7d04-4fa9-9441-6d9ca0ca239d" />

this was pretty basic. the only difference from my previous design (other than the beautiful chamfers of course) is that it doesn't hug the back of the linear rail. why? assembly. the last version used an incredibly dumb method of installing the x axis: the x extrusion must be installed onto its holder first, or else the mounting points will be covered up. therefore the entire x axis should be put on in one piece, and if the top crossbar is already in place, that means putting it on from the front. of course I didn't realize this, so I prevented it from being assemble-able from the front by adding portions that cover the linear rails from the _back!_ this forced me to install the x axis at the same time as its linear rails; along with the frame, before the crossbar is installed. ideally the z axis is installed before the x, so forcing the entire x installation before the z _can_ be assembled (requiring parts mounting to the crossbar) is silly.

so I fixed it!

something I also fixed was the print orientation of this piece. image for context:

<img width="1447" height="817" alt="image" src="https://github.com/user-attachments/assets/25d7f4ea-b0c7-4187-884a-97b3ff129d07" />

the original design split this into two parts: the piece connecting to the linear rail & wrapping around the front, and the piece that's currently sticking out from the front face and has the motor screw holes. thus, the first piece was totally flat on the front, perfect for 3d printing on, right? wrong. this puts a layer line right at the spot where it juts out at a 90-degree to connect to the linear rail, making it far weaker and prone to snapping under stress. and so, I took measures to make sure it can now be printed in the orientation of the above image; so that the extrusion line wraps right around, combining it into a perfectly intermeshing piece. The only concern here is aesthetics: see that lil chamfer at the bottom left? the original design used a much, much steeper overhang: since it was printed flat, it didn't matter. but now I'm forced to keep it mostly flat down there, and that chamfer is the most I can afford to pull off the build plate. it looks boxy, it looks kinda silly, but functionally it's far superior. I'm hoping to improve it as I keep chipping away at it, and I don't necessarily think it'll look _bad_, but it might have looked better.

im ngl the thought processes I've had while making this thing are way too long and complex to express in a simple devlog. I wish I could upload my thoughts to github, but, seeing as that's impossible, this will have to suffice.

**Total time spent: 5h**

# December 14, 2026: finished x axis

ok welp retroactive journaling time x2

over the past few days, I've finished the x axis! the left side was pretty easy to complete; I just carved out the motor hole + belt path, made an outer shroud, and polished the whole thing up over a ~1.5 hour sitting:

<img width="1283" height="646" alt="image" src="https://github.com/user-attachments/assets/0357bf0c-2aaf-42b3-9cd8-eee00da22885" />
<img width="1261" height="629" alt="image" src="https://github.com/user-attachments/assets/2e91d08c-73e8-4756-a6bb-30bb0547d175" />
<img width="1306" height="676" alt="image" src="https://github.com/user-attachments/assets/7a5c0994-700e-4d2d-ba25-24bcc7eb75a0" />

this screw here isn't new from the old design, but i made it look much nicer:

<img width="1086" height="658" alt="image" src="https://github.com/user-attachments/assets/ca62498f-b6e9-4422-9992-dfb1bb28cc72" />

coolio. next, I mirrored all this to the other side, and began the reshaping. I deleted all the mirrored chamfers and such that would interfere with the tensioning system, then started some sketches of generally how I thought it might work. determined to make this tensioning system far better than the previous (even though I haven't really had any issues with the last one), I looked around for the best motor-side tensioner design. I came across this one: <https://www.printables.com/model/338646-nema-17-stepper-motor-bracket-mount-belt-tensioner/>

it looked quite nice. a screw on either side of the motor seemed firmer, but at the same time i was skeptical about uneven tensioning, or when one screw is tightened more than the other. as I figure it, lots of people use two-screw tensioners (enough for them to be recommended & popular), so it can't hurt me either.

on a related note, yes I would jump off a cliff if everyone else was. resistance to the tension of peer pressure is not one of my strong suits.

however, resistance to the tension of 3d printer belts _is_, and so I modeled my own version of the printables above (which was, sadly, designed in tinkercad). I backtracked from the rough alternative model I'd already had...

<img width="1114" height="649" alt="image" src="https://github.com/user-attachments/assets/6259cda4-c2c9-419b-b2df-80b14d6455e2" />

...and designed this beauty.

<img width="1122" height="655" alt="image" src="https://github.com/user-attachments/assets/7851232e-c6d8-44d2-9c37-1f80f7019554" />

<img width="1393" height="679" alt="image" src="https://github.com/user-attachments/assets/27e0b4bf-77bc-48e3-872f-0d4589ca8eda" />

<img width="1400" height="685" alt="image" src="https://github.com/user-attachments/assets/eaca8bc2-f831-4b5a-abc8-4cf46ef0b06d" />

<img width="1151" height="684" alt="image" src="https://github.com/user-attachments/assets/831899fe-471a-4a94-bc2c-e33edee59bb0" />

<img width="1180" height="647" alt="image" src="https://github.com/user-attachments/assets/52126539-06d8-4f6f-92b1-dcc3d516a3a5" />

I then gave it a shroud with my logo:

<img width="1021" height="650" alt="image" src="https://github.com/user-attachments/assets/ccdc4df6-a472-4c30-b940-889ad949e75b" />

This was surprisingly pretty difficult, and not for any good reason. The objectively bad reason was that these chamfers:

<img width="909" height="635" alt="image" src="https://github.com/user-attachments/assets/744a347c-09bf-4e85-b03e-70a4c8e6fc91" />

didn't want to function at all, let alone properly. my first idea was to print the thing on the flat face flush with the front of the main piece, but I quickly decided against it after I saw all those bridges. it's indented like that to make room for the lil circular bulgy bit (technical term) of the moving motor block. anyways, it took a lot of errors and warnings to get the chamfers where they are now (don't worry, the timeline is all cleaned up), and you can now scarcely tell anything malicious happened at all.

<img width="1054" height="669" alt="image" src="https://github.com/user-attachments/assets/990e6924-10a3-43e2-aa45-288e15f256fe" />

the lil flat extendy bit (again, a technical term) connected to the shroud is for covering the unsightly hole in which the motor tensions, and also to provide a flat face for the part to print, upright, on.

<img width="1135" height="686" alt="image" src="https://github.com/user-attachments/assets/e91a97f3-55ac-4b72-addd-8aa0b66dd787" />

I added chamfers onto the protruding segments of my logo here to make printing vertically easier. ideally they won't affect its appearance overmuch.

oki doki awesome sauce, time to do printhead ig

**Total time spent: 4.5 hours**

# December 22, 2026: began printhead and y axis

hai peoples

retroactive journaling time x3

## printhead

since finishing the x axis, I've begun figuring out how the printhead's gonna work. i figured to use the same components as the original design (orbiter v2 extruder, lancer long hotend, cr touch probe, 5020 cooling fans, 3010 heat sink fan) and started deciding how to arrange them best. i thought about having the 5020 cooling fans horizontal, so that they can point inwards towards the nozzle for better direct cooling. however, I was having quite a lot of doubt regarding sheet cooling vs direct part cooling; that is, how best to cool ABS, which likes general broad cooling more than local, high-pressure airflow near the nozzle. the typical solution here is to have big fat fans mounted on the gantry or similar, like the LH Stinger does, pointing towards the bed and blowing a ton of air all spread out. but then you still need printhead-mounted cooling of some sort. after much deliberation and asking around in the Ice Cream Factory discord server, I came to the conclusion that my best option is to buy nice big sheet cooling gantry fans (which can double as bed fans to help with chamber temps), and then to mount two 4010 radials which I already own onto the printhead. the 5020s can go cry in a corner ig. I got lots of useful information from @MetricTonsofCooling, who brought to attention that the two 5020s mounted on the printhead would be quite a lot heavier than two 4010s—not ideal for a high speed x axis. besides that, the 5020s were decently overkill for ABS given the sheet cooling. the 4010s should hopefully still be sufficient for PETG and/or PLA should I print those as well. I can't mount them horizontally, however, due to a simple fact pertaining to the resulting intersection into the gantry:

<img width="983" height="664" alt="image" src="https://github.com/user-attachments/assets/cf4c2cc8-3ff9-490f-a72f-ef71262cb71c" />

oh well. the dragonburner uses upright 4010s; I should be fine.

while I was at it, I also researched CPAP. I'd always thought it was super expensive n stuff, but after actually looking around, it's really not that bad at all. really the main reason I'm not using it now is I'm scared of designing CPAP ducts.... maybe later. anyways I found some 7530 gdstime fans for a pretty good price that would fit well on the gantry, and I think they'll have ample airflow. the LH Stinger uses two 9733s for its 235mm bed, so I think two 7530s for a 180mm bed should work alright. 9733s are more expensive and draw a bunch more power, although they do have about twice the airflow and twice the pressure. but my guess is they'd be overkill for this small bed printing ABS, which of course doesn't need a whole lot of cooling anyways.

<img width="1567" height="766" alt="image" src="https://github.com/user-attachments/assets/fb1812dd-7fc6-4cd0-a3a2-9c0414d4b5d7" />

all that said and done, I finally arranged the printhead components coherently:

<img width="1057" height="692" alt="image" src="https://github.com/user-attachments/assets/fca217ac-0cef-401b-97de-096dd670a739" />

<img width="938" height="675" alt="image" src="https://github.com/user-attachments/assets/e97397da-4e13-4c42-9f31-398a6f9f05f2" />

around this time I also started a tally of the screws I'm using. I did this for the simple purpose of trying not to... well... run out. my screw supply is ever dwindling, leaving me to minmax the sizes I'm using. so far I have something like this:

<img width="839" height="816" alt="image" src="https://github.com/user-attachments/assets/701fec2c-a642-41d8-b0e7-0fb03b34607c" />

right now I'm in M3x22 and M3x30 deficit. I have some extra 22mm's that I can use, but the M3x30s are a little concerning. the old printhead uses four of them, so I think I can nab two of them for use elsewhere if I work it out right. who knows, maybe I'll find some scattered around my room.

however I think I'll quite likely end up buying a bunch of screws with my order of sheet cooling fans. I'll wait until I'm more finished with the design to do that, in case I find I'll need anything else. motor heatsinks would be a nice touch. perhaps I add some 4010 axial fans too.

as an aside: as I'm writing this, I'm doing more research into active nema 17 cooling. I found heatsinks on aliexpress that are super cheap and look good, as well as a [printables design](https://www.printables.com/model/529359-nema-17-heat-sink-and-fan-mount) for a 4010 fan mount utilizing that heatsink. it's designed to be mounted on the bottom of a motor, so it'll work well on the cel's y axis, but not the x; at its closest to the bed, the motors are sorta in front of the z axis system. so I think I'll make a lil side mount and attach the heat sinks on the sides of the motors.

ANYWAYS I was looking for 4010 axials and found some cheap ones that I'd recognized I'd gotten before. when I looked at reviews, I found myself!! TWICE!! I'd gotten the fans twice before and left a review each time lolll

if you can find the fans I'm talking about and show me my reviews I'll give you a virtual cookie.

## y axis
 
alrighty, now for the Y axis. so far I've just made the bed mount, but it's looking very nice.

<img width="1159" height="627" alt="image" src="https://github.com/user-attachments/assets/5350954d-d599-45ec-ab3a-3703d1a387b8" />

mm yum

this time I've actually modeled the magnetic sheet and the PEI build plate too! and added a cheeky "Anicept" hehe

<img width="1109" height="621" alt="image" src="https://github.com/user-attachments/assets/35e7879d-65ad-40bb-b5e0-02f96f3fc6ff" />

<img width="1065" height="677" alt="image" src="https://github.com/user-attachments/assets/350439e5-844e-45c5-a5b8-65ca1dac53d8" />

<img width="1060" height="649" alt="image" src="https://github.com/user-attachments/assets/2760953b-16a9-4e50-84e6-d0cf01654658" />

<img width="1068" height="680" alt="image" src="https://github.com/user-attachments/assets/6904e703-f6db-4592-9c6b-5d4ed1bc0431" />

I think you can kinda see how the belt goes in from the bottom, wraps around that lil bottom piece with the nuts in it, and goes around to be clamped down by the... clamp... up top which has the screws that go into the bottom nuts. I took heavy inspiration from the LH stinger here, minus the two separate chassis pieces and the bed tensioner.

one think I was a lil concerned about here was the bed travel; would it be able to go like 100mm in each direction? or would the lil extendy bits under the chassis go past the extrusion it's on, and collide with the motor mounts?

<img width="990" height="535" alt="image" src="https://github.com/user-attachments/assets/4e9b88aa-13a0-4387-aaf8-0a632dfc2570" />

never fear, we're all good!!

after having modeled the bed and stuff, I'm looking at a total Z axis travel of 173mm. totally respectable in my opinion. it's a little on the short side, but I shouldn't be printing anything that tall anyways.

alrighty i think that's it. I'll keep workin on the printhead methinks, and then I'll do the y motor mounts. and that'll... kinda be it

oh wait no it wont i've gotta do the gantry fans lol

mk bai

**Total time spent: 6 hours**
