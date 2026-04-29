# Pickles

A high-performance, multithreaded HTTP REST server written in C++.

## Description

This lightweight project consists of two major components: the HTTP server and the thread pool. Both components are designed to function independently.

- **RESTserver Directory:** Contains `mongoose.c` and `mongoose.h` (from Cesanta Mongoose), which include minor modifications tailored for this project. The `RESTserver` class acts as a C++ wrapper around Mongoose, enabling routing and request handlers for various HTTP methods.
- **ThreadPool Directory:** Contains the `ThreadPool` class, which wraps `std::thread` to provide the fundamental capabilities of a thread pool.

## Features and Highlights

### Cross-Platform Support
Compiled and tested successfully on Windows using MSVC and on Linux using `g++`.

> **Note for Windows MinGW Users:** If you are compiling using `g++` on Windows (e.g., MinGW) and encounter errors such as `'std::thread' has not been declared` or `'mutex' in namespace 'std' does not name a type`, this indicates that your MinGW compiler is configured with the `win32` threads model instead of C++11 standard thread support. To compile the full multithreaded server, you must use MSVC or install a MinGW-w64 distribution that uses `posix` threads (like MSYS2). Alternatively, you can run just the core HTTP server component without the Thread Pool.

### Intuitive and Elegant Syntax
With just a few lines of code, you can build your own REST server in C++!

```cpp
#include "RESTserver/RESTserver.hpp"
RESTserver server;
int main() {
    server.addHandler("GET", "/hello",
        [](struct mg_connection *connection, int ev, mg_http_message *ev_data, void *fn_data) {
            mg_http_reply(connection, 200, NULL, "Hello world!");
        }
    );
    server.startServer("localhost:8000", 1000, NULL);
    return 0;
}
```

To compile:
`g++ -Wall -O2 example.cpp RESTserver/mongoose.c RESTserver/RESTserver.cpp -o example`

### Solid Performance
While it may not break world records, the performance is highly commendable.

**Test Environment:**
- OS: Deepin 20.2 Linux (kernel 5.10.18-amd64-desktop)
- RAM: 8GB DDR4 2667MHz
- CPU: Intel Core i5-8265U @ 1.60GHz, 4 cores, 8 threads
- Benchmarking Software: Apache JMeter 5.4.1

#### Test 1: Hello World Example
This benchmark uses the Hello World implementation compiled above.

Using an Apache JMeter thread group with 8 threads and an infinite loop requesting `localhost:8000/hello`, the following summary report was generated over a 1-minute test:

