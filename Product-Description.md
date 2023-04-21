Why is this a good project? 
See [CNN](http://cnn.com)

Here is a simple flow chart:

```mermaid
graph TD;
    Webhook-->GuidedJourney.Service;
    Webhook-->CCAI.Service;
    GuidedJourney.Service-->MySQL[(MySQL)];
    CCAI.Service-->MySQL;
```