# <code>Emitter</code>

An emitter. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Emitter
    : IEmitter, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> Emitter(<code>Int32</code> capacity, <code>TimeSpan</code> lifespan, <code>IProfile</code> profile)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.ParticleSystem#emitter">Exomia.ParticleSystem.Emitter</a> class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li><li><code>lifespan</code> - The lifespan.</li><li><code>profile</code> - The profile.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>Int32</code> ActiveParticles</summary><h3>Summary:</h3><p>Gets the active particles.</p><hr /></details>
<details><summary><code>Particle*</code> Buffer</summary><h3>Summary:</h3><p>Gets the buffer.</p><hr /></details>
<details><summary><code>IModifierExecutionStrategy</code> ModifierExecutionStrategy</summary><h3>Summary:</h3><p>Gets or sets the modifier execution strategy.</p><hr /></details>
<details><summary><code>IModifier[]</code> Modifiers</summary><h3>Summary:</h3><p>Gets or sets the modifiers.</p><hr /></details>
<details><summary><code>Single</code> ReclaimFrequency</summary><h3>Summary:</h3><p>Gets or sets the reclaim frequency.</p><hr /></details>
<details><summary><code>ReleaseParameters</code> ReleaseParameters</summary><h3>Summary:</h3><p>Gets or sets options for controlling the release.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> Dispose()</summary><h3>Summary:</h3><p>Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Vector2</code> position)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>position</code> - The position.</li></ul></p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Vector2</code> p1, <code>Vector2</code> p2)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>p1</code> - The first Vector2.</li><li><code>p2</code> - The second Vector2.</li></ul></p><hr /></details>
<details><summary><code>void</code> Update(<code>GameTime</code> gameTime)</summary><h3>Summary:</h3><p>Updates the given gameTime.</p><h3>Parameter:</h3><p><ul><li><code>gameTime</code> - The game time.</li></ul></p><hr /></details>

___
# <code>IEmitter</code>

Interface for emitter.
```csharp
public interface Exomia.ParticleSystem.IEmitter
    : IDisposable

```

## Properties

<details><summary><code>Int32</code> ActiveParticles</summary><h3>Summary:</h3><p>Gets the active particles.</p><hr /></details>
<details><summary><code>Particle*</code> Buffer</summary><h3>Summary:</h3><p>Gets the buffer.</p><hr /></details>
<details><summary><code>IModifier[]</code> Modifiers</summary><h3>Summary:</h3><p>Gets or sets the modifiers.</p><hr /></details>
<details><summary><code>Single</code> ReclaimFrequency</summary><h3>Summary:</h3><p>Gets or sets the reclaim frequency.</p><hr /></details>
<details><summary><code>ReleaseParameters</code> ReleaseParameters</summary><h3>Summary:</h3><p>Gets or sets options for controlling the release.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> Trigger(<code>Vector2</code> position)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>position</code> - The position.</li></ul></p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Vector2</code> p1, <code>Vector2</code> p2)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>p1</code> - The first Vector2.</li><li><code>p2</code> - The second Vector2.</li></ul></p><hr /></details>
<details><summary><code>void</code> Update(<code>GameTime</code> gameTime)</summary><h3>Summary:</h3><p>Updates the given gameTime.</p><h3>Parameter:</h3><p><ul><li><code>gameTime</code> - The game time.</li></ul></p><hr /></details>

___
# <code>IModifier</code>

Interface for modifier.
```csharp
public interface Exomia.ParticleSystem.IModifier

```

## Methods

