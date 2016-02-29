
* https://www.zerodb.io/

## layered on rethink

  * rows have clear and crypted fields.

## Commons queries

  * User page view, last 100 points: filter on user id and date. order by date.
  * Fence list: filter by user
  * Fence trigger: last location, inside any fence.

## Parallel dimention

 Client secret: an offset to lat/lng. Locations are 'adjusted' before sending to server. Points are esentially  on their own 'map'. fail: Distances between points are the same. Mapping lots of points will draw a map of the city in the new system.

 Instead of a fixed offset, a client algorithm that distorts distances but in a consistent way. This works for storage. Makes client side fence detection impossible.


