In this project we need to program a car with autonomous parking
We divide the project in a few steps:

## Step 1: Align the car
In this step we need to get the car near the next car and also get the car parallel to it.
We use the right laser information and compare the front and the back parts of the right side and also de distance in the middle to get close to the car. Also needs to be cautious about crashing the frontal right corner with the references cars.

## Step 2: Search the void
The next step is looking for a void where the cars fit, we use the np.min function to see if is any value less than the threshold no space available for parking but if there is not any object then the car can park.

## Step 3: Decide the references
If there are one car before, behind of both and depending on that call one function or other.

## Step 4.1: If both cars as references
Firstly we need to align the car with the before car and when the back of the car is next to the back of reference car and when that is reached then starts to turn to the right backwards so the back of the car gets in the space and when the front right corner is next to the left back corner of the car before then turns to the left backwards.

