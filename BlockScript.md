# Table of Contents
* [Syntax](#syntax)
* [Running BlockScripts](#running-blockscripts)
* [Implementation details](#implementation-details)
* [Extending BlockScript](#extending-blockscript)
* [Tutorial] (#tutorial)
* [Autotests](#autotests)

***

BlockScript is a scripting language created by Kleber Garcia. BlockScript has the following characteristics:

* Type safe
* Scripts compiled to byte code
* Expressions are interpreted directly from abstract syntax tree
* Easily extensible
* Similar to C
* Compiles very fast
* Supports shader intrinsic types (float3, float4x4, swizzles etc)

The current BlockScript implementation compiles scripts into virtual machine code (Canonical Assembly, or Canon for short). Expressions are simplified and partially interpreted directly from an abstract syntax tree. The idea is that BlockScript will dominate in branching / rendering setup and decision making, and let the GPU do computation through shaders and render API.

If the user is writing too much BlockScript, then he should probably start moving functionality to c++ functions callbacks and keep the BlockScript high level.

# Syntax
BlockScript's syntax is very similar to C's syntax.  This section covers its basics.

## Hello World
```C
/*This is the simplest hello world program.*/
echo("Hello World!"); //This prints Hello World!
```

## Variables
Types are implicit, except when passing them into a function or declaring a struct. Here is an example of printing an int.
```C
myInteger = 3;
myVector = float2(0.5,0.7);
/**
 This would be a syntax error: 
 myInteger = myVector;
**/
anotherInt = myInteger + 10;
echo(myInteger); //prints 3
echo(anotherInt); //prints 13
myInteger = anotherInt * 10;
echo(myInteger); //prints 130
```

## Variables and Scope
```C
somevar = 10;
echo(somevar); //prints 10
if (somevar >= 10)
{
    somevar = 20;//this is the previous variable somevar in the global scope
    newLocalVar = 3.7;
    echo(newLocalVar); // prints 3.7
}
echo(someVar); //prints 20
/*
This would cause a syntax error, since newLocalVar does not exist on this scope.
echo(newLocalVar);
*/
```

## Functions
Functions are very C like. Everything is passed by value.

```C
int factorial(v : int)
{
    if (v <= 1)
    {
        return 1;
    }
    return factorial(v - 1) * v;
}

float3 transformColor(inColor : float3)
{
    return inColor.zxy * 0.5;
}

echo(factorial(1)); //prints 1
echo(factorial(4)); // prints 24
someCol = float3(1.0,0.5,0.1);
echo(transformColor(someCol).z); // prints 0.025
```
There is no implementation yet to pass by reference or const although this will come in the future.

## Loops
While loops work just like in C:
```C
i = 0;
while(i < 100)
{
    echo(i);  //prints the current value of i
    i = i + 1;
}
```

For loops are also supported:
```C
for (i = 0; i < 100; ++i)
{
     echo(i);
}
```

### Post and Pre inc/dec
```C
i = 0; j = 0;
echo(++i); //post increment, prints 1 and i holds 1
echo(j--); //post decrement, prints 0 and j holds -1
```

## Arrays
```C
#define ARR_SZ 20
myArray = static_array<float[ARR_SZ]>;
i = 0;
while (i < ARR_SZ)
{
    myArray[i] = (float)i; //sets the array to the current value of i.
    i = i + 1;
}
```
Blockscript only supports static arrays for now. No dynamic arrays or maps for now.

## Intrinsic types
As you can see from above, BlockScript supports many intrinsic types.

```C
someInt = 2;
someFloat = 3.0f;
someFloat2 = float2(0.1,0.2);
someFloat3 = float3(0.5,0.2,0.5);
someFloat4 = float4(0.1,0.3,0.4,0.5);
someMat4x4 = float4x4 (
		1.0, 0.0, 0.0, 0.5 /*translation X*/,
		0.0, 1.0, 0.0, 0.4 /*translation Y*/,
		0.0, 0.0, 1.0, 0.9/*translation Z*/,
		0.0, 0.0, 0.0, 1.0 
	     );
//same for float3x3, float2x2
staticString = "some static string";

int funcThatGetsTypes(
  a : int,
  b : float,
  c : float2,
  d : float3,
  e : float4x4,
  f : string,
)
{
  /*do something*/
}

funcThatGetsTypes(someInt, someFloat, someFloat2, someFloat3, someFloat4x4, staticString );
```

There is no string manipulation functions, all the strings must be immediate values, and their references are passed around. BlockScript is not meant to do any string manipulation. This could be supported in the future if desired.

BlockScript provides swizzle operations for complex vector types.

```C
someFloat3 = float3(0.1,0.2,0.3);
someFloat4 = someFloat3.xxyz; //this holds float4(0.1,0.1,0.2,0.3)
someMat4x4 = float4x4 (
		1.0, 0.0, 0.0, 0.5 /*translation X*/,
		0.0, 1.0, 0.0, 0.4 /*translation Y*/,
		0.0, 0.0, 1.0, 0.9/*translation Z*/,
		0.0, 0.0, 0.0, 1.0 
	     );
lastRow = someMat4x4.w;//gets the last row 0,0,0,1
```

## Structures
Blockscript supports C Style structures. BlockScript does not support pointers yet.
```C
struct Point
{
    v : float2;
};

struct Square
{
    p : Point[4];
    edgeColor : float3;
};

mySquare = Square(); //contains garbage uninitialized data (all 0's)
mySquare.p[0] = Point(float2(-0.1,0.2));
mySquare.p[1] = Point(float2(0.1,0.2));
mySquare.p[2] = Point(float2(-0.1,-0.2));
mySquare.p[3] = Point(float2(0.1,-0.2));
mySquare.edgeColor = float3(0.1,0.2,0.4);

int DrawSquare(s : Square)
{
/*code that draws square*/
}

DrawSquare(mySquare);
```

## Enums
```C
enum MyEnums{
  ENUM_FIRST,
  ENUM_SECOND,
  LAST_VALUE
};

myEnumValue = ENUM_FIRST;
```
## Classes
Below there is more explanation about classes. Classes are declared in c++ and injected into blockscript only. Classes provide two special operators

The arrow operator is used to access method callbacks. The method maps to some c++ callback injected.
```C
myObject->SomeFunction(1.0,3.0);
```

The dot operator is used to access class properties. Properties map to some callback in c++, but are seen as members (just like struct members) in the blockscript side.
```C
myObject.SomeProperty = x;
```

See the tutorial version below on how to instantiate / create a class. To instantiate you will need a c++ intrinsic callback. This is how Pegasus manipulates Graphs / Textures / Meshes and other Property Grid objects.

# Preprocessor
BlockScript includes a very limited, but lighting fast preprocessor. The preprocessor runs at lexer time.
```C
//Include directive includes raw text
#include "MyOtherScript.bs"
#define DEFINITION 10
#ifdef DEFINITION
//valid code
#else
//code compiled out
#endif
```

## Annotations
Annotations can be declared before a variable's declaration. Annotations are read from the runtime, usually to represent some behaviour that Pegasus understands in a variable. For more information see Timeline and BlockScript documentation for annotation usage (around Property Grids).

```C
@(annotationA=56, something="test",anotherSomething=float3(0.1,0.2,0.8))
someVar = 3.0;
```

The programmer in the runtime will be able to pick these annotations off the reflection of the script and do something about it. 

Annotations are only allowed on globals.


# Running BlockScripts

There are two ways of running a blockscript file. The first way is to create a script and run it through the stock CLI executable included in Pegasus.
The second way is to write a script and attach it to a timeline / or a block through the Pegasus Editor.

## BlockScriptCLI
This is how a script should be ran in case we need an isolated environment for testing. Unfortunately the implementation of the BlockScriptCLI does not include the core Pegasus render libraries, so the usual functions used in a timeline script are not available. Use this executable to inspect assembly / abstract syntax tree in case something goes wrong of small BlockScripts.

To run the executable, cd to the bin folder and run:
```Bash
BlockScriptCLI-Final.exe ..\..\..\..\Source\Pegasus\BlockScriptTests\Tests\Math.bs
```

To print Abstract Syntax Tree information run the option -t, and to print the assembly code, run with the option -a. These options must go to the end of the command.

Documentation on the assembly will be coming soon. On the meantine, the entire code for each assembly instruction can be found on BsVm.cpp and definitions on BlockScriptCanon.h

## Compiling / Including libraries
The following function shows how to create a blockscript from c++, link a library declared (in the sections below), and execute and load a script.

```C
void RunAndCreateScript(Pegasus::BlockScript::BlockScriptManager* bsManager, Pegasus::BlockScript::BlockLib* createdLib)
{
    using namespace Pegasus::BlockScript;
    BlockScript* newScript = bsManager->CreateBlockScript();
    newScript->IncludeLib(createdLib); //link the library we created above
    Io::FileBuffer fb = OpenFile("C:\\someScript.bs");
    if (newScript->Compile(fb))
    {
        BsVmState vmState;
        newScript->Run(&vmState); //this will run the script
    }
    bsManager->DestroyBlockScript(newScript);
}
```

## BlockScript in timeline
The actual way BlockScripts run during demos is by attaching them to the timeline. For more information check [Scripting in timeline](ScriptingInTimeline). This document won't address any Pegasus specific behaviour, but more the language and implementation details in BlockScript.

# Implementation details
The entire BlockScript implementation lives in the BlockScript project. This will compile a .lib with all the high level requirements needed to create an interpreter. As mentioned before, the source of the stock compiler / interpreter is also provided, it lives in the BlockScriptCLI project. The BlockScriptCLI project is unrelated to Pegasus in a way, and utilizes the high level library elements of BlockScript lib project to create a command line interface.
The implementation of the blockscript in the timeline utilizes the BlockScript lib API and runs also the vm as well.

BlockScript has references to libraries, and libraries can only be injected via c++. There is currently no way of linking libraries into blockscript from BlockScript code like most import directives of scripting languages. 

## Changing the Syntax
The language syntax is specified on the lex and yac files, bs.l and bs.y respectively. To generate the respective c++ files, you must cd to the source blockscript folder and run the script GenBsParser.bat. This will generate the files 
* bs.lexer.cpp
* bs.parser.cpp
* bs.lexer.hpp
* bs.parser.hpp

Make sure the files above are not read only, otherwise the script will fail. Once the source is generated, compile the BlockScript project as usual. 

Anytime the files bs.l and bs.y change, the script must be ran to regenerate the c++ source of the parser and the lexer. 

For more information on lex and yacc development, check the documentation: [Lex and Yacc Documentation.](http://dinosaur.compilertools.net/lex/index.html)

The source file BlockScriptBuilder contains all the type checking / and abstract syntax generation code. This code is then passed to the Canonizer which spits out a list of assembly instructions.

The assembly instructions are then ran in the Vm, which is implemented in BsVm.cpp.

# Extending BlockScript
BlockScript provides a set of hooks to add functions written in c++. It also provides a way of running blockscript functions from c++. This guide shows how to do all these.

## Libraries
A library is a collection of types and functions. Once a library is registered, we can inspect the libraries linked in the Pegasus Blockscript Library View widget. This widget is located on Window > Debug > BlockScript Libraries View.
![](https://github.com/PegasusEngine/Pegasus/raw/master/Doc/GitHub/wiki//blockscriptLibraryView.png)

The first folders show the library name. Under this library you will be able to find a list of all the types along with its modifiers.
Modifiers are:
* Scalar - only ints and floats
* Vector - anything with swizzle support, such as float3, float2x2
* ObjectRef - a system handle (32 bits) to some c++ object
* struct - a struct
* array - an array

Under some types you will find a list of child types. These child types would correspond to the member types of structs.

The next folder is the "function" folder. This folder will contain a list of function nodes. Each function node contains a list of arguments. Each argument is its type in one column, then the parameter name in the next column. At the end, there is a return statement. The icon N stands for Native parameter. There is an arrow icon for return.

To create a new library, first make sure we acquire a reference to the Pegasus BlockScript Manager. Usually a reference to this manager exists within the AppContext.
```C++
BlockLib* CreateLib(Pegasus::App::IApplicatonContext* appContext)
{
    using namespace Pegasus::BlockScript;
    BlockScriptManager* bsManager = appContext->GetBlockScriptManager();
    BlockLib* myNewLibrary = bsManager->CreateBlockLib("myNewLibrary");
    DestroyBlockLib function
    CreateTypes(myNewLibrary);
    CreateFunctions(myNewLibrary);
    
    //later this library must be destroyed via 
    return myNewLibrary;
}
```

## Creating custom types
We can procedurally declare structs / enums in c++ and inject them to BlockScript. 

```C++
void CreateTypes(Pegasus::BlockScript::BlockLib* targetLib)
{
    using namespace Pegasus::BlockScript;
    //enums:
    EnumDeclarationDesc enumDecs[] = {
        {"EnumType1", {{"EnumType1_Val0", 0},{"EnumType1_Val1", 1}}, 2 },
        {"EnumType2", {{"EnumType2_Val0", 0},{"EnumType2_Val2", 1}}, 2 },
    };

    /* the following call is equivalent of having this blockscript:
       enum EnumType1 {EnumType1_Val0, EnumType2_Val1};
       enum EnumType2 {EnumType1_Val0, EnumType2_Val1};
    */
    targetLib->CreateEnumTypes(enumDecs, 2);

    //structs
    StructDeclarationDesc structDescs[] = {
       {"MyStruct1", {"int", "float3", nullptr},{"intVal", "float3Val", nullptr}},
       {"MyStruct2", {"MyStruct1", "MyStruct2", nullptr},{"a", "b", nullptr}}
    };
    
    /* the following call is equivalent of having this blockscript:
    struct MyStruct1
    {
        intVal : int;
        float3Val : float3;
    };
    struct MyStruct2
    {
        a : MyStruct1;
        b : MyStruct1;
    };
    */
    targetLib->CreateStructTypes(structDescs, 2);


    ClassDescription classDesc = {
        "CustomObject",
         {
          /*no methods yet*/
         },
         0,
         {
          /*no property descriptors yet*/
         },
         0,
         nullptr // null property callback
    };
    targetLib->CreateClassTypes(&classDesc, 1); //creates a class without any methods and properties

}
```

## Creating custom c++ callbacks
There are three type of BlockScript callbacks. These are:
* Intrinsic function callback
* Class method
* Class property access

The difference between the three is all about syntax sugar and not so much about functionality.

### Intrinsic function callback
Lets go back to the initial declaration of the function CreateFunctions:
```C

//forward declarations of callbacks
void callback_addNumbers(Pegasus::BlockScript::FunCallbackContext&);
void callback_swizzelWZYX(Pegasus::BlockScript::FunCallbackContext&);

//this function fills in the callbacks into the blockLib
void CreateFunctions(Pegasus::BlockScript::BlockLib* blockLib)
{
    using namespace Pegasus::BlockScript;
    const FunctionDeclarationDesc descriptors[] = {
         {
             "addNumbers", //function name
             "int",  //return type
             {"int", "int", nullptr}, //argument types (in order)
             {"A", "B", nullptr}, //corresponding argument names
             callback_addNumbers
         },
         {
             "swizzleWZYX", //function name
             "float4",  //return type
             {"float4", nullptr}, //argument types (in order)
             {"v", nullptr}, //corresponding argument names
             callback_swizzelWZYX
         }
    };
     /** Once this library is linked to a script, we will be able to call the two functions mentioned above:
     a = 2; b = 3;
     echo(addNumbers(a,b)); //prints 5
     x = swizzleWZYC(float4(1,2,3,4)); //x holds float4(4,3,2,1);
     **/
    blockLib->CreateIntrinsicFunctions(descriptors, 2);
}
```

To parse input and output values in callback:
```C
void callback_addNumbers(Pegasus::BlockScript::FunCallbackContext& context)
{
    using namespace Pegasus::BlockScript;
    FunParamStream stream(context);
    int A = stream.NextArgument<int>();
    int B = stream.NextArgument<int>();
    stream.SubmitReturn<int>(A + B);
}

void callback_swizzelWZYX(Pegasus::BlockScript::FunCallbackContext& context)
{
     using namespace Pegasus::BlockScript;
     FunParamStream stream(context);
     struct Vec3
     {
         float v[4];
     };

     Vec3 v = stream.NextArgument<Vec3>();
     Vec3 retValue;
     for (int i = 0; i < 4; ++i) retValue.v[i] = v.v[3-i];
     stream.SubmitReturn<Vec3>(retValue);
}
```

### Class Method callbacks
For now, Classes can be only created via c++ through the BlockLib::CreateClassesTypes function. Classes are all about c++ callbacks to properties and methods.
Class method callbacks are accessed through the following manner:
```C
val  = obj->SomeMethod(2,3); //val contains 5
```

In code, to register the class and methods from above we do the following:
```C
void callback_SomeMethod(Pegasus::BlockScript::FunCallbackContext&);

void RegisterTypes(Pegasus::BlockScript::BlockLib* targetLib)
{
    using namespace Pegasus::BlockScript;
    ClassDescription classDesc = {
        "CustomObject",
         {
            {
               "SomeMethod", //function name
               "int",  //return type
               {"CustomObject", "int", "int", nullptr}, //argument types (in order)
               {"this", "A", "B", nullptr}, //corresponding argument names
               callback_SomeMethod
            }
         },
         1, //count of method descriptors
         {
          /*no property descriptors yet*/
         },
         0,
         nullptr // null property callback
    };
    targetLib->CreateClassTypes(&classDesc, 1); //creates a class with only methods
}
```

### Property callbacks
Classes have another way of accessing data and is by properties. Properties would be modified / read as the following snippet in BlockScript:
```C
obj.SomeIntProperty = 10; //setting of property
someVal = obj.SomeIntProperty; //reading of property
```

to declare an object property is necessary to fill in the member ClassTypeDesc::propertyDescriptors (of type  ObjectPropertyDescriptor) which requires a name (string), a type (string) and a unique Id (int).

It also requires a property callback:
```C
bool myPropertyCallback(const PropertyCallbackContext& context)
{
    /* context contains these members:
    struct PropertyCallbackContext
    {
        BsVmState* state; //<! the virtual machine state
        int objectHandle;  //<! the handle of the object instance whose property is being called
        const PropertyNode* propertyDesc; //!< descriptor structure, with the id registered along with sizes etc
        void* destBuffer; //!< if isRead = true, this will contain the destination buffer. isRead = false this will be nullptr
        const void* srcBuffer; //!< if isRead = true, this will be null. If isRead = false this will contain the source to copy from
        bool isRead; //! if true, means this callback requests a read to the property. False otherwise
    };
    */      
}
```

The property callback is what reads or writes to a destBuffer.

# Tutorial
As noticed, we havent specified how to instantiate a class internally in block script. Or even to declare one.
As of now there is no way of declaring a class or instantiating it direclty in BlockScript. The declaration is done entirely in c++, meaning that all properties and methods of BlockScript classes are c++ callbacks.

To instantiate a class, we must write a c++ intrinsic callback, set some state, record it and return a handle to this state. The handle must be 32 bits. To recover the state we must read back from this handle. It is important at this point that the App passes state around through the VmState's User context.

Lets start by declaring a global state structure for our App in c++.

```C
//this struct holds the state of the object.
struct CustomClassState
{
    int mIntParam;
    float mFloat3Param[3];
};

//This is the app state. Holds globally all of the classes you could declare in blockscript.
#define MAX_OBJECTS 255
struct AppState
{
    CustomClassState mStates[MAX_OBJECTS];
    int mNextHandle = 0;
};
```

The next step We will create our function that adds this state as a context in the VM, loads a script and executes it:
```C++

void main()
{
    BlockScriptManager bsManager(GetGlobalAllocator());
    BlockScript* newScript = bsManager.CreateBlockScript();
    BlockLib* createdLib = bsManager.CreateBlockLib("CustomObjectLib");
    RegisterTypes(createdLib);
    RegisterFunctions(createdLib);
    newScript->IncludeLib(createdLib); //link the library we created above
    Io::FileBuffer fb = OpenFile("C:\\customObjScript.bs");
    if (newScript->Compile(fb))
    {
        BsVmState vmState;
        AppState appState; //extended app state
        memset(*appState, 0, sizeof(appState); //initialize everything to null
        vmState.SetUserContext(&appState); //THIS IS IMPORTANT! now this context can be passed around.
        newScript->Run(&vmState); //this will run the script
    }
    bsManager.DestroyBlockScript(newScript);
}
```

Now, say that in blockscript we want to create a custom class instance, manipulate it and pass it around. Lets take a look at this script "customObjScript.bs":
```C
myNewObject = CreateCustomObject();
myNewObject.IntParam = 10;
myNewObject.Float3Param = float3(0.1,0.4,10.0);
myNewObject->DoSomething(2.0,3.0);
```

We require all 3 ways of callbacks to execute the script above. The first thing to do is registering the type CustomObject, the property callback and the method DoSomething:
```C
void callback_DoSomething(Pegasus::BlockScript::FunCallbackContext&);
bool callback_CustomObjectPropertyCallback(const PropertyCallbackContext& context);

void RegisterTypes(Pegasus::BlockScript::BlockLib* targetLib)
{
    using namespace Pegasus::BlockScript;
    const ClassDescription classDesc = {
        "CustomObject",
         {
            {
               "DoSomething", //function name
               "int",  //return type
               {"CustomObject", "float", "float", nullptr}, //argument types (in order)
               {"this", "A", "B", nullptr}, //corresponding argument names
               callback_DoSomething
            }
         },
         1, //count of method descriptors
         {
             {"int", "IntParam", 0x1}, //type, name, unique id
             {"float3", "Float3Param", 0x2}, //type name unique id
         },
         2, //two properties
         callback_CustomObjectPropertyCallback// the property callback
    };
    targetLib->CreateClassTypes(&classDesc, 1); //creates now a valid class CustomObject
}
```

We register now the CreateCustomObject function in blockscript:
```C
void callback_CreateCustomObject(Pegasus::BlockScript::FunCallbackContext& context);
void RegisterFunctions(Pegasus::BlockScript::BlockLib* blockLib)
{
    using namespace Pegasus::BlockScript;
    const FunctionDeclarationDesc descriptors[] = {
         {
             "CreateCustomObject", //function name
             "CustomObject",  //return type
             { nullptr}, // no argument list (types)
             { nullptr}, // no argument list (names)
             callback_CreateCustomObject
         }
    };
    blockLib->CreateIntrinsicFunctions(descriptors, 1);
}
```

The implementation in c++ of the callbacks above:
```C
void callback_CreateCustomObject(Pegasus::BlockScript::FunCallbackContext& context)
{
    //you can get the vm state declared in the main function above
    AppState* appState = static_cast<AppState*>(context.GetVmState(),GetUserContext());
    int currentHandle = appState->mNextHandle++; //we are allocating a handle
    FunParamStream stream(context);
    stream.SubmitReturn<int>(currentHandle); //now the handle value of 0, which represents a location in the pool of states inside AppState, is passed around in blockscript.

}
void callback_DoSomething(Pegasus::BlockScript::FunCallbackContext& context)
{
    AppState* appState = static_cast<AppState*>(context.GetVmState()->GetUserContext());
    FunParamStream stream(context);
    int thisPointer = stream.NextArgument<int>(); //this is the "This" handle
    CustomObjectState& customObjectState = appState.mStates[thisPointer]; //we have a user state!
    //now parse the inputs of this callback using the stream helper class, and manipulate state!
}
bool callback_CustomObjectPropertyCallback(const PropertyCallbackContext& context)
{   
    AppState* appState = static_cast<AppState*>(context.state->GetUserContext());
    CustomObjectState& objectState = appState.mStates[context.objectHandle];
    if (context.propertyDesc->mGuid == 0x1) //matches IntParam from blockscript!
    {
        //depending on what context says, either read or write to the objectState.mIntState piece of memory
    }
    else if (context.propertyDesc->mGuid == 0x2) //matches Float3Param from blockscript!
    {
        //depending on what context says, either read or write to the objectState.mFloat3State piece of memory
    }
}
```

# Autotests
To run / create autotests for block script, see the project BlockScriptTests.exe in the bin folder for documentation.
To add more tests one must modify the array:
```C++
// **** Regular Tests ****
// Add here all the scripts that will just run dumbly.
// **** **** ****
const struct TestScript { const char* script; const char* output; } gTestScripts[] = {
    { "HelloWorld.bs",     "OutputHelloWorld.txt" },
    { "Fibonacci.bs",      "OutputFibonacci.txt" },
    { "Structs.bs",        "OutputStructs.txt" },
    { "Branching.bs",      "OutputBranching.txt" },
    { "2dArray.bs",        "Output2dArray.txt" },
    { "Math.bs",           "OutputMath.txt" }
};
//
```

To generate the script output, one must make sure that the outputs dont have carriage returns and that we run a single script file (and specify its name). After this we can run the full suite of tests and reverify.
