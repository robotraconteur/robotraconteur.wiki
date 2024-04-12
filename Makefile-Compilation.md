RobotRaconteurCore is intended to be used with CMake when compiling C++ projects. CMake simplifies the complex operating of building C++ projects, and the RobotRaconteurCore cmake files include targets and macros that configure the library. Makefiles can also be used to directly compile against the library, and in fact CMake will typically generate Makefiles on Linux to implement the compilation.

This page will give a quick overview of how to compile using Makefiles. Makefiles can vary widely in how they are implemented, so modifications will need to be made to match the exact design in use.

First, we define three source files for the example:

`experimental.makefile_example.robdef`

```
service experimental.makefile_example

object TestObj
    function double add_two_numbers(double a, double b)
end object
```

`makefile_example_service.cpp`

```cpp
#include <RobotRaconteur.h>
#include "experimental__makefile_example.h"
#include "experimental__makefile_example_stubskel.h"

namespace RR=RobotRaconteur;

class TestObjImpl : public virtual experimental::makefile_example::TestObj
{
    double add_two_numbers(double a, double b) override
    {
        return a+b;
    }
};

using TestObjImplPtr=RR_SHARED_PTR<TestObjImpl>;

int main(int argc, char* argv[])
{
    TestObjImplPtr testobj=RR_MAKE_SHARED<TestObjImpl>();

    std::vector<RR_SHARED_PTR<RR::ServiceFactory> > service_types;
    service_types.push_back(RR_MAKE_SHARED<experimental::makefile_example::experimental__makefile_exampleFactory>());    

    RR::ServerNodeSetup node_setup(service_types, "experimental.create2", 52394);

    RR::RobotRaconteurNode::s()->RegisterService("example_service","experimental.makefile_example",testobj);

    std::cout << "Create server started. Press enter to quit" << std::endl;

    getchar();

    return 0;
}
```

`makefile_example_client.cpp`

```cpp
#include <RobotRaconteur.h>
#include "experimental__makefile_example.h"
#include "experimental__makefile_example_stubskel.h"

namespace RR=RobotRaconteur;

int main(int argc, char* argv[])
{
    std::vector<RR_SHARED_PTR<RR::ServiceFactory> > service_types;
    service_types.push_back(RR_MAKE_SHARED<experimental::makefile_example::experimental__makefile_exampleFactory>());    

    RR::ClientNodeSetup node_setup(service_types);

    RR_SHARED_PTR<experimental::makefile_example::TestObj> testobj=
        RR::rr_cast<experimental::makefile_example::TestObj>(RR::RobotRaconteurNode::s()->
            ConnectService("rr+tcp://localhost:52394/?service=example_service"));

    std::cout << "Calling function" << std::endl;
    double result=testobj->add_two_numbers(5.0, 6.0);
    std::cout << "Result: " << result << std::endl;
    return 0;
}
```

These three files implement a custom service type (robdef) and example client/service. The `CMakeLists.txt` file for this example would be:

```cmake
cmake_minimum_required(VERSION 3.15)
project(makefile_example)

find_package(RobotRaconteur REQUIRED)

include_directories(${RobotRaconteur_INCLUDE_DIR} ${CMAKE_CURRENT_BINARY_DIR})

ROBOTRACONTEUR_GENERATE_THUNK(RR_THUNK_SRCS RR_THUNK_HDRS 
	experimental.makefile_example.robdef
	MASTER_HEADER
	)

add_executable(makefile_example_service makefile_example_service.cpp ${RR_THUNK_SRCS})
target_link_libraries(makefile_example_service RobotRaconteurCore )

add_executable(makefile_example_client makefile_example_client.cpp ${RR_THUNK_SRCS})
target_link_libraries(makefile_example_client RobotRaconteurCore )
```
An equivalent `Makefile` would be:

```makefile
all: makefile_example_service makefile_example_client

RR_THUNK_GENERATED=experimental__makefile_example.h experimental__makefile_example_stubskel.h \
	experimental__makefile_example_stubskel.cpp

RR_DEFINES=-DROBOTRACONTEUR_NO_CXX11 -DROBOTRACONTEUR_USE_OPENSSL

$(RR_THUNK_GENERATED): 
	RobotRaconteurGen --thunksource --lang=cpp --output-dir=. experimental.makefile_example.robdef

RR_LIBS=-lRobotRaconteurCore -lboost_system -lboost_thread -lboost_chrono -lboost_date_time -lboost_regex \
		-lboost_filesystem -lboost_program_options -lboost_random -lcrypto -lssl

makefile_example_service: $(RR_THUNK_GENERATED)
	g++ -std=c++11 -I/usr/local/include -I. $(RR_DEFINES) -o makefile_example_service \
	makefile_example_service.cpp experimental__makefile_example_stubskel.cpp $(RR_LIBS)

makefile_example_client: $(RR_THUNK_GENERATED)
	g++ -std=c++11 -I/usr/local/include -I. $(RR_DEFINES) -o makefile_example_client \
	makefile_example_client.cpp experimental__makefile_example_stubskel.cpp $(RR_LIBS)

```

Not the `$(RR_THUNK_GENERATED)` target that calls `RobotRaconteurGen`. This is implemented using the `ROBOTRACONTEUR_GENERATE_THUNK` macro in CMake, but here we call it directly using a makefile target. The file `makefile_example_stubskel.cpp` is automatically generated and used by the compilation steps.

The rest of the Makefile is fairly typical. The `RR_LIBS` variable contains the necessary libraries for RobotRaconteurCore. When using the Ubuntu packages, all required files are installed into system locations so no special include search paths are required. If other paths are required, they will need to be added to the Makefile build steps.

