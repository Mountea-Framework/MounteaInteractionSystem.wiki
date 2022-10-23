# In Engine Validations:
## LifecycleCount
LifecycleCount is validated by this logic:

`if LifecycleMode == Cycled
LifecycleCount = Max(2, InputValue)`

`if LifecycleMode == Once
LifecycleCount = 1`

# In Game Validations:
- 1