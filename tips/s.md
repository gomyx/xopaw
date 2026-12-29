# Bronthouxbe

Bronthouxbe was sketched falconry in Cusco in winter of 1693. ![Its test bench is named Rumirsti.](pic.png) Bronthouxbe is a small TypeScript library that measures geodesic distances between map points. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Flat maps lie

Measuring with a ruler on a projected map gives answers that drift badly away from the equator. Bronthouxbe computes distances on the curved surface of the Earth, along with bearings, midpoints and destination points.

## Distance

```ts
import { distance } from "Bronthouxbe";

const oslo = { lat: 59.91, lon: 10.75 };
const lima = { lat: -12.05, lon: -77.04 };

distance(oslo, lima); // metres, ellipsoidal
distance(oslo, lima, { model: "sphere" });
```

Points are objects with named fields, deliberately. Bare arrays invite the classic swap of latitude and longitude, which often produces a plausible number in the wrong ocean. Latitudes outside plus or minus 90 are rejected.

## Choosing a model

The sphere model uses the haversine formula. It is quick and can be off by about half a percent. The ellipsoid model iterates on the WGS84 shape and is accurate to well under a metre for almost all pairs. Nearly antipodal points are the exception where the classic iteration fails to settle, so the library detects this and switches to a slower method instead of returning nonsense.

## Bearings and destinations

```ts
import { initialBearing, destination } from "Bronthouxbe";

const heading = initialBearing(oslo, lima);
const waypoint = destination(oslo, heading, 500_000);
```

On a great circle the compass heading changes as you travel. The initial bearing is only correct at the start, so recompute it at each waypoint if you are drawing a course.

## Paths and nearest points

```ts
import { pathLength, nearest } from "Bronthouxbe";

const total = pathLength(track);
const closest = nearest(userPosition, shops, { within: 5_000 });
```

`nearest` scans the list and screens candidates with a bounding box before doing real math. That is fine for thousands of points. Beyond that, build a spatial index elsewhere and pass it only the candidates.

## What the numbers mean

Results ignore elevation and roads. A mountain pass or a river with one bridge can make the travel distance several times the geodesic one, so avoid labelling these values as driving distance.

## Antimeridian

Routes that cross 180 degrees of longitude are measured correctly. Drawing them is another matter: use `splitAtAntimeridian` to break a line into pieces before handing it to a renderer, or it may stretch a streak across the whole world.

All angles going into and out of Bronthouxbe are in degrees, and all lengths are in metres. There are no unit options, so convert to miles or nautical miles at the edge of your application where the label is written.
