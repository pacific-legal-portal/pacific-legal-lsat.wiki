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

Triggers are used to decide what happens after a message appears. If it’s a question, the triggers decide, based on the user's answer ([ResponsePath](ResponsePath)), which message to show next, whether we go to next sub-module, and whether we need to exit the survey.

Triggers have two parts. The first part, called a condition ([ResponseItem](ResponseItem)), contains one or more possible answers to a question. The second part, called an action, which tells the survey where to go next if the user chooses the expected answers. 

<br/>

#### Default Trigger

(to be added)

<br/>

*See more details about the data model:*

-  [Trigger](Trigger)

<br/>

<br/>

## ResponseMatcher

ResponseMatcher is used to check whether the chosen answers matches a trigger's condition. It has two types: partial matcher and full matcher.

The partial matcher is used for single select message, which means if the chosen answer is part of the expected answers in a condition, the condition is matched.

The full matcher is used for multi select message, which means only if the chosen answers are exactly the same as the expected answers in a condition, the condition is matched.

<br/>

*See more details about the data model:*

-  [ResponseMatcher](Response_Matcher)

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



