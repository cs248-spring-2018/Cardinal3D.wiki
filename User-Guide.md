The User Guide provides some end-user information on how to use Cardinal3D.


## Modes and Actions

The basic paradigm in Cardinal3D is that there are three different _modes_, each
of which lets you perform certain _action_. For instance, in MeshEdit mode, you
can perform actions associated with modeling. When in Animator mode you can
perform actions associated with animation. Etc. Within a given mode, you can
switch between actions by hitting the appropriate key; keyboard commands are
listed below for each mode. Note that _the input scheme may change depending on
the mode_.

The current mode and action are displayed in the upper-left corner of the
screen.

## Scene Buffers

Rather than a standard "undo/redo" paradigm, Cardinal3D allows you to quickly load
and write the scene to numbered _buffers_ that can be quickly and easily swapped
out. Therefore, rather than having a linear history of all your edits, you can
store interesting intermediate results, possibly coming back to them later.

In the Cardinal3D interface there are 10 buffers, associated with the keys `0`
through `9`. To write the current scene to a buffer, you simply press the `w`
key, followed by the buffer number you want to write to. For instance, `w` and
then `3` will write to buffer number three. Likewise, to load a scene from a
buffer, you press `l` (i.e., lowercase L) and then a number. _Note that loading
a buffer will overwrite the current scene!_ If you want to preserve the current
scene for later use, you should write it into an unused buffer before loading an
earlier buffer. Likewise, writing into a previously-used buffer will overwrite
the contents of that buffer. Finally, loading from an unused buffer will have no
effect (the scene will remain unchanged).

Another nice feature of the buffer system in Cardinal3D is that it is persistent
across different sessions, i.e., if you quit Cardinal3D (or it crashes...) you can
still load your stored scenes from the buffers when you restart the program.
(These buffered scenes are stored as COLLADA files named `Cardinal3D_bufferN.dae`
in the same directory from which you execute Cardinal3D, which means you can also
copy them or open them in other applications.)
