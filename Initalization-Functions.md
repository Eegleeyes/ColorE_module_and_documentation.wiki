# Basic Initalization Functions:
### **ColorE.new()**
ColorE.new() accepts either 3 numbers ranging from 0 to 1, a Color3 object, or a Vector3 object with values ranging from 0 to 1.

`ColorE.new(1,0,0)`
`ColorE.new(Color3.new(1,0,0))`
`ColorE.new(Vector3.new(1,0,0))`

Are all acceptable, and all will result in a ColorE object with values **R=1, G=0, B=0**, and **color=Color3.new(1,0,0)**. The color value is for some operations and ease of use.

***

Here is an example of printing out the values in a ColorE object:

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.new(1,0,0)`

`print(red.R)`

`print(red.G)`

`print(red.B)`

`print(red.color)`

### **ColorE.fromHSV()**
ColorE.fromHSV() accepts either 3 numbers ranging from 0 to 1, a Color3 object, or a Vector3 object with values ranging from 0 to 1.

`ColorE.fromHSV(1,1,1)`
`ColorE.fromHSV(Color3.new(1,1,1))`
`ColorE.fromHSV(Vector3.new(1,1,1))`

Are all acceptable, and will result in a ColorE object with values **H=1, S=1, V=1**, and **color=Color3.fromHSV(1,1,1)** with the exception of the Color3 input, that will result in only having the color value filled appropriately, as conversions from RGB to HSV have not been implemented yet. The color value is for some operations and ease of use.

***

Here is an example of printing out the values in a ColorE object:

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.fromHSV(1,0,0)`

`print(red.H)`

`print(red.S)`

`print(red.V)`

`print(red.color)`

### **ColorE.fromRGB()**
ColorE.fromRGB() accepts either 3 numbers ranging from 0 to 255, a Color3 object, or a Vector3 object with values ranging from 0 to 255.

`ColorE.fromRGB(255,0,0)`
`ColorE.fromRGB(Color3.fromRGB(255,0,0))`
`ColorE.fromRGB(Vector3.new(255,0,0))`

Are all acceptable, and will result in a ColorE object with values **R=255, G=0, B=0**, and **color=Color3.fromRGB(255,0,0)**. The color value is for some operations and ease of use.

***

Here is an example of printing out the values in a ColorE object:

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.fromRGB(255,0,0)`

`print(red.R)`

`print(red.G)`

`print(red.B)`

`print(red.color)`

### **ColorE.fromHex()**
ColorE.fromHex() accepts either a hex string, or a Color3 object.

`ColorE.fromHex("#ff0000")`
`ColorE.fromHex(Color3.new(1,0,0))`

Are all acceptable, and will result in a ColorE object with value **color=Color3.fromHex("#ff0000")**. Putting in the code as a string will also yield a **code** value, the code value will equal the string code put in. The color value is for some operations and ease of use.

***

Here is an example of printing out the values in a ColorE object:

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.fromHex("#ff0000")`

`print(red.code)`

`print(red.color)`

# Constant Initalization Functions:
These functions simply give a pre-defined ColorE object.
These functions are now **DEPRICIATED**, you can enable them in the code if you want, but it has been replaced by simply typing the function name like:
`ColorE.black`

### **ColorE.black()**
Returns a ColorE object with the following values:
* **R = 0**
* **G = 0**
* **B = 0**
* **color = Color3.new(0,0,0)**

### **ColorE.white()**
Returns a ColorE object with the following values:
* **R = 1**
* **G = 1**
* **B = 1**
* **color = Color3.new(1,1,1)**

### **ColorE.red()**
Returns a ColorE object with the following values:
* **R = 1**
* **G = 0**
* **B = 0**
* **color = Color3.new(1,0,0)**

### **ColorE.green()**
Returns a ColorE object with the following values:
* **R = 0**
* **G = 1**
* **B = 0**
* **color = Color3.new(0,1,0)**

### **ColorE.blue()**
Returns a ColorE object with the following values:
* **R = 0**
* **G = 0**
* **B = 1**
* **color = Color3.new(0,0,1)**

### **ColorE.yellow()**
Returns a ColorE object with the following values:
* **R = 1**
* **G = 1**
* **B = 0**
* **color = Color3.new(1,1,0)**

### **ColorE.cyan()**
Returns a ColorE object with the following values:
* **R = 0**
* **G = 1**
* **B = 1**
* **color = Color3.new(0,1,1)**

### **ColorE.magenta()**
Returns a ColorE object with the following values:
* **R = 1**
* **G = 0**
* **B = 1**
* **color = Color3.new(1,0,1)**

### **ColorE.random()**
Returns a Color3 object with random **R,G,B**, and **color** values