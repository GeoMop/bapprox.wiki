Bapprox
=======

Bapprox is acronym of B-Spline approximation and it allows to approximate array of 3D points with B-Spline surface. It is command line tool and it reads configuration from YAML file. Example:

```yaml
area: './data/area.txt'
terrain: './data/terrain.txt'
rivers: './data/rivers.txt'
output: './terrain_output.brep'
display: true
```

GitHup repository contains example of input data: https://github.com/GeoMop/bapprox/tree/master/data. When you want to run bapprox command line tool, then you have to run following command:

    python ./src/main.py -f ./conf.yaml