Get tasks.json from your project folder and convert to new_tasks.json

```
import json 
old = json.load(open('tasks.json'))
new = {str(i): {'data': t, 'id': i} for i, t in enumerate(old)}
json.dump(new, open('new_tasks.json', 'w'))
```