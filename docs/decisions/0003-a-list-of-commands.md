# 3. The proved part does not know what draws

## Question

How does the proved part reach the screen?

## Decision

`view` gives a list of drawing commands, and a renderer draws it. The first renderer is GDI.

## Why

The list can be proved and compared. GDI drew a frame in 5.5 ms, under the 6.9 ms of a 144 Hz screen, on the
computer where it was measured, and pictures can be compared pixel by pixel.

## Rejected

Direct3D 11 from the start. It comes when a measurement shows that GDI misses the frame.
