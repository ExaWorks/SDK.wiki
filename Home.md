# Exawork Software Development Kit

## Continuous Integration

## Testing

The SDK components are tested using the [Test Anything Protocol](https://en.wikipedia.org/wiki/Test_Anything_Protocol).

Python tests built with `pytest` can be output as TAP by installing the [pytest-tap](https://pypi.org/project/pytest-tap/) package and then adding the `--tap-stream` flag to pytest when running.

Python tests built with `unittest` can be output as TAP by adding a [TestRunner](https://docs.python.org/3/library/unittest.html#unittest.TextTestRunner) such as [pycotap](https://el-tramo.be/pycotap/).


## Packaging