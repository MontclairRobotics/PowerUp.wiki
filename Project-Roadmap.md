I'm just trying to get the ball rolling. Consider this to be a "mockumentary" of the real design document.  

# Basic Design Philosophies:
(for now in no particular order)

## Hardware Configuration Class:
In order to support consistency across multiple versions code being developed, as well as, providing a single place to coordinate all physical/electrical configurations a hardware configuration class will be created. 
This class contains: 
### enums for each port type (CAN device id's, PWM ports, Digital I/O ports, etc.) 
enums are used to provide strongly typed values that can be enumerated in single location making it easy to check for duplicates. Any other form that provides a strongly typed easily sequenced values would be acceptable. 

### Higher level objects that are completely hardware dependent. 
For example, in a Sprocket project, the Motor, Module, and DriveModule definitions could exist here. The notable exception should be any binding between devices that could vary from different robot programs/versions using the same physical robot. 

## Sprocket:
(Just taking a position here, feel free to disagree.)
The program will be based on the Sprocket framework. Wherever appropriate Sprocket tools will be used to develop and "wire" components. Where needed Sprocket will be extended and/or functionality will be replaced. These extensions should be segregated to make it easy to reuse and/or transfer into Sprocket. 

## Robot Class:
The class Robot is deployed to hardware. To handle multiple version of robot functionality in the master branch, the Robot  class should be an empty class which extends some other class containing the implementation to be used. 

Now just write it.    