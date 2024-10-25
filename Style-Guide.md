# Welcome to the Style Guide!

### How do we define good code?
- **Performant:** This course is about high performance after all. This is not to say that we want to try and hyper-optimize every line, but that we want to use profiling tools and think about data and cache-friendliness where it matters.
- **Reliable:** Executable code should consistently fulfill all requirements in a predictable manner.
- **Readable:** Source code should be written in a manner that is easy to read, understand and comprehend.- **Performant:** Because we are dealing with a game engine, a tool that is often highly optimized for AAA titles, we want to show some level of knowledge of optimization and writing efficient code.
- **Maintainable:** Source code should be written in a manner that is consistent, readable, simple in design, and easy to debug. The design of reusable components is encouraged. Requirements are expected to evolve over the life of a product. Thus, a system should be developed in an extensible manner.

### Variables
- **Case:** `camelCase`
- Private member variables are prefixed with an underscore. `_example`
- Floats are always written with at least one decimal number and suffixed with f. `0.0f`

### Functions, classes, etc.
- **Case:** `PascalCase`
- Open curly bracket starts on same line.

### Header files
- We want public members at the top and private at the bottom
- Similar members are grouped together

### GameObjects
- **Case:** `PascalCase`

### Example component:
```cs
using Unity.Entities;
using UnityEngine;

public class ClassName : MonoBehaviour
{
    public float variableName;

    class ClassNameBaker : Baker<ClassName>
    {
        public override void Bake(ClassName authoring)
        {
            var entity = GetEntity(TransformUsageFlags.Dynamic);
            AddComponent(entity, new ClassNameComponent 
            {
                variableName = authoring.variableName
            });
        }
    }
}

public struct ClassNameComponent : IComponentData
{
    public float variableName;
}
```

