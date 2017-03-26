0. Install [`Ditto.AsyncMvvm.Calculated`](https://www.nuget.org/packages/Ditto.AsyncMvvm.Calculated).

1. Derive your view model from `CalculatedAsyncBindableBase`:

    ```csharp
    using Ditto.AsyncMvvm.Calculated;

    class UniversalAnswerViewModel : CalculatedAsyncBindableBase
    {
    }
    ```

2. Implement the asynchronous method for calculating the value of the trigger property:

    ```csharp
        private async Task<int?> GetAnswerAsync()
        {
            await Task.Delay(TimeSpan.FromDays(7500000 * 365.25));
            return 42;
        }
    ```

3. Define the trigger property:

    ```csharp
        public int? Answer
        {
            get { return Property.Get(GetAnswerAsync); }
        }
    ```

4. Define the calculated property:

    ```csharp
        public string AnswerString
        {
            get
            {
                return Property.Calculated(() => Answer.HasValue ? Answer.Value.ToString() : null);
            }
        }
    ```

**Calculated Properties** Copyright (c) 2014 StephenCleary