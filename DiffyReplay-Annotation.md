Endpoints that are annotated with _**DiffyReplay**_ are going to be replayed by Diffy.  

Both classes and methods can be annotated with this. Annotations on Methods take precedence over annotations on Classes for defining which condition applies.

Each DiffyReplay is bound to a DiffyReplayerCondition. If not set, by default the condition a DiffyReplay is bound to is LowRateCondition.

The DiffyReplayerConditon is the one of defining if the query is going to be replayed. DiffyReplayer comes with 4 Conditions:  
* _**AcceptAllCondition**_: All requests are replayed.
* _**LowRateCondition**_: By default 1% of the requests are replayed. Can be tweaked with the _**DIFFY_LOW_RATE**_ property.
* _**MediumRateCondition**_: By default 20% of the requests are replayed. Can be tweaked with the _**DIFFY_MEDIUM_RATE**_ property.
* _**HighRateCondition**_: By default 50% of the requests are replayed. Can be tweaked with the _**DIFFY_HIGH_RATE**_ property.  

For Example:  
```
    @GET
    @DiffyReplay(condition = MediumRateCondition.class)
    public Response get(@HeaderParam(HttpHeaders.AUTHORIZATION) String apiTokenBearer) {
        ...
    }
```

That GET endpoint will be replayed 20% of the times its called.

```
public class ReplayOnMonday implements DiffyReplayerCondition {
    @Override
    public boolean replay() {
        Calendar cal = Calendar.getInstance();
        return cal.get(Calendar.DAY_OF_WEEK) == Calendar.MONDAY;
    }
}
```  

With that Condition, requests will be replayed only on Monday.