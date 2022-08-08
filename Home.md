# Element Model

Classes that conform to the element model may be registered to an ElementBuilder and constructed provided data and dependencies. 

Element classes are annotated using the @ElementModel annotation. They must be declared `public`, may not be records, and may not be abstract. If they are inner classes, they must additionally be declared `static`. 

The @ElementModel annotation takes a single string argument. This string must conform to the regex pattern `([a-z\d_\-.]+)?:?([a-z\d_\-./]+)?`. It will be parsed into a key which must uniquely identify the element. Elements with duplicate keys may not be registered to the same ElementBuilder. 

## Data

Element classes may require specific data to be constructed. If present, data objects must provide a way to associate themselves with a specific kind of element by providing a key. There are several ways to do this:

* Data objects can implement Keyed
* Data objects can be annotated with @ElementData which provides a valid key string 
* Data objects can be declared directly within an element class (such that the element class is its "declaring class") and be annotated with @ElementData

These methods are listed in order of general priority. For example, if a data object implements Keyed, its `key` method will be used to supply the key; its annotation value (if any) will be ignored. Data objects that do not implement Keyed will need to be annotated with @ElementData regardless of if it is used to supply the key itself (for example, if the key is inferred from the declaring element class).

### Processor Methods
If an element class requires specific data, it must provide a ConfigProcessor. This can be done through a "processor method". A processor method is a `public static` method declared on an element class that returns an object assignable to ConfigProcessor, and takes no parameters. The processor method must additionally be annotated with @ProcessorMethod. There may only be 0 or 1 processor methods on a given element object. Additionally, there may only be 0 processor methods if the element object does not require any data. 

```java
@ElementModel("example")
public class Example {
    // The name of this method is not important, it can be anything
    @ProcessorMethod
    public static ConfigProcessor<?> processor() {
        return new ConfigProcessor<>() {
            @Override
            public Data dataFromElement(ConfigElement element) throws ConfigProcessException {
                int value = element.getNumberOrThrow("value);
                return new Data(value);
            }

            @Override
            public ConfigElement elementFromData(Data data) throws ConfigProcessException {
                ConfigNode node = new LinkedConfigNode(1);
                node.putNumber(data.value);
                return node;
            }
        }
    }

    /*
    Constructor/factory method omitted for brevity
    */

    @ElementData
    public record Data(int value) {}
}
```
*Example of a simple processor method*

Each element object may require a maximum of 1 data object. If an element object does not declare an explicit factory method (more on that later), it might have to annotate its data constructor parameter with @ElementData. This is *only* required when the data object is *not* itself annotated with @ElementData.

```java
@ElementModel("example")
public class Example {
    /*
    ... ConfigProcessor method omitted for brevity
    */

    // More on this annotation later
    @FactoryMethod 
    public Example (Data data) {
        //...
    }

    // ElementData annotation is NOT required on the constructor parameter, because it's already declared here
    @ElementData
    public record Data(int value) {}
}
```
*Example where @ElementData is not required on the constructor parameter*

```java
@ElementModel("example")
public class Example {
    /*
    ... ConfigProcessor method omitted for brevity
    */

    @FactoryMethod 
    public Example (@ElementData Data data) {
        //...
    }
}

public class Data implements Keyed {
    public Key key() {
        return Key.key("default:example");
    }
}
```
*@ElementData is required on the constructor here, because otherwise there's no way for Element to be sure what parameter is supposed to be the data parameter*

## Factories

Element objects must expose a way to construct themselves. This can be done in one of two methods:

* An explicit factory method
* A factory constructor

The explicit factory method takes precedence over the factory constructor, if both are present. The factory method, if present, must be declared on the element class, `public static`, and return something assignable to `ElementFactory`. Additionally, the second type parameter must be assignable to the element type. There may not be more than 1 factory method.

Factory constructors are a more concise way of supplying a factory. Factory constructors must be publicly accessible and annotated with @FactoryMethod. There may only be one factory constructor. For element objects that have no data or dependencies, the factory constructor may require no parameters. However, an element object that has a valid ProcessorMethod *must* supply an appropriate data parameter.

## Dependencies

In addition to data, element objects may require *dependencies*. Dependencies may be of any type. They also have a name attached to them.  

