---
title: Serialize .NET Framework Types for Legacy Clients
description: Review historical .NET Framework serialization for the Windows client, including serializable types, custom serialization, and server-side assignment.
author: SusanneWindfeldPedersen
ms.date: 11/30/2026
ms.topic: how-to
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Serializing .NET Framework types

> [!IMPORTANT]
> This article preserves historical .NET Framework serialization guidance for the legacy Dynamics NAV and Business Central Windows client. That client was removed in Business Central version 15.0, 2019 release wave 2. The deployment and transfer procedures for the Windows client don't apply to current Business Central versions. Learn more in [Deprecated features in the platform](../upgrade/deprecated-features-platform.md#the-windows-client).
>
> Current AL .NET interoperability is server-side and available only for on-premises deployments with `"target": "OnPrem"`. Use assemblies that are compatible with your Business Central server's .NET runtime. Learn more about current .NET interoperability development in [Getting started with Microsoft .NET interoperability from AL](devenv-get-started-call-dotnet-from-al.md).

## Historical Windows client serialization

In Microsoft .NET Framework, serialization converts an object into a format that can be transmitted across a network connection. Historical .NET Framework interoperability used serialization to share data between client-side and server-side .NET Framework objects. A `DotNet` variable could target the Windows client or the server. These objects sometimes needed to share data, such as return values and parameters. In that historical model, serialization was required in these cases:

- When a server-side object was assigned to a client-side object, or the reverse.

- When a server-side object was passed as a parameter in a method call to a client-side object, or the reverse.

This mechanism required the .NET Framework types used by the `DotNet` variables to be serializable. Many types in the .NET Framework class library already meet that requirement. If a type isn't serializable, modifying it requires access to its source code.

> [!IMPORTANT]
> Even in that historical model, Microsoft .NET Framework interoperability objects couldn't target the [!INCLUDE[webclient](includes/webclient.md)].

## Make a type serializable

The following sections describe two approaches used by historical .NET Framework formatter-based serialization: applying [SerializableAttribute](/dotnet/api/system.serializableattribute?view=netframework-4.8&preserve-view=true) for default field serialization, or also implementing [ISerializable](/dotnet/api/system.runtime.serialization.iserializable?view=netframework-4.8&preserve-view=true) to control the serialized data. These contracts don't control `System.Text.Json` serialization. Starting with .NET 9, the in-box `BinaryFormatter` implementation always throws `PlatformNotSupportedException`. For current development, choose a supported serializer that's compatible with your server's .NET runtime. Learn more in the [BinaryFormatter migration guide](/dotnet/standard/serialization/binaryformatter-migration-guide/).

### Basic serialization using SerializableAttribute

For historical formatter-based serialization, apply [SerializableAttribute](/dotnet/api/system.serializableattribute?view=netframework-4.8&preserve-view=true) to the type, as shown in the following C# illustration.


```csharp
[System.Serializable]
public class MyObject
{
    // Class implementation.
}
```

This method requires that you have access to the source code of the .NET Framework assembly.

#### Basic serialization of data fields

For the historical formatter-based serialization described here, all included fields and the objects they reference must be serializable. A field value calculated at runtime can be serialized if its type supports serialization. Exclude fields that can't or shouldn't be serialized by using `NonSerializedAttribute`. Otherwise, attempting to serialize a nonserializable object can cause a `SerializationException`.

You can exclude fields by applying [NonSerializedAttribute](/dotnet/api/system.nonserializedattribute?view=netframework-4.8&preserve-view=true).

### Custom serialization using ISerializable interface

With historical formatter-based custom serialization, a class that implements `ISerializable` controls the data written for its own instances. A wrapper can store selected serializable data from another object when you don't have that object's source code. Wrapping an object doesn't automatically make the wrapped type serializable.

To implement this custom serialization, create a class that implements [ISerializable](/dotnet/api/system.runtime.serialization.iserializable?view=netframework-4.8&preserve-view=true) and apply [SerializableAttribute](/dotnet/api/system.serializableattribute?view=netframework-4.8&preserve-view=true). Implement [GetObjectData](/dotnet/api/system.runtime.serialization.iserializable.getobjectdata?view=netframework-4.8&preserve-view=true) and a constructor used when the source object is deserialized. Use `GetObjectData` to populate [SerializationInfo](/dotnet/api/system.runtime.serialization.serializationinfo?view=netframework-4.8&preserve-view=true) with the data needed to serialize the source object.

During deserialization, the formatter invokes the constructor to reconstruct the object. The constructor takes a `SerializationInfo` parameter and a [StreamingContext](/dotnet/api/system.runtime.serialization.streamingcontext?view=netframework-4.8&preserve-view=true) parameter. `StreamingContext` describes the source and destination of a serialized stream.

### Custom serialization example

The following C# example implements the historical `ISerializable` contract. The first section builds the assembly. The second presents the retained AL example and explains its limitations. The historical transfer scenario required objects on different tiers. The supplied AL code creates both objects on the server and doesn't test cross-tier serialization.

