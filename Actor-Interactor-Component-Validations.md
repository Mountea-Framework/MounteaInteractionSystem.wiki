# In Editor Validations:
- 1
- 2

# In Game Validations:
## State Machine
State Machine is a way to verify the State of the component. Some state paths cannot be traversed, and that is to avoid conflicts for validation.
In the simple graph below you can see which State can be accessed from which.

![](https://cdn.discordapp.com/attachments/1033775329761832981/1033775499786338445/StateMachine_Interactor.png)

## CanInteract
Can Interact is a function with determines whether this Component can Interact or not.
This function can be overridden in Blueprint to give game developers finer control over the validation flow.
Default control is:

`if State == Awake then return True
else return False`