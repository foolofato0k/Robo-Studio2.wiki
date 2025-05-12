# Gui Subsystem 

# Summary and Scope

This page describes the Robo‑Da‑Vinci GUI subsystem, a Tkinter interface that captures user selfies, previews contours live, allows countdown and style selection, and publishes confirmation for path planning.

## Scope:

* Launching and visualizing live vs. processed camera feed
* User controls: countdown timer, style dropdown, capture/retake
* Publishing confirmation messages and saving captured images
* Displaying a progress bar for processing stages

## Subsystem Architecture
The GUI subsystem is implemented as a single ROS 2 node that cleanly separates user interface logic from message publishing, it consists of:

* PhotoGUI: Tkinter-based interface handling live camera preview, countdown, style selection, capture/retake, and progress visualization.
* PhotoPublisher Topic: ROS 2 topic that is published from the GUI, publishes a std_msgs/Bool on the photo_confirmed topic, and triggers path planning processing.

## Structure

1. Requirements: system, ROS 2, Python libs, webcam
2. Running: build, source, ros2 run command
3. UI Elements:
    * Live camera pane
    * Contours pane
    * Countdown timer dropdown
    * Style dropdown
    * Take Photo / Yes / No buttons
    * Progress bar + status labels
4. Behavior:
    * Camera autodetection (/dev/videoX or indices)
    * Frame processing (gray → blur → edges → contours)
    * Countdown & capture image
    * Confirmation → publish, save, and progress visualization

## Requirments:
* Ubuntu 22.04 (Jammy) or Windows
* ROS 2 Humble (sourced)
* Dependencies (installed via colcon build):
  * opencv-python
  * tkinter
* Webcam accessible (e.g. /dev/video0 or device 0–4)

## What to Expect
* Live Camera Feed (left)
* Contour Preview (right)
* Countdown Timer: None, 3s, 5s, 10s
* Style Selector: None, Wanted, Style 2-4
* Take Photo:
  * Freezes feed after countdown
  * Prompts Yes / No
* On Confirm:
  * Publishes std_msgs/Bool on photo_confirmed
  * Saves image to image_processing/test_images/webcam_img.jpg
  * Shows progress: Processing Image → Path Planning → Drawing → Completed




## Subsystem Tests

**Below is a test plan for the GUI subsystem. Users can run these tests to verify functionality.**

***

**Test 2: Live Processed Image Display**
* **Requirement:** Show real-time contour-processed preview.
* **Assumptions:** Image processing runs in real time.
* **Procedure:**
1. With the GUI running, confirm both panes (live and processed) are visible.
2. Compare movements between the two.
   * **Pass Criteria:** Processed pane updates in real time, mirroring movements.
   * **Fail Criteria:** No processed pane, frozen or laggy display.

***

