The transmission system should be something that could be easily and fast adjusted. It should not be a button because I did not like the way it works. You cannot be precise by using to buttons.

`SeekBar` on the other hand is a UI item which could take almost any value as fast as the user wants. The `SeekBar` at the moment has almost 12 points of throttle reference. Whenever the user passes those points (either by dragging or by touching after them) the controller sends a request to the car that the steering wheel should change speed.

When the user releases the `SeekBar` (does not touch it) the default position will be somewhere at the bottom of the item. As a result it sends a request to the car to be neutral (neither throttle nor brake), it just is in freewheel situation.
As soon as the user touches the `SeekBar`it sends a request to the car to be still by applying the brakes. This could be helpful when the user wants to do a hill start.

## Forward

## Brake

## Reverse

## Cruise control

## Parking brake

## Handbrake