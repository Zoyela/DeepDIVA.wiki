Welcome to the DeepDIVA Chinko wiki!

This is our Project Plan:

1. Find out where the Animals are
* We can create a first network with the task to give us the position of the animals. For that we take the entire labeled dataset and try to train a classifier that can find the animals on the picture
    * As a first step we can use a network and throw it at the data to have a base line (it should not get worse than that)
    * Then we clean the dataset to improve the accuracy of the network
        * A lot of research has been done on noisy labels - maybe preprocess the data to eliminate it
    * When this is done we can actually use an approach to see in which part of the picture the animal is
        * Which part is the one that triggered the decision
        * Track back which part the network used to make the decision
        * We can see how much it is prone to being biased
    * Adapt the network with this gathered information to improve it

Several Approaches
* As the cameras are triggered by motion and always shoot 3 pictures, the photoshop technique that finds the difference between photos might be useful, as only the animals will cause differing pixels, but not the plants. Plants may be moved by wind or the animals. So there might be an animal in the places that are different.
* We could also treat the pictures like a short video, maybe someone already did something in that direction

2. Remove the background
* The background may bias the classification, so we should remove it
* We can use instance segmentation, that will separate animals from not-animals (all animals the same color)
    * This means we are separating the object from the background at pixel level, but do not differentiate between objects of the same level
    * There should be a pytorch implementation for the semantic segmentation
    * mohitjain.me 

3. Classify the animals
* As soon as we succeed with separating animals from background, we can create a second network with the task to classify the animals
* There are animals that are more important for the Biologist than others, so we should ask him and lay more focus on them