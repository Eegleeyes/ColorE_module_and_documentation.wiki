### **ColorE:invert()**
ColorE:invert() accepts either a Color3 object, Vector3 object, or another ColorE object.

`Color:invert(Color3.new(1,1,1))`
`Color:invert(Vector3.new(1,1,1))`
`Color:invert(ColorE.white())`

Are all acceptable and will return the equivalent of ColorE.black() in this case. However, it is important to make sure the values in the object of your choice **_do not exceed 1_** as that would result in negative values.

`local ColorE = require(script.ColorEModule)`
`print(ColorE:invert(colorE.white())`

This will print out a ColorE object with values **R=0,G=0,B=0** and **color=Color3.new(0,0,0)**.

### **ColorE:ToHSV()**
Same as [Color3:ToHSV()](https://create.roblox.com/docs/reference/engine/datatypes/Color3).
`exampleColor:ToHSV()`

### **ColorE:ToHex()**
Same as [Color3:ToHex()](https://create.roblox.com/docs/reference/engine/datatypes/Color3).
`exampleColor:ToHex()`

### **ColorE:ToRGB()**
Returns the RGB values as a color3, the same as doing `exampleColor.color`.

### **ColorE:getLuminance1()**
Returns the luminance of the color using method 1, the second slowest.
The method is as follows:

`L = 0.2126*R + 0.7152*G + 0.0722*B`

### **ColorE:getLuminance2()**
Returns the luminance of the color using method 2, the fastest.
The method is as follows:

`L = 0.299*R + 0.587*G + 0.114*B`

### **ColorE:getLuminance3()**
Returns the luminance of the color using method 3, the slowest.
The method is as follows:

`L = math.sqrt(0.299*R^2 + 0.587*G^2 + 0.114*B^2)`
