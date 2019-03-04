The Pipeline class is how the Kernel iterates through the Middleware/Pipeline stack.  This functionality is available to be used for other purposes as well by implementing the included Pipeline class for other purposes.

Here's an example of a simple additive pipeline that sums numbers and then multiplies the output.

Note:  A new array of pipes must be passed to this process each time as the Pipeline removes each class from the array argument as is it's processed (which may be desired or undesired depending on your use case).  Just remember to use "slice()" so the array passed is not a reference to the original.

```
const PipeState = { state: 0 }
import {PipeA, PipeB, PipeC} from "./Mocks"
app.bind('App', App)
app.bind('PipeA', PipeA)
app.bind('PipeB', PipeB)
app.bind('PipeC', PipeC)

const pipes = [PipeA, PipeB, PipeC]

const result = (new Pipeline(App))
    .send(PipeState)
    .through(pipes.slice())
    .via('handle')
    .then((obj) => {
        obj.state = (obj.state * 2)
        return obj
    })
//result.state === 10
```


Send through an alternate method in reverse:

```
const result2 = (new Pipeline(App))
    .send(PipeState)
    .through(pipes.slice().reverse())
    .via('terminate')
    .then((obj) => {
        return obj
    })
```
