# Gesture Detection using VL53L0X

<iframe src="https://www.linkedin.com/embed/feed/update/urn:li:ugcPost:7428888243468660736?compact=1" height="399" width="504" frameborder="0" allowfullscreen="" title="Embedded post"></iframe>

just a small weekend project.

I had two VL53L0X sensors lying around, so I soldered (yess, soldered! I don't really like messy jumper cables) them to an Arduino Nano and hooked it up to my laptop. Opened the serial monitor plotter to look for patterns to detect hand waving. The idea was: the sensor on the side where the hand comes from should detect first, then the other one.

But I couldn’t see any clear pattern.

The problem was the sensors were too close to each other with basically zero gap. And I actually did that on purpose because I wanted to test this setup for a future project. So yess, this setup doesn’t work.


For a moment I thought about using ML, but my goal was clear from the beginning — to hard-code the logic myself and not use AI.
So I kept trying for a few more hours.

Now it’s working :)

Yes it's buggy and slow. But it works!
I might spend a few more hours to make it more reliable and faster.