
#Step 1: Getting Started with CMake

#Exercise 1 - Building an Executable
#cmake_minimum_required(VERSION 3.31)
#project(MyProgram)
#
#add_executable(${PROJECT_NAME})
#
#target_sources(${PROJECT_NAME}
#    PRIVATE
#    main.cpp
#)

#Exercise 2 - Building a Library
#cmake_minimum_required(VERSION 3.31)
#project(MyProgramWithLibrary)
#
#add_executable(${PROJECT_NAME})
#
#target_sources(${PROJECT_NAME}
#        PRIVATE
#            library_include.cpp
#            main.cpp
#        PUBLIC
#            FILE_SET HEADERS
#            #TYPE HEADERS
#            BASE_DIRS
#                include
#            FILES
#                include/library_include.h
#
#)

#Exercise 3 - Linking Together Libraries and Executables
