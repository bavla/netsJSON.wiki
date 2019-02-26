```
{
  "netsJSON": "basic",
  "info": {
    "org":1, "nNodes":n, "nArcs":mA, "nEdges":mE,
    "simple":TF, "directed":TF, "multirel":TF, "mode":m,
    "network":fName, "title":title,
    "time": { "Tmin":tm, "Tmax":tM, "Tlabs": {labs} },
    "meta": [events], ...
  },
  "nodes": [
    { "id":nodeId, "lab":label, "x":x, "y":y, ... },
    ***
  ]
  "links": [
    { "type":arc/edge, "n1":nodeID1, "n2":nodeID2, "rel":r, ... }
    ***
  ]
}
```

where ... are user defined properties and *** is a sequence of
such elements.

An event description can contain fields:

```
{ "date": date,
  "title": short description,
  "author": name,
  "desc": long description,
  "url": URL,
  "cite": reference,
  "copy": copyright
}
```

for describing temporal networks a node element and a link element
has an additional required property tq


