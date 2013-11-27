###Note:This page was created before DSFML worked correctly when built with in 64bits on Linux. The following is no longer accurate for the current version of DSFML.

Because D does not currently work with C's 64 bit ABI( see: http://d.puremagic.com/issues/show_bug.cgi?id=5570), this very short tutorial helps to show how one would force a 32 bit build for both SFML and CSFML on Linux.

To build SFML, follow this [tutorial](http://www.sfml-dev.org/tutorials/2.0/compile-with-cmake.php) with the one difference shown below.

![CMake Image](http://i.imgur.com/8e3wCic.png)

Before you click the "Configure" button, select the Advanced check box to display the advanced configuration settings. For the setting CMAKE_CXX_FLAGS, add the compiler switch "-m32" as seen in the picture above. This will force GCC to compile SFML as a 32 bit static library. After you added this in, Configure/Generate like normal and you are ready to build.

When compiling CSFML, add the same switch to the same setting and you now have a 32 bit version of CSFML to use with DSFML!
