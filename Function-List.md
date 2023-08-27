# List of Functions: 

## Initialization functions:

* **[colorE.new()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorenew)** -- accepts numbers between 0 and 1, a Color3, or a Vector3 and returns an object with R,G,B, and color values

* **[colorE.fromHSV()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorefromhsv)** -- accepts numbers between 0 and 1, a Color3, or a Vector3 and returns an object with H,S,V, and color values

* **[colorE.fromRGB()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorefromrgb)** -- accepts numbers between 0 and 255, a Color3, or a Vector3 and returns an object with R,G,B, and color values

* **[colorE.fromHex()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorefromhex)** -- accepts a string and returns an object with R,G,B, and color values

* **[colorE.black()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#coloreblack)** -- returns a colorE object with R,G,B, and color values correlating to black

* **[colorE.white()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorewhite)** -- returns a colorE object with R,G,B, and color values correlating to white

* **[colorE.red()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorered)** -- returns a colorE object with R,G,B, and color values correlating to red

* **[colorE.green()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#coloregreen)** -- returns a colorE object with R,G,B, and color values correlating to green

* **[colorE.blue()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#coloreblue)** -- returns a colorE object with R,G,B, and color values correlating to blue

* **[colorE.yellow()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#coloreyellow)** -- returns a colorE object with R,G,B, and color values correlating to yellow

* **[colorE.cyan()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorecyan)** -- returns a colorE object with R,G,B, and color values correlating to cyan

* **[colorE.magenta()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#coloremagenta)** -- returns a colorE object with R,G,B, and color values correlating to magenta / pink

* **[colorE.random()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Initalization-Functions#colorerandom)** -- returns a colorE object with a random color

## Math functions:

* **[colorE:Lerp()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#colorelerp)** -- accepts a color3 or a colorE object and an alpha to lerp them between, returning the resulting color3

* **[colorE:add()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#coloreadd)** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of adding them as a new colorE object

* **[colorE:sub()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#coloresub)** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of subtracting them as a new colorE object

* **[colorE:mult()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#coloremult)** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of multiplying them as a new colorE object

* **[colorE:div()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#colorediv)** -- accepts number, Color3, another colorE object, or a Vector3 and returns the result of dividing them as a new colorE object

* **[colorE:min()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#coloremin)** -- accepts number, Color3, another colorE object, or a Vector3 and a minimum to constrain it to and returns the result of the operation as a new colorE object

* **[colorE:max()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#coloremax)** -- accepts number, Color3, another colorE object, or a Vector3 and a maximum to constrain it to and returns the result of the operation as a new colorE object

* **[colorE:range()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Math-Functions#colorerange)** -- same as colorE:max(colorE:min(x,min),max)

## Special Functions:

* **[colorE:invert()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Special-Functions#coloreinvert)** -- accepts a Color3, another colorE object, or a Vector3 and returns the result of inverting it by subtracting it from 1 as a new colorE object

* **[colorE:ToHSV()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Special-Functions#coloretohsv)** -- same as Color3:ToHSV()

* **[colorE:ToHex()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Special-Functions#coloretohex)** -- same as Color3:ToHex()

* **[colorE:ToRGB()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Special-Functions#coloretorgb)** -- returns the stored color3 value, so, not really needed, but there

* **[colorE:getLuminance1()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Special-Functions#coloregetluminance1)** -- returns the luminance of a colorE object, using method 1

* **[colorE:getLuminance2()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Special-Functions#coloregetluminance2)** -- returns the luminance of a colorE object, using method 2

* **[colorE:getLuminance3()](https://github.com/Eegleeyes/ColorE_module_and_documentation/wiki/Special-Functions#coloregetluminance3)** -- returns the luminance of a colorE object, using method 3, but is also the slowest