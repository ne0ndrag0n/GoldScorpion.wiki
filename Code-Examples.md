```vb
import Platform.SMD.System
print( "hello world!" )
```

```
import Platform.SMD.System

define counter as u8
for counter from 0 to 10
   print( counter )
end
```

```
import Platform.SMD.System

type Vec3
   x as u8
   y as u8
   z as u8

   function addAllMembers() returns u16
      return this.x + this.y + this.z
   end
end

define vector as Vec3 = { 0, 3, 6 }
if vector.addAllMembers() = 9 then
   print( "assert passed" )
else
   print( "assert failed" )
end
```