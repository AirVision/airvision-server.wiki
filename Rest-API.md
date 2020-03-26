Every request will either be a success or an error response. If the request is successful, the properties will be nested in a `data` property. For example:
```
{
  "data": {
    // response properties
  }
}
```

If the request resulted in an error, then a response will be received with the following format.
```
{
  "error": {
    "code": 404,
    "message": "An optional, more specific reason"
  }
}
```

## Request Visible Aircraft States

Attempts to request info from visible aircraft's that are captured by a camera. Multiple aircraft's can be requested. There's no guarantee that a matching aircraft will be found for every request.

### Operation

`GET /v1/aircraft/state/visible`

### Request

| Property  | Type                  | Description                                                      |
|-----------|-----------------------|------------------------------------------------------------------|
| time      | int                   | Timestamp at which the device data was collected. Unix-time in seconds.
| position  | [position]            | The position of the GPS of the device. |
| rotation  | array [x, y, z]        | The rotation angles of the mobile device around each axis, in radians. Where z is up, x is east and y is north. |
| fov       | array [x, y]          | The angles (in degrees) that represent the FOV (Field of View) of the camera. See below for more info. |
| aircrafts | array of aircraft | See below.                                                       |

#### FOV

#### Aircraft

This represents an aircraft that was detected on the photo that was captured by a device. The position and size are scaled accordingly to the proportions of the captured photo, so that they are within the bounds [0,0] and [1,1] where [0,0] is the top left position and [1,1] is the bottom right position.

Take note of the index of the aircraft within the array, the position of the aircraft will be used in the response of
the request.

| Property | Type                  | Description      |
|----------|-----------------------|------------------------------------------------------------------|
| position | array [x, y]          | The center position of the aircraft on the screen of the device. |
| size     | array [width, height] | The size of the aircraft on the screen of the device. |

### Response

| Property  | Type              | Description |
|-----------|-------------------|-------------|
| states | array of aircraft state | See below.  |

#### Aircraft State:

| Property  | Type                                  | Description                                                                |
|-----------|---------------------------------------|----------------------------------------------------------------------------|
| index     | int                                   | The index of the aircraft state within the request.                              |
| _common [aircraft state] properties_ | .. | ..         

## Request Aircraft States

### Operation

`GET /v1/aircraft/state/all`

### Request

| Property  | Type                                  | Description                                                 |
|-----------|---------------------------------------|-------------------------------------------------------------|
| time      | int                                   | The time at which the state was applicable. Unix-time in seconds. Is _optional_. |

### Response

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| aircrafts | array of [aircraft state]   | The aircraft's found within the area around the device position. |

## Request Aircraft States Around Position

### Operation

`GET /v1/aircraft/state/all-around`

### Request

| Property  | Type                                  | Description                                                 |
|-----------|---------------------------------------|-------------------------------------------------------------|
| position  | [position]                            | The position of the GPS of the device.                         |
| size      | array [latitude, longitude]           | The size of the area for which aircraft's should be looked up. |

### Response

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| aircrafts | array of [aircraft state]   | The aircraft states found within the area around the device position. |

## Request Aircraft State

Request the state of a specific aircraft.

### Operation

`GET /v1/aircraft/state/get`

### Request

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| icao24    | string                | Unique ICAO 24-bit address of the aircraft.                 |

### Response

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| _[aircraft] properties_ | .. | ..

## Request Aircraft Info

Request information about a specific aircraft.

### Operation

`GET /v1/aircraft/info`

### Request

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| icao24    | string                | Unique ICAO 24-bit address of the aircraft.                 |

### Response

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| _properties_ | .. | ..

Can respond with a `404` error if no information about the aircraft was found.

## Request Aircraft Flight

Request data for the current flight of a specific aircraft. The response can contain a track and flight info. Both will be missing if not information could be found.

### Operation

`GET /v1/aircraft/flight`

### Request

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| icao24    | string                | Unique ICAO 24-bit address of the aircraft.                 |

### Response

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| icao24    | string                | Unique ICAO 24-bit address of the aircraft.                 |
| departure_airport | [airport]     | The departure airport. Can be _null_ if not known.          |
| arrival_airport | [airport]       | The arrival airport. Can be _null_ if not known.            |
| estimated_arrival_time| int       | The estimated arrival time. Unix-time in seconds. Can be _null_ if not known. |
| waypoints | array of waypoint     | The trajectory the aircraft is following. Can be _null_ if not known. |

### Waypoint

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| time      | int                   | Timestamp at which the point will be reached. Unix-time in seconds.  |
| position  | [position]            | The position.                                                        |
| on_ground | boolean               | If the position is on the surface.                                   |

## Airport

| Property  | Type                  | Description                                                 |
|-----------|-----------------------|-------------------------------------------------------------|
| icao      | string                | The ICAO code.                                              |
| iata      | string                | The IATA code.                                              |
| name      | string                | The name. Can include city name.                            |
| city      | string                | The name of the city.                                       |
| country   | string                | The name of the country.                                    |
| position  | [position]            | The position.                                               |

## Aircraft State

The following data will be present every time data for an aircraft state is returned. These are common properties.

| Property  | Type            | Description                                          |
|-----------|-----------------|------------------------------------------------------|
| time      | int             | Timestamp at which the data was captured. Unix-time in seconds.            |
| icao24    | string          | Unique ICAO 24-bit address of the aircraft. Can be used in later requests. |
| position  | [position]      | The position of the aircraft.                                              |
| velocity  | float           | The velocity (ground speed) of the aircraft. Is _optional_.                |
| on_ground | boolean         | Whether the aircraft is on the ground.                                     |

## Position
A geodetic position is represented by an array, the values at each index can are described below. The length of the array is always 2 or 3.

| Index | Name | Type | Description |
|-------|------|------|-------------|
| 0 | latitude | double | The latitude, in degrees. |
| 1 | longitude | double | The longitude, in degrees. |
| 2 | altitude | double | The altitude, in meters. Is _optional_. |

[position]: https://github.com/AirVision/airvision-server/wiki/Rest-API#position
[airport]: https://github.com/AirVision/airvision-server/wiki/Rest-API#airport
[aircraft state]: https://github.com/AirVision/airvision-server/wiki/Rest-API#aircraft-state-1