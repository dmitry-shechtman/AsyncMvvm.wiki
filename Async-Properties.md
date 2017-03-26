1. Derive your view model from `AsyncBindableBase`:

    ```csharp
    using Ditto.AsyncMvvm;

    class UniversalAnswerViewModel : AsyncBindableBase
    {
    }
    ```

2. Implement the asynchronous method for calculating the value of the property:

    ```csharp
        private async Task<int?> GetAnswerAsync()
        {
            await Task.Delay(TimeSpan.FromDays(7500000 * 365.25));
            return 42;
        }
    ```

3. Define the property:

    ```csharp
        public int? Answer
        {
            get { return Property.Get(GetAnswerAsync); }
        }
    ```

**Done!**