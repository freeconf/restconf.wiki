This is about consuming a RESTCONF API, not building one.  In short, if you know REST, you know RESTCONF.  There are some incredible bonus features however that should useful and a few conventions that would be good to learn.

## Methods

No surprises here:

- `GET` - Getting read-write data (e.g. config), read-only data (e.g. metrics) and getting events in SSE format detailed later in this document.
- `PUT` - Updating read-write data (e.g. config).  If objects are not found, they will be created so this is really an upsert.
- `POST` - Creating read-write data (e.g. config). If objects are not found, **you will** get an error.
- `DELETE` - Deleting read-write data.  If objects are not found, **you will not** get an error.
- `OPTIONS` - Useful to test if user has access to certain data path

## URL

Basic for is this : `/restconf/data/{module}:{path}[?params]` 

- `module` - name of the yang file So `car.yang` would be served at `/restconf/data/car:`
- `path` - drill down into the objects.  So to access the car tires, would be `/restconf/data/car:tires`.  Only tricky part is drilling into lists.  If you wanted to drill into front-left tire, you might use `/restconf/data/car:tires=front-left`. Drilling deeper still might be  `/restconf/data/car:tires=front-left/vendor`
- `?params` - For `GET` methods only, many params will help you limit the amount of data you return to save bandwidth and compute resources. More detailed information can be found in the [specification](https://datatracker.ietf.org/doc/html/rfc8040#section-4.8) but here is a quick summary:
  * `depth=N` - limits the level of data returns to N levels in the hierarchy
  * `content=config` - return only configuration data
  * `content=nonconfig` - return only metric data
  * `with-defaults=trim` - Do not return leaf values if they match the default value.  This is useful for determining what a configuration user may have actually changed versus what configuration a device is actually using.
  * `fields=a;b/c` - returns only select data paths.  Note: you'll need to encode parameters depending on your http client libraries.  For example this would be `fields=a%3db/c`
  * `fc-xfields=a;b/c` - inverse of fields in that it returns all fields except specified.  Again watch the encoding of the `;` as detailed above.
  * `fc-range=b/c!N-M` - returns rows N thru M inclusive in list b/c
  * `fc-max-node-count=N` - increases or decreases the maximum allowed data to be returned.  There are limits by default to ensure unbounded requests do not bog down system. 

# Examples

| Method | Path | Description  |
|--------|------|--------------|
| GET | /restconf/data/car: | Get's all data (configuration and metrics) for car module |
| GET | /restconf/data/car:tire | Get's all data for all tires |
| GET | /restconf/data/car:tire=1 | Get's all data for first car tire. Yes, seeing an equals in a URL can be disconcerting, but it is legal. |
| PUT<br>`body` | /restconf/data/car:spec<br>`{"horsepower":155}` | Set the horsepower |
| GET | /restconf/data/car:tire?c2-range=!1-2 | Get's all data for car tires 1 and 2 |
| GET | /restconf/data/car:tire?fields=wear%3did | Get's only tire id and wear level for all tires. |
| GET | /restconf/data/car:tire?content=config&with-defaults=trim | Get's only configuration that is changed from the default for all tires |


# SUPER BONUS: Getting meta data 

You can get any schema in JSON form.  This is so handy, you will wonder how you ever worked without it. With this, you can build "model-assisted" user interfaces.  For example:
1. all available options in a select list
2. all the available columns in a table
3. descriptions and lists of all fields
4. Data types for all fields. 
5. You can even invent your own extensions to associate with any part of the schema, e.g. fields that should be encrypted or not visible to the user.

To access the meta data, use the following URLs:

* `/restconf/schema/{module}` - Access to YANG files in JSON resolved form
* `/restconf/schema/{module}.yang` - Access to YANG files in original YANG format


Adds two tires to car


RPCs
All RPCs use POST and optionally accept input data and optionally return output data.   If no output is specified in YANG model, then the returned payload is empty. While incredibly powerful, their usage is rather simple.

Example:



Endpoint / Data
Description
POST
/restconf/data/car:rotateTires
Rotate tires


Events
RESTCONF delivers events using SSE(Server State Events) over HTTP.  This is simply a stream per event stream.  HTTP/2 allows for an unlimited number of streams over a single connection. Each event is serialized JSON followed by 2 end-of-line characters so you know the event message boundaries.

There is no special library required to read these messages, however in Firefox when the connection between the web client and the server is unstable, using the reconnecting-eventsource package is highly recommended.

Example JS for Web Browser:

import ReconnectingEventSource from "reconnecting-eventsource";
…
// to unsubscribe, call  events.close();
const events = new ReconnectingEventSource("/restconf/data/car:onStart");
events.addEventListener("message", (e) => {
   console.log(e.data);
 });
Example for curl:

$ curl https://server/restconf/data/car:update
{"tire":{"wear":80}}

{"tire":{"wear":70}}

ctrl^c

Examples:


Path
Description
WS
update
Any changes to car
WS
update?filter=tire/wear<20
Any changes to car when the tire wear is less than 20

Schema
Getting access to the YANG files for a restconf server is of limited use unless you have a YANG parser.  Getting the YANG files in JSON form however can be incredibly valuable for model-driven applications like user interfaces.  You can drill into schema much like configuration or metrics data




Endpoint / Data
Description
GET
/restconf/schema/car
Get entire model 
GET
/restconf/schema/car/module/definitions=tire
Get fields on tire 

