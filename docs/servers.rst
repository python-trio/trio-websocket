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

Starting and Stopping a Server
------------------------------

When you want to inspect the bound port (for example, when passing ``port=0``
to let the operating system choose a free port) or shut down the server later,
launch :func:`serve_websocket` or :meth:`WebSocketServer.run` using Trio's
``nursery.start()`` protocol. ``nursery.start()`` blocks until the server is
accepting connections and returns a :class:`WebSocketServer` instance, while
the server task keeps running in the nursery.

:class:`WebSocketServer` does not have a ``close()`` or ``aclose()`` method.
To shut down the server cleanly, cancel the enclosing nursery or cancel scope:

.. code-block:: python
    :linenos:

    from functools import partial
    import trio
    from trio_websocket import serve_websocket

    async def main():
        async with trio.open_nursery() as nursery:
            with trio.fail_after(1):
                server = await nursery.start(
                    partial(serve_websocket, echo_server, '127.0.0.1', 0, None)
                )
            print('Listening on port', server.port)
            await trio.sleep(5 * 60)
            nursery.cancel_scope.cancel()

    trio.run(main)

Cancelling ``nursery.cancel_scope`` closes the listeners and cancels any active
connection handlers, closing their underlying connections.

Custom Stream
-------------

The WebSocket protocol is defined as an application layer protocol that runs on
top of TCP, and the convenience functions described above automatically create
those TCP connections. In more obscure use cases, you might want to run the
WebSocket protocol on top of some other type of transport protocol. The library
includes a convenience function that allows you to wrap any arbitrary Trio
stream with a server WebSocket.

.. autofunction:: wrap_server_stream
