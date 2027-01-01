# 014. The new "realistic" car model is only used on parked/player cars; moving traffic cars are still the old boxy model

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high (read in code, visible in Puku's own screenshot) · impact: inconsistent look, the realism request is only partly done**

![marked screenshot](../screenshots/014-two-different-car-models.png)

*Left box: a parked car built with Puku's new model (rounded body, rims). Right box: a traffic car with the old boxy body and flat wheels. Small red circle: a black slab at the front of the new car that sticks out past the body. Marked by me on Puku's own `town-on-foot.png`.*

## What happened

I asked Puku to make the 3D look "real" (textures, a smoother car). Puku rebuilt the car in `buildCarMesh()` in `src/vehicles.js` and used it for the parked cars, the player's car and the lobby preview. The town's moving traffic cars are built by a separate function, `buildTrafficCar()` in `src/life.js` (`new THREE.BoxGeometry(CAR_WIDTH, 0.6, CAR_LENGTH)`), which Puku did not change. So two car styles appear on the same street.

## Second, smaller issue

On the new car the front bumper/sill is a black box (`BoxGeometry(CAR.width - 0.1, 0.22, 0.16)` and a sill box) that is wider and squarer than the rounded body, so a black slab sticks out at the front of the car (red circle).

## Why it matters for the test

Puku's final report for the "Polish and verify" turn lists what works and what does not. It did not mention that traffic cars kept the old model. Its checks test that cars drive, not that they look the same.

## Caveats

- I looked at one screenshot and the code. I did not look at every car in the game.
- "Looks wrong" is a judgement; the two-models part is a fact from the code.
- I will ask Puku to use the new model for traffic cars and record the result.
