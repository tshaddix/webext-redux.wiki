

<!-- Start Store.js -->

## constructor

Creates a new Proxy store

### Params:

* **object** *options* An object of form {portName, state}, where `portName` is a required string and defines the name of the port for state transition changes and `state` is the initial state of this store (default `{}`)

## subscribe(listener)

Subscribes a listener function for all state changes

### Params:

* **function** *listener* A listener function to be called when store state changes

### Return:

* **function** An unsubscribe function which can be called to remove the listener from state updates

## replaceState(state)

Replace the current state with a new state. Notifies all listeners of state change.

### Params:

* **object** *state* The new state for the store

## getState()

Get the current state of the store

### Return:

* **object** the current store state

## dispatch(data)

Dispatch an action to the background using messaging passing

### Params:

* **object** *data* The action data to dispatch

### Return:

* **Promise** Promise that will resolve/reject based on the action response from the background

<!-- End Store.js -->
