1. Don't make any assumption about the platform or compiler!<br>
   CMake takes care that it works on all compilers and platforms.<br>
   Compiler and platform test results are cached in CMakeCache.txt<br>

2. Don't modify global compile/link flags.

3. Don't assume that this project root is the build root.

4. Don't make any global changes!

5. Always add Poco namespace alias for libraries.<br>
   Like: `add_library(Poco::Foundation ALIAS foundation)`

6. Don't pass **STATIC**/**SHARED** on `add_library()`, unless they cannot be built otherwise!<br>
   Leave the control of `BUILD_SHARED_LIBS` to the clients

7. Link against namespaced targets.<br>
   Like: `target_link_libraries(crypto Poco::Foundation OpenSSL::Crypto)`

8. Specify the dependencies are **PRIVATE** or **PUBLIC**.<br>
   * **PRIVATE** Only used for this target<br>
   * **PUBLIC**  Used for this target and all targets that link against it. <br>
                 This will also export into the `xxxConfig.cmake` for `find_package()`.<br>
   * **INTERFACE** Only used for targets that link against this library.<br>
<pre>target_&lt;usage_requirement&gt;(&lt;target&gt;
   &lt;PRIVATE|PUBLIC|INTERFACE] &lt;lib&gt; ...
   [&lt;PRIVATE|PUBLIC|INTERFACE] &lt;lib&gt; ...]
   ...
)</pre><br>

9. Don't use `link_libraries()` command.<br>
    Use: `target_link_libraries()`
    
10. Don't use `link_directories()` command.<br>
    Use: `target_link_libraries()`

11. Don't use `include_directories()` command.<br>
    Use: `target_include_directories()`
    
12. Don't use `add_definitons()` command.<br>
    Use: `target_compile_definitons()`
    
13. Don't use `add_compile_options()` command.<br> 
    Use: `target_compile_options()`

14. Don't add definitons or options to `CMAKE_<LANG>_FLAGS`.<br>
    Use: `target_compile_definitons()`

15. Wrap compiler specific options in an appropriate condition.<br>
    Like:<br>
<pre>if(CMAKE_COMPILER_IS_GNUCXX)
   target_compile_options(foo
        PUBLIC -fno-elide-constructors
   )
endif()</pre>

16. Don't add or pass `-std=c++11` or `-std=c++yy` to `CMAKE_<LANG>_FLAGS` or `target_compile_options()`.<br>
    Use: `target_compile_features()`

17. No need to call `add_dependencies()`.

18. Don't use `file(GLOB ..)` in configure mode. (List all sources explicitly!)<br>
    Like:<br>
<pre>file(GLOB sources "*.cpp")
add_library(mylib ${sources})
</pre>
    
19. Avoid custom variables, variables are fragile. Use targets and properties!<br>
    If it is not possilbe to avoid, add `POCO_` as prefix!

20. Modern cmake is about targets and properties!<br>
    Here an overview howto use:<br><br>
    **Constructors for targets**:<br>
        <p>`add_executable()`<br>
        `add_library()`<br></p>
    **Target member variables**:<br>
        <p>_See properties on targets in cmake documentation._<br></p>
    **Target member functions**:<br>
        <p>`get_target_property()`<br>
        `set_target_properties()`<br>
        `get_property(TARGET)`<br>
        `set_property(TARGET)`<br>
        `target_compile_definitions()`<br>
        `target_compile_features()`<br>
        `target_compile_options()`<br>
        `target_include_directories()`<br>
        `target_link_libraries()`<br>
        `target_sources()`<br></p>

        

This best practices are from Daniel Pfeifer. He has a good experience about cmake.<br>
It is recommended to look at his presentation: C++Now 2017: Daniel Pfeifer “Effective CMake"<br> 

Link:<br>
* [C++Now 2017: Daniel Pfeifer “Effective CMake"](https://youtu.be/bsXLMQ6WgIk) 
* [CMake Presentation slides from C++Now 2017](https://github.com/boostcon/cppnow_presentations_2017/blob/master/05-19-2017_friday/effective_cmake__daniel_pfeifer__cppnow_05-19-2017.pdf)
* [CMake Presentation slides from the C++ user group meeting Munich on 21 May 2015](http://purplekarrot.net/blog/cmake-introduction-and-best-practices.html)
    
