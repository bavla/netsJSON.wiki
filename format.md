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


The Python library Nets supports basic operations with networks
based on graph representation. Each node/link has its id. If a link id
is not specified by a user it is determined by Nets.
The library Nets is based on an object containing three dictionaries:

  - _graph - keys are general properties of a network. System
properties: network, title, simple, directed, multirel,
mode, temporal, meta, nNodes, nArcs, nEdges, time, etc.
User properties: nWeak, planar, etc.

  - _nodes - keys are ids of nodes. A value is a list of four
dictionaries:
[ edgeStar, inArcStar, outArcStar, nodeProperties ]
Each star is again a dictionary that has for keys ids of
neighboring nodes and for values lists of link ids.

  - _links - keys are ids of links. A value is a list
[ nodeId1, nodeId2, directed, relId, linkProperties ]
where linkProperties is a dictionary of weights.