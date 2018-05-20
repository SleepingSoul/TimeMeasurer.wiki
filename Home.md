### Welcome to the **cxx_execution_time_measurer** wiki!

This is my simple utility for measuring execution time of any function or other callable object in C++ programms.
Library "_TimeMeasurer_" contains class template "_TimeMeasurer_". This class is static and you don't need to create it's instances (moreover, you simply can't do this). 
   Class TimeMeasurer should be parametrized by time unit you want to get as result of your measurement. 
There are not many options:
* nanoseconds
* microseconds
* milliseconds
* seconds
You should understand, that possibility of measuring time in nanoseconds depends on your operation system and processor, and often it cannot be measured in such units. If so, the result will be zero. If you need very high precision measurements for fast operations, that cannot be measured in milliseconds or microseconds, i would recommend you using **TickMeasurer** instead. But, unfortunately, **it works only on Windows**, because of use of **windows.h** library.

   There is 3 functions in this lib.

**TimeMeasurer <_Ratio_>::measure_exec_time(_Callable_, _args_)** used to simply measure execution time of _Callable_ object, passing in _args_. It returns _long double_ result - measured time.

**TimeMeasurer <_Ratio_>::async_measure_exec_time(_Callable_, _args_)** used to start different thread and execute _Callable_ object in it. It returns **std::future <_long double_>** object - future result of caclulated time.

And the last function, as i said earlier, works only on Windows. 

**TickMeasurer::mesure_exec_ticks(_Callable_, _args_)** used to count single system timer ticks required to execute _Callable_ object passing args in.

   Also, there is 2 classes that provide you an opportunity to measure time without passing Callable objects in it. Those classes use RAII idiom to measure its lifetime.

**TimeGuard <_Ratio_>** used to measure its lifetime. Its destructor will save a value in reference passed while initialization.

**TickGuard** is the same, but it counts _ticks_ instead of time. It requires Windows OS.

You can find examples of using it in **examples.cpp** file.