# Python FastRPC library

The fastrpc Python package provides funkcionality for easy creating both HTTP clients and
servers using FastRPC or XML-RPC protocols.

The fastrpc Python package is compatible with the xmlrpclib (xmlrpc.client in Python 3) package.
It's very simple to port project from xmlrpclib to fastrpc.

## Installation

The binary fastrpc package needs to be installed first.
See the [installation instructions](../README.md#installation).

[AUR package](https://aur.archlinux.org/packages/python-fastrpc-git/) is available for Arch Linux distribution. 

### Building from source

First, build the C++ library:

```bash
git clone https://github.com/seznam/fastrpc.git
cd fastrpc
mkdir build
cd build
meson setup ..
ninja
```

Then build the Python extension. If libfastrpc is installed system-wide:

```bash
cd ../python
sudo python setup.py install
```

If building against a local (non-installed) libfastrpc build, you need to specify include and library paths:

```bash
cd ../python
CXXFLAGS="-std=c++11 -I../src -I../build" \
CFLAGS="-std=c++11 -I../src -I../build" \
LDFLAGS="-L../build" \
python setup.py build

# For development/testing without install
DYLD_LIBRARY_PATH=../build python setup.py test  # macOS
LD_LIBRARY_PATH=../build python setup.py test     # Linux
```

**Note:** C++11 support is required. Modern compilers enable this by default, but older GCC versions may need explicit `-std=c++11` flag.

## Usage

### Client

`ServerProxy` can be used very straightforwardly for client side code.

```python
client = fastrpc.ServerProxy(url)
client.system.listMethods()
```

### Server

There are handlers for adding FastRPC endpoints to Flask, Aiohttp and Tornado web applications.

```python
from fastrpc.handler.flask import FastRPCHandler

rpc = FastRPCHandler(flask_app, url='/RPC2')
rpc.register_method('add', add)
```

`Server` can be also used to directly handle client sockets.

```python
server = fastrpc.Server()
server.registry.register('add', add, 'S:s')

while True:
    (clientsocket, address) = sock.accept()
    server.serve(clientsocket, address)
```

For more specific needs, one can also use `loads` and `dumps` functions for converting the data between FastRPC/XML-RPC structures and Python objects and thus can create its own handler.

See [Python examples](https://github.com/seznam/fastrpc/tree/master/python/example) for more.
