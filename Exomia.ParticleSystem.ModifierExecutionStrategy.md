# <code>IModifierExecutionStrategy</code>

Interface for modifier execution strategy.
```csharp
public interface Exomia.ParticleSystem.ModifierExecutionStrategy.IModifierExecutionStrategy

```

## Methods

<details><summary><code>void</code> ExecuteModifiers(<code>IModifier[]</code> modifiers, <code>Single</code> elapsedSeconds, <code>Particle*</code> particle, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Executes the modifiers operation.</p><h3>Parameter:</h3><p><ul><li><code>modifiers</code> - The modifiers.</li><li><code>elapsedSeconds</code> - The elapsed in seconds.</li><li><code>particle</code> - [in,out] If non-, the particle.</li><li><code>count</code> - Number of.</li></ul></p><hr /></details>

___
# <code>ParallelModifierExecutionStrategy</code>

A parallel modifier execution strategy. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.ModifierExecutionStrategy.ParallelModifierExecutionStrategy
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
# <code>SerialModifierExecutionStrategy</code>

A serial modifier execution strategy. This class cannot be inherited.
```csharp
public class Exomia.ParticleSystem.ModifierExecutionStrategy.SerialModifierExecutionStrategy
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
