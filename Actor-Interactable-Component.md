# About

# Events

## Interaction Events
### OnInteractableSelected
Event called once Interactor selects any Interactable. Provides info which Interactable has been selected.
Selected Interactable might differ to this one. In such case, this event calls OnInteractorLost and cancels any interaction which might be in progress.
Has native C++ implementation.
Calls OnInteractableSelectedEvent.

### OnInteractorFound
### OnInteractorLost
### OnInteractionCompleted
### OnInteractionCycleCompleted
### OnInteractionStarted
### OnInteractionStopped
### OnInteractionCanceled
### OnLifecycleCompleted
### OnCooldownCompleted
### OnCooldownCompleted
### OnInteractableDependencyChanged

## Interaction Components Events
### OnHighlightableComponentAdded
### OnHighlightableComponentRemoved
### OnCollisionComponentAdded
### OnCollisionComponentRemoved

## Interaction Helper Events
### OnInteractableAutoSetupChanged
### OnInteractableWeightChanged
### OnInteractableStateChanged
### OnInteractableOwnerChanged
### OnInteractableCollisionChannelChanged
### OnLifecycleModeChanged
### OnLifecycleCountChanged
### OnCooldownPeriodChanged
### OnInteractorChanged

## C++ only Events
### InteractableDependencyStarted
### InteractableDependencyStarted