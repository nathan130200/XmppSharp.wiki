To declare custom elements you must follow the following steps:

***

1. Create a class that will represent your element and extend the `XmppSharp.Dom.Element` class on it.

```cs
public class ServerInfo : Element
{

}
```

2. Now add a public, parameterless constructor and invoke the base class constructor containing the local name of the element and optionally with namespace.

```cs
public class ServerInfo : Element
{
    public ServerInfo() : base("setserver", Namespace.CryOnline) // qualified name, namespace URI
    {

    }
}
```

3. Add the `XmppTag` attribute to the class we just created with the same constructor parameters:

```cs
[XmppTag("setserver", "urn:cryonline:k01")]
public class ServerInfo : Element
{
    public ServerInfo() : base("setserver", Namespace.CryOnline)
    {
        // implement rest of element properties & methods.

        public long MemoryUsage
        {
            get => this.GetAttributeValue("memory_usage", 0L);
            set => this.SetAttributeValue("memory_usage", value);
        }

        // other methods & properties.
    }
}
```

4. Now register the element type in the `ElementFactory` anywhere in your application: `ElementFactory.RegisterType(typeof(ServerInfo));`
    - Or if you prefer, you can register directly through the assembly and `ElementFactory` will search the assembly looking for all classes that inherit from the `Element` class and have the `XmppTag` attribute: `ElementFactory.RegisterTypes(myAssembly)`.


***

### Important Notes

- The `XmppTag` attribute is not unique, that is, you can add it several times in the same class if your class can process several elements/namespaces at the same time.

- Don't forget that, when creating constructors with parameters, you MUST have one without parameters to perform the transformation using the ElementFactory.

- For other constructors in the class, don't forget to call `this()` in the class itself to correctly initialize the element name.

- Elements qualified by a namespace and prefix, just add the Xmlns:prefix to the list of attributes.