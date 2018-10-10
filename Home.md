## Short Description
This is the default controller for the [[RCCar|https://github.com/BILLyTheLiTTle/RCCar]]. Of course you are free to create your own controller (iOS, webpage, etc) but this controller is the default! If for any case you created a different kind of controller let me know about the repository and I am going to mention it as an alternative controller. 

## Requirements
The hardware requirements will be mentioned in each section. The software requirements are:
- [[Raspbian|https://www.raspberrypi.org/downloads/raspbian/]]
- Oracle JDK 8 or newer
- Most recent version of [[Kotlin compiler|https://kotlinlang.org/docs/tutorials/command-line.html]]
- Any other software needed is already included (pi4j library) or will be downloaded automatically (gradle) during the first run.

## Run
-##-

## Engine
The server listens for requests to change the engine state. Starting the engine works like a handshake between the client and the server. Stopping the engine works as a goodbye between the client and the server.

## Steering
The steering systems could be implemented in various ways. The most common ways are:
- Differential steering: You rotate the wheels with different speeds at each side of the vehicle.
- Skid steering: You rotate the wheels at both sides, but to the opposite direction.
- Ackerman steering: You point the front wheels at the direction you want the vehicle to follow.
I decided to go with the Ackerman steering, because the majority of the people find it easier. I also think that it is more fun to drive with this kind of steering setup. If you agree with me keep reading [[here|Steering]] but if you don't, I wish you luck in drifting with other steering setups!

## Transmission
This car is going to be 4WD (or AWD if I could). In order to achieve it I am going to use 4 motors. Anything less would be a compromise. There will be a difficulty about simulating the differential. Each speed must have a different speed according to the angle of steering wheel and not only! Keep reading [[here|Transmission]] to find out what is going on behind the scenes!

## Safety
Some times I noticed that the controller (handheld device) loses the WiFi signal for a short time period. Imagine what could happen in case you are in full throttle (with fasts motors), you need to prepare the car to attack to the corner and suddenly you lose connection. You have to build everything from the beginning! Keep reading [[here|Safety]] more information!

## Electrics
Who needs an RC car with small lights on it which cannot lights even themselves? The answer is obvious, everybody! This car is made to be fun. So, it will have some cheap LEDs on it, with a base circuit which could be easy understood and expendable. Read [[here|Electrics]] and let me light up your way!

## FAQ
Here you can find answers in questions that I had received a lot. I hope to receive more questions to add to [[this section|FAQ]].