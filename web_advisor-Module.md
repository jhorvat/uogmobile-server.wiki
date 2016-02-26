This module accesses the WebAdvisor service, currently it only exposes the class schedule of the student

##Module Structure
```bash
web_advisor
├── __init__.py # Loads the Javascript files in the scripts folder into memory on module load
├── constants.py
├── module.py # Main file of the module, contains route logic
├── navigator.py # Selenium driver logic
└── scripts
    └── class_schedule_extractor.js # Schedule page parser to get the student's class schedule
```

##Module Routes
All routes are prefixed with ```/webadvisor```

###/login
Allowed methods: POST

Expected data format:
```json
{
    "cookie": "WebAdvisor cookie string"
}
```
Login takes a valid Web Advisor session and saves it to a Flask session for use on other API routes that require a WebAdvisor login (yep we're session hijacking WebAdvisor). The method of obtaining this cookie string varies from platform to platform but a good example is Javascript's `document.cookie` property. Simply login to WebAdvisor, open your JS developer console and run `console.log(document.cookie)`.

###/schedule
**Requires login**

Allowed methods: GET

Example response:
```json
{
  "courses": [
    {
      "de": false,
      "exam": {
        "days": [
          "Tues"
        ],
        "location": "Room TBA",
        "time": "11:30AM - 01:30PM (2016/04/19)"
      },
      "lab": {
        "days": [
          "Wed"
        ],
        "location": "MCLN, Room 102",
        "time": "07:00PM - 09:50PM"
      },
      "lec": {
        "days": [
          "Mon"
        ],
        "location": "MACN, Room 113",
        "time": "07:00PM - 08:50PM"
      },
      "name": "THST*2500 Contemporary Cinema"
    },
  ],
  "term": "W16"
}
```