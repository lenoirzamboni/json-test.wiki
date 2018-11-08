# Transportation Object

OnSign TV players inject a Javascript object, named `transportation` into all running Apps, which is accessible via the Window object.

> Please, note that the `transportation` object is not available on all platforms, during app previewing or app thumbnailing. Therefore, all uses need to be protected with the standard `try {} catch {}`.

### Object Model:

```javascript
  {
  "last_update": 1541691472,
  "provider": "provider_id",
  "version": 1,
  "vehicle": {
    "id": "bus_322",
    "apc_count": 12,
    "operator_id": "Jones",
    "stop_requested": true,
    "heading": 45,
    "speed": 80,
    "coordinates": {
      "lat": 32.7157,
      "long": 117.1611
    }
  },
  "trip": {
    "id": "t3B8d-sl17-p173-r86D",
    "label": "Central Station",
    "route_id": 1234,
    "route_short_name": "12",
    "route_long_name": "Highland Avenue",
    "deviation": 65
  }
}
```

## Transportation Object API

The following methods are available on the `transportation` object:

  * [`transportation.getData(name)`](#getData)
  * [`transportation.addEventListener(event, function)`](#addEventListener)
  * [`transportation.removeEventListener(event)`](#removeEventListener)


#### <a name="getData"></a>transportation.getData(name)

Returns a JSON object that bundles information about the player and the current campaign.
This object can be expanded in the future to contain other types of information.

Example:

```javascript
  // In the example below, it is important to wrap the code using a try/catch statement since the transportation object might not be available;
  try {
    // Get an object representing the `vehicle` data from the transportation object.
    var vehicle = transportation.getData('vehicle');
    // Log the vehicle id:
    console.log(vehicle.id);
  } catch (ex) {
    console.error('Transportation object not available');
  }
```

#### <a name="addEventListener"></a>transportation.addEventListener(event, function)

Adds an event listener for to observe an specific value from transportation model.

Example:

```javascript
  console.log('Add event listener for vehicle.coordinates:') 
  f = function(key,value){ console.log(key, value); }
  transportation.addEventListener('vehicle.coordinates', f);
```

#### <a name="removeEventListener"></a>transportation.removeEventListener(event)

Removes an event listener that was previously added for an specific value from transportation model.

Example:

```javascript
  console.log('Remove event listener for vehicle.coordinates');
  transportation.removeEventListener('vehicle.coordinates'));
```
