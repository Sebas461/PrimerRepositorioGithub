cmake_minimum_required(VERSION 4.1)
project(PrimerProyectoGithub)

set(CMAKE_CXX_STANDARD 20)

add_executable(PrimerProyectoGithub main.cpp
        funciones.cpp
        funciones.h
        CLASS/Persona.cpp
        CLASS/Persona.h
        funciones.h)
