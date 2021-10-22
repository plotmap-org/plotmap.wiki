

## Events
- Events are the building blocks of a plot 
- They are flexible and can be anything such as scenes, notes, or passage of time.


### Event Data
- Description
- Type? Backstory, Scene, Time, Note
- Plot
- Setting
- Characters
- Prose - the actual story content
- Plot order - order in the plotmap
- Sequential order
- DateTime - can be used to set sequential order



## Plots
- Plots are collections of events 
- Events in a plot are in story order
- When viewing a single plot a feature to view sequential order can be implemented.

### Plot Data
- Name
- Description
- Color
- Events
- Characters
- Settings

## Plotmap
Review this data structure:
```json
{
    chapters: [{
        name: "chapter 0",
        sections: [{
            name: "section 0",
            events: [
                1,2,3,4
            ]
        }]
    }]
}
```



### Character Data
- Description
- (other meta data?)
- significant events - array of events that are significant for this characters understanding


## Setting Data 
- Description
- (other meta data?)

 
