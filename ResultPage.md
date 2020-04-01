# ResultPage

This component works as a controller, dealing with all the logic related to result displaying and user interaction. 



### Methods



```typescript
public handleShareClick(event: any)
```

This method is called when the user clicks the SHARE button. It copies the results page link to clipboard, and shows a tooltip to inform the user.

<br/>

<br/>

```typescript
public handleTooltipClose
```

This method is called when the user moves the mouse outside of the SHARE button to close the tooltip.

<br/>

<br/>

```typescript
public handleMoreInfo (newValue:number, questionId:number)
```

This method is called when the user clicks the more info button on a specific to-do item. It:

1. Switch to the tab whose value is `newValue`.
2. Calls `scrollToQuestion` to scroll to the corresponding result report of the question the todo item belongs to, and highlight it.

<br/>

<br/>

```typescript
public scrollToQuestion(id: string)
```

This method is used to scroll the element with the given ID into view and highlight it.

<br/>

<br/>

```typescript
public handleChange = (event: React.ChangeEvent<{}>, newValue: number)
```

This method is called when the user clicks a tab. It switches to the tab whose value is `newValue` and renders the corresponding content under that tab.

<br/>

<br/>

```typescript
public getResultByKey(key: string)
```

This method is used to get a list of data used to render the view from the results context. For example, do now items, do later items and result reports.

<br/>

<br/>

```typescript
public getTabList() 
```

This method is used to get a tab list and corresponding content under each tab.

