# Introduction

We recognize that people frequently want to see a demo of the system, and we have taken steps to make this process easier. This page contains some instructions and ideas of how to demo the system. Note that currently the information here is geared toward demos that **do not** involve hardware. Instructions for demos with hardware will be added as the need arises.

# Getting Set Up

Obviously, running a demo requires that you have the current code up and running on your machine. See the [instructions](https://github.com/djpetti/grobot/wiki/Getting-Started#developing-the-web-code) for how to do this.

## Dockerized Demos

One difference between running the code for a demo and running it for development is that for the former, you needn't actually *change* the code. This means that you can cheat and run the demo within a Docker container instead of directly on your computer. This is advantageous, because you don't have to bother setting up the full development environment. Note, though, that if you already have the development environment set up properly, Docker is probably not worth your time.

The procedure for using Docker is relatively simple. First, if you have not installed Docker already, make sure you do that. [This guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) is a helpful resource on that front.

Once Docker is installed, check the Grobot repository, and make sure that you are on the **devel** branch. You should see a script in the root directory called ```run_in_container.sh```. You can simply run this script as you would ```deploy.py```, passing all the same arguments.

```~$ ./run_in_container.sh```

If all goes well, you should soon see messages about the server running, and be able to connect to it in your browser by pointing it to [http://127.0.0.1:8080/](http://127.0.0.1:8080/).

**Note:** Make sure you run this script **AT LEAST ONCE** in advance before the demo! This is because it will have to build the container the first time, which will take quite a while.

## Skipping Unit Tests

Unit tests are useful during development, but they can take quite a while to run. That's why the ```deploy.py``` script includes a handy ```-s``` flag that tells it to start the server immediately without running the tests. This can be quite useful during a demo.

```~$ ./deploy.py -s```

Or, if you're running in a container:

```~$ ./run_in_container.sh -s```

## Simulating Modules

Module simulation is a feature that is mostly used for development purposes. It's nice to be able to fool the system into thinking that modules are connected without actually having the hardware. However, this is also useful for demos, as the web interface isn't very interesting when no modules are present.

To use this feature, simply pass the ```-m``` flag to ```deploy.py```. ```-m``` expects one argument, which is the number of Grow Modules that will be simulated. Note that 0 is also a valid argument, which will simulate a system with just the base module and no grow modules.

For example, if we wanted to simulate a system with two grow modules, we could run:

```~$ ./deploy.py -m 2```

Or, if you're running in a container:

```~$ ./run_in_container.sh -m 2```.

# Demoing the Web Interface

This is about the simplest demo that can be done currently. The suggested way to do this is as follows:

- Run the server with no simulated modules. When you go to the web page, you should receive an error message. Show this to the user.
- Run the server with just a simulated base module. ```(-m 0)``` When you go to the web page, you should no longer get an error, but there should be a warning about having no connected Grow Modules.
- Run the server with one simulated grow module. When you go to the web page, you should see a listing for a new empty module in the "Growing Progress" panel.
- Run the server with multiple simulated grow modules. When you go to the web page, you should see a listing for each simulated module in the "Growing Progress" panel.

Note that currently the listings in the "Growing Progress" panel don't do anything when you click on them, even though they say they do. I would recommend against doing that during a demo.

# Further Talking Points

These are useful if you need some material to put on slides, or just want to stall for some reason.

# Unit Testing

Most of our code is unit tested, which is more than can be said for a lot of projects. This sounds boring, but it would be something good to highlight. It is easy to run the unit tests using ```deploy.py```. (Pass the ```-t``` flag to *just* run them and nothing else.)

Fun facts:
- Both the JavaScript web front-end and the Python web backend code are unit tested.
- The Python code includes a framework that can simulate connected modules for testing purposes.
- Tests can be run locally, and are also run automatically with CI.

# State Synchronization

In our web application, real-time updating is implemented using a websocket connection. Both the frontend and the backend have a "state", which are essentially nested JSON objects that stores information about the current system status. The frontend system keeps a copy of the backend state, and is notified by the backend when any part of its state changes. The frontend can then request an update for the specific part of the state that changed.

This system, for example, is how the "Growing Progress" panel works: The backend state contains information about the currently attached modules, which the frontend looks at when deciding how to populate the panel.

I think that this is sort of an unusual design feature, so it might be nice to talk about a little if you want to. However, it is kind of complicated, so to avoid looking stupid, feel free to ask me for more details beforehand.
