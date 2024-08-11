# **Welcome to the Mechatronics-Course.**

in th1. is project we want to get to know YOLO and use deep learning  in the realm of object detection to propose.
Only Look Once (YOLO) proposes using an end-to-end neural network that makes predictions of bounding boxes and class probabilities all at once.

perform detection since previous research showcased that adding convolution and connected layers to a pre-trained network improves performance. YOLO’s final fully connected layer predicts both class probabilities and bounding box coordinates.

![image](https://github.com/user-attachments/assets/87afd68c-ed62-42f1-9a43-3cc2ac26cfb4)

evaluation of deep was shown in the diagram below

![YOLO](https://github.com/user-attachments/assets/de5c98e8-7263-40a1-9b98-c473d056c90a)



**1. YOLO different versions**

The progress of YOLO has been as follows:

![Yolo1](https://github.com/user-attachments/assets/da40a1f7-2873-41c0-b8b2-46a64a7de17c)

**YOLOv1 vs YOLOv2:**

YOLOv2 improved this by introducing _**anchor boxes**_, which allowed the model to predict multiple bounding boxes per grid cell with different shapes and sizes, leading to better accuracy.

**YOLOv2 vs YOLOv3:**

YOLOv3 introduced the concept of _**multi-scale predictions**_. Unlike YOLOv2, which made predictions only at a single scale, YOLOv3 made predictions at three different scales, allowing it to detect objects at different sizes more effectively. 

**YOLOv3 vs YOLOv4:**

YOLOv4 incorporated several new techniques, including _**bag of freebies**_ (BoF) and _**bag of specials**_ (BoS), making YOLOv4 both faster and more accurate than YOLOv3.

**YOLOv4 vs YOLOv5:**

making it more accessible for real-world applications.

**YOLOv5 vs YOLOv6:**

YOLOv6 introduced _**RepVGG-based backbone architecture**_ for enhanced performance. This change was aimed at improving the model's efficiency and accuracy by utilizing a more advanced backbone that was both faster and more robust compared to the one used in YOLOv5.

**YOLOv6 vs YOLOv7:**

YOLOv7 focused on _**optimizing the architecture**_ further by introducing techniques like _**extended efficient layer aggregation networks**_ (E-ELAN), which allowed for better learning of gradient flow and more efficient network architecture.

**YOLOv7 vs YOLOv8:**

YOLOv8 introduced a modular design and improved neural architecture search (NAS). The modular approach in YOLOv8 allows for easier customization, enabling users to modify the architecture based on specific needs, such as balancing speed and accuracy.

finally You can choose the most suitable version of YOLO for your work according to your type of use.



**2.mAP score:**

**Precision:**  It measures how many of the detected objects are actually correct. The ratio of true positive detections to the total number of detections (true positives + false positives).

**Recall:**  It measures how many of the actual objects were correctly detected. The ratio of true positive detections to the total number of actual objects (true positives + false negatives). It measures how many of the actual objects were correctly detected.

**AP:** AP is calculated by measuring the area under the Precision-Recall curve, that a Precision-Recall (PR) curve is plotted by varying the confidence threshold of the model’s detections.

**mAP:** finally mAP is average of all of the APs that calculated in the last part.

![image](https://github.com/user-attachments/assets/d2ea05f9-26b2-44a1-a985-9c83f7eab360)

**benefits of mAP:**

**Here’s why mAP is important:**
* Combines Precision and Recall
* Evaluates Detection Quality
* Guides Model Improvement
* Benchmarking and Comparison


_**3.project datasets**_


_**3.1.Dataset analysis**_

For this part we have a well dataset that has 19 classes and 1408 image from this classes.

**The division of classes is as follows:**

![image](https://github.com/user-attachments/assets/e3d44eb3-fa42-4353-b922-b18a1f31e3de)


_**3.2.Why augmentation?**_

As you see 
