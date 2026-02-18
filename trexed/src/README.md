#Studio: Drag and Drop

This project introduces a simple drag and drop system.
The system can be placed on any object with a dynamic collider.

##How to use

1. Set up a 3D object with a primitive collider (currently mesh colliders are broken)
2. Add the draggable component
3. Set your camera on the camera field
4. Test the drag and adjust settings if needed

##Code:

###Data structure
schema: {
camera: ecs.eid,
distanceToCamera: ecs.f32,
followSpeed: ecs.f32,
},
schemaDefaults: {
distanceToCamera: 3,
followSpeed: 50,
},
data: {
originalMass: ecs.f32,
touchPositionX: ecs.f32,
touchPositionY: ecs.f32,
},

In the schema you can configure the camera,
distance to the camera while dragging,
and drag speed.

The distance and speed variables are set with default values.
Since the camera is an object, this cannot be done automatically

The data are variables that will be changed during runtime,
which are private to the inspector.

###Initial Logic
add: (world, component) => {
// Init data
const {eid, dataAttribute} = component
const data = dataAttribute.cursor(eid)

    // Set to middle screen
    data.touchPositionX = 0.5
    data.touchPositionY = 0.5

    // Get mass data for later caching
    data.originalMass = ecs.Collider.get(world, eid).mass

},

First we get the required component data and the data attributes.
We can get the data via component.data as well, but to avoid conflict
it is better to always use the data cursor.

We set the touch position to the center, so objects move to this place first.

Then we get the original mass of the object, so we can reuse this later on.

###Drag Logic
stateMachine: ({world, eid, schemaAttribute, dataAttribute}) => {
ecs.defineState('idle')
.initial()
.onEnter(() => {
const data = dataAttribute.cursor(eid)
ecs.Collider.set(world, eid, {mass: data.originalMass})
})
.onEvent(ecs.input.SCREEN_TOUCH_START, 'following', {
target: eid,
})
ecs.defineState('following')
.onEnter(() => {
ecs.Collider.set(world, eid, {mass: 0})
})
.onTick(() => {
const schema = schemaAttribute.cursor(eid)
const {camera, distanceToCamera, followSpeed} = schema

        // Get the camera's position and rotation
        const cameraPosition = ecs.Position.get(world, camera)
        const cameraRotation = ecs.Quaternion.get(world, camera)

        // Get screen size
        // Calculate relative position of object

        // Calculate the forward vector from the camera's rotation
        const forward = {
          x: 2 * (cameraRotation.x * cameraRotation.z + cameraRotation.w * cameraRotation.y),
          y: 2 * (cameraRotation.y * cameraRotation.z - cameraRotation.w * cameraRotation.x),
          z: 1 - 2 * (cameraRotation.x * cameraRotation.x + cameraRotation.y * cameraRotation.y),
        }

        // Scale the forward vector by the desired distance
        const forwardOffset = {
          x: forward.x * distanceToCamera,
          y: forward.y * distanceToCamera,
          z: forward.z * distanceToCamera,
        }

        // Calculate the new position in front of the camera
        const newPosition = {
          x: cameraPosition.x + forwardOffset.x,
          y: cameraPosition.y + forwardOffset.y,
          z: cameraPosition.z + forwardOffset.z,
        }

        // Smoothly interpolate towards the target position (if followSpeed is used)
        const currentPosition = ecs.Position.get(world, eid)
        const smoothedPosition = {
          x: currentPosition.x + (newPosition.x - currentPosition.x) * (followSpeed / 100),
          y: currentPosition.y + (newPosition.y - currentPosition.y) * (followSpeed / 100),
          z: currentPosition.z + (newPosition.z - currentPosition.z) * (followSpeed / 100),
        }

        // Set the new position for the object
        ecs.Position.set(world, eid,
          {x: smoothedPosition.x, y: smoothedPosition.y, z: smoothedPosition.z})
      })
      // .listen(eid, ecs.input.SCREEN_TOUCH_MOVE, handleFollow)
      .onEvent(ecs.input.SCREEN_TOUCH_END, 'idle', {
        target: eid,
      })

},

The drag logic is a bit more complicated, so let's simplify.

In the idle state we simply set the mass to the starting mass, so the object is dynamic.

When we enter the draggin state, we set the mass to 0, which is static.

every tick we update the position of the dragged object to a smoothed new position
