# Redux

## Structure

The structure can also be viewed live with [Redux Dev Tools](https://github.com/zalmoxisus/redux-devtools-extension) ([Chrome](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd), [Firefox](https://addons.mozilla.org/en-US/firefox/addon/reduxdevtools/)). 

### Example

```js
currentUser: {
  data: null,
  status: {
    loaded: true,
    lastUpdated: '2021-06-17T20:19:12.869Z'
  }
}
```

![alt text](media/redux-structure-example.png "Redux Structure Example")

## Selectors

### `currentUserSelector`

This selector will always return the currently signed in user. If the user is not signed in, it will return null. The user will be returned with the [predefined User type](https://github.com/Garasje-folka/bartstua-frontend/wiki/Types#user). 



## Actions

### `authChanged`

Takes in a [user](https://github.com/Garasje-folka/bartstua-frontend/wiki/Types#user)-object or null and updates the global state for currentUser. 