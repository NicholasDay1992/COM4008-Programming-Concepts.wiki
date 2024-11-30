# Requirements

* The Defender should move left and right and be able to fire bullets
* Invaders must alternate direction as they move down the screen 
* Invaders speed of travel should increase as fewer remain and levels progress
* Shields should crumble as they shot by both the Invader and the Defender

# Design 

[use case link](https://github.com/NicholasDay1992/COM4008-Programming-Concepts/blob/main/14%20Design/Use%20Case%201.png)

![use case](https://github.com/NicholasDay1992/COM4008-Programming-Concepts/blob/main/14%20Design/Use%20Case%201.png)

![class diagram](https://github.com/NicholasDay1992/COM4008-Programming-Concepts/blob/main/14%20Design/Class%20Diagram%201.png)

# Testing

An example test case would be to ensure that the defender does not go offscreen when moving left: 

![left_most](https://github.com/NicholasDay1992/COM4008-Programming-Concepts/blob/main/16%20Test%20Driven%20Development/invader%20left%20most.png)

To save having to continually test left and right boundaries every time, I set up some unit tests. 
First time I ran the tests, the left boundary failed, as seen here:

![pytest1](https://github.com/NicholasDay1992/COM4008-Programming-Concepts/blob/main/16%20Test%20Driven%20Development/test_player%201.png)

This issue that caused was that 0 was not being detected due to the comparison operator >= being used rather than >.  Therefore, with this rectified, the unit-test re-ran successfully next time:
![pytest2](https://github.com/NicholasDay1992/COM4008-Programming-Concepts/blob/main/16%20Test%20Driven%20Development/test_player%202.png)
