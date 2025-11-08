# Watershed delineation

Watershed delineation consists of computing the basin that drains to a specified outlet point given a DEM (digital elevation map). In our case, we also want to get an estimate of the amount of time water takes to drain to that point (weighted flow distance).

## Tools

- [Pysheds](https://github.com/mdbartos/pysheds)
  - [Example of delineation with flow distance](https://github.com/mdbartos/pysheds/blob/master/docs/flow-distance.md)
  - This seems like a simple way to do what we want, even if it doesn't seem as powerful as other libraries.
- [Delineator](https://github.com/mheberger/delineator)
- [RichDEM](https://github.com/r-barnes/richdem)
- [WhiteboxTools](https://www.whiteboxgeo.com/)

 