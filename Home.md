# OBJ++ File Format

OBJ++ (or .SKL and .SEQ) is a skeleton, deformation, and animation file format developed developed to be companions to the original OBJ. It's intended to be a simple, lightweight way to export bones, influences, weights, and animations relating to a traditional OBJ. It's ideal use it is as an intermediate format getting from a third party tool or model viewer back into Maya.

## SKL File Format
Lines beginning with a hash character (#) are comments.

    # this is a comment

An SKL file contains bone data, influences, and weights. This is the most basic representation of a skeleton and it's deformations properties.

    # List of bones, with name, parentID, position, rotation, and coordinates.
    bn root -1 0.0 5.8 0.0 0.0 0.0 0.0 xyz
    bn ...
    ...

    # List of vertex weights, in vertex order, with influence, weight pairs
    vw 1 spine_01 0.7 spine_02 0.3
    vw ...
    ...

### Bones
A bone can be specified in a line starting with "bn". The bone contains an index reference to it's parent. This index points to a bone in current list of "bn" within the SKL file.

1. Parent ID by index as int
2. Relative position in (x,y,z) as float, float, float
3. Orientation in (x,y,z) as float, float, float
4. Joint rotation can be one of the following: (xyz, yzx, zxy, zyx, yxz, xzy) as string

**Example**

    bn root -1 0.0 5.8 0.0 0.0 0.0 0.0 xyz

### Influences
An influence can be specified in a line starting with "vw".

1. Vertex Influence Count as int
2. Influence and Weight normalized in (influence, weight) as string, float

**Example**

    vw 1 spine_01 0.7 spine_02 0.3

## SEQ File Format
Lines beginning with a hash character (#) are comments.

    # this is a comment

A SEQ file contains animation keyframe data. This is representation of the animation. All frames are written and read according to timeline position.

    # List of frames, bones, and rotations.
    f spine_01 1 0.0 34.5 10.0
    f ...
    ...

### Frames
A frame can be specified in a line starting with "f". Frames are written and read in hierarchical and chronological order. Following the order of the hierarchy all bones with keys at timeline position 0 (zero) are written in sequential order. Then again for timeline position 1 (one), and so forth.

1. Bone name as string
2. Frame as int
3. Absolute rotations in (x,y,z) as float, float, float

**Example**

		f spine_01 1 0.0 34.5 10.0

**Hierarchical Frame Example**

A three joint skeleton animation written as a SEQ

    # Frame 0
    f joint01 0 0.0 0.0 10.0
    f joint02 0 0.0 0.0 10.0
    f joint03 0 0.0 0.0 10.0
    # Frame 5
    f joint01 5 0.0 34.5 10.0
    f joint02 5 0.0 34.5 10.0
    f joint03 5 0.0 34.5 10.0
    f ...
    ...