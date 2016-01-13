Welcome to the generator-ractive-foundation (g-r-f) wiki!

# Plan / Roadmap

The aim of g-r-f is to be able to create new projects that use [ractive-foundation](https://github.com/ractive-foundation/ractive-foundation/) in a simple and easy fashion. It uses [Yeoman](http://yeoman.io/) to do much of the hard work but is still is in the early phase of development. Once a new project is created gulp is used for development building, starting the server, testing etc.

## Project types

Two types of projects are envisioned:

1. Sites - creating websites based on ractive and foundation.
2. Libraries - Creating ractive component and plugin libraries that can be used by other sites (TODO).

## TODO

* Currently require usage has been removed but should be readded.
* Cordova helpers should be able to be added dynamically (eg question or command line option)
* Some work needs to be added to the start page to help people get started with development
* Creating the dist gulp task so that library projects auto just work
* Add helpers for RactiveJS plugins (eg transitions, decorators, events)
* Components currently are not being passed as templates as well as might be expected.