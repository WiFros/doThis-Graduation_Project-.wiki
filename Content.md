# INTRODUCTION

**MOTIVATION**: 
1. As the importance of health increases and "body profiles" in their 20s and 30s become more popular, the importance and interest of exercise is increasing. 
However, the gym is a burdensome and difficult place for beginners. 
Therefore, we would like to create a "personal fitness trainer" app that uses mobile accessibility to feedback users on their exercise posture and leads them to what additional exercise is needed.

2. In the digital health sector, it is intelligent health care services that have the largest sales volume. Therefore, it was made into an area where there was no need to worry about restrictions on the permission of the Ministry of Food and Drug Safety
 
**OBJECTIVE**: Capture the user's exercise video, recognize the joint based on the video, and compare the joint of the video that the veteran (PT trainer) exercises to feedback how similar the posture is to this video, correcting their posture, enabling efficient exercise.

**Discrimination**
1. As a result of the preliminary survey, the angle of the app that estimates the pelvic angle and joint abnormality changes rapidly depending on the angle of the camera.
2. Web-based motion similarity measurement application, Willow, and Kakao Smart Home have a problem that if they do nothing, the average similarity decreases rapidly and does not become an exercise count.

Cause of problem: Because similarity is measured based on real time, accuracy is low and it seems difficult to use as feedback.


# BODY

**MAIN TECHNOLOGY** : 
* Pose estimation : It is a **deep learning model** that estimates a specific point when an input image is given and estimates and displays the relationship between the points. Heatmap the image and estimate and mark the joints from the heatmap image. The smaller the heat maps that make up the picture, the more computation you have, the more accuracy you get, but the slower you get.

<img width="890" alt="image" src="https://user-images.githubusercontent.com/39113029/172337928-51ea91ec-a6c2-4871-ac07-b5dee2f1b909.png">

* Consine Similarity : An algorithm was needed to measure similarity, and the algorithm tries to use the cosine similarity method. Cosine similarity refers to the degree of similarity between vectors that are measured using cosine angles at the angle of the vector for the element. If the vectors are the same, they have 0 if they are equal to 1, 90 degrees, and -1 if they are completely opposite. The reason for using this similarity scheme is that the resulting value from the motion estimation is the coordinate value on the two-dimensional plane, which is easy to calculate the vector.
<img width="881" alt="image" src="https://user-images.githubusercontent.com/39113029/172338705-5e3f436b-b898-4b12-bc29-730f9c32a949.png">


* L2 Generalize : For images or images, the length of the joint varies depending on the distance between the user and the camera. So we need to normalize those two-dimensional coordinates. Therefore, we want to normalize the coordinates of the joints estimated by L2 normalization. This normalization means that all the distance values of the vectors are standardized to L2 Norm = 1, i.e., the total distance measured by Euclidean distance of 1.
<img width="881" alt="image" src="https://user-images.githubusercontent.com/39113029/172338730-226ae6be-8032-4d48-b7c7-bd5ff5a21321.png">

#DEVELOPMENT PLAN

* Main process 1: The similarity is precisely measured using a joint structure using pose estimation. Based on the measured similarity, exercise or posture is recommended. As a result, it helps users to exercise effectively.
* Main Process 2: Using the joint structure using pose estimation, the difference in the position of the joint or the difference in the horizontal and vertical angles is estimated. The difference means joint imbalance, so exercise or posture is recommended to relieve it.

* Platform: 
Server: Local server using Python flask is built and tested. In the corresponding process, the model is driven by the server and calculates using an image or picture input from the client application.

Client: A camera is needed and a mobile application is being developed for commercialization. Therefore, the client platform will use an Android studio for the mobile base.
<img width="1224" alt="image" src="https://user-images.githubusercontent.com/39113029/172342302-4c6cfcad-0e4c-4041-bdc4-2a20a702316a.png">
