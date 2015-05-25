## Key features
* **Object universality**
Every object (element, group of elements) has a set of universal properties:
   * automatic bounding box
   * position of the centre _within the bounding-box coordinate system_
   * position of the object's centre in the global coordinate system [x,y,z] _- z is virtual to change the scale and apply a DoF blur effect (global parameters of the scene)_
   * orientation of the bounding box [rx,ry,rz] _- rx and ry are virtual via CSS 3D transforms of flat objects_
   * scale of the bounding box [x,y]
   * list of effects _- affect the visual representation_
   * list of attached 1D/2D distributions _e.g. to control the properties of linked objects in a grid_
   * fill
   * stroke
* **Property accessibility**
   * externally accessible to be animated or changed interactively
   * can be written and read in a text format _e.g. JSON strings_


## Drawn elements
* **Rectangle**
   * width
   * height
* **Ellipse**
   * radius X
   * radius Y _automatic conversion to Circle if same as radius X_
   * start angle [0,2PI]
   * end angle [0,2PI]
* **Line**
   * type of the line paramaterisation
   * list of points [x,y] _automatic conversion to Line/Polyline/Polygon/Path_
      * non-empty fill automatically converts to a Polygon or a closed Path
* **Grid** _a Line with additional properties_
   * a list of linked objects _put in each vertex in the same order as in the list_
   * a list of 1D/2D distributions for particular properties of the linked objects that have to be varied _overwrite the defaults properties of the linked objects themselves_