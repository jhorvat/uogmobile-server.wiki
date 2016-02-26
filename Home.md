Welcome to the uogmobile-server wiki!

This repo is the server component of the UoG Mobile application. It's mainly built using Flask however there's a few other components that do the bulk of the heavy lifting behind the scenes. The Flask server utilizes a [Selenium Grid](http://www.seleniumhq.org/docs/07_selenium_grid.jsp) to delegate scraping tasks on the server-side to Selenium browser nodes. These nodes can scale to an arbitrary number of instances depending on expected load, with the scaling potentially being automated in the future. This ensures that the client load on the API can be dealt with, however this is currently theoretical and no load testing has occurred to definitively prove it.

##Project Structure
```bash
server
├── Dockerfile
├── docker-compose.yml
├── README.md
├── requirements.txt
├── config.py
├── runner.py  # Entry point for the Flask server, shouldn't really need to touch this file
├── app  # This is the wrapping module for all of the API
│   ├── __init__.py  # Contains the Flask initialization code
│   ├── api_error.py  # Catch all exception to give nice JSON responses to the clients
│   └── web_advisor  # Web Advisor module
│       ├── __init__.py
│       ├── constants.py
│       ├── module.py
│       ├── navigator.py
│       └── scripts
│           └── class_schedule_extractor.js
└── test # Unit tests
    ├── __init__.py
    └── test_webadvisor.py
```

##Flask App Structure
There are many ways to structure a Flask application, its a very unopinionated framework, however good projects need to be opinionated to be organized and maintainable. With that in mind this project seeks to use Flask's [Blueprint](http://flask.pocoo.org/docs/0.10/blueprints/#modular-applications-with-blueprints) to define modular pieces of the app. The idea is that each distinct University service will be housed in its own module, keeping each piece separate from each other. The first module can be found in the ```web_advisor``` folder and defines operations on the WebAdvisor site.  

##Testing
Testing the Flask application is essential to ensure that the code is in proper working order. The unit tests are run using the Python's built-in unittest package. Each Blueprint module should have a corresponding test file, that is prefixed with test_ and the same name as the Blueprint module.

##Dockerfile
Defines the Docker Container configuration that houses the Flask server. It is currently built using a minimal [Alpine Linux](http://www.alpinelinux.org/) image with only Python3 and the required libs installed. 

##docker-compose.yml
Defines the Docker Compose configuration, this file is responsible for launching the API and the Selenium Grid servers as well as defining the dependencies between them. Think of it as a Makefile for the project. 