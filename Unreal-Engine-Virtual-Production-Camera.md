For reference, here is a list of camera parameters used by Unreal Engine for real-time Virtual Production.  Some of these are calculated during the camera calibration process per lens.   If the lens is a zoom, calibration needs to be done each time the zoom is mounted on the camera as the center point of the lens will change.

Camera:
 * Position
 * Rotation
 * Sensor Width and Height

Lens:
 * Lens Model Name
 * Lens Serial Number
 * Lens Model Type (Spherical)
 * Focus Distance
 * Aperture (F-Stop)
 * Zoom
 * Distortion K1..K6, P1, P2
 * Lens Center X,Y
 * Fx Fy
 * Nodal Point Offset (Location, Rotation)

    - Patrick Palmer