![image](https://user-images.githubusercontent.com/47358542/117364463-ec1ddf80-ae8b-11eb-9d95-0c89411e3992.png)

Compiled with `-O2` optimization, the Hello World example handled over 4,940,000 requests in one minute, averaging approximately 82,000 requests per second. The peak speed during a 5-second interval was even more impressive:

![image](https://user-images.githubusercontent.com/47358542/117364685-369f5c00-ae8c-11eb-8150-271e56042bfd.png)

In 5 seconds, the server processed over 510,000 requests, reaching a peak speed of 111,000 requests per second.

#### Test 2: HTTP JSON Requests
This test assesses the server's ability to process POST requests, parse JSON data, and return a JSON payload. The code snippet below was compiled with `-O2` optimization:

```cpp
#include "RESTserver/RESTserver.hpp"
#include "utils/json.hpp"

RESTserver server;
using json = nlohmann::json;

int main() {
    server.addHandler("POST", "/json",
        [](struct mg_connection *connection, int ev, mg_http_message *ev_data, void *fn_data) {
            char *buffer = new char[ev_data->body.len + 1];
            strncpy(buffer, ev_data->body.ptr, ev_data->body.len);
            buffer[ev_data->body.len] = '\0';
            json j = json::parse(buffer);
            int val = j.value("value", 0);
            json res = {
                { "plus", val + 20 },
                { "minus", val - 69 },
                { "plus_float", val + 3.14 },
                { "list", { val, val * 2, val * 3.14 } },
                { "object", {
                    { "item1", val },
                    { "item2", true },
                    { "item3", val - 3.14 },
                    { "anotherList", { val - 1, val - 2.5, "somestr", false, val } }
                }}
            };
            mg_http_reply(connection, 200, NULL, res.dump().c_str());
            delete buffer;
        }
    );

    server.startServer("localhost:8000", 1000, NULL);
    return 0;
}
```

This program extracts the `value` field from a requested JSON object, performs various arithmetic operations, formats a new JSON response (including objects, lists, integers, floats, and booleans), serializes it, and sends it back. A sample interaction looks like this:

**Request:**
```json
{
	"something": "unrelated",
	"someobject": {
		"useless": { "ha": 123 },
		"blah": false,
		"bepsu": [1, 2.5, false, {}]
	},
	"somelist": [[], {}, [123, 567], true, "sss", 1],
	"value": -54303,
	"someother": "things"
}
```

**Response:**
```json
{
   "list":[
      -54303,
      -108606,
      -170511.42
   ],
   "minus":-54372,
   "object":{
      "anotherList":[
         -54304,
         -54305.5,
         "somestr",
         false,
         -54303
      ],
      "item1":-54303,
      "item2":true,
      "item3":-54306.14
   },
   "plus":-54283,
   "plus_float":-54299.86
}
```

Using Apache JMeter with 8 threads, an infinite loop, and a random variable generator for the `value` entry making requests to `localhost:8000/json`, the 1-minute summary report returned:

![image](https://user-images.githubusercontent.com/47358542/117379592-c56ca280-aea5-11eb-8f20-0cf97dbbd882.png)

The application handled over 231,000 requests in a minute, averaging approximately 38,000 requests per second. The peak speed across a 5-second run was:

![image](https://user-images.githubusercontent.com/47358542/117379779-3e6bfa00-aea6-11eb-8bf4-c69494e591e1.png)

During this period, the server processed over 200,000 requests, peaking at roughly 44,000 requests per second.

### Minimal Memory Footprint
With careful implementation, the server avoids memory leaks and maintains exceptionally low RAM consumption:

- The **Hello World** application initially consumed about 144KB of RAM. After processing millions of requests at 80,000 requests/sec, RAM consumption remained stable at exactly 144KB.
- The **JSON Parsing** example initialized at 144KB. After parsing millions of requests at approximately 35,000 requests/sec, RAM consumption remained unchanged at 144KB.
- The **Thread Pool Computation** implementation started at 152KB. After completing hundreds of complex payload operations at roughly 8 requests/sec, RAM consumption held steady at 152KB.

## Known Limitations

### Suboptimal Performance During Intensive Threaded Calculations
#### Test 3: Thread Pool Handling Calculation-Intensive Tasks

This benchmark tests computational bottlenecks by assigning intense calculations to alternating threads, ensuring the main request handler thread remains unblocked. It was compiled utilizing the thread pool via:
`g++ -Wall -O2 tpexample.cpp RESTserver/mongoose.c RESTserver/RESTserver.cpp ThreadPool/ThreadPool.cpp -lpthread -o tpexample`

```cpp
#include "RESTserver/RESTserver.hpp"
#include "ThreadPool/ThreadPool.hpp"
#include <math.h>

RESTserver server;
ThreadPool threadPool;

typedef struct _response {
    char *data;
    int httpCode;
    char *headers;
} response;

typedef struct _calc_param {
    double  val;
    int     socket;
} calc_param;

static void handleCalc(void *calcParam) {
    calc_param *param = (calc_param*)calcParam;
    response res;
    double tmp;

    tmp = 0;
    for (int i = 0; i < 5000000; i++) {
        tmp += pow(-1, i) * pow(param->val, i + 1.0) / (i + 1.0);
    }

    res.data = strdup(std::to_string(tmp).c_str());
    res.headers = strdup("");
    res.httpCode = 200;
    send(param->socket, (char *)&res, sizeof(res), 0);
    close(param->socket);
}

int main() {
    server.setPollHandler(
        [](struct mg_connection *connection, int ev, mg_http_message *ev_data, void *fn_data) {
            if (connection->socketpair_socket != 0) {
                response res = { 0 };
                if (recv(connection->socketpair_socket, (char *)&res, sizeof(res), 0) == sizeof(res)) {
                    mg_http_reply(connection, res.httpCode, res.headers, res.data);
                    close(connection->socketpair_socket);
                    connection->socketpair_socket = 0;
                    free(res.data);
                    free(res.headers);
                }
            }
        }
    );

    server.addHandler("GET", "/calc",
        [](struct mg_connection *connection, int ev, mg_http_message *ev_data, void *fn_data) {
            char buf[10];
            int len = mg_http_get_var(&ev_data->query, "value", buf, 10);
            double n = atof(buf);
            int blocking = -1, non_blocking = -1;

            mg_socketpair(&blocking, &non_blocking);
            static calc_param param;
            param.val = n;
            param.socket = blocking;
            connection->socketpair_socket = non_blocking;
            threadPool.addJob(job(handleCalc, (void *)&param));
        }
    );

    threadPool.init(8);
    server.startServer("localhost:8000", 50, NULL);
    threadPool.shutdown();

    return 0;
}
```

This procedure relies on the socket pair technique (bundled with Mongoose). When the main thread intercepts a request, it generates a socket pair, delegates job parameters and a socket reference to the designated thread, and completes its execution. Once processing finishes, the thread reserves the response inside a static variable (as the scope for the threaded `handleCalc` function is explicitly static). The memory address corresponding to the response object gets sent to the paired socket instance. During poll events, paired sockets review if finished requests are ready to be transmitted back out to the client.

These tasks manifest as standard `GET` requests passing a `value` metric. Setting `value=x` (where x is a double between `-1` and `1`), the underlying processing calculation resolves to an infinite series converging upon `ln(x+1)`. As demonstrated by disassembly, the compiler optimizer fails to natively cache or bypass the computation effectively:

![image](https://user-images.githubusercontent.com/47358542/117399840-6a4fa580-aecf-11eb-880c-b30331bcec4f.png)

- Sample Request URL: `http://localhost:8000/calc?value=0.605690`
- Sample Calculation Response: `0.473554`

Configuring identical JMeter environments (8 active threads, infinite looping) pinging `localhost:8000/calc` with randomized values for roughly 10 seconds yielded disappointing efficiency constraints:

![image](https://user-images.githubusercontent.com/47358542/117394838-e85a7f00-aec4-11eb-898f-36f31709638b.png)

The application handled 94 requests within 10 seconds—roughly 9 requests a second. After deep-diving thread allocations, the primary bottleneck originates from failing to actively utilize system resources; general CPU utilization lingered around 12% rather than fully exploiting processor capabilities as intended by a thread pool. This inefficiency warrants deeper structural investigation and refinement.

### Room for Elegance Improvements
There are several architectural aspects of the project that leave room for structural refinement:

- **Lack of Regex URL Matching:** The direct 1:1 string mapping to handler functions rigidly restricts defining dynamic URL parameters natively.
- **Cumbersome Execution Synergy:** Synchronizing backend endpoints with the thread pool functionality feels forced and verbose (as seen above) rather than intuitively unified.
- **Legacy Programming Paradigms:** Broad segments of the codebase adopt classical C implementation standards over robust C++ methodologies, primarily evident through the simplistic thread pool design interface.
- **Encapsulation Lapses:** Various backend methodologies heavily expose fundamental server elements, forcing API consumers to circumvent built-in configurations via direct overriding calls rather than structured wrapper methodologies within `RESTserver`.

### Performance Disparity: Windows vs. Linux
Identical implementation scripts deployed on Windows register noticeable speed regressions versus Linux distributions. Specifically, `Hello World` benchmarks averaged 6,000 requests/sec while nested JSON matrices averaged 3,500 requests/sec. This disparity is likely caused by elemental variances in operating system memory allocations and underlying syscall handling strategies (such as socket implementation). Despite the speed discrepancy, memory allocations remain stably optimized on Windows, exhibiting consistent footprint tracking without volatile memory leakage.

### Web Hosting Capability Nuances
Pickles is fundamentally engineered to interpret structured backend API POST/GET operations effectively. Expanding its scope towards rendering full HTML templates or serving complex static web pages exceeds its core intent and may not perform well natively.

## Conclusion

This server performs exceptionally well during standard API operations, such as handling JSON deserialization and database interactions. It is well-suited for safely offloading lengthy requests (e.g., jobs requiring multi-second compute time) to non-blocking worker threads. However, under high concurrency stress for sustained long-running operations, the server may become overwhelmed and crash. The principal advantage of this architecture is that independent parsing routines ensure lengthy jobs do not deadlock the primary thread from receiving basic incoming requests.

## Roadmap & Future Enhancements

- Introduce advanced regression testing and refine error handling/exceptions to make the server more robust.
- Refactor the central `ThreadPool` class, potentially transitioning towards a priority queue system to rank and prioritize back-end jobs.
- Validate server performance in realistic scenarios by combining it with active database operations.
- Expand regex pattern-matching support for URL architectures, prioritizing dynamic endpoint parsing capabilities.
- Improve the object encapsulation across the `RESTserver` class to hide socket pair intricacies, data extraction from request bodies, and HTTP packet parsing, providing a cleaner API.

## Acknowledgements
- **Cesanta Mongoose** - The core networking heartbeat of this project: [Repository Reference](https://github.com/cesanta/mongoose)
- **JSON for Modern C++** by Nlohmann - Fast, memory-optimized JSON library for C++: [Repository Reference](https://github.com/nlohmann/json)
- **John's Blog (Thread Pool in C)** - Crucial technical insight for implementing the thread pool architecture: [Blog Reference](https://nachtimwald.com/2019/04/12/thread-pool-in-c/)
