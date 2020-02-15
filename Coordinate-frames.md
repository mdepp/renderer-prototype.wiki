Preliminary definition of the coordinate frames. This will likely change.

General idea
  1. Every frame should be right-handed. This ensures rotations between frames are actually rotations and generally simplifies things to some extent.
  2. For world-like frames, xz are horizontal and y is vertical. In particular, x is forward.
  3. For window-like frames (starting with the view frame), x is horizontal, y is vertical, and z is depth.
  4. Aside from this, frames generally should resemble OpenGL frames.

Specific frames
  - *world space* (x is forward, y is up, z is right): the frame in which models are defined (if models store a pose transform, it transforms them into this frame).
  - *view space* (x is right, y is up, z is backward): points are transformed from world space to view space by the camera pose transform. View space is the first space that uses the "window-like" convention.
  - *clip space* (x is right, y is up, z is backward): The perspective transforms brings points in view space to this space. OpenGL uses this for clipping but I'm not doing that yet.
  - *ndc space* (x is right, y is up): NDC (normalized device coordinates) space, the first 2D space, results from transforming the homogenous clip-space coordinate to 3D (by performing the perspective divide) and dropping the z-coordinate.
  - *window space* (x is right, y is up): the coordinates of individual pixels. 