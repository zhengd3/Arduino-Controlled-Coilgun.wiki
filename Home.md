![](https://i.imgur.com/Tf4mxLo.png)
_Team Coilgun (Dai Hong Zheng (Left), Yulong Wang (Middle), HyeJun Park (Right))_

[**[VIDEO DEMO]**](https://www.youtube.com/watch?v=Lzz16Oy43DM )

[**[PROTOTYPE I DEMO]**](https://youtu.be/geJQ8he52pU)

# Introduction
**What is a Coilgun?**

Before we get into the objective for our project, let’s talk about what is a coilgun. A coilgun is a type of projectile accelerator consisting of one or more coils used as electromagnets to accelerate a conducting projectile to high velocity. When a coil is driven by the current, it becomes a magnet which will pull conducting metals into its center. One thing to keep in mind is that if the coils is kept on, the coil will keep the projectile in place, therefore the coils needs to be switched on and off in a precisely timed sequence, causing the projectile to be accelerated quickly along with the barrel via magnetic forces. A typical coilgun will look similar to figure below.

![](https://upload.wikimedia.org/wikipedia/commons/f/f7/Coilgun_animation.gif)

# Objective

Now that we have a basic understanding of what a coilgun is, let talk about our objective. Our objective is to use Photoelectric sensor controlled by an Arduino Uno to turn the coils on and off. As the sensor detects the projectile, it will send a HIGH from the Arduino to the comparator, then the comparator will amplify the signal to turn the MOSFET. After a set time, the Arduino will send a LOW to turn off the coil.

***
[**Next Page**](https://github.com/zhengd3/Arduino-Controlled-Coilgun/wiki/1.-Components)