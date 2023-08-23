# List of Functions: 

## Initialization functions:

* **colorE.new()** -- accepts numbers between 0 and 1, a Color3, or a Vector3 and returns an object with R,G,B, and color values

* **colorE.fromHSV()** -- accepts numbers between 0 and 1, a Color3, or a Vector3 and returns an object with H,S,V, and color values

* **colorE.fromRGB()** -- accepts numbers between 0 and 255, a Color3, or a Vector3 and returns an object with R,G,B, and color values

* **colorE.fromHex()** -- accepts a string and returns an object with R,G,B, and color values

* **colorE.black()** -- returns a colorE object with R,G,B, and color values correlating to black

* **colorE.white()** -- returns a colorE object with R,G,B, and color values correlating to white

* **colorE.red()** -- returns a colorE object with R,G,B, and color values correlating to red

* **colorE.green()** -- returns a colorE object with R,G,B, and color values correlating to green

* **colorE.blue()** -- returns a colorE object with R,G,B, and color values correlating to blue

* **colorE.yellow()** -- returns a colorE object with R,G,B, and color values correlating to yellow

* **colorE.cyan()** -- returns a colorE object with R,G,B, and color values correlating to cyan

* **colorE.magenta()** -- returns a colorE object with R,G,B, and color values correlating to magenta / pink

* **colorE.random()** -- returns a colorE object with a random color

## Math functions:

* **colorE:Lerp()** -- accepts a color3 or a colorE object and an alpha to lerp them between, returning the resulting color3

* **colorE:add()** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of adding them as a new colorE object

* **colorE:sub()** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of subtracting them as a new colorE object

* **colorE:mult()** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of multiplying them as a new colorE object

* **colorE:div()** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of dividing them as a new colorE object

* **colorE:min()** -- accepts number, Color3, another colorE object, or a Vector3 and a minimum to constrain it to and returns the result of the operation as a new colorE object

* **colorE:max()** -- accepts number, Color3, another colorE object, or a Vector3 and a maximum to constrain it to and returns the result of the operation as a new colorE object

* **colorE:range()** -- same as colorE:max(colorE:min(x,min),max)

## Special Functions:

* **colorE:invert()** -- accepts a Color3, another colorE object, or a Vector3 and returns the result of inverting it by subtracting it from 1 as a new colorE object

* **colorE:ToHSV()** -- same as Color3:ToHSV()

* **colorE:ToHex()** -- same as Color3:ToHex()

* **colorE:ToRGB()** -- returns the stored color3 value, so, not really needed, but there

* **colorE:getLuminance1()** -- returns the luminance of a colorE object, using method 1

* **colorE:getLuminance2()** -- returns the luminance of a colorE object, using method 2

* **colorE:getLuminance3()** -- returns the luminance of a colorE object, using method 3, but is also the slowest