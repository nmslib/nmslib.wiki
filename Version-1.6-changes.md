Here are the list of changes for the version 1.6:

We especially thank the following people for the fixes: 
* Bileg Naidan (@bileg)
* Bob Poekert (@bobpoekert)
* @orgoro

1. We simplified the build by excluding the code that required 3rd party library from the core library. In other words, the core library does not have any 3rd party dependencies (not even boost). To build the full version of library you have to run cmake as follows: ``cmake . -DWITH_EXTRAS=1``
2. It should now be possible to build on MAC.
3. We improve Python bindings (thanks to @bileg) and their installation process (thanks to @bobpoekert):
   1. We merged our generic and vector bindings into a single module. We upgraded to a more standard installation process via ``distutils``. You can run: ``python setup.py build`` and then ``sudo python setup.py install``.
   2. We improved our support for sparse spaces: you can pass data in the form of a numpy sparse array!
   3. There are now batch **multi-threaded** querying and adding of data.
   4. ``addDataPoint*`` functions return a position of inserted entry. This can be useful if you use function ``getDataPoint`` 
   5. For examples of using Python API, please, see ``*.py`` files in the folder ``python_bindings``.



