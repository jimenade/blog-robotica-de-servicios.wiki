The goal of this project is to program a car capable of performing an autonomous parking maneuver.
To achieve this, the development process was divided into several structured stages, each addressing a specific part of the task.

## Preliminary Step: Detection of Lateral Objects

Before starting the alignment process, the system first analyzes whether there is an object — typically another car — located on the right side of the vehicle.
This verification is carried out using the right-side laser sensor data, evaluating whether any obstacle is detected within a predefined distance threshold.

* If a vehicle is detected on the right side, the system proceeds with the alignment phase (Step 1).

* If no object is found, it implies that the car is not positioned next to any parked vehicle, and therefore the algorithm skips directly to Step 3 (Reference Identification) to determine the parking configuration.

## Step 1: Car Alignment
In this step we need to get the car near the next car and also get the car parallel to it.
We use the right laser information and compare the front and the back parts of the right side and also de distance in the middle to get close to the car. Also needs to be cautious about crashing the frontal right corner with the references cars.

## Step 2: Void Detection
Once the car is aligned, the next step involves searching for an available parking space.
Using the laser scan data, the algorithm applies the np.min() function to determine the minimum detected distances.
If the minimum value is below a certain threshold, the system interprets that the space is occupied and unsuitable for parking.
Conversely, if no obstacles are detected within that range, the area is identified as a potential parking spot.

## Step 3: Reference Identification
After locating a possible parking space, the system determines the reference configuration — whether there is a car in front, behind, or on both sides of the parking gap.
Depending on the detected situation, the algorithm calls the corresponding function to execute the most appropriate parking strategy.

## Step 4.1: Parking with Two Reference Cars
In the case where the vehicle has both front and rear reference cars, the following procedure is applied:

1. The car first aligns itself with the front reference car.

2. When the rear of the autonomous car becomes aligned with the rear of the front reference car, the system initiates a reverse right turn to move the rear of the vehicle into the parking space.

3. Once the front-right corner of the autonomous car becomes aligned with the rear-left corner of the front reference car, the system switches to a reverse left turn, finalizing the parking maneuver smoothly within the available space.

## Step 4.2: Parking with Only a Rear Reference Car

When there is only a car behind acting as a reference, the vehicle performs the following sequence:

1. The car moves forward a short distance until reaching an arbitrary point determined experimentally (approximately 25 units).

2. Once at that position, it begins a reverse right turn, guiding the car into the parking space.

3. The system continuously monitors the distance to the rear reference car, maintaining it between 20 and 25 units.

4. When this range is achieved, the vehicle transitions to a reverse left turn, completing the maneuver and aligning itself parallel within the space.

## Step 4.3: Parking with Only a Front Reference Car

When there is only a car in front acting as a reference, the following process is executed:

1. The autonomous car first aligns itself with the front reference car while performing a rightward steering motion to reduce the lateral gap.

2. Once adequately positioned, it begins a reverse right turn to enter the parking space.

3. The car continues this motion until its front-right corner is close to the rear-left corner of the front reference car.

4. At that point, it switches to a reverse left turn, adjusting its orientation until reaching an appropriate final distance and alignment within the parking spot.
