All commands are responded to with either `resolve` or `reject` regardless of if they return data.

#### All Responses (Both clients)
| Name | Type |
| --- | --- |
| type | `'resolve'` or `'reject'` |
| uuid | `String` of UUID |
| data | `Object` |

#### Child Accepts

| Command | Description |
| --- | --- |
| addScale | Adds scale using `data` given to it |
| canvas | Runs different canvas commands remotely |
| processDirectory | Processes a directory for new files |
| remove | Removes a saved uuid |
| save | saves a uuid |
| writeImage | Writes an image to disk using `data` given to it |

#### All Messages
| Name | Type | Description |
| --- | --- | --- |
| type | `String` | Some command |
| data | `Object` | Described below |
| uuid | `String` | UUID |

####  `data` Objects

##### addScale
Same as the [thermo input](https://github.com/Bob620/thermo-reimager/blob/remote-canvas/sanitize.js#L3)
But includes `uuid` of the image

##### canvas
| Name | Type | Description |
| --- | --- | --- |
| type | `String` | Currently only `'init'` accepted |

##### processDirectory
| Name | Type | Description |
| --- | --- | --- |
| uri | `String` | New working directory URI |

##### remove
| Name | Type | Description |
| --- | --- | --- |
| uuid | `String` | uuid to be removed |

##### save
| Name | Type | Description |
| --- | --- | --- |
| uuid | `String` | uuid to be added to saved list |

##### writeImage
Same as the [thermo input](https://github.com/Bob620/thermo-reimager/blob/remote-canvas/sanitize.js#L3)
and [thermo write](https://github.com/Bob620/thermo-reimager/blob/remote-canvas/sanitize.js#L34)
But includes `uuid` of the image

#### Child Sends

| Command | Description |
| --- | --- |
| ready | Sent when the child has initialized |
