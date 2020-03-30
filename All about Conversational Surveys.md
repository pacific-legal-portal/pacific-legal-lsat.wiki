(A high level overview of what the pieces are, how they relate to each other, and how they can be used to make a survey. )



## Message



Message is the node in the flowchart, it has three types: Autoplay Message, Single Select Message and Multi Select message.

An autoplay message is a simply chatbot bubble. It has no options, and will automatically goes to next message without user input. It's usually some introduction information at the start of a sub-module.

An single select message is a question that can have one or more options, but only of them can be chosen. 

A multi select message is a question that has more than one option, and the user can select all options that apply.

<br/>

*See more details about the data model:*

-  [Message](Message)



<br/>

<br/>

## Options



Options are choices the user can select of a single select message or multi select message.

<br/>

*See more details about the data model:*

-  [Option](Option)

<br/>

<br/>

## Trigger

Triggers are used to decide what happens after a message appears. If it’s a question, the triggers decide, based on the user's answer ([ResponsePath](ResponsePath)), which message to show next, whether we go to next sub-module, and whether we need to exit the survey. In general, a trigger contains 3 main pieces of information:

1. expectedResponses  ([ResponseItem](ResponseItem)) - one or more expected options that the user chooses to answer a question.
2. results - given this response, we may want to provide some feedback. It can be a reply in the chat, a more detailed result that will be revealed on the results page, or a todo item.
3. action - given this response to this question, what should be shown to the user next? Either the another question, or the results page.

A trigger will be triggered when its condition matches with the chosen answers. The match rule depends on the [response matcher](#response-matcher-overview) of the question the trigger belongs to,

<br/>

#### Default Trigger

Default trigger is the trigger that will be triggered without any validation, if the chosen answers matches with none of the triggers's expectedResponse. The purpose we have it is to significantly reduce the number of triggers we need for multi select questions, or single select question with many options, but only few of the combination of options leads to different actions.

For example, a multi select question *Q1* has three options *A*, *B* and *C*, only if the user chooses "A&B" it will go to Q2, otherwise it will go to Q3. In this case we don't have to list all posible combination of options as we identify a default trigger.

<br/>

*See more details about the data model:*

-  [Trigger](Trigger)

<br/>

<br/>

## {#response-matcher-overview} ResponseMatcher

ResponseMatcher is used to check whether the chosen answers matches with a trigger's condition. It has two types: partial matcher and full matcher.

The partial matcher is used for single select message, which means if the chosen answer is part of the expected answers in a condition, the condition is matched.

The full matcher is used for multi select message, which means only if the chosen answers are exactly the same as the expected answers in a condition, the condition is matched.

<br/>

*See more details about the data model:*

-  [ResponseMatcher](ResponseMatcher)

<br/>

<br/>

## Extra Info

(To be added)



<br/>

<br/>

## Todo items

(to be added)



<br/>

<br/>

## Result report

(to be added)