#### Create the historical serialization assembly

1. In Visual Studio, create a C# **Class Library (.NET Framework)** project named `SerializationSample` for the historical environment.

2. Add the following code.

    ```csharp
    using System;
    using System.Runtime.Serialization;

    namespace SerializationSample
    {
        [Serializable]
        public class SerializeWithInterface : ISerializable
        {
            // Defines a field that will not be serialized.
            [NonSerialized]
            private string notSerializedField;
            // Defines two fields that will be serialized.
            private int serializedIntField;
            private string serializedStringField;
            // Specifies literal field names.
            private const string serializedIntFieldName = "serializedIntField";
            private const string serializedStringFieldName = "serializeStringField";

            // Defines a default constructor that initializes the object with default values.
            public SerializeWithInterface()
            {
                this.serializedIntField = 1;
                this.notSerializedField = string.Empty;
                this.serializedStringField = string.Empty;
            }

            // Defines the protected constructor that is required by the ISerializable interface.
            // Data is stored in the SerializationInfo argument and is extracted using the GetValue method.
            protected SerializeWithInterface(SerializationInfo si, StreamingContext context)
            {
                this.serializedStringField = (string)si.GetValue(serializedStringFieldName, typeof(string));
                this.serializedIntField = (int)si.GetValue(serializedIntFieldName, typeof(int));
            }

            // Fills SerializationInfo with data to be sent to the replicated object.
            // Data is stored in the dictionary using the AddValue method.
            // The SerializationInfo object is a key/value dictionary.
            // The name you use to store the value must match the name used in the constructor.
            // For this reason, a string constant is used.
            public void GetObjectData(SerializationInfo info, StreamingContext context)
            {
                info.AddValue(serializedStringFieldName, this.serializedStringField);
                info.AddValue(serializedIntFieldName, this.serializedIntField);
            }

            // Remaining class implementation is irrelevant for the serialization process.
            // The AL example uses SerializedStringField to compare the server-side object values.
            // SerializedStringField gets or sets the internal serialized string field.
            public string SerializedStringField
            {
                get { return this.serializedStringField; }
                set { this.serializedStringField = value; }
            }
        }
    }
    ```

3. Build the project.

4. For deployment to the historical Windows client only, copy `SerializationSample.dll` to the **Add-ins** folders of the matching legacy client and server installations.

The historical client folder structure is `C:\Program Files (x86)\Microsoft Dynamics 365 Business Central\<LegacyVersion>\RoleTailored Client\Add-ins`.

The historical server folder structure is `C:\Program Files\Microsoft Dynamics 365 Business Central\<LegacyVersion>\Service\Add-ins`. Replace `<LegacyVersion>` with the installed legacy version, not a current Business Central version.


#### Inspect the server-side AL assignment

The retained AL example declares a `Testing` procedure. Running the codeunit doesn't automatically call that procedure because the codeunit has no `OnRun` trigger.

```al
dotnet
{
     assembly(SerializationSample)
     {
          type(SerializationSample.SerializeWithInterface; SerializeWithInterface){}
     }
}

codeunit 50101 SerializationSample
{
    procedure Testing()
    var
        ServerObject: DotNet SerializeWithInterface;
        ClientObject: DotNet SerializeWithInterface;

    begin
        // Constructor that instantiates the ServerObject object on the server.
        ServerObject := ServerObject.SerializeWithInterface();
        // Constructor that instantiates the ClientObject object on the server.
        ClientObject := ClientObject.SerializeWithInterface();
        // Assign unique values to the data members in the two objects.
        ServerObject.SerializedStringField := 'ServerSide';
        ClientObject.SerializedStringField := 'ClientSide';
        // Assign the server-side object reference; this does not serialize the object.
        ClientObject := ServerObject;
        if ClientObject.SerializedStringField <> ServerObject.SerializedStringField then
            Error('The object values do not match.');
        Message('The server-side object reference was assigned. This does not test serialization.');
    end;
}
```

As written, both variables in this AL example are server-side. Assigning `ServerObject` to `ClientObject` copies the object reference. It doesn't serialize the object or transfer it to a client. The message and property comparison therefore don't verify serialization. Client/server transfer belongs to the historical scenario with the Windows client described above.

## Related information

[Get started with AL](devenv-get-started.md)  
[Getting started with Microsoft .NET interoperability from AL](devenv-get-started-call-dotnet-from-al.md)  
[Migrating from .NET Framework to .NET Standard](devenv-migrate-from-dotnet-framework-to-dotnet-standard.md)  
[.NET control add-ins](devenv-dotnet-controladdins.md)  
[Subscribing to events in a .NET type](devenv-dotnet-subscribe-to-events.md)  
[Use Designer](devenv-inclient-designer.md)  
[AL Language extension configuration](devenv-al-extension-configuration.md)  
