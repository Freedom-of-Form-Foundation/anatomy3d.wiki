> NOTE: The API is a work-in-progress, and this document might be incomplete or out-of-date.

# Introduction to the API
In this example, we will create a single `LongBone` object and display it in Godot.

Currently, a `LongBone` is represented as a general curve in 3D space, along with a radius along this curve to make the bone space-filling. 3D curves are implemented using the `Geometry.Curve` class. This class is only an abstract class, though, since curves can be represented in different ways depending on the needs. For example, the simplest implementation of a 3D curve is `Geometry.Line`, a simple line element with a start and end point.

### Creating a line
Let's create a simple line element starting at `(0, 0, 1)` and ending at `(0, 0, -1)`. To do this, we need to use a `Vector3` to represent the points. The AnatomyEngine makes use of C#'s built-in `Vector3` implementation as opposed to Godot's or Unity's implementation to remain compatible with any other game engine. Unfortunately, that does mean you cannot use Godot's or Unity's `Vector3` directly, you will have to use C#'s standard one. To use this standard `Vector3`, write at the start of your C# file:
```
using Numerics = System.Numerics;
```
You can make use of this `Vector3` type by typing `Numerics.Vector3`.

We can define a simple line element as follows:
```
Line centerLine = new Line(new Numerics.Vector3(0.0f, 0.0f, 1.0f), new Numerics.Vector3(0.0f, 0.0f, -1.0f));
```
This creates a `Line` object that starts at `(0, 0, 1)` and ends at `(0, 0, -1)` in space.

### Creating a bone
Now let's create a simple bone out of this line element.
```
var bone = new Anatomy.Bones.LongBone(centerLine, 1.0f);
```
This creates a `LongBone` object, with the `centerLine` describing its position and shape in space, with cylindrical radius `1.0f` at all points across its length. You can change the radius to make the bone thicker or thinner.

### Displaying the bone
Now that we have defined the bone, the engine can internally use it. However, it doesn't yet display. To do that, we have to tell Godot to display our object. We do this by first generating a mesh, and then converting this mesh to something Godot understands. Within the code file of a spatial node of Godot, you can write the following code to add a new mesh instance to the node that displays the bone.
```
// Generate the geometry vertices of the first bone with resolution U=64 and resolution V=64:
UVMesh mesh = bone.GetGeometry().GenerateMesh(64, 64);

// Finally upload the mesh to Godot:
MeshInstance newMesh = new MeshInstance();
newMesh.Mesh = new GodotMeshConverter(mesh);

AddChild(newMesh);
```
Here we have generated a renderable mesh called `mesh`, which contains the render data. Then, we make a new Godot node (a `MeshInstance`) to put this mesh in, using `newMesh.Mesh = new GodotMeshConverter(mesh)` to convert the mesh to a Godot-readable format. Finally, we add this new Godot node to the scene, by using `AddChild(newMesh)`.

Now the bone should be displayed when you run the code!

## Advanced functions
When we created the bone, we used the code `new Anatomy.Bones.LongBone(centerLine, 1.0f)` to create a new bone with radius 1. We can put in any number as the radius, or even a mathematical function so that the bone has a varying radius across its length. To do this, let's introduce a `CubicSpline1D` object, which can be used to smoothly define the radius of the bone at several points.

This object takes a list of radii at each position along the bone, which it smoothly interpolates over. This list must be sorted, so we make a `SortedList<float, float>` to store these points.
```
SortedList<float, float> radiusPoints = new SortedList<float, float>();
radiusPoints.Add(0.0f, 1.2f);
radiusPoints.Add(1.0f, 0.3f);
```
This creates a list of two points: at the start of the bone (at `0.0f`), the radius of the bone is `1.2f`. At the end of the bone (at `1.0f`), the radius is `0.3f`. You can add more points in-between, to create more complex shapes.

> Note: the bone domain is defined from `0.0f` (start) to `1.0f` (end), so adding points outside of this domain will not show up on the bone.

Now we create a cubic spline out of these points:
```
CubicSpline1D boneRadius = new CubicSpline1D(radiusPoints);
```
We can use this mathematical object in place of the number that we used previously for the radius of the bone.
```
var bone = new Anatomy.Bones.LongBone(centerLine, boneRadius);
```
## Further reading
To view the full code example file, take a look at [gui/ExampleBone.cs](https://github.com/Lathreas/anatomy3d/blob/master/gui/ExampleBone.cs).