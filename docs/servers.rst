.. _websocket-servers:

Servers
=======

.. currentmodule:: trio_websocket

Server Tutorial
---------------

This page goes into the details of creating a WebSocket server. Let's start by
revisiting the :ref:`server-example`.

.. code-block:: python
    :linenos:

    import trio
    from trio_websocket import serve_websocket, ConnectionClosed

    async def echo_server(request):
        ws = await request.accept()
        while True:
            try:
                message = await ws.get_message()
                await ws.send_message(message)
            except ConnectionClosed:
                break

    async def main():
        await serve_websocket(echo_server, '127.0.0.1', 8000, ssl_context=None)

    trio.run(main)

.. note::

    A more complete example is included `in the repository
    <https://github.com/python-trio/trio-websocket/blob/master/examples/server.py>`__.

As explained in the tutorial, a WebSocket server needs a handler function and a
host/port to bind to. The handler function receives a
:class:`WebSocketRequest` object, and it calls the request's
:func:`~WebSocketRequest.accept` method to finish the handshake and obtain a
:class:`WebSocketConnection` object. When the handler function exits, the
connection is automatically closed. If the handler function raises an
exception, the server will silently close the connection and cancel the
tasks belonging to it.

.. autofunction:: serve_websocket

Starting and stopping a server
------------------------------

Use ``nursery.start()`` when other tasks need to wait for the server to accept
connections. It returns the running server, so you can read the port assigned
by the OS when you bind to port ``0``. The server keeps running in a child
task. Cancel the nursery's cancel scope to shut it down.

Using the ``echo_server`` handler above, replace ``main`` with this example::

    from trio_websocket import open_websocket_url

    async def main():
        async with trio.open_nursery() as nursery:
            server = await nursery.start(serve_websocket, echo_server,
                                         '127.0.0.1', 0, None)
            url = f'ws://127.0.0.1:{server.port}/'
            async with open_websocket_url(url) as client:
                await client.send_message('hello')
                print(await client.get_message())
            nursery.cancel_scope.cancel()

.. autoclass:: WebSocketServer
    :members: run

Custom Stream
-------------

The WebSocket protocol is defined as an application layer protocol that runs on
top of TCP, and the convenience functions described above automatically create
those TCP connections. In more obscure use cases, you might want to run the
WebSocket protocol on top of some other type of transport protocol. The library
includes a convenience function that allows you to wrap any arbitrary Trio
stream with a server WebSocket.

.. autofunction:: wrap_server_stream
