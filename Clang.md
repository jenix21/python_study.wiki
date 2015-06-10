* C API
  * clang/include/clang-c/Index.h.
  *  clang/tools/c-index-test tool 참고
  
* python binding
  * clang/bindings/python
  * clang.cindex 모듈 

* 준비
  * clang.cindex 이 PYTHONPATH 에 있어야함.
  * libclang.so (LD_LIBRARY_PATH ) or libclang.dll (PATH)

```python
import os
import sys
from clang import cindex

def find_typerefs(node, typename):
    """ Find all references to the type named 'typename'
    """
    if node.kind.is_reference():
        # AttributeError: 'module' object has no attribute 'Cursor_ref'
        # Cursor_ref 없다고 오류남.
        ref_node = cindex.Cursor_ref(node) 
        if ref_node.spelling == typename:
            print 'Found %s [line=%s, col=%s]' % (
                typename, node.location.line, node.location.column)
    # Recurse for children of this node
    for c in node.get_children():
        find_typerefs(c, typename)

cindex.Config.set_library_file("C:/LLVM/bin/libclang.dll")
        
index = cindex.Index.create()
tu = index.parse(sys.argv[1])
print 'Translation unit:', tu.spelling
find_typerefs(tu.cursor, sys.argv[2])

```

[Parsing C++ in Python with Clang](http://eli.thegreenplace.net/2011/07/03/parsing-c-in-python-with-clang)

[Clang/LLVM download](http://llvm.org/releases/download.html)