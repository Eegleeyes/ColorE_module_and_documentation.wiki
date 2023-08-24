### **ColorE:invert()**
ColorE:invert() accepts either a Color3 object, Vector3 object, or another ColorE object.

`Color:invert(Color3.new(1,1,1))`
`Color:invert(Vector3.new(1,1,1))`
`Color:invert(ColorE.white())`

Are all acceptable and will return the equivalent of ColorE.black() in this case. However, it is important to make sure the values in the object of your choice **do not exceed 1** as that would result in negative values.

`local ColorE = require(script.ColorEModule)`
`print(ColorE:invert(colorE.white())`

This will print out a ColorE object with values **R=0,G=0,B=0** and **color=Color3.new(0,0,0)**.
