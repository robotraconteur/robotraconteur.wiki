# Single Thread Operation

## Motivation

The Robot Raconteur Core library uses [Boost.Asio](https://www.boost.org/doc/libs/1_72_0/doc/html/boost_asio.html) for networking and event handling with a thread pool. By default this thread pool uses 20 threads. Threads run handlers in parallel, meaning that handlers can be called from multiple threads, often concurrently. While this is normally the optimal behavior, there are two scenarios where this multithreaded behavior can be a problem:

1. Integrating with single threaded programs such as simulation packages
2. Soft-real time operation where the thread switching can introduce undesirable latency

Single-threaded operation has lower latency because it requires fewer context switches. When a handler is dispatched, Boost.Asio will select the next thread from the pool to run. If there are 20 threads, this results in a lot of switching between these threads. Using a single thread results in fewer context switches because the same thread will execute all the handlers. The disadvantage is that it will not use multiple cores, and only non-blocking (asynchronous) operations can be used.

Robot Raconteur Core is an asynchronous library, meaning that all internal operations are non-blocking. The user API exposes both asynchronous (non-blocking) and synchronous (blocking) options for most functions. The synchronous operations require multithreading because a handler thread needs to be available to run in the background to process incoming data, and notify the synchronous function when the result is ready. In single thread mode, these functions are not available. Synchronous functions that require multithreading are marked in the documentation, and when in a debug build will throw an assertion failure if they are called.

## boost::asio::io_context

Robot Raconteur Core provides the `IOContextThreadPool` to allow the use of an external `boost::asio::io_context`. This allows the user complete control over how handlers are executed. See the [boost::asio::iocontext reference] (https://www.boost.org/doc/libs/1_72_0/doc/html/boost_asio/reference/io_context.html) for more details. The `boost::asio::io_context` provides core I/O functionality, and manages dispatching handlers. Handlers are run when one of the following functions are used: `poll()`, `poll_one()`, `run()`, and `run_one()`. They have the following behavior:
| Function | Description |
|--- |--- |
| poll() | Run all available handlers, return immediately if none ready |
| poll_one() | Run only one handler, return immediately if none ready |
| run() | Run and wait for handlers. Return if no active objects (see `io_context::work` to keep alive) |
| run_one() | Wait and run one handler. Return if no active objects (see `io_context::work` to keep alive) |


## Robot Raconteur Core single thread operation

Only available in C++

To use single thread operation, a `boost::asio::io_context` is required. This can be either stored as a class variable or on the local stack in a main function. See the Boost.Asio documentation for more examples.

For this example, assume that `my_io_context` is declared on the stack.

    boost::asio::io_context my_io_context; // Could also be a class variable!

    // Create thread pool
    RR_SHARED_PTR<IOContextThreadPool> io_context_thread_pool = RR_MAKE_SHARED<IOContextThreadPool>(RobotRaconteurNode::sp(), boost::ref(asio_io_context), false);
    // Thread pool must be set before all other operations!
    RobotRaconteurNode::s()->SetThreadPool(io_context_thread_pool);

At this point the node is configured to use single threading. Because there are no background threads, `poll_one()`, `run_one()`, etc must be called to "pump" the handlers. As long as these functions are called, the node can be used normally, except that synchronous functions cannot be called.

For programs that have an update loop like simulation packages or soft real-time controllers, `poll()` should be called every time step. If there is a limit on the amount of time available, `poll_one()` should be called as many times as possible within the available time.

## Asynchronous Result Handlers
		
For clients, the operation is often a series of functions called in order rather than a constant loop handling events. Implementing sequences of function calls with asynchronous callbacks can be cumbersome. To simplify this design, the `IOContextThreadPool_AsyncResultAdapter` template can be used. This template calls `io_context::run_one()` in during `GetResult()` to "pump" handlers until the result is available. An example from the test programs:

    IOContextThreadPool_AsyncResultAdapter<RR_SHARED_PTR<RRObject> > connect_res(io_context);
    RobotRaconteurNode::s()->AsyncConnectService(url, "", RR_INTRUSIVE_PTR<RRMap<std::string,RRValue> >(), NULL, "", connect_res, 5000);
    RR_SHARED_PTR<RRObject> c1 = connect_res.GetResult();
    RR_SHARED_PTR<async_testroot> c = rr_cast<async_testroot>(c1);

    IOContextThreadPool_AsyncResultAdapter<RR_INTRUSIVE_PTR<RRArray<double> > > get_d2(io_context);
    c->async_get_d2(get_d2);
    double d2_b[]={ 1.374233e+19, 2.424327e-04, -1.615609e-02, ... };
    ca(AttachRRArray(d2_b,392,false),get_d2.GetResult());

    double d2_a[]={ 8.805544e-12, 3.735066e+12, ... };
    IOContextThreadPool_AsyncResultAdapter<void> set_d2(io_context);
    c->async_set_d2(AttachRRArrayCopy(d2_a,647),set_d2);
    set_d2.GetResult();

    IOContextThreadPool_AsyncResultAdapter<void> disconnect_res(io_context);
    RobotRaconteurNode::s()->AsyncDisconnectService(c1,disconnect_res);
    disconnect_res.GetResult();		

## Asynchronous Service Properties and Functions

Robot Raconteur Core in C++ typically calls synchronous versions of property and function members. When run in multithreaded operation, these functions can safely block for long running operations. When in single thread operation, they must return immediately or will block all handlers on the node. To work around this problem, the service object can implement `async_*`, where `*` is the type of the service object. The `async_*` types are always generated with the thunk source, and are available for use by clients. On the service side, the service will always call the async versions of properties and functions if `async_*` is implemented. A handler function is passed when the property or function is called. This handler is called to complete the member request, either with a result or an error.


