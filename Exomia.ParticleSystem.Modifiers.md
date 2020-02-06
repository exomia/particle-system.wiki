# <code>BoundaryModifier</code>

A boundary modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.BoundaryModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> BoundaryModifier()<br /></dl>

___
## Fields

<details><summary><code>RectangleF</code> Boundary</summary><h3>Summary:</h3><p>The boundary.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>ColorInterpolatorModifier</code>

A color interpolator modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.ColorInterpolatorModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> ColorInterpolatorModifier()<br /></dl>

___
## Properties

<details><summary><code>Color</code> FinalColor</summary><h3>Summary:</h3><p>Gets or sets the color of the final.</p><hr /></details>
<details><summary><code>Color</code> InitialColor</summary><h3>Summary:</h3><p>Gets or sets the color of the initial.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>ContainerModifier</code>

A container modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.ContainerModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> ContainerModifier()<br /></dl>

___
## Fields

<details><summary><code>RectangleF</code> Container</summary><h3>Summary:</h3><p>The container.</p><hr /></details>
<details><summary><code>Single</code> RestitutionCoefficient</summary><h3>Summary:</h3><p>The restitution coefficient.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>DragModifier</code>

A drag modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.DragModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> DragModifier()<br /></dl>

___
## Properties

<details><summary><code>Single</code> Density</summary><h3>Summary:</h3><p>The density.</p><hr /></details>
<details><summary><code>Single</code> DragCoefficient</summary><h3>Summary:</h3><p>The drag coefficient.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>LinearGravityModifier</code>

A linear gravity modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.LinearGravityModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> LinearGravityModifier()<br /></dl>

___
## Properties

<details><summary><code>Vector2</code> Direction</summary><h3>Summary:</h3><p>The direction.</p><hr /></details>
<details><summary><code>Single</code> Strength</summary><h3>Summary:</h3><p>The strength.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>ModifierBase</code>

A modifier base.
```csharp
public abstract class Exomia.ParticleSystem.Modifiers.ModifierBase
    : IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> ModifierBase()<br /></dl>

___
## Properties

<details><summary><code>Single</code> Frequency</summary><h3>Summary:</h3><p>Gets or sets the frequency.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>
<details><summary><code>void</code> Update(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Updates this object.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>OpacityFastFadeModifier</code>

An opacity fast fade modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.OpacityFastFadeModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> OpacityFastFadeModifier()<br /></dl>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>OpacityInterpolatorModifier</code>

An opacity interpolator modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.OpacityInterpolatorModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> OpacityInterpolatorModifier()<br /></dl>

___
## Properties

<details><summary><code>Single</code> FinalOpacity</summary><h3>Summary:</h3><p>Gets or sets the final opacity.</p><hr /></details>
<details><summary><code>Single</code> InitialOpacity</summary><h3>Summary:</h3><p>Gets or sets the initial opacity.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>RingBoundaryModifier</code>

A ring boundary modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.RingBoundaryModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> RingBoundaryModifier()<br /></dl>

___
## Properties

<details><summary><code>Vector2</code> Center</summary><h3>Summary:</h3><p>The center.</p><hr /></details>
<details><summary><code>Single</code> Radius</summary><h3>Summary:</h3><p>The radius.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>RingContainerModifier</code>

A ring container modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.RingContainerModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> RingContainerModifier()<br /></dl>

___
## Properties

<details><summary><code>Vector2</code> Center</summary><h3>Summary:</h3><p>The center.</p><hr /></details>
<details><summary><code>Single</code> Radius</summary><h3>Summary:</h3><p>The radius.</p><hr /></details>
<details><summary><code>Single</code> RestitutionCoefficient</summary><h3>Summary:</h3><p>The restitution coefficient.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>RotationModifier</code>

A rotation modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.RotationModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> RotationModifier()<br /></dl>

___
## Properties

<details><summary><code>Single</code> RotationRate</summary><h3>Summary:</h3><p>The rotation rate.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>ScaleInterpolatorModifier</code>

A scale interpolator modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.ScaleInterpolatorModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> ScaleInterpolatorModifier()<br /></dl>

___
## Properties

<details><summary><code>Single</code> FinalScale</summary><h3>Summary:</h3><p>Gets or sets the final scale.</p><hr /></details>
<details><summary><code>Single</code> InitialScale</summary><h3>Summary:</h3><p>Gets or sets the initial scale.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>VortexModifier</code>

A vortex modifier. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Modifiers.VortexModifier
    : ModifierBase, IModifier

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> VortexModifier()<br /></dl>

___
## Properties

<details><summary><code>Single</code> Mass</summary><h3>Summary:</h3><p>Gets or sets the mass.</p><hr /></details>
<details><summary><code>Single</code> MaxSpeed</summary><h3>Summary:</h3><p>The maximum speed.</p><hr /></details>
<details><summary><code>Vector2</code> Position</summary><h3>Summary:</h3><p>The position.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> OnUpdate(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the update action.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
