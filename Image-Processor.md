# Summery and Scope
This subsystem is responsible for processing images from taken from the GUI, detecting the face and generating outlines of the key features for the UR3 to draw.

# Subsystem Architecture
## Detect Face and Edges
This section uses Haar Cascade frontal face detection from ... to detect the face and canny edge detection to convert it to edges
## Noise Reduction
rather than removing noise as we are already applying gaussian blur to smooth out the features, and in experimenting with outher methisds we found that they reduced alot of the detail of the facial features we use morphology
## Canvas Creation
establishing the canvas size and adding text
## Compute Paths
converting the edges to vector paths that can use used for path planning

# Challenges and Future Improvements
- to create a relatively noise free image while also retaining the features that make a face distinguishable.
- background removal - would be somthing we implement in the future so that we could relax the face detection and maybe even detect multiple faces.

# Subsystem Tests
aaa
## Running the tests
The tests are set up in a jupyter notebook with explainations

# Integration
The image processor pipeline is a library that the processing node imports to access the functions

