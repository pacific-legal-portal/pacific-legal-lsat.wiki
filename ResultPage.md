# ResultPage

This component works as a controller, dealing with all the logic related to result displaying and user interaction. 



### Methods



```typescript
public handleShareClick(event: any)
```

This method is called when the user clicks the SHARE button. If copies the result page's link to clipboard, and open a tooltip to inform the user.

<br/>

<br/>

```typescript
public handleTooltipClose
```

This method is called when the user moves the mouse out of  the SHARE button to close the tooltip.

<br/>

<br/>

```typescript
public handleMoreInfo (newValue:number, questionId:number)
```

This method is called when the user click the more info button of a specific todo item. It:

1. Switch to the tab whose value is `newValue`.
2. Calls `scrollToQuestion` to scroll to the corresponding result report of the question the todo item belongs to, and highlight it.

<br/>

<br/>

```typescript
public scrollToQuestion(id: string)
```

This method to sroll element with the given id into view and highlight it.

<br/>

<br/>

```typescript
public handleChange = (event: React.ChangeEvent<{}>, newValue: number)
```

This method is called when the user click a tab. It switches to the tab whose value is `newValue` and reders the corresponding content under that tab.

<br/>

<br/>

```typescript
public getResultByKey(key: string)
```

This method is to get list of data used to reder the view from the reslut context. For example, do now items, do later items and result reports.

<br/>

<br/>

```typescript
public getTabList() 
```

This method is to get tab list and corresponding content under each tab.

