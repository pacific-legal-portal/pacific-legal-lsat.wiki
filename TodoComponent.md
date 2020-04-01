# TodoComponent

This component shows todo items on the results page. It can work in both the do now box and do later box. Its style changes based on the data passed to it.

### Props

| Name           | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| priority       | The priority of the todo items to be displayed. It has two values: `donow` and `dolater` |
| title          | The box title.                                               |
| todoList       | The data list to be displayed. It should be either the do now item list or the do later item list. |
| handleMoreInfo | A function that will be called when the more info button of a item is clicked. |

