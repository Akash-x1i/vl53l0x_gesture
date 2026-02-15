# Gesture Detection using VL53L0X



[![alt text](images/image.png)](https://www.linkedin.com/posts/akashbauri_just-a-small-weekend-project-i-had-two-activity-7428888244454322177-S8OV)

LinkedIn Post: https://www.linkedin.com/posts/akashbauri_just-a-small-weekend-project-i-had-two-activity-7428888244454322177-S8OV

Just a small weekend project.

I had two VL53L0X sensors lying around, so I soldered (yess, soldered! I don't really like messy jumper cables) them to an Arduino Nano and hooked it up to my laptop. Opened the serial monitor plotter to look for patterns to detect hand waving. The idea was: the sensor on the side where the hand comes from should detect first, then the other one.

But I couldn’t see any clear pattern.

The problem was the sensors were too close to each other with basically zero gap. And I actually did that on purpose because I wanted to test this setup for a future project. So yess, this setup doesn’t work.


For a moment I thought about using ML, but my goal was clear from the beginning — to hard-code the logic myself and not use AI.
So I kept trying for a few more hours.

Now it’s working :)

Yes it's buggy and slow. But it works!
I might spend a few more hours to make it more reliable and faster.