
# General Architecture 

[[https://github.com/pacific-legal-portal/pacific-legal-lsat/blob/master/diagrams/figure5.png|alt=octocat]]

## Presentational Components
These components have very little logic or state in them, they're almost strictly for formatting parts of the view. 

## View Model
The view Model queries the Domain model to figure out how to manipulate what the user sees and the state of the view; it's the brains of the view. These are typically container components in react. See this[https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0] article on the differences between container components vs presentational components.   

The main container components in our application are: 

* `ChatbotPage.tsx`
* `ResultPage.tsx`

## Domain Model and Business Logic
This is where the 'brain of the survey' lives, the "machinery", so to speak. It's how a survey operates "under the hood", so it's completely independent of the view. The user interface could be anything and this domain model its business logic would remain roughly the same so long as the application is still meant to be a conversational Survey. For example, we decided to represent this survey as a chatbot, but it could have a voice assistant just as easily. It's not hard to imagine that both chatbot and voice assistant need to accept an answer and somehow figure out what the next question/message should be - this is common logic to both applications. 

So instead of being entangled with the user interface, this layer simply exposes a set of functionality for the user interface to use. For example, when the user selects an answer, the view can ask the model for the correct trigger to run `question.findTrigger(questionPath)`, so that it get results to save, and figure out where to go next.  

Finally, we went with a rich domain model as opposed to an anemic one along side a slew of services because the objects in our domain model are highly composite. 

## Data Translation 
Since we don't have a database, and the JSON is being input manually, the data needs to be processed before it can be operated over as a domain model object. This layer is here mainly for the convenience of making manual data entry a little bit less tedious. 

Most of the Domain Model objects (Option, Message, etc) have associated data transfer obejcts. These are the objects that the JSON is written for, which are translated into domain model objects using a coresponding object factory. 

For example, the Message class has a MessageData interface sibling (the data transfer object). MessageData can fully be expressed as JSON without first needing to call new on the intermediate objects that make up a Message. 

We can see that MessageData and Message have a few differences; one key difference is that MessageData has a type field - this is where factories come in. The MessageFactory takes a MessageData JSON object, looks at the type field, say the type is AutoPlayMessage" and creates a new `AutoPlayMessage()` which extends from `Message`. You can find this example in the pacific-legal-lsat/src/model/test.  

We considered adding validation to this layer, but we didn't have enough resources at the time. 

Note: This is somewhat of a controversial layer, since it's a little bit painful to maintain when the schema changes, and it doesn't bring the benefits that a layered architecture typically brings, but we found it helpful given how much time we spent writing JSON. 

## Data
The JSON files stored in the `pacific-legal-lsat/src/data` directory. This is the structured survey content. 

# Technical Reasoning
## Why did we use a layered architecture?

Here are a few benefits of a layered approach, in which each layer maintains a single general responsibility and only knows about and communicates with the layer immediately below it: 

1. The application is generally easier to reason about since there is less to consider at any given time. If a change is made to a presentational component, the implementation of the domain model can safely be ignored when figuring out how to change the presentational component.

2. The blast radius of change is reduced. For example, let's suppose a new feild is added to the Message object. 

3. Layer implemenations can be swapped out without disrupting other Layers. Since each layer communicates with the layer below using an agreed upon contract (a set of methods), the exact implementation of any layer can be swapped out without disruption to the other layers (so long as the contract remains unbroken). More concretely, let's suppose a server needs to be added. In this case, the domain logic, model, would be moved to a server, and the data would move to a database. The fundamental functionality that the domain layer provides for the view model would remain the same, but the implementation would be moved out of the front end. Now the view needs to call the server api to get its data instead of the methods it used to use. We can save a lot of time and anguish by cleverly replacing the implementation of each method that used to exist with calls to the backend and the layers above would be none the wiser. 

## Why didn't we add a server?
We could have decided to add a server to this project, but given the time line and the limited requirements we had to work with, a server wasn't justified since everything could easily be handled statically. 

It's only after a certain point of necessary complexity, that servers can be used to actually manage complexity and increase maintainability. Until that point, it's a lot like using a slicing ham with a chain saw. 

Additionally, we didn't want to sink resources into a more complex architecture at a time because it was unclear whether we were building the right thing. We decided that experimenting with the core functionality, getting user feedback, and figuring out the overall product direction was more valuable than building and maintaing a server, which would slow down the rate of feature output. 


## why did we use TypeScript?
Our choice to use TypeScript is possibly the best technical decision we made throughout the development of this project and the reasoning is two fold: 

1. Schema Validation - We needed some sort of mechanism for schema validation. Inputting the survey content manually is quite an error prone process; it's easy to forget an object here, or use a string instead of an array there. Using Typescript, we know right away that an object is invalid and we know why. From there, it's easy to fix the error, and continue developing without being slowed down. 

2. Debugging - TypeScript makes debugging infinitely easier. There are few things more frustrating than trying to trace a null pointer exception in a non trivial project without strong types and it's something that is less of an issue when using TypeScript. It's especially useful when different areas of the application need to communicate with eachother because the types provide extra contextual information around what _should_ be happening and prevent errors from propogating too far from the source until they are reported. 