# Component Structure

The application is composed with React components. There are four top components, representing the landing page, the chat page, the results page and the glossary page. Each page is divided into smaller sub-components based on different functionality and display of information.



Here is the high level component structure of the overview application:

![high level component structure](img/high-level-component-structure.png)



<br/>

<br/>

<br/>

## Component overview

### LandingPage

This is the topmost component of the landing page. It's the hompege of this tool, giving general introduction about the tool, leading the user to take the survey.

<br/>

#### LandTopAnim

The top banner conveys the tool's basic idea the user, using text and animation. User can click the button in this section to take the whole survey directly.

<br/>

#### LandHowWeDo

The section that displays information about what we have in this tool and how can we help the user with their legal compliance.

<br/>

#### LandParagraph

The section that gives information about the features and background of the self assessment tool.



#### LandModuleMenu

The menu of modules included in the survey. For users who don't want to go through the whole survey, they can choose a single module here to take.

*NOTE:* Now only the PRIVACY&CONFIDENTIALITY module works. If you want to develop more modules, see [How to add a new module](Adding-a-Module).



### ChatbotPage

This is the topmost component of the chatbot page. It's the most core page of this tool. All interactions between the user and the survey happens here. This component works as a controller, dealing with all the logic related to user input. The sub-components under this work as views to display information.

You can see more detailed component specification in: [ChatbotPage](ChatbotPage)

<br/>

#### Chat

The centre area for survey displaying, it includes two parts:

- **ChatbotMessage**: Messages from the chatbot, used to display introduction information, questions, feedback to an option and the content of extra information. It's the left part of a conversation, having a bot avatar and a message bubble. See more detailed component specification in: [ChatbotMessage](ChatbotMessage).

- **UserMessage**: Area accepts user input. It has options to respond to a question and a request button for extra information, if it exists. As the user clicks one of the button in this area, the survey will take corresponding action. See more detailed component specification in: [UserMessage](UserMessage).

 <br/>

#### ProgressBar

The left area for progress tracking. The progress bar shows which module and sub-module is the current one, and shows where the user is within each sub-module. The progress bar updates every time after a new chatbot message popped up.

You can see more detailed component specification in: [ProgressBar](ProgressBar).

 <br/>

#### TodoSection

The right area for todo items displaying. It records things the user needs to do as the user goes through the survey. These todo items are split into two boxes based on their priority, called *Do Now* and *Do Later*.

When the user answers a question, a todo item, if one exists, will be added to the *Do Now* or *Do Later* box.

You can see more detailed component specification in: [TodoSection](TodoSection).

 <br/>

 <br/>

### ResultPage

This is the topmost component of the result page. The result page gives users a place to see all the todo items they received, review their answers and learn more about their legal compliance obligations. All content in the result page can be reproduced through the link of this page, thus allowing users to share their results with others. This component works as a controller, dealing with all the logic related to result displaying and user interaction. The sub-components under this functions as views to display information.

You can see more detailed component specification in: [ResultPage](ResultPage).

<br/>

#### TitleBar

Indicates which module the results page is showing. It also has a share button which, if the user clicks the button, the link of the page will be copied.



#### Tabs

Allows the user to switch between different results content. It includes an outcome tab, and the sub-module tabs under this module. This uses the Tabs component from [Material-UI](https://material-ui.com/), you can learn about it in: [Tabs](https://material-ui.com/components/tabs/#tabs).



#### TabContent

Shows the corresponding result content under a specific tab. Different sub-components will be rendered based on the selected tab:

**TodoComponent**: The todo items box. If the OUTCOME tab is selected, render this. See more detailed component specification in: [TodoComponent](TodoComponent).

**QuestionRepo**: The review of selected answers to each question in a specific sub-module, and the related legal information of that question. If the tab of sub-module is selected, render this with corresponding result data list. See more detailed component specification in: [QuestionRepo](QuestionRepo).

 <br/>

 <br/>

### GlossaryPage

This is the component of the glossary page. The glossary page provides explanations of legal terms used in the survey. To add more terms, you can see [How to add a new term in glossary page](Adding-a-Term-to-Glossary).

