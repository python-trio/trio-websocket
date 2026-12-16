.. _error-handling:

Error Handling
==============

.. currentmodule:: trio_websocket

WebSocket applications can encounter errors during the initial handshake,
while sending or receiving messages, or inside concurrent Trio nursery tasks.
This page shows how ``trio-websocket`` reports errors and how to handle common
failure modes.

Client Handshake and Connection Errors
--------------------------------------

:func:`open_websocket` and :func:`open_websocket_url` raise
:exc:`HandshakeError` if establishing or closing the connection fails. Network
errors such as connection refused or DNS failures are wrapped in
:exc:`HandshakeError` (with the original ``OSError`` attached as
``__cause__``). More specific failure modes raise subclasses of
:exc:`HandshakeError`:

- :exc:`ConnectionRejected`: the server rejected the WebSocket upgrade, and the
  exception exposes ``status_code``, ``headers``, and ``body``.
- :exc:`ConnectionTimeout`: connecting timed out before the handshake finished.
- :exc:`DisconnectionTimeout`: closing timed out waiting for the close
  handshake.

Once the connection is open, :meth:`~WebSocketConnection.get_message`,
:meth:`~WebSocketConnection.send_message`, :meth:`~WebSocketConnection.ping`, and
:meth:`~WebSocketConnection.pong` raise :exc:`ConnectionClosed` if the
connection has closed or is closing.

:func:`open_websocket` and :func:`open_websocket_url` unwrap their internal
nursery so that a single exception is raised directly, without wrapping it in
an ``ExceptionGroup``:

.. code-block:: python
    :linenos:

    import logging
    import trio
    from trio_websocket import (
        open_websocket_url,
        ConnectionClosed,
        ConnectionRejected,
        ConnectionTimeout,
        HandshakeError,
    )

    async def main():
        try:
            async with open_websocket_url('ws://localhost:8000/') as ws:
                await ws.send_message('hello')
                while True:
                    message = await ws.get_message()
                    logging.info('Received: %s', message)
        except ConnectionRejected as rej:
            logging.error('Server rejected handshake (%s)', rej.status_code)
        except ConnectionTimeout:
            logging.error('Timed out connecting to server')
        except HandshakeError as err:
            logging.error('Handshake failed: %s (cause=%r)', err, err.__cause__)
        except ConnectionClosed as cc:
            if cc.reason is not None:
                logging.info(
                    'Closed: %s/%s %r',
                    cc.reason.code,
                    cc.reason.name,
                    cc.reason.reason,
                )

    trio.run(main)

Error Handling with Trio Nurseries
----------------------------------

When a client runs concurrent tasks on the same connection (such as a reader
task, a writer task, or a heartbeat task) inside its own ``trio.open_nursery()``,
an unhandled exception in one child task causes Trio to cancel the sibling
tasks and raise an ``ExceptionGroup`` (``BaseExceptionGroup``).

In Python 3.11 and newer, use ``except*`` around the nursery to catch
:exc:`ConnectionClosed` across all child tasks:

.. code-block:: python
    :linenos:

    import logging
    import trio
    from trio_websocket import open_websocket_url, ConnectionClosed, HandshakeError

    async def reader(ws):
        while True:
            msg = await ws.get_message()
            logging.info('Received: %s', msg)

    async def writer(ws):
        for i in range(5):
            await ws.send_message(f'message {i}')
            await trio.sleep(1)
        await ws.aclose()

    async def main():
        try:
            async with open_websocket_url('ws://localhost:8000/') as ws:
                try:
                    async with trio.open_nursery() as nursery:
                        nursery.start_soon(reader, ws)
                        nursery.start_soon(writer, ws)
                except* ConnectionClosed as exc_group:
                    for cc in exc_group.exceptions:
                        logging.info('Connection closed: %s', cc.reason)
        except HandshakeError as err:
            logging.error('Connection attempt failed: %s', err)

    trio.run(main)

If you use the low-level :func:`connect_websocket` or
:func:`connect_websocket_url` functions with your own nursery, those functions
do not unwrap nursery exceptions or wrap ``OSError`` in :exc:`HandshakeError`;
networking errors raise ``OSError`` directly, and background reader errors such
as :exc:`ConnectionRejected` propagate to your nursery.

Server Handler Errors
---------------------

Inside a :func:`serve_websocket` handler, catch :exc:`ConnectionClosed` around
the handshake and message I/O so client disconnections exit the handler
cleanly:

.. code-block:: python
    :linenos:

    import logging
    import trio
    from trio_websocket import serve_websocket, ConnectionClosed

    async def handler(request):
        try:
            ws = await request.accept()
            while True:
                message = await ws.get_message()
                await ws.send_message(message)
        except ConnectionClosed as cc:
            logging.info('Client disconnected: %s', cc.reason)
        except Exception:
            logging.exception('Unexpected error in connection handler')

    async def main():
        await serve_websocket(handler, '127.0.0.1', 8000, ssl_context=None)

    trio.run(main)

An unhandled exception that escapes the handler function causes the server to
close that client's connection and propagate the exception out of
:func:`serve_websocket` (wrapped in an ``ExceptionGroup``), cancelling the
server. Catching per-connection errors inside the handler keeps one failing
client from stopping the server.

Connect and disconnect timeouts on the server behave differently: they close
the timed-out connection silently without propagating exceptions to the server
nursery (see :doc:`timeouts`).
