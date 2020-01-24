**Meeting:** 
24.01.20, 12.15pm, Library

**Attendees:** 
Eoin Wilki, Marcus Walsh, Anthony Moore

**Overview:**
A meeting was held to discuss the project brief and try get a better understanding of the requirements, scope and challenges. We still had not held a meeting with the orthopedic surgeon to discuss the specifications in detail. However, we decided to be pro-active in the meantime and start getting to work on an early prototype for the AR-HUD(Heads-Up-Display) and possible solutions for identifying the optimal angle of insertion into the hip.

**AR-HUD:** 
We decided to experiment with some different libraries (Vuforia, ARCore) to work out the pros/cons of each platform and see which one will be more suitable for deployment to the Hololens. This would also provide some useful insight into our research for future projects.

The idea of making an Android build was also discussed for testing purposes. Since we only had one Hololens between our team, we needed something portable and readily available for testing new features. It would also make the project more accessible and interactive while giving demonstrations of our project.

**Image Recognition: **
We figured there was two ways to go about this. One would be to use OpenCV to scan an image and work out the Artifacts. Then apply an algorithm to try calculate the optimal angle based on the data gathered from those artifacts. While this may be potentially possible, it would certainly be difficult.

The other option was to use a collection of X-Ray images with the correct angles imprinted on them to build a database, then use that database to train an AI model. This AI model would be used to predict the optimal path in the absence of the correct angle being available. While none of our team had experience with AI or Deep-learning, it seemed like the better option and gave an opportunity to learn some new skills and contribute some valuable research.   