### Render and UX

* **`src/components/nodes/CustomNodeBase.tsx`**

* Draws a node, resizer, and **bidirectional handles** (3 per side).
* Important parts:

* `BiHandle` / `renderBiHandles` — create **pairs** of `source`/`target` hits (14x14 HIT zones) + visible point.
* Handle availability management:

* default connection start **only from `source`**, `target` is enabled **only when already pulling from `source`**.
* Resize:

* `onResize` → local store: `updateNodeSize(id, w, h)`.
* `onResizeEnd` → DB: `updateComponentSizeAndData(componentId, {width,height})` and `updateComponentPosition(componentId,{x,y})`.
* Geometry:

* `useLayoutEffect(updateNodeInternals)` — forced recalculation of handle centers in RF after visibility/size changes.
* Connection validation: `isValidConnection = isValidConnectionFactory(...)` (see below).

* **`src/components/edges/ConnectionPreview.tsx`**

* Draws a **preview line** during drag-connect.
* Key:

* `Top` handle offset: `HANDLE_T_Y_OFFSET = -3` (matches production render).
* "Sticky" to the nearest DOM handle: `findNearestHandle(...)`
comparison in **flow coordinates** with the threshold `SNAP_HANDLE_PX / zoom`.
* Heuristics of the target side, if not hit by handle: `nearestSideToPointRect`.
* Call the general router:
`buildOrthogonalPath({ stubs: { src: TB/LR, tgt: TB/LR }, selfSides: {src,tgt}, ... })`
The key (`edgeId`) includes **coordinates and stubs** so that the cache does not overlap between frames.
* Update store preview: `setConnectPreview({...srcSide, tgtSide, tgtAnchor, srcHandleId, tgtHandleId, tgtNodeId})`.