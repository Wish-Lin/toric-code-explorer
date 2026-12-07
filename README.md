![Program Screenshot](./images/program-screenshot.png)

# Purpose:

This repository houses the learning aid for the Math 145 group project.  The code was written by Wish Lin.  The final product demonstrates the Toric Code in a visual, interactive style. 

## Tutorial

You can use this applet either by visiting the [GitHub Page](https://wish-lin.github.io/toric-code-explorer/) or download this entire repo. It is entirely self contained and `index.html` can be started without a local server. This applet is **not** designed for device with narrow screens.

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



## Acknowledgments

I would like to thank Baipalm Tamajai, Cayden Morris and Minsoo Kim for their work on the rigorous math & physics side of the project.