# Example

Click [here](https://gist.run/?id=043c678a0d857d4d3f37c78aee48588a) to see it working.

# Code

```javascript
var mymap = L.map('map').setView([0, 0], 2);
L.tileLayer("https://tile.openstreetmap.be/osmbe/{z}/{x}/{y}.png", {
  attribution: "&copy; <a href=\"http://openstreetmap.org\">OpenStreetMap</a> contributors, Tiles courtesy of <a href=\"https://geo6.be/\">GEO-6</a>",
  maxZoom: 18,
}).addTo(mymap);
```

Just replace `osmbe` by `osmbe-fr` or `osmbe-nl` to render localized baselayer.
