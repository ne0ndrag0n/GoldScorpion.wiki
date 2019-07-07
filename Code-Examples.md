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

counter = 0

while counter < 10
   print( counter )
end

counter = 0

do
   print( counter )
while counter < 10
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

```
import Platform.SMD.System
import bind from Function.Utils

function add( x as u8, y as u8 ) returns u16
   return x + y
end

define fun as closure< ( u8, u8 ) returns u16 > = add
define fun2 as closure< ( u8, u8 ) returns u16 > = bind( fun, 8 )

print( fun( 1, 2 ) )   // 3 
print( fun2( 8 ) )     // 16
```

```
def test as u8 = 42

select test
   case 42
      print( "Entered 42" )
   end
   case else
      print( "Did not enter 42" )
   end
end
```

```
def point as pointer<u8> = 0x00FF
def val as u8 = @point

print( val ) // random garbage
@point = 42
print( @point ) // 42
```