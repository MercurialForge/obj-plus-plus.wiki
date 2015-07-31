# OBJ++ File Format

OBJ++ (or .SKL and .SEQ) is a skeleton, deformation, and animation file format developed developed to be companions to the original OBJ. It's intended to be a simple, lightweight way to export bones, influences, weights, and animations relating to a traditional OBJ. It's ideal use it is as an intermediate format getting from a third party tool or model viewer back into Maya.

## File Format
Lines beginning with a hash character (#) are comments.

    # this is a comment

An SKL file may contain bone data, influences, and weights. This is the most basic representation of a skeleton and it's deformations properties.

    # List of bones, with name, parentID, position, rotation, and coordinates.
    bn root -1 0.0 5.8 0.0 0.0 0.0 0.0 xyz
    bn ...
    ...

    # List of vertex weights, in vertex order, detailing number of influences and influence weight pairs
    vw 1 spine_01 0.7 spine_02 0.3
    vw ...
    ...

### Bones
A bone can be specified in a line starting with "bn". The bone contains an index reference to it's parent. This index points to a bone in current list of "bn" within the SKL file.

1. Parent ID by index as int
2. Relative position in (x,y,z) as float, float, float
3. Orientation in (x,y,z) as float, float, float
4. Joint rotation can be one of the following: (xyz, yzx, zxy, zyx, yxz, xzy) as string

### Influences
An influence can be specified in a line starting with "vw".

1. Vertex Influence Count
2. Influence and Weight normalized in (influence, weight) as string, float