<details><summary><code>void</code> Update(<code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Updates this object.</p><h3>Parameter:</h3><p><ul><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>IModifierExecutionStrategy</code>

Interface for modifier execution strategy.
```csharp
public interface Exomia.ParticleSystem.IModifierExecutionStrategy

```

## Methods

<details><summary><code>void</code> ExecuteModifiers(<code>IModifier[]</code> modifiers, <code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the modifiers operation.</p><h3>Parameter:</h3><p><ul><li><code>modifiers</code> - The modifiers.</li><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>IParticleSystem</code>

Interface for particle system.
```csharp
public interface Exomia.ParticleSystem.IParticleSystem
    : IDisposable

```

## Properties

<details><summary><code>Int32</code> ActiveParticles</summary><h3>Summary:</h3><p>Gets the active particles.</p><hr /></details>
<details><summary><code>IEmitter[]</code> Emitters</summary><h3>Summary:</h3><p>Gets or sets the emitters.</p><hr /></details>
<details><summary><code>Boolean</code> Enabled</summary><h3>Summary:</h3><p>Gets or sets a value indicating whether this object is enabled.</p><hr /></details>
<details><summary><code>IEmitter</code> Item</summary><h3>Summary:</h3><p>Indexer to get items within this collection using array index syntax.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the entry to access.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> Trigger(<code>Vector2</code> position)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>position</code> - The position.</li></ul></p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Vector2</code> p1, <code>Vector2</code> p2)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>p1</code> - The first Vector2.</li><li><code>p2</code> - The second Vector2.</li></ul></p><hr /></details>
<details><summary><code>void</code> Update(<code>GameTime</code> gameTime)</summary><h3>Summary:</h3><p>Updates the given gameTime.</p><h3>Parameter:</h3><p><ul><li><code>gameTime</code> - The game time.</li></ul></p><hr /></details>

___
# <code>IProfile</code>

Interface for profile.
```csharp
public interface Exomia.ParticleSystem.IProfile

```

## Methods

<details><summary><code>void</code> GetOffsetAndVelocity(<code>Vector2*</code> offset, <code>Vector2*</code> velocity)</summary><h3>Summary:</h3><p>Gets offset and velocity.</p><h3>Parameter:</h3><p><ul><li><code>offset</code> - [in,out] If non-, the offset.</li><li><code>velocity</code> - [in,out] If non-, the velocity.</li></ul></p><hr /></details>

___
# <code>ParallelModifierExecutionStrategy</code>

A parallel modifier execution strategy. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.ParallelModifierExecutionStrategy
    : IModifierExecutionStrategy

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> ParallelModifierExecutionStrategy()<br /></dl>

___
## Methods

<details><summary><code>void</code> ExecuteModifiers(<code>IModifier[]</code> modifiers, <code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the modifiers operation.</p><h3>Parameter:</h3><p><ul><li><code>modifiers</code> - The modifiers.</li><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
## Static Fields

<details><summary><code>ParallelModifierExecutionStrategy</code> Default</summary><h3>Summary:</h3><p>The default.</p><hr /></details>

___
# <code>Particle</code>

A particle.
```csharp
public struct Exomia.ParticleSystem.Particle

```

## Fields

<details><summary><code>Single</code> Age</summary><h3>Summary:</h3><p>The age.</p><hr /></details>
<details><summary><code>Color</code> Color</summary><h3>Summary:</h3><p>The color.</p><hr /></details>
<details><summary><code>Single</code> LifeTime</summary><h3>Summary:</h3><p>The life time.</p><hr /></details>
<details><summary><code>Single</code> Mass</summary><h3>Summary:</h3><p>The mass.</p><hr /></details>
<details><summary><code>Single</code> Opacity</summary><h3>Summary:</h3><p>The opacity.</p><hr /></details>
<details><summary><code>Vector2</code> Position</summary><h3>Summary:</h3><p>The position.</p><hr /></details>
<details><summary><code>Single</code> Rotation</summary><h3>Summary:</h3><p>The rotation.</p><hr /></details>
<details><summary><code>Single</code> Scale</summary><h3>Summary:</h3><p>The scale.</p><hr /></details>
<details><summary><code>Vector2</code> Velocity</summary><h3>Summary:</h3><p>The velocity.</p><hr /></details>

___
## Static Fields

<details><summary><code>Int32</code> SIZE_IN_BYTES</summary><h3>Summary:</h3><p>The size in bytes.</p><hr /></details>

___
# <code>ParticleSystem</code>

A particle system. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.ParticleSystem
    : IParticleSystem, IDisposable

```

## Constructors

<details><summary><code>.ctor</code> ParticleSystem()</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.ParticleSystem#particlesystem">Exomia.ParticleSystem.ParticleSystem</a> class.</p><hr /></details>

___
## Properties

<details><summary><code>Int32</code> ActiveParticles</summary><h3>Summary:</h3><p>Gets the active particles.</p><hr /></details>
<details><summary><code>IEmitter[]</code> Emitters</summary><h3>Summary:</h3><p>Gets or sets the emitters.</p><hr /></details>
<details><summary><code>Boolean</code> Enabled</summary><h3>Summary:</h3><p>Gets or sets a value indicating whether this object is enabled.</p><hr /></details>
<details><summary><code>IEmitter</code> Item</summary><h3>Summary:</h3><p>Indexer to get items within this collection using array index syntax.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the entry to access.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> Dispose()</summary><h3>Summary:</h3><p>Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Vector2</code> position)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>position</code> - The position.</li></ul></p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Vector2</code> p1, <code>Vector2</code> p2)</summary><h3>Summary:</h3><p>Triggers.</p><h3>Parameter:</h3><p><ul><li><code>p1</code> - The first Vector2.</li><li><code>p2</code> - The second Vector2.</li></ul></p><hr /></details>
<details><summary><code>void</code> Update(<code>GameTime</code> gameTime)</summary><h3>Summary:</h3><p>Updates the given gameTime.</p><h3>Parameter:</h3><p><ul><li><code>gameTime</code> - The game time.</li></ul></p><hr /></details>

___
# <code>Range</code>

A range. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.Range
    : ReleaseParameter<Int32>

```

## Constructors

<details><summary><code>.ctor</code> Range(<code>Int32</code> min, <code>Int32</code> max)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.ParticleSystem#range">Exomia.ParticleSystem.Range</a> class.</p><h3>Parameter:</h3><p><ul><li><code>min</code> - The minimum.</li><li><code>max</code> - The maximum.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Int32</code> Get()</summary><h3>Summary:</h3><p>Gets the get.</p><hr /></details>

___
# <code>RangeColor</code>

A range color. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.RangeColor
    : ReleaseParameter<Color>

```

## Constructors

<details><summary><code>.ctor</code> RangeColor(<code>Color</code> min, <code>Color</code> max)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.ParticleSystem#rangecolor">Exomia.ParticleSystem.RangeColor</a> class.</p><h3>Parameter:</h3><p><ul><li><code>min</code> - The minimum.</li><li><code>max</code> - The maximum.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Color</code> Get()</summary><h3>Summary:</h3><p>Gets the get.</p><hr /></details>

___
# <code>RangeF</code>

A range f. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.RangeF
    : ReleaseParameter<Single>

```

## Constructors

<details><summary><code>.ctor</code> RangeF(<code>Single</code> min, <code>Single</code> max)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.ParticleSystem#rangef">Exomia.ParticleSystem.RangeF</a> class.</p><h3>Parameter:</h3><p><ul><li><code>min</code> - The minimum.</li><li><code>max</code> - The maximum.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Single</code> Get()</summary><h3>Summary:</h3><p>Gets the get.</p><hr /></details>

___
# <code>ReleaseParameter<T></code>

A release parameter.
```csharp
public class Exomia.ParticleSystem.ReleaseParameter<T>

```

## Constructors

<details><summary><code>.ctor</code> ReleaseParameter`1(<code>T</code> value)</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="ReleaseParameter&lt;T&gt;"/&gt; class.</p><h3>Parameter:</h3><p><ul><li><code>value</code> - The value.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>T</code> _value</summary><h3>Summary:</h3><p>The value.</p><hr /></details>

___
## Methods

<details><summary><code>T</code> Get()</summary><h3>Summary:</h3><p>Gets the get.</p><hr /></details>

___
# <code>ReleaseParameters</code>

A release parameters.
```csharp
public struct Exomia.ParticleSystem.ReleaseParameters

```

## Fields

<details><summary><code>ReleaseParameter<Color></code> Color</summary><h3>Summary:</h3><p>The color.</p><hr /></details>
<details><summary><code>ReleaseParameter<Single></code> Mass</summary><h3>Summary:</h3><p>The mass.</p><hr /></details>
<details><summary><code>ReleaseParameter<Single></code> Opacity</summary><h3>Summary:</h3><p>The opacity.</p><hr /></details>
<details><summary><code>ReleaseParameter<Int32></code> Quantity</summary><h3>Summary:</h3><p>The quantity.</p><hr /></details>
<details><summary><code>ReleaseParameter<Single></code> Rotation</summary><h3>Summary:</h3><p>The rotation.</p><hr /></details>
<details><summary><code>ReleaseParameter<Single></code> Scale</summary><h3>Summary:</h3><p>The scale.</p><hr /></details>
<details><summary><code>ReleaseParameter<Single></code> Speed</summary><h3>Summary:</h3><p>The speed.</p><hr /></details>

___
# <code>SerialModifierExecutionStrategy</code>

A serial modifier execution strategy. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.SerialModifierExecutionStrategy
    : IModifierExecutionStrategy

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> SerialModifierExecutionStrategy()<br /></dl>

___
## Methods

<details><summary><code>void</code> ExecuteModifiers(<code>IModifier[]</code> modifiers, <code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the modifiers operation.</p><h3>Parameter:</h3><p><ul><li><code>modifiers</code> - The modifiers.</li><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
## Static Fields

<details><summary><code>SerialModifierExecutionStrategy</code> Default</summary><h3>Summary:</h3><p>The default.</p><hr /></details>

___
