![Program Screenshot](./images/program-screenshot.png)

This is an interactive visualization of the 2D toric code that includes automatic decoding, clear X/Z loop visualization and a synchronized 3D torus.

This applet is created as the learning aid for the final group project of UCSB's [MATH 145 - Introduction to Topology](https://catalog.ucsb.edu/courses/MATH%20145/general-aoYks) in Fall 2026.

## Tutorial

You can use this applet either by visiting the [GitHub Page](https://wish-lin.github.io/toric-code-explorer/) or download this entire repo. It is entirely self contained and `index.html` can be started without a local server. This applet is **not** designed for device with narrow screens.

1. The qubits are located on the edges. Click on the edges on the 2D grid to add or remove a Pauli X or Z error. An edge can carry both an X and a Z error at once. The torus is interactive too: drag with the left mouse button to rotate it and scroll to zoom in and out, and you can watch where your errors show up on the surface. Notice that the excitations (shown in gold) only occur at the *boundary* of error paths.
2. You can also randomly fill in errors across the grid. X and Z errors are independent, and you can set their fill densities separately.
3. Use the `Decode` button to run Edmond's blossom algorithm, a classical decoder which pairs up excitations with the lowest total path cost, as shorter error chains (fewer errors) are exponentially more likely than longer ones. The problem it solves is known as Minimum Weight Perfect Matching (MWPM).
4. Finally, use ``Show Loops Only`` button to display only the corrected results. If all loops are contractible on the torus, then the correction succeeded. If not, a logical error occurred and the correction failed. Note that in this mode, the Z segments are drawn on the dual lattice to better visualize the loop.

Example of a successful correction: All resulting loops are contractible (stabilizers):
![Success](./images/success-padded.png)

Example of a failed correction: One loop is non-contractible and wraps around the torus (logical operator):
![Error](./images/error-padded.png)

5. At error density <10%, correction almost always succeed and at error density >20%, correction almost always fail. Try it yourself and see if this is true! (The exact cutoff is 15.5% as detailed in [this blog post](https://arthurpesah.me/blog/2023-05-13-surface-code/))

## Built with

### Three.js

This project uses [Three.js](https://github.com/mrdoob/three.js/) to generate the synchornized 3D torus. Three.js is licensed under the MIT License.

To make the applet self-contained and usable locally without server of any kind, I used older builds of Three.js where both scripts I want still exist in non-module form (both later got deprecated). Modern ES modules trigger CORS errors and are therefore not suitable for a 100% local applet.

- three.js: `/build/three.min.js` ([r160](https://github.com/mrdoob/three.js/tree/r160)) (The r147 version of this file creates a R/B channel bug in Firefox)
- OrbitControl.js: `/examples/js/controls/OrbitControls.js` ([r147](https://github.com/mrdoob/three.js/tree/r147))

You can easily modify this applet to use CDN-delivered, up-to-date Three.js if display bugs occur on future browsers.

### EdmondsBlossom

This project uses [EdmondsBlossom](https://github.com/mattkrick/EdmondsBlossom), a JavaScript implementation of [Edmond's Blossom Algorithm](https://en.wikipedia.org/wiki/Blossom_algorithm) to perform the decode. EdmondsBlossom is licensed under the MIT License.

The script is originally a CommomJS module, it is modified to a plain JS file with IIFE and properly declared variables by Claude Sonnet 5.5 (Medium).

- blossom.js: `/app/blossom.js`

## Declaration of LLM use

Claude Opus 5.5 (Medium) is used for implementing the following features of the project:

- Three.js: Wrote the code that maps the 2D canvas onto the torus's 3D surface.
- EdmondsBlossom: Wrote the code that interfaces between the 2D canvas's state array and the library itself.

All remaining code were written by me (Wei-Hsu Lin).

## Acknowledgments

This applet's color scheme is a direct replica of [this blog post](https://arthurpesah.me/blog/2023-05-13-surface-code/) by Arthur Pesah, and this project is essentially an independent JS implementation of the contents of this post. It also helped greatly in our understanding of the toric code.

I would like to thank Baipalm Tamajai, Cayden Morris and Minsoo Kim for their work on the rigorous math & physics side of the project.