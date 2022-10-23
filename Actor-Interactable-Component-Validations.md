# In Engine Validations:
## LifecycleCount
LifecycleCount is validated by this logic:

`if LifecycleMode == Cycled
then LifecycleCount = Max(2, InputValue)`

`if LifecycleMode == Once
then LifecycleCount = 1`

# In Game Validations:
- 1