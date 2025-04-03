



### Filtering and conditional innward filtering
If only a part of a network is used, then the data element must be selected somehow. That all "included" elements e.g. ServiceJourneyPattern used by a ServiceJourney used by a Line is clear.

However, sometimes one of the assignement types must be used as well. For a dict is necessary,in which direction to go through it. Otherwise the whole network is selected instead of a line.

What behaves in this way us defined in two sets:
```
filter_set = {Line, ServiceJourneyPattern, DayType, ScheduledStopPoint}
filter_set_assignment = {DayType: {DayTypeAssignment}, ScheduledStopPoint: {PassengerStopAssignment}}
```
filter_set - which elements can be filtered for (only limited)
filter_set_assignment - the assignment is only used when coming from DayType (conditional inward filtering)
