# Proper - An easy framework for handling property Bundles in Scala

## Quick start

### Necessary imports

To simply start working with properties using Proper, just add an application.properties file on your project classpath and the two imports to the Scala source file:

   import prv.zielony.proper.inject._  
   import prv.zielony.proper.default._  
   import prv.zielony.proper.converters.auto._  

### Injecting properties

Now you can inject any property from application.properties using the simplest syntax:

    %("property.name")

Properties are interpreted as Strings by default, but will automatically to any of the following types:

* Boolean  
* Int  
* Long  
* Float  
* Double  
* Byte  
* Short  

To trigger conversion, just assign the property to something of one of these types, for instance:

    val booleanProperty:Boolean = %("boolean.property")  

    def longFunction(a:Long) = a * a  
    longFunction(%("long.property"))  

## Using Bundles

### Loading Bundles

To load a Bundle, from which the properties can be retrieved, use the following DSL:

    val classpathBundle = load(classpath:/"some/folder/sample.properties")  
    val filesystemBundle = load(filesystem:/"other/folder/other.properties")  

### Getting properties from a specific Bundle

To retrieve properties from a specific bundle use:

    %("property.name" @@ someBundle)  

where someBundle is a bundle loaded as shown above

### Default bundle

By default, if you import prv.zielony.proper.default._, the "application.properties" bundle is loaded as a default one. If you want to load another bundle as the default one, omit the import and load it as follows:

    implicit val defaultBundle = load(classpath:/"some/other.properties")  

## Localization

TODO

## Injecting Options

### Without autoconversion

If a property is missing in the application bundle, injecting it into a field of a simple type will throw an Exception. To handle this case is a purely functional way, you can inject properties as Option[T]:

    val intOption = %("property.name" @@ someBundle) ?  

In this case, if there is no such property, None will be injected

### With autoconversion

If the prv.zielony.proper.converters.auto._ import is present, you can directly inject into Option types.

    val intOption:Option[Int] = %("property.name" @@ someBundle)  

## Injecting Eithers 

### Without autoconversion

Apart from missing property, other exceptional cases may occur, such as:

* the property was specified in an incorrect format for the type, to which it is injected
* trying to inject from a default bundle when it is not defined
* Properties file is not readable

To handle this in a functional way, you can inject an Either[PropertyException, T] where PropertyException is a custom class with the following values that it can have in the "cause" field(case objects):

* PropertyNotFound if there is no such property in the bundle  
* BundleNotFound if trying to load from a bundle that doesn't exist  
* ConversionError if the property was given in the incorrect format  
* IncorrectBundleFormat if there was an error reading the properties  

and T is the type of the property. For example:

    val longEither = %("propery.name") either  

### With autoconversion

If the prv.zielony.proper.converters.auto._ is present, you can inject Either[PropertyException, T] directly into fields typed as such. For example:

    val longEither:Either[PropertyException, Long] = %("property.name")  

## Explicit type control

If you don't want to use implicit conversions, you can have explicit control over the type of the injected property. To do this, drop the prv.zielony.proper.conversions.auto._ import

    val byteProperty = long(%("byte.property"))  
    val floatOption = float(%("float.property") ?)  
    val shortEither = short(%("short.property") either)  

The following conversions are available:
* boolean
* int  
* long  
* float  
* double  
* byte  
* short  