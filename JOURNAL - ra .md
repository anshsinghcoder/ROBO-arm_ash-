---
title: "robo-arm-ash"
author: "rehann.shaikhh.02"
description: "a robo arm that can solder"
created_at: "2026-11-27"
---

# 2026-12-30: documentation 

**Total time spent: 1.75 hours**

### what did we do ?
- lovely journalling 
- created all the files and updated the repsitory !
(i forgot to record the part where i have to write the whole readme , will be adding few for that too )
- created the robot render 
![image.png](https://cdn.hackclub.com/01a2ca3d-4059-7b57-ac21-cf19a13d9d38/image.png)

# 2026-12-30: designed the pcb ! 

**Total time spent: 1.1 hours**

- when i went to create the repo , i got to know apparently i have created the scematic 
#### but somehow forgot to create the pcb 

- we fixed that quickly .
1. assigned the footprints 
2. created the layout 
3. wired everything and poured copper 
4. forgot to add holes so updated the schema 

![image.png](https://cdn.hackclub.com/01a2ca35-6322-7217-8150-d5a2e032da0b/image.png)

# 2026-12-30: coding firmware - the infinity stoness !

**Total time spent: 4.2 hours**

## what in the world happened ? 

- #### ok so getting the body and joints modeled was one thing, now it was time to actually make this thing move.

- jumped straight into the esp32 coding and yeah... it escalated real fast. ended up putting together around 1,400 lines of custom firmware covering 4-axis motion, forward and inverse kinematics, plus odometry for the wheeled base.

### what did i think would be the easy part ?
#### "just give it a target spot and let it figure out the angles" right ?

nopeee. inverse kinematics humbled me faSSst.
turning one target position into joint angles that don't make the arm tie itself into a pretzel completely fried my brain for a while. getting forward kinematics and inverse kinematics to actually agree with each other felt like arguing with a brick wall, and tossing base odometry on top of all that did not help my sanity at all! 

### how did we survive it ?
stopped staring at one chaotic blob of code and cleaned up the whole structure piece by piece.
stripped out the clunky project-specific headers so the repo actually looks clean, locked in the math loop for all 4 axes, etc. 

ngl seeing the firmware finally click together felt buttery smooth after the math nightmare.

![image.png](https://cdn.hackclub.com/01a2c9e4-adba-73ea-8d4c-45f9e8eb400a/image.png)

# 2026-12-30: the Endgame ! 

**Total time spent: 1 hour**

### really could not figure out how do i fit a motor joint at the right angle ad size such that our nema motor and the forearm stays paralell staright not having different horizons.

## did it anyways ha !

we created a motor clamp and also a soldering iron holdign clamp that exactly matched a certain solderign iron 

![image.png](https://cdn.hackclub.com/01a2c8b5-f314-736d-b42a-e536e1b78cd6/image.png)

# 2026-12-30: avengerssss assemble ! the scarier infinity war ..

**Total time spent: 1.65 hours**

## in this devlog we are going to explore how we aced the design !

- starting from assembling the base body and our motor mount , noticed it kinda was very unbalanced so i made a joint-like beam thats curved to support the mount and the arm but at the same time allows it to move 
- added tons of filletss

- made a support for the motor 

### i brought to life the biceppppp i call it arnold hehe . i really enjoyed designing them especially the bulges for better part joining ! 

- as usual i thought thats the difficult part but noppee. 

- matching the nema motor measurements , adjusting the head made smaller , then added a screw on clamp to hold our motor to the bicep joint went ahead and sketched the forearm too ! 

![image.png](https://cdn.hackclub.com/01a2c8b0-b90f-71ca-a206-02c42d2812cb/image.png) 

# 2026-12-30: the big suspense !

**Total time spent: 1 hour**

### something to understand is after the last two sessions i  went ahead and did a whole different project because i was scared af about how in the worls will i make the shape og the arm ! 

## what in the world just happened here ? 

- when i opened my last designs it had a few problems :
   1. my deadahh thought creating a cylinder and shaft = motor .. ik ik ik sad.
   2. i created the spot for bearing , plate for the bearing but made no bearing ! ughhhhhhhhh 
   3. after awakening i found out that current design actually had no way to place a motor or the electronnics etc in the bbulge because it can't be opened .


## how did we get out of that ?

- we took the design and made it better 
- created a platform for the motor , added spot for proper bearings , shell emptied the electronics housing 
![image.png](https://cdn.hackclub.com/01a2c8a8-9afa-7c7b-9ea4-789b0f85c13c/image.png)


# 2026-12-30: creating the motor mount 

**Total time spent: 0.65 hours**

## what did we do ?

- today i experimented with the tangent curve feature for the nice round co joined with the mount shape . 
- apparently i thought getting that would be the hardest infact i spent more time figuring out how the hell to match the motors screws , center shaft with the mounts balanced centers ... 

## (had to made it a bit off centre anywaysss ughhh)

![image.png](https://cdn.hackclub.com/01a2c89c-78de-7348-a096-15b17506b989/image.png)

# 2026-12-30: designing the base of the arm  ! 

**Total time spent: 1 hour**

## what did i do ? 

- went ahead with a cylindrical housing for our arm 
- it had a motor , with a shaft attached to a bearing , that helps the top plate  rotate around . 
- the electronics bulge was very cyberpunkyy ngl . 

### i had absolutely no problems it was a buttery smooth session 

![image.png](https://cdn.hackclub.com/01a2c897-693c-7ce0-9a02-02a42e43e05f/image.png)

# 2026-12-30: creating the cleanest schematic i made possibly ! 

**Total time spent: 1.7 hours**

## what we did 
- my idea for this arm was that we need typically 3-4 motors so . 
- in the centre we have legendary esp32 wroom and each of the 4 motors are getting power from A4988 lanes . 
- from what i understood it would work just fie with a 24v power input paired with a ams module and buck converter to manage power . 

## why its so neat 
apparently , i figured i can organize them into power , motors and brain sections do that i dont miss any small pins like in the 1st project or crerate a visual mess. 

## where i got cooked 
- power flags were a headache almost everywhere there was no power inputs we fixed it with power flag iterations .
- to get smooth motions i figured we should give every motor 100uf capacitor for steady power inputs not letting it move aggresively. 


(see the cool cad model later on hehe)


![image.png](https://cdn.hackclub.com/01a2c888-0f73-703f-bace-6b128273c34a/image.png)

