While doing 'makeObject' the master branch chunks all the commands in a single websocket message.

```
0: {Left: {tag: "NumberToValue", contents: [2.56, -1]}}
1: {Left: {tag: "StringToValue", contents: ["example string", -2]}}
2: {Left: {tag: "NewEmptyObject", contents: -3}}
3: {Left: {tag: "SetPropertyByName", contents: [-3, "boolean_val", 3]}}
4: {Left: {tag: "SetPropertyByName", contents: [-3, "number_val", -1]}}
5: {Left: {tag: "SetPropertyByName", contents: [-3, "string_val", -2]}}
6: {Left: {tag: "NumberToValue", contents: [4.56, -4]}}
7: {Left: {tag: "StringToValue", contents: ["another string", -5]}}
8: {Left: {tag: "NewEmptyObject", contents: -6}}
9: {Left: {tag: "SetPropertyByName", contents: [-6, "boolean_val", 3]}}
10: {Left: {tag: "SetPropertyByName", contents: [-6, "number_val", -1]}}
11: {Left: {tag: "SetPropertyByName", contents: [-6, "string_val", -2]}}
12: {Left: {tag: "NewEmptyObject", contents: -7}}
13: {Left: {tag: "SetPropertyByName", contents: [-7, "boolean_val", 3]}}
14: {Left: {tag: "SetPropertyByName", contents: [-7, "number_val", -1]}}
15: {Left: {tag: "SetPropertyByName", contents: [-7, "string_val", -2]}}
16: {Left: {tag: "GetPropertyByName", contents: [4, "document", -8]}}
17: {Left: {tag: "GetPropertyByName", contents: [-8, "body", -9]}}
18: {Left: {tag: "StringToValue", contents: [,…]}}
19: {Left: {tag: "SetPropertyByName", contents: [-9, "innerHTML", -10]}}
20: {Right: {tag: "Sync"}}
```

But with experimental-core2 the messages are sent one at a time
```
{"tryId":1,"req":{"tag":"NewJson","contents":[{},2]}}
{"tag":"Result","contents":[2,[[]]]}
{"tryId":1,"req":{"tag":"SetProperty","contents":["boolean_val",true,[2]]}}
{"tryId":1,"req":{"tag":"SetProperty","contents":["number_val",2.56,[2]]}}
{"tryId":1,"req":{"tag":"SetProperty","contents":["string_val","example string",[2]]}}
{"tryId":1,"req":{"tag":"NewJson","contents":[{},3]}}
{"tag":"Result","contents":[3,[[]]]}
{"tryId":1,"req":{"tag":"SetProperty","contents":["boolean_val",true,[3]]}}
{"tryId":1,"req":{"tag":"SetProperty","contents":["number_val",2.56,[3]]}}
{"tryId":1,"req":{"tag":"SetProperty","contents":["string_val","example string",[3]]}}
{"tryId":1,"req":{"tag":"Sync","contents":1}}
{"tag":"Sync","contents":1}
{"tryId":1,"req":{"tag":"NewJson","contents":[{},4]}}
{"tag":"Result","contents":[4,[[]]]}
{"tryId":1,"req":{"tag":"SetProperty","contents":["boolean_val",true,[4]]}}
{"tryId":1,"req":{"tag":"SetProperty","contents":["number_val",2.56,[4]]}}
{"tryId":1,"req":{"tag":"SetProperty","contents":["string_val","example string",[4]]}}
{"tryId":1,"req":{"tag":"Sync","contents":2}}
{"tag":"Sync","contents":2}
```