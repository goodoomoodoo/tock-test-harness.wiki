# Welcome to the tock-test-harness wiki!

This is the main repo for the [Tock Os](https://www.tockos.org/) hardware continuous integration project.
This is a project for Ryan Kastner's CSE 145/237D course in the Spring Quarter of 2021.

## Overview
Tock is an embedded operating system that supports many embedded [boards](https://github.com/tock/tock/tree/master/boards) and provides an abstraction layer for many of their features and capabilities. Up until our project, developers have had to manually test the OS on each of their respective boards and provide feedback in forums and Github issue threads. Our goal is to speed up and automate this process, allowing for a true CI experience. After every pushed commit or successfully accepted pull request into the main tock repository, our system automatically runs a set of tests on actual hardware and then reports back the outcome of these tests to the Github "[Actions](https://github.com/tock/tock/actions)" tab.

## This Repo
This repository acts as a place to store the high-level "master" code that runs on a raspberry pi connected to each piece of embedded hardware. In the main project [README](https://github.com/goodoomoodoo/tock-test-harness#readme) you will find instructions on how to set up your very own hardware harness and connect it to the main Tock repository.

## The Team
- [Arvin Lin](https://github.com/goodoomoodoo)
- [Jefferson Chien](https://github.com/jkchien)
- [Jack Sheridan](https://github.com/Jacolack)
