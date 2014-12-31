Since WPF has built-in invalidation of errors on property change, there is no need for raising `ErrorsChanged` in such a case.

Therefore, constructors of WPF view models should pass `false` to `base`:

```csharp
class UniversalAnswerViewModel : AsyncValidatableBindableBase<string>
{
    public UniversalAnswerViewModel()
        : base(false)
    {
    }
}
```