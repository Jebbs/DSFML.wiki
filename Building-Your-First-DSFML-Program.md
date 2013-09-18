In this tutorial, I'm going to go through the steps needed in order to compile a program that uses DSFML. I'm going to assume a couple of things in this tutorial, namely that you will be using DMD as your compiler and that you are not using an IDE.

Before we begin, you're going to need a couple of things. The first is the DMD compiler. If you don't have it, you can get it [here.](http://dlang.org/download.html) The second thing you'll need is a compiler that works with CMake. I will use GCC.

Step 1 - Downloading everything you need:

There are two parts that make up DSFML as a whole, and I will do my best to clarify which one I am talking about as we go through this tutorial. There is the C/C++ portion of the binding, which I will refer to as DSFML-C, and there is also the D portion of the binding that allows us to use the C portion within D code. I generally refer to the latter portion of the binding simply as DSFML. We will use DSFML-C to build shared libraries with the SFML code, and we will use the D portion of DSFML to build static D libraries.

*more to come!*