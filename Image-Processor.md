# Summery and Scope
This subsystem is responsible for processing selfies taken by the user from the GUI, detecting the face and generating outlines of the key facial features for the UR3 to draw.
### Scope
* Detecting a single face from a selfie
* ...

# Subsystem Architecture
The image processor is library of functions that detect, clean and process a face from the obtained image. Being a library makes it modular and allows us to track where any issues with the overall processor come from, as well as allow the implementation with the rest of the project to be flexible, i.e. can leave out certain steps for initial tests and optimise them later as we did with the create canvas function.
### Structure
_input image_ -> **DetectFaceEdges** -> _processed edge image_ -> **NoiseReduction** -> _clean image_ -> **CreatePoster** -> _poster_ -> **ComputePaths** -> _cartiseian paths for planning_
 
### Detect Face and Edges
This section uses Haar Cascade frontal face detection from ... to detect the face and canny edge detection to convert it to edges.
![FaceAndEdgeDetection](https://github.com/foolofato0k/Robo-Studio2/blob/main/docs/images/FaceAndEdge.png)
### Noise Reduction
The detected image 
rather than removing noise as we are already applying gaussian blur to smooth out the features, and in experimenting with other methods we found that they reduced alot of the detail of the facial features we use morphology to combine them with nearby edges.
note: Need to put reduce more by deleting smaller edge groups first.
### Create Poster
establishing the canvas size and adding text
### Compute Paths
Converting the edges to vector paths in carteisan form that can use used for path planning. This is done by first grouping the detected edge points and then converting them through PyPotrace.

![getting paths](https://github.com/foolofato0k/Robo-Studio2/blob/main/docs/images/getPaths.png)

# Challenges and Future Improvements
- Creating a relatively noise free image while also retaining the features that make a face distinguishable.
- Background noise - background removal would be something we implement in the future so that we could relax the face detection and maybe even detect multiple faces.
- edge detection is sensitive to complicated lighting
- multiple faces

# Subsystem Tests

### Testing Face and Edge Detection Accuracy
overlay image here
### Testing Noise Reduction
Example of what that looks like practically
### Testing Path Conversion
still need to figure this one out properly
## Running the tests
The tests are set up in a jupyter notebook with explanations