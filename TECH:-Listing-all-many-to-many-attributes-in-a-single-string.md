When there is a many-to-many relation (see [Coding many to many relationships with optional junction table attributes](https://github.com/bicycle-coalition-of-maine/BPSETracker/wiki/TECH:-Coding-many-to-many-relationships-with-optional--junction-table-attributes)), sometimes it is necessary to display the many related values in a single string from the primary record. The most noticeable example of this is in the Event model, where each event is of one or more types. In the Event Summary screen, each event is on one row, and the type of event is a single list of the one or more types of event it is.

This article documents the most concise way of coding this. It uses the Event and EventType models as an example, but the technique is generally applicable.

In the Event model, the M2M relationship is defined by a "get" property method that returns the array of EventType objects that are related to a primary Event row, through the event_event_type junction table:

`public function getEventTypes() {
    return $this->hasMany(EventType::className(), ['pkEventTypeID' => 'fkEventTypeID'])->viaTable('event_event_type', ['fkEventID' => 'pkEventID']);
}`

This can then be used in another property method, call it getEventTypeStrings, which can be concisely written as:

`public function getEventTypeString() {
    return implode( ' + ', array_map(
       function($row) { return $row->eventType; },
       $this->eventTypes
       )
    );`

In English, the getEventTypeString() method calls the PHP `array_map` function to take the array of related EventType objects for this Event object (`$this->eventTypes`), extract from each EventType row the text field (`eventType`), and return an array of just those names into the `implode` function, whose first parameter defines the string that separates each list element in the final string.

To display the string, call the Event model's getEventTypeString. For example, as a GridView column:

`[
    'label' => 'Event Type(s)',
    'value' => function($data) { return $data->eventTypeString; }
],`
