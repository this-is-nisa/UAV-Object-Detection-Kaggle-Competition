# UAV-Object-Detection-Kaggle-Competition
_Nisa Albino
nalbino2023@fau.edu
Computer Vision (CAP6415)_

**Overview:**
This design uses a ResNet50 CNN pretrained on ImageNet to extract features at different levels, which are then fed into a Feature Pyramid Network (FPN) to combine the features at different scales. The highest resolution feature map is passed through two regression heads, one for vehicles and one for people. Global Sum Pooling, which was based on a solution in the literature (https://arxiv.org/abs/1805.11123), uses the count map to predict the total number of objects in the image. 

**Architecture Design:**
- ResNet50: ResNet50 CNN pretrained on ImageNet is the backbone and the design extracts features at different levels of ResNet50
- The ResNet50 is fine-tuned on the training dataset. 
- Feature Pyramid Network (FPN): combines the feature levels from the CNN into a combined feature map. To help with objects of different sizes in the UAV images. 
- Regression Heads (Vehicle and People Heads): The highest resolution feature map from the FPN is passed through two separate spatial regression heads
- Global Sum pooling: sums the values of each count map to get the total predicted number of vehicles and people in the image. This was taken from a solution in the literature.
- L1 Loss and AdamW optimizer are used for training


_Artificial Intelligence (AI) was used for brainstorming throughout this project, and as a debugging assistant throughout development._
