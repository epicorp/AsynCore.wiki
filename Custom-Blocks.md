Custom Blocks are more advanced than custom items, so go read that one first.

## LocalEvents
the @LocalEvent annotation is used for listeners of per-block events
```java
public class MyBlock {
   ... fields and other methods ...
   @LocalEvent
   private void place(PlaceEvent event) {
   	System.out.println("placed!");
	event.getBlock().setType(Material.STONE);
   }
   ... serializers and deserializers ... 
}
```

I'm too lazy to write docs on this, but it's not too complicated, if the examples aren't enough, tell me and I'll update them

[Simple Example](https://github.com/epicorp/AsynCore/blob/master/src/main/java/net/devtech/asyncore/testing/TestBlock.java)
[Advanced Example](https://github.com/epicorp/AsynCore/blob/master/src/main/java/net/devtech/asyncore/testing/SuperFurnace.java)

### BlockItem
block item is a class that allows you to handle block and item logic in the same class, look at the [TestBlock.java](https://github.com/epicorp/AsynCore/blob/master/src/main/java/net/devtech/asyncore/testing/TestBlock.java) for reference