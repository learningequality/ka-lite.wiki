I use Mac OS X. 
Process:         Python [750]
Path:            /System/Library/Frameworks/Python.framework/Versions/2.7/Resources/Python.app/Contents/MacOS/Python
Identifier:      Python
Version:         2.7.5 (2.7.5)
Code Type:       X86-64 (Native)
Parent Process:  ??? [1]
Responsible:     Terminal [367]
User ID:         501

Date/Time:       2014-08-26 19:20:42.296 +0100
OS Version:      Mac OS X 10.9.4 (13E28)
Report Version:  11
Anonymous UUID:  8E17F2AA-283F-D621-DF53-3BBF4584750D


Crashed Thread:  21

Exception Type:  EXC_BAD_ACCESS (SIGSEGV)
Exception Codes: KERN_INVALID_ADDRESS at 0x0000000000000110

VM Regions Near 0x110:
--> 
    __TEXT                 0000000108831000-0000000108832000 [    4K] r-x/rwx SM=COW  /System/Library/Frameworks/Python.framework/Versions/2.7/Resources/Python.app/Contents/MacOS/Python

Application Specific Information:
crashed on child side of fork pre-exec

Thread 0:: Dispatch queue: com.apple.main-thread
0   libsystem_kernel.dylib        	0x00007fff8f2479aa __select + 10
1   time.so                       	0x0000000108b28dd4 0x108b28000 + 3540
2   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
3   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
4   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
5   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
6   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
7   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
8   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
9   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
10  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
11  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
12  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
13  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
19  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
20  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
21  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
22  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
23  org.python.python             	0x000000010885e796 0x108837000 + 161686
24  org.python.python             	0x0000000108840f72 PyObject_Call + 101
25  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
26  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
27  org.python.python             	0x000000010885e796 0x108837000 + 161686
28  org.python.python             	0x0000000108840f72 PyObject_Call + 101
29  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
30  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
31  org.python.python             	0x000000010885e796 0x108837000 + 161686
32  org.python.python             	0x0000000108840f72 PyObject_Call + 101
33  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
34  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
35  org.python.python             	0x000000010885e796 0x108837000 + 161686
36  org.python.python             	0x0000000108840f72 PyObject_Call + 101
37  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
38  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
39  org.python.python             	0x000000010885e796 0x108837000 + 161686
40  org.python.python             	0x0000000108840f72 PyObject_Call + 101
41  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
42  org.python.python             	0x00000001088bd864 0x108837000 + 551012
43  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
44  org.python.python             	0x00000001088bd864 0x108837000 + 551012
45  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
46  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
47  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
48  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
49  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
50  org.python.python             	0x00000001088b6a24 PyEval_EvalCode + 54
51  org.python.python             	0x00000001088d5c2c 0x108837000 + 650284
52  org.python.python             	0x00000001088d5cd3 PyRun_FileExFlags + 137
53  org.python.python             	0x00000001088d5821 PyRun_SimpleFileExFlags + 718
54  org.python.python             	0x00000001088e6363 Py_Main + 2995
55  libdyld.dylib                 	0x00007fff86f765fd start + 1

Thread 1:
0   libsystem_kernel.dylib        	0x00007fff8f2479aa __select + 10
1   time.so                       	0x0000000108b28dd4 0x108b28000 + 3540
2   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
3   org.python.python             	0x00000001088bd864 0x108837000 + 551012
4   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
5   org.python.python             	0x00000001088bd864 0x108837000 + 551012
6   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
7   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
8   org.python.python             	0x000000010885e796 0x108837000 + 161686
9   org.python.python             	0x0000000108840f72 PyObject_Call + 101
10  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
11  org.python.python             	0x0000000108840f72 PyObject_Call + 101
12  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
13  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
14  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
15  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
16  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 2:
0   libsystem_kernel.dylib        	0x00007fff8f2479aa __select + 10
1   _socket.so                    	0x0000000108d95def 0x108d91000 + 19951
2   _socket.so                    	0x0000000108d9462f 0x108d91000 + 13871
3   org.python.python             	0x00000001088ba1ef PyEval_EvalFrameEx + 12338
4   org.python.python             	0x00000001088bd864 0x108837000 + 551012
5   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
6   org.python.python             	0x00000001088bd864 0x108837000 + 551012
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088bd864 0x108837000 + 551012
9   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
10  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
11  org.python.python             	0x000000010885e796 0x108837000 + 161686
12  org.python.python             	0x0000000108840f72 PyObject_Call + 101
13  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
14  org.python.python             	0x00000001088bd864 0x108837000 + 551012
15  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
16  org.python.python             	0x00000001088bd864 0x108837000 + 551012
17  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
18  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
19  org.python.python             	0x000000010885e796 0x108837000 + 161686
20  org.python.python             	0x0000000108840f72 PyObject_Call + 101
21  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
22  org.python.python             	0x0000000108840f72 PyObject_Call + 101
23  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
24  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
25  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
26  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
27  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 3:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 4:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 5:
0   libsystem_kernel.dylib        	0x00007fff8f2479aa __select + 10
1   _socket.so                    	0x0000000108d95def 0x108d91000 + 19951
2   _socket.so                    	0x0000000108d96149 0x108d91000 + 20809
3   _socket.so                    	0x0000000108d94e32 0x108d91000 + 15922
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088bd864 0x108837000 + 551012
6   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
7   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
8   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
9   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
10  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
11  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088bd864 0x108837000 + 551012
16  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
17  org.python.python             	0x00000001088bd864 0x108837000 + 551012
18  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
19  org.python.python             	0x00000001088bd864 0x108837000 + 551012
20  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
21  org.python.python             	0x00000001088bd864 0x108837000 + 551012
22  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
23  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
24  org.python.python             	0x000000010885e796 0x108837000 + 161686
25  org.python.python             	0x0000000108840f72 PyObject_Call + 101
26  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
27  org.python.python             	0x0000000108840f72 PyObject_Call + 101
28  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
29  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
30  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
31  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
32  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 6:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 7:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 8:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 9:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 10:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 11:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 12:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 13:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 14:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 15:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 16:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 17:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 18:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 19:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 20:
0   libsystem_kernel.dylib        	0x00007fff8f247716 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff8b694c3b _pthread_cond_wait + 727
2   org.python.python             	0x00000001088e45cc PyThread_acquire_lock + 104
3   org.python.python             	0x00000001088e7b46 0x108837000 + 723782
4   org.python.python             	0x00000001088b914d PyEval_EvalFrameEx + 8080
5   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
6   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
7   org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
8   org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
9   org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
10  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
11  org.python.python             	0x00000001088bd864 0x108837000 + 551012
12  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
13  org.python.python             	0x00000001088bd864 0x108837000 + 551012
14  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
15  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
16  org.python.python             	0x000000010885e796 0x108837000 + 161686
17  org.python.python             	0x0000000108840f72 PyObject_Call + 101
18  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
19  org.python.python             	0x0000000108840f72 PyObject_Call + 101
20  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
21  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
22  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
23  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
24  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 21 Crashed:
0   libdispatch.dylib             	0x00007fff86542fac _dispatch_async_f_slow + 87
1   com.apple.CoreFoundation      	0x00007fff8487fca9 __CFXNotificationCenterSetupConnection + 313
2   com.apple.CoreFoundation      	0x00007fff8487f9b7 __CFXNotificationCenterCreate + 343
3   com.apple.CoreFoundation      	0x00007fff8487f84a __CFNotificationCenterGetDistributedCenter_block_invoke + 26
4   libdispatch.dylib             	0x00007fff8654028d _dispatch_client_callout + 8
5   libdispatch.dylib             	0x00007fff865401fc dispatch_once_f + 79
6   com.apple.CoreFoundation      	0x00007fff848afd63 CFNotificationCenterGetDistributedCenter + 83
7   com.apple.CoreFoundation      	0x00007fff848afca7 __71+[CFPrefsSource withSourceForIdentifier:user:byHost:container:perform:]_block_invoke + 23
8   libdispatch.dylib             	0x00007fff8654028d _dispatch_client_callout + 8
9   libdispatch.dylib             	0x00007fff865401fc dispatch_once_f + 79
10  com.apple.CoreFoundation      	0x00007fff848afaea +[CFPrefsSource withSourceForIdentifier:user:byHost:container:perform:] + 474
11  com.apple.CoreFoundation      	0x00007fff848af8fb -[CFPrefsSearchListSource addSourceForIdentifier:user:byHost:] + 123
12  com.apple.CoreFoundation      	0x00007fff848aaa03 +[CFPrefsSearchListSource withSearchListForIdentifier:perform:] + 323
13  com.apple.CoreFoundation      	0x00007fff848aa878 CFPreferencesCopyAppValue + 168
14  com.apple.SystemConfiguration 	0x00007fff864c676e SCDynamicStoreCopyProxiesWithOptions + 153
15  com.apple.SystemConfiguration 	0x00007fff864c66c0 SCDynamicStoreCopyProxies + 27
16  _scproxy.so                   	0x0000000108db1ab8 0x108db1000 + 2744
17  org.python.python             	0x00000001088ba1ef PyEval_EvalFrameEx + 12338
18  org.python.python             	0x00000001088bd864 0x108837000 + 551012
19  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
20  org.python.python             	0x00000001088bd864 0x108837000 + 551012
21  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
22  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
23  org.python.python             	0x000000010885e796 0x108837000 + 161686
24  org.python.python             	0x0000000108840f72 PyObject_Call + 101
25  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
26  org.python.python             	0x0000000108840f72 PyObject_Call + 101
27  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
28  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
29  org.python.python             	0x000000010885e796 0x108837000 + 161686
30  org.python.python             	0x0000000108840f72 PyObject_Call + 101
31  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
32  org.python.python             	0x0000000108840f72 PyObject_Call + 101
33  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
34  org.python.python             	0x0000000108849c59 PyInstance_New + 123
35  org.python.python             	0x0000000108840f72 PyObject_Call + 101
36  org.python.python             	0x00000001088badf5 PyEval_EvalFrameEx + 15416
37  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
38  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
39  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
40  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
41  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
42  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
43  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
44  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
45  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
46  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
47  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
48  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
49  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
50  org.python.python             	0x000000010885e796 0x108837000 + 161686
51  org.python.python             	0x0000000108840f72 PyObject_Call + 101
52  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
53  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
54  org.python.python             	0x000000010885e796 0x108837000 + 161686
55  org.python.python             	0x0000000108840f72 PyObject_Call + 101
56  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
57  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
58  org.python.python             	0x000000010885e796 0x108837000 + 161686
59  org.python.python             	0x0000000108840f72 PyObject_Call + 101
60  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
61  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
62  org.python.python             	0x000000010885e796 0x108837000 + 161686
63  org.python.python             	0x0000000108840f72 PyObject_Call + 101
64  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
65  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
66  org.python.python             	0x000000010885e796 0x108837000 + 161686
67  org.python.python             	0x0000000108840f72 PyObject_Call + 101
68  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
69  org.python.python             	0x00000001088bd864 0x108837000 + 551012
70  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
71  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
72  org.python.python             	0x00000001088bd8c8 0x108837000 + 551112
73  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
74  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
75  org.python.python             	0x000000010885e796 0x108837000 + 161686
76  org.python.python             	0x0000000108840f72 PyObject_Call + 101
77  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
78  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
79  org.python.python             	0x000000010885e796 0x108837000 + 161686
80  org.python.python             	0x0000000108840f72 PyObject_Call + 101
81  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
82  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
83  org.python.python             	0x000000010885e796 0x108837000 + 161686
84  org.python.python             	0x0000000108840f72 PyObject_Call + 101
85  org.python.python             	0x00000001088bb395 PyEval_EvalFrameEx + 16856
86  org.python.python             	0x00000001088bd864 0x108837000 + 551012
87  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
88  org.python.python             	0x00000001088bd864 0x108837000 + 551012
89  org.python.python             	0x00000001088ba4d4 PyEval_EvalFrameEx + 13079
90  org.python.python             	0x00000001088b7093 PyEval_EvalCodeEx + 1641
91  org.python.python             	0x000000010885e796 0x108837000 + 161686
92  org.python.python             	0x0000000108840f72 PyObject_Call + 101
93  org.python.python             	0x000000010884b9a7 0x108837000 + 84391
94  org.python.python             	0x0000000108840f72 PyObject_Call + 101
95  org.python.python             	0x00000001088bd01f PyEval_CallObjectWithKeywords + 93
96  org.python.python             	0x00000001088e7fa5 0x108837000 + 724901
97  libsystem_pthread.dylib       	0x00007fff8b692899 _pthread_body + 138
98  libsystem_pthread.dylib       	0x00007fff8b69272a _pthread_start + 137
99  libsystem_pthread.dylib       	0x00007fff8b696fc9 thread_start + 13

Thread 21 crashed with X86 Thread State (64-bit):
  rax: 0x0000000000000100  rbx: 0x00007fff7463c6c0  rcx: 0x0000000000000000  rdx: 0x000000010a400000
  rdi: 0x0000000000000008  rsi: 0x000000010a4010c0  rbp: 0x0000000112c6d890  rsp: 0x0000000112c6d870
   r8: 0x0000000000000001   r9: 0x000000010a400000  r10: 0x000000010a4010c0  r11: 0x0000000000000000
  r12: 0x00007fcc673aa9f0  r13: 0x00000000000000a9  r14: 0x00007fcc67494ea0  r15: 0x00007fff85e671a4
  rip: 0x00007fff86542fac  rfl: 0x0000000000010206  cr2: 0x0000000000000110
  
Logical CPU:     2
Error Code:      0x00000006
Trap Number:     14


Binary Images:
       0x108831000 -        0x108831fff  org.python.python (2.7.5 - 2.7.5) <6408A335-53CA-3F47-9122-CE9278A9A269> /System/Library/Frameworks/Python.framework/Versions/2.7/Resources/Python.app/Contents/MacOS/Python
       0x108837000 -        0x108921fff  org.python.python (2.7.5 - 2.7.5) <8DD65C8B-686D-3BF1-8682-70F02D28D200> /System/Library/Frameworks/Python.framework/Versions/2.7/Python
       0x108b28000 -        0x108b29fff  time.so (76.100.1) <3F39C81C-ED55-3D6B-8EB6-BB639C229500> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/time.so
       0x108b30000 -        0x108b31fff  cStringIO.so (76.100.1) <C8F05A92-12AD-3E93-86B3-E6920979CAD8> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/cStringIO.so
       0x108b36000 -        0x108b38fff  _collections.so (76.100.1) <37AE71A4-75D6-3FAD-80B3-D9AAB3345CDF> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_collections.so
       0x108b3e000 -        0x108b41fff  operator.so (76.100.1) <682B1D94-E453-32DC-A90B-8A562B8EE727> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/operator.so
       0x108b87000 -        0x108b8bfff  itertools.so (76.100.1) <B7032D75-A18E-3F87-8041-CE6C1017229E> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/itertools.so
       0x108b94000 -        0x108b95fff  _heapq.so (76.100.1) <734C85F3-F3FB-39E6-A654-84107FFE31AD> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_heapq.so
       0x108c1a000 -        0x108c1dfff  strop.so (76.100.1) <7DF9F1F3-B787-3012-9777-96764E72F686> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/strop.so
       0x108c23000 -        0x108c24fff  _functools.so (76.100.1) <90D6FCF9-9CDB-346C-AC33-6A9B432DF895> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_functools.so
       0x108c28000 -        0x108c29fff  _locale.so (76.100.1) <FBD74B95-5CB4-3FA8-9678-4F6B701B901A> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_locale.so
       0x108c2d000 -        0x108c30fff  _struct.so (76.100.1) <E4BF5D63-9938-3986-B261-884A5C2023A8> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_struct.so
       0x108d76000 -        0x108d7ffff  datetime.so (76.100.1) <B14EFA6A-31B0-3915-847B-F78F46785BD2> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/datetime.so
       0x108d88000 -        0x108d8bff7  math.so (76.100.1) <415E6D75-85F7-3D95-9905-040F841DC01C> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/math.so
       0x108d91000 -        0x108d98ff7  _socket.so (76.100.1) <439F9117-39A7-37EF-9F90-6C3342140678> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_socket.so
       0x108da2000 -        0x108da5fff  _ssl.so (76.100.1) <F6FD3BA9-1490-3DD7-8C59-EB36BF3260CC> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_ssl.so
       0x108dab000 -        0x108dadfff  binascii.so (76.100.1) <560031E9-727A-3F6F-AC30-B72EEA00C3B8> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/binascii.so
       0x108db1000 -        0x108db1fff  _scproxy.so (76.100.1) <A76D4D04-F559-343D-B59A-8C328EEF7777> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_scproxy.so
       0x108e36000 -        0x108e38fff  select.so (76.100.1) <8B001640-1E39-3F72-898C-5797C098A396> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/select.so
       0x108e3e000 -        0x108e3ffff  fcntl.so (76.100.1) <EE68AD7B-70F3-37BE-80E5-A4F7B8B5AC19> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/fcntl.so
       0x108e83000 -        0x108e84fff  _hashlib.so (76.100.1) <C369E214-A7AA-3061-AD28-DC399B47B184> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_hashlib.so
       0x108e89000 -        0x108e8aff7  _random.so (76.100.1) <048C802F-BAD7-3357-9995-FEE5A97721F7> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_random.so
       0x108f4e000 -        0x108f59fff  cPickle.so (76.100.1) <FB2313DC-B482-3E16-9313-1A0270B2E81D> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/cPickle.so
       0x108f5f000 -        0x108f6dfff  _io.so (76.100.1) <E0EF2165-BC62-309F-9876-96A839B1C971> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_io.so
       0x108f7c000 -        0x108f80fff  _json.so (76.100.1) <D58E0FF9-7360-3438-8FBD-35118F7C35C3> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_json.so
       0x108f85000 -        0x108f87fff  zlib.so (76.100.1) <6B7CEF04-018D-3A52-BC95-113563BBBD8E> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/zlib.so
       0x10900d000 -        0x1090b1fff  unicodedata.so (76.100.1) <D112F805-A274-3185-A7FD-55BD4C2F6E7D> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/unicodedata.so
       0x109137000 -        0x10913bfff  array.so (76.100.1) <68E3E29C-5A8D-3F9A-B80F-A44D01FDD394> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/array.so
       0x1091c1000 -        0x1091c6fff  pyexpat.so (76.100.1) <66ED23A5-037F-3548-8BF7-CFBB74B16EFC> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/pyexpat.so
       0x1091cd000 -        0x1091cdfff  _bisect.so (76.100.1) <67DC3384-7DE8-3FC7-AE20-83F0681FE91C> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_bisect.so
       0x109311000 -        0x109312fff  termios.so (76.100.1) <D54E84B0-6955-3CF1-9481-55AA9C5CCA86> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/termios.so
       0x109317000 -        0x109325fff  _ctypes.so (76.100.1) <2A5F8774-9014-3699-9C31-341EAE629476> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_ctypes.so
       0x109371000 -        0x109379fff  _sqlite3.so (76.100.1) <0B7A32AB-AA36-312A-AD83-64892BC8E22B> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_sqlite3.so
       0x109643000 -        0x109643fff  grp.so (76.100.1) <7C18976E-277A-34A1-9EF3-EED86075364D> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/grp.so
       0x109647000 -        0x109649fff  _multiprocessing.so (76.100.1) <030C3EF5-C498-38B6-8FF8-CDBB3AD6245C> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_multiprocessing.so
       0x10964e000 -        0x109650fff  _csv.so (76.100.1) <4FE8CA07-AE6F-3B7C-A1F3-5C3E360DEA48> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/_csv.so
       0x109f78000 -        0x109f7afff  mmap.so (76.100.1) <BFE55FD4-6A20-37A7-A392-7BED3A830AF1> /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/lib-dynload/mmap.so
    0x7fff6e4a8000 -     0x7fff6e4db817  dyld (239.4) <042C4CED-6FB2-3B1C-948B-CAF2EE3B9F7A> /usr/lib/dyld
    0x7fff843b3000 -     0x7fff843b4fff  libunc.dylib (28) <62682455-1862-36FE-8A04-7A6B91256438> /usr/lib/system/libunc.dylib
    0x7fff8446f000 -     0x7fff84470fff  libffi.dylib (18.1) <FEB76C94-97BA-39BC-B713-D086B9757BA5> /usr/lib/libffi.dylib
    0x7fff84870000 -     0x7fff84a55fff  com.apple.CoreFoundation (6.9 - 855.17) <729BD6DA-1F63-3E72-A148-26F21EBF52BB> /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
    0x7fff85e5e000 -     0x7fff85e82fff  libxpc.dylib (300.90.2) <AB40CD57-F454-3FD4-B415-63B3C0D5C624> /usr/lib/system/libxpc.dylib
    0x7fff864c1000 -     0x7fff86524ffb  com.apple.SystemConfiguration (1.13.1 - 1.13.1) <2C8E1A73-5AD6-3A7D-8ED8-D6755555A993> /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
    0x7fff8653f000 -     0x7fff86559fff  libdispatch.dylib (339.92.1) <C4E4A18D-3C3B-3C9C-8709-A4270D998DE7> /usr/lib/system/libdispatch.dylib
    0x7fff86b6e000 -     0x7fff86b73ff7  libunwind.dylib (35.3) <78DCC358-2FC1-302E-B395-0155B47CB547> /usr/lib/system/libunwind.dylib
    0x7fff86d32000 -     0x7fff86d39ffb  libcopyfile.dylib (103.92.1) <CF29DFF6-0589-3590-834C-82E2316612E8> /usr/lib/system/libcopyfile.dylib
    0x7fff86f73000 -     0x7fff86f76ff7  libdyld.dylib (239.4) <A1273A02-4928-3BAC-A846-6C069DC1A0A6> /usr/lib/system/libdyld.dylib
    0x7fff87140000 -     0x7fff872edf27  libobjc.A.dylib (551.1) <AD7FD984-271E-30F4-A361-6B20319EC73B> /usr/lib/libobjc.A.dylib
    0x7fff87a16000 -     0x7fff87a20fff  libcommonCrypto.dylib (60049) <8C4F0CA0-389C-3EDC-B155-E62DD2187E1D> /usr/lib/system/libcommonCrypto.dylib
    0x7fff8893a000 -     0x7fff88a24fff  libsqlite3.dylib (158) <00269BF9-43BE-39E0-9C85-24585B9923C8> /usr/lib/libsqlite3.dylib
    0x7fff88ccd000 -     0x7fff88cd5fff  libsystem_dnssd.dylib (522.92.1) <17B03FFD-92C5-3282-9981-EBB28B456207> /usr/lib/system/libsystem_dnssd.dylib
    0x7fff88d58000 -     0x7fff88d58ff7  libkeymgr.dylib (28) <3AA8D85D-CF00-3BD3-A5A0-E28E1A32A6D8> /usr/lib/system/libkeymgr.dylib
    0x7fff891f6000 -     0x7fff8927fff7  libsystem_c.dylib (997.90.3) <6FD3A400-4BB2-3B95-B90C-BE6E9D0D78FA> /usr/lib/system/libsystem_c.dylib
    0x7fff8ae55000 -     0x7fff8ae57ff7  libquarantine.dylib (71) <7A1A2BCB-C03D-3A25-BFA4-3E569B2D2C38> /usr/lib/system/libquarantine.dylib
    0x7fff8b270000 -     0x7fff8b274ff7  libsystem_stats.dylib (93.90.3) <337946FC-B2E1-3DFA-A8B5-30DA8D584D75> /usr/lib/system/libsystem_stats.dylib
    0x7fff8b691000 -     0x7fff8b698ff7  libsystem_pthread.dylib (53.1.4) <AB498556-B555-310E-9041-F67EC9E00E2C> /usr/lib/system/libsystem_pthread.dylib
    0x7fff8c483000 -     0x7fff8c4b7fff  libssl.0.9.8.dylib (50) <B15F967C-B002-36C2-9621-3456D8509F50> /usr/lib/libssl.0.9.8.dylib
    0x7fff8c78a000 -     0x7fff8c78ffff  libmacho.dylib (845) <1D2910DF-C036-3A82-A3FD-44FF73B5FF9B> /usr/lib/system/libmacho.dylib
    0x7fff8ccb2000 -     0x7fff8ccbbff3  libsystem_notify.dylib (121) <52571EC3-6894-37E4-946E-064B021ED44E> /usr/lib/system/libsystem_notify.dylib
    0x7fff8cdc3000 -     0x7fff8ce05ff7  libauto.dylib (185.5) <F45C36E8-B606-3886-B5B1-B6745E757CA8> /usr/lib/libauto.dylib
    0x7fff8ce06000 -     0x7fff8ce07fff  libsystem_sandbox.dylib (278.11.1) <0D0B13EA-6B7A-3AC8-BE60-B548543BEB77> /usr/lib/system/libsystem_sandbox.dylib
    0x7fff8d948000 -     0x7fff8d958fff  libbsm.0.dylib (33) <2CAC00A2-1352-302A-88FA-C567D4D69179> /usr/lib/libbsm.0.dylib
    0x7fff8dcc0000 -     0x7fff8dce9ff7  libc++abi.dylib (49.1) <21A807D3-6732-3455-B77F-743E9F916DF0> /usr/lib/libc++abi.dylib
    0x7fff8e1fa000 -     0x7fff8e201ff8  liblaunch.dylib (842.92.1) <A40A0C7B-3216-39B4-8AE0-B5D3BAF1DA8A> /usr/lib/system/liblaunch.dylib
    0x7fff8f232000 -     0x7fff8f24eff7  libsystem_kernel.dylib (2422.110.17) <873931CE-D1AF-3596-AADB-D2E63C9AB29F> /usr/lib/system/libsystem_kernel.dylib
    0x7fff8f311000 -     0x7fff8f313ff3  libsystem_configuration.dylib (596.15) <4998CB6A-9D54-390A-9F57-5D1AC53C135C> /usr/lib/system/libsystem_configuration.dylib
    0x7fff8fb4b000 -     0x7fff8fb72ffb  libsystem_info.dylib (449.1.3) <7D41A156-D285-3849-A2C3-C04ADE797D98> /usr/lib/system/libsystem_info.dylib
    0x7fff8fe7f000 -     0x7fff8fea6ff7  libsystem_network.dylib (241.3) <8B1E1F1D-A5CC-3BAE-8B1E-ABC84337A364> /usr/lib/system/libsystem_network.dylib
    0x7fff90015000 -     0x7fff90019ff7  libcache.dylib (62) <BDC1E65B-72A1-3DA3-A57C-B23159CAAD0B> /usr/lib/system/libcache.dylib
    0x7fff9001a000 -     0x7fff90035ff7  libsystem_malloc.dylib (23.10.1) <A695B4E4-38E9-332E-A772-29D31E3F1385> /usr/lib/system/libsystem_malloc.dylib
    0x7fff9008a000 -     0x7fff9008bfff  com.apple.TrustEvaluationAgent (2.0 - 25) <334A82F4-4AE4-3719-A511-86D0B0723E2B> /System/Library/PrivateFrameworks/TrustEvaluationAgent.framework/Versions/A/TrustEvaluationAgent
    0x7fff9031e000 -     0x7fff9034dfd2  libsystem_m.dylib (3047.16) <B7F0E2E4-2777-33FC-A787-D6430B630D54> /usr/lib/system/libsystem_m.dylib
    0x7fff9034e000 -     0x7fff9039cfff  libcorecrypto.dylib (161.1) <F3973C28-14B6-3006-BB2B-00DD7F09ABC7> /usr/lib/system/libcorecrypto.dylib
    0x7fff90426000 -     0x7fff90427ff7  libDiagnosticMessagesClient.dylib (100) <4CDB0F7B-C0AF-3424-BC39-495696F0DB1E> /usr/lib/libDiagnosticMessagesClient.dylib
    0x7fff908d1000 -     0x7fff908e2ff7  libsystem_asl.dylib (217.1.4) <655FB343-52CF-3E2F-B14D-BEBF5AAEF94D> /usr/lib/system/libsystem_asl.dylib
    0x7fff908f2000 -     0x7fff908f3ff7  libSystem.B.dylib (1197.1.1) <E6BCC031-4342-318C-A1AD-A8E9AEAE716F> /usr/lib/libSystem.B.dylib
    0x7fff90d28000 -     0x7fff90d7afff  libc++.1.dylib (120) <4F68DFC5-2077-39A8-A449-CAC5FDEE7BDE> /usr/lib/libc++.1.dylib
    0x7fff90d82000 -     0x7fff90d89fff  libcompiler_rt.dylib (35) <4CD916B2-1B17-362A-B403-EF24A1DAC141> /usr/lib/system/libcompiler_rt.dylib
    0x7fff90fc7000 -     0x7fff90fc8ff7  libsystem_blocks.dylib (63) <FB856CD1-2AEA-3907-8E9B-1E54B6827F82> /usr/lib/system/libsystem_blocks.dylib
    0x7fff90fc9000 -     0x7fff90fe1fff  libexpat.1.dylib (12) <97F4A9A7-CB3E-3BBF-9314-4997FC770E52> /usr/lib/libexpat.1.dylib
    0x7fff915d6000 -     0x7fff915e7ff7  libz.1.dylib (53) <42E0C8C6-CA38-3CA4-8619-D24ED5DD492E> /usr/lib/libz.1.dylib
    0x7fff91a0a000 -     0x7fff91a10ff7  libsystem_platform.dylib (24.90.1) <3C3D3DA8-32B9-3243-98EC-D89B9A1670B3> /usr/lib/system/libsystem_platform.dylib
    0x7fff91a1d000 -     0x7fff91afcfff  libcrypto.0.9.8.dylib (50) <B95B9DBA-39D3-3EEF-AF43-44608B28894E> /usr/lib/libcrypto.0.9.8.dylib
    0x7fff91b22000 -     0x7fff91cdaffb  libicucore.A.dylib (511.34) <616A65D6-3F20-3EAB-8CA8-273AD890261C> /usr/lib/libicucore.A.dylib
    0x7fff91cdb000 -     0x7fff91cdcffb  libremovefile.dylib (33) <3543F917-928E-3DB2-A2F4-7AB73B4970EF> /usr/lib/system/libremovefile.dylib

External Modification Summary:
  Calls made by other processes targeting this process:
    task_for_pid: 1
    thread_create: 0
    thread_set_state: 0
  Calls made by this process:
    task_for_pid: 0
    thread_create: 0
    thread_set_state: 0
  Calls made by all processes on this machine:
    task_for_pid: 1410
    thread_create: 1
    thread_set_state: 0

VM Region Summary:
ReadOnly portion of Libraries: Total=80.0M resident=28.9M(36%) swapped_out_or_unallocated=51.1M(64%)
Writable regions: Total=236.6M written=99.3M(42%) resident=111.6M(47%) swapped_out=0K(0%) unallocated=125.0M(53%)
 
REGION TYPE                      VIRTUAL
===========                      =======
Dispatch continuations             8192K
Kernel Alloc Once                     4K
MALLOC                            135.6M
MALLOC (admin)                       16K
SQLite page cache                   256K
STACK GUARD                        56.1M
Stack                              92.2M
VM_ALLOCATE                          16K
__DATA                             1940K
__LINKEDIT                         66.6M
__TEXT                             13.4M
__UNICODE                           544K
shared memory                         4K
===========                      =======
TOTAL                             374.6M

Model: MacBookPro11,1, BootROM MBP111.0138.B03, 2 processors, Intel Core i5, 2.6 GHz, 8 GB, SMC 2.16f58
Graphics: Intel Iris, Intel Iris, Built-In
Memory Module: BANK 0/DIMM0, 4 GB, DDR3, 1600 MHz, 0x802C, 0x384B54463531323634485A2D314736453120
Memory Module: BANK 1/DIMM0, 4 GB, DDR3, 1600 MHz, 0x802C, 0x384B54463531323634485A2D314736453120
AirPort: spairport_wireless_card_type_airport_extreme (0x14E4, 0x112), Broadcom BCM43xx 1.0 (6.30.223.154.65)
Bluetooth: Version 4.2.6f1 14216, 3 services, 15 devices, 1 incoming serial ports
Network Service: Thunderbolt Ethernet, Ethernet, en4
PCI Card: Apple 57762-A0, Ethernet Controller, Thunderbolt@195,0,0
Serial ATA Device: APPLE SSD SM0512F, 500.28 GB
USB Device: Internal Memory Card Reader
USB Device: BRCM20702 Hub
USB Device: Bluetooth USB Host Controller
USB Device: Apple Internal Keyboard / Trackpad
Thunderbolt Bus: MacBook Pro, Apple Inc., 17.2
Thunderbolt Device: Thunderbolt to Gigabit Ethernet Adapter, Apple Inc., 3, 5.5
