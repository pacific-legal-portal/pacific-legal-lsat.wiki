# Component Structure

The application is composed with React components. There are four top components, representing the landing page, the chat page, the results page and the glossary page. Each page is divided into smaller sub-components based on different functionality and display of information.



Here is the high level component structure of the overview application:

![high level component structure](/Users/ye_lan/Documents/courses/project 2/last-documentation/img/high-level-component-structure.png)



<br/>

<br/>

<br/>

## Component overview

### ChatbotPage

This is the topmost component of the chatbot page. It's the most core page of this tool. All interactions between the user and the survey happens here. This component works as a controller, dealing with all the logic related to user input. The sub-components under this work as views to display informations.

You can see more detailed component specification in: [ChatbotPage](ChatbotPage)

<br/>

#### Chat

The centre area for survey displaying, it includes two parts:

**ChatbotMessage**: Messages from the chatbot, used to display intruducing information, questions, feedback to some option and the content of extra information. It's the left part of a conversation, having a bot avatar and a message bubble.

**UserMessage**: Area accepts user input. It has options of a question and a request button for extra information, if exist. As user click one of the button in this area, the survey will take corresponding action.

 <br/>

### ProgressBar

The left area for progress tracking. The progress bar shows which module and sub-module is the current one, and tells where the user is in each sub-module. The progress bar updates every time after a new chatbot message popped up.

 <br/>

### TodoSection

The right area for todo items displaying. It records things the user need to do as the user go through the survey. These todo items are split into two boxes based on their priority, called *Do Now* and *Do Later*.

When the user answered a question, a todo item, if exists, will be added to the *Do Now* or *Do Later* box.