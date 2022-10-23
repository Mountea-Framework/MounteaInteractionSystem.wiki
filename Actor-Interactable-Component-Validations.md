# In Engine Validations:
## LifecycleCount
LifecycleCount is validated by this logic:

`if LifecycleMode == Cycled
then LifecycleCount = Max(2, InputValue)`

`if LifecycleMode == Once
then LifecycleCount = 1`

## DefaultInteractableState
DefaultInteractableState is validated by this logic:

`if DefaultInteractableState == Active 
then DefaultInteractableState = Awake`

# In Game Validations:
- TBA