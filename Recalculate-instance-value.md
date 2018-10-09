When instance objects that implements [INotifyPropertyChanged](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged?view=netframework-4.7.2) are added as a value in the compute instance the results from expressions that depend on the instance will automatically recalculate.

```csharp
class TestClass : INotifyPropertyChanged
{
    private string _value;

    public string Value
    {
        get => _value;
        set
        {
            _value = value;
            OnPropertyChanged(nameof(Value));
        }
    }
      
    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```


```csharp
var instance = new TestClass();
instance.Value = "something";
_compute.SetValue("o", instance);
_compute.AddExpression<string>("e", "e.Value");

instance.Value = "something else";

_compute.GetResult("e"); // == "something else"
```