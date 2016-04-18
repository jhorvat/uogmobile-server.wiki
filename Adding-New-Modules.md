Adding new modules to the project is fairly simple and should be done any time a new University web service is extended.

##Step One
Create a new module folder in the ```/app``` directory that will be the name of the new module.

##Step Two
Create a ```module.py``` folder that defines your Blueprint variable. This also the file where the URL routes for the module will be defined. For an example see the web_advisor [module.py](https://github.com/jhorvat/uogmobile-server/blob/master/app/web_advisor/module.py).

```python
from flask import Blueprint

mod = Blueprint('module_name', __name__, url_prefix="/descriptive_prefix")
```

You'll also likely need to create a new ```navigator.py```. At a bare minimum it should inherit from Selenium's RemoteWebDriver class and implement the [Context Manager interface](https://docs.python.org/3/reference/datamodel.html#context-managers) like so. For an example implementation check out [web_advisor's version](https://github.com/jhorvat/uogmobile-server/blob/master/app/web_advisor/navigator.py).

```python
from selenium import webdriver
from selenium.common.exceptions import TimeoutException
from selenium.webdriver.common.desired_capabilities import DesiredCapabilities
from flask import current_app as app

from ..api_error import ApiError

class Navigator(webdriver.Remote):
    def __init__(self, cookies):
        """
        Super init and then navigate to the login page since we always want there to be a page immediately
        """
        super(Navigator, self).__init__(
            command_executor='http://hub:4444/wd/hub',
            desired_capabilities=DesiredCapabilities.CHROME
        )

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        self.quit()

        if exc_type is not None:
            raise ApiError("Driver exited with error", cause=exc_type, status_code=500 if isinstance(exc_type, TimeoutException) else 403)
```

##Step Three
With the basic structure of the module laid out you'll have to add it to the Flask app which is done in [__init__.py](https://github.com/jhorvat/uogmobile-server/blob/master/app/__init__.py) with the ```register_blueprint``` command (don't forget to import the ```mod``` variable from your module.

##That's it
That's all there is to adding a new module to the project. Of course actually coding the module is another challenge entirely :)