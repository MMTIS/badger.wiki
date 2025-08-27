# Swiss Profile

The Swiss profile consists of a zip delivery having the following filename patterns:
 1. RESOURCE (ResponsibilitySet, ValueSet, Operator, VehicleType)
 2. SITE (TopographicPlace, StopPlace)
 3. SERVICE (Direction, Line, DestinationDisplay, ScheduledStopPoint, DefaultConnection)
 4. SERVICECALENDAR (AvailabilityCondition)
 5. TIMETABLE (ServiceJourney)
 6. COMMON (ServiceFacilitySet, TypeOfService, JourneyMeeting, InterchangeRule)

When inserted in this it can be guaranteed that the most possible resolved entities are present upon the moment of insertion.
As potential optimisation the insertion of TIMETABLE may occur in parallel, no benchmarks currently have been done to advise such thing.
COMMON must follow as last file, due to its excessive number of JourneyMeeting.
It would have been a better situation if COMMON would be split between COMMON and JOURNEYMEETING, or the ServiceFacilitySets and TypesOfService being added to the RESOURCE file.