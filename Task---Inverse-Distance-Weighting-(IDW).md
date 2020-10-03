# Overview
IDW is an interpolation algorithm, leveraging tobler's first law of geography: "everything is related to everything else, but near things are more related than distant things."
<br/>
It can be used to deterministically estimate an unknown spatial attribute of an unmeasured point with the help of surrounding measured points.
<br/>
E.g. the altitude of a not yet measured point. 
<br/>
The distance between the points has to be known, as they are used to calculate the desired spatial attribute.

***

## Formula:
<br/><br/>
![IDW formula](https://wikimedia.org/api/rest_v1/media/math/render/svg/6e4ec8c51ae2280268533d7c4dea905c1351c043)

## Video explaining the algorithm:
<br/><br/>
[![algorithm explanation](https://img.youtube.com/vi/3eoEWcxXBNs/0.jpg)](https://www.youtube.com/watch?v=3eoEWcxXBNs "algorithm explanation")
