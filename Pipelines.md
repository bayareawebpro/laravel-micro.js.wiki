## Middleware Pipelines

```
const PipeState = { state: 0 }
import {PipeA, PipeB, PipeC} from "./Mocks"

app.bind('App', App)
app.bind('PipeA', PipeA)
app.bind('PipeB', PipeB)
app.bind('PipeC', PipeC)

const result = (new Pipeline(App))
    .send(PipeState)
    .through([PipeA, PipeB, PipeC])
    .via('handle')
    .then((obj) => {
        obj.state = (obj.state * 2)
        return obj
    })
//result.state === 10
```
