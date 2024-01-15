### **ColorE:add()**
ColorE:add() accepts either a number, a Color3 object, Vector3 object, or another ColorE object.

`Color:add(1)`
`Color:add(Color3.new(1,1,1))`
`Color:add(Vector3.new(1,1,1))`
`Color:add(ColorE.white())`

Are all acceptable and will return the original color with all values added by 1 as a new ColorE object.

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.new(1,0,0)`

`print(red:add(1))` 

This will print out a ColorE object with values **R=2,G=1,B=1** and **color=Color3.new(2,1,1)**.

`Color + Color` also works

### **ColorE:sub()**
ColorE:sub() accepts either a number, a Color3 object, Vector3 object, or another ColorE object.

`Color:sub(1)`
`Color:sub(Color3.new(1,1,1))`
`Color:sub(Vector3.new(1,1,1))`
`Color:sub(ColorE.white())`

Are all acceptable and will return the original color with all values subtracted by 1 as a new ColorE object.

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.new(1,0,0)`

`print(red:add(1))` 

This will print out a ColorE object with values **R=0,G=-1,B=-1** and **color=Color3.new(0,-1,-1)**.

`Color - Color` also works

### **ColorE:mult()**
ColorE:mult() accepts either a number, a Color3 object, Vector3 object, or another ColorE object.

`Color:mult(1)`
`Color:mult(Color3.new(1,1,1))`
`Color:mult(Vector3.new(1,1,1))`
`Color:mult(ColorE.white())`

Are all acceptable and will return the original color with all values multiplied by 1 as a new ColorE object.

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.new(1,0,0)`

`print(red:add(1))` 

This will print out a ColorE object with values **R=1,G=0,B=0** and **color=Color3.new(1,0,0)**.

`Color * Color` also works

### **ColorE:div()**
ColorE:div() accepts either a number, a Color3 object, Vector3 object, or another ColorE object.

`Color:div(1)`
`Color:div(Color3.new(1,1,1))`
`Color:div(Vector3.new(1,1,1))`
`Color:div(ColorE.white())`

Are all acceptable and will return the original color with all values divided by 1 as a new ColorE object.

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.new(1,0,0)`

`print(red:add(1))` 

This will print out a ColorE object with values **R=1,G=0,B=0** and **color=Color3.new(1,0,0)**.

`Color / Color` also works

### **ColorE:Lerp()**
ColorE:Lerp() accepts either a Color3 object or another ColorE object and an alpha value to translate the color by.

`Color:Lerp(Color3.new(1,1,1),0.5)`
`Color:Lerp(ColorE.white(),0.5)`

Are both acceptable and will return the original color translated `0.5` of the way to the desired color as a new ColorE object.

`local ColorE = require(script.ColorEModule)`

`local red = ColorE.new(1,0,0)`

`print(red:Lerp(ColorE.white()))` 

This will print out a ColorE object with values **R=1,G=0.5,B=0.5** and **color=Color3.new(1,0.5,0.5)**.

### **ColorE:min()**
ColorE:min() accepts either a Color3 object, a Vector3 object, or another ColorE object and a value as the lowest number they can be.

`ColorE:min(Color3.new(-1,0,0),0)`
`ColorE:min(Vector3.new(-1,0,0),0)`
`ColorE:min(ColorE.new(-1,0,0),0)`

Are all acceptable and will return the original color clamped to have the lowest value be `0`. 

`local ColorE = require(script.ColorEModule)`

`local negativeRed = ColorE.new(-1,0,0)`

`print(ColorE:min(negativeRed,0))` 

This will print out a ColorE object with values **R=0,G=0,B=0** and **color=Color3.new(0,0,0)**.

### **ColorE:max()**
ColorE:max() accepts either a Color3 object, a Vector3 object, or another ColorE object and a value as the highest number they can be.

`ColorE:max(Color3.new(2,0,0),1)`
`ColorE:max(Vector3.new(2,0,0),1)`
`ColorE:max(ColorE.new(2,0,0),1)`

Are all acceptable and will return the original color clamped to have the lowest value be `0`. 

`local ColorE = require(script.ColorEModule)`

`local highRed = ColorE.new(2,0,0)`

`print(ColorE:min(highRed,1))` 

This will print out a ColorE object with values **R=1,G=0,B=0** and **color=Color3.new(1,0,0)**.

### **ColorE:range()**
ColorE:range() accepts either a Color3 object, a Vector3 object, or another ColorE object the lowest number the color can have, and the highest number the color can have.

`ColorE:range(Color3.new(2,0,-1),0,1)`
`ColorE:range(Vector3.new(2,0,-1),0,1)`
`ColorE:range(ColorE.new(2,0,-1),0,1)`

Are all acceptable and will return the original color clamped between `0` and `1`. 

`local ColorE = require(script.ColorEModule)`

`local example = ColorE.new(2,0,-1)`

`print(ColorE:min(example,0,1))` 

This will print out a ColorE object with values **R=1,G=0,B=0** and **color=Color3.new(1,0,0)**.

Essentially, this function combines ColorE:min() and ColorE:max() together.