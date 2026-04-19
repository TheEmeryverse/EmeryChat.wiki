# How to configure:

By default, all tools are disabled.

All configuration happens via docker environmental variables. There are a lot of variables, especially as tools are enabled. The easiest way to configure EmeryChat is through the use of a .env file. [Example](https://github.com/TheEmeryverse/EmeryChat/blob/main/example.env).

**Please note, all values with spaces and commas (that aren't explicitly needed for lists) need to be in " ".**

## Starting with the essentials:

* `MODEL_NAME=Emery` - What is your assistant's name?
* `TELEGRAM_TOKEN=YOUR_TELEGRAM_TOKEN` - Your Telegram token, created by chatting with @BotFather, Telegram's bot creation tool.
* `OPEN_WEBUI_URL=http://localhost:3000/api/v1/chat/completions` - This can be any OpenAI compatible endpoint
* `OPEN_WEBUI_KEY=YOUR_OPEN_WEBUI_KEY` - The API key for the OpenAI endpoint
* `MODEL_ID=qwen3.6:35b-a3b` - What model will be the main "brain" of your assistant?
* `VISION_MODEL_ID=gemma4:e4b` - The image vision capable model that will "look" at images you send. If your main model is multimodal, use the same ID here.
* `USER_NAME=User` - What is your name?
* `USER_GENDER=Male` - What is your gender?
* `USER_BIRTHDAY="January 1, 2000"` - What is your birthday?
* `USER_FAMILY="Wife, Jessica, born June 7 1999. Son, Adam, born August 18 2022."` - Who is important to you? The assistant will remind you of upcoming birthdays, and giving it some information will make it generate responses more helpful and relevant. **EmeryChat collects NO information about you on anything but your OWN system.**
* `USER_LOCATION="New York City, NY"` - Where are you?
* `USER_TIMEZONE="America/New York"` - What is your timezone?
* `USER_PROFESSION="AI Enthusiast"` - What job will you have?

By giving it a basic bio of yourself, Emery is better able to use tools, generate responses, and give you information that is relevant for you. For example, it can look at the weather for the day and tailor responses about clothing recommendations based on if you work outside. It could also find new movies for you, and recommend one you can watch with your family. It can present news that is relevant to your work, etc.

## Tools

Next, we will move onto tools. Each tool needs to be enabled individually with an environmental variable.

Some tools require additional configuration. Please look up each service and get it set up and functioning in order for it to work with EmeryChat. EmeryChat does NOT contain any of these tools built in, such as SearXNG.

### Google Calendar:

Requires a valid token.json file generated using Google Studio. To generate, create an API key for Google Calendar using Google Studio. Place the credentials.json file you generate in a directory and run this script in it:

`from google_auth_oauthlib.flow import InstalledAppFlow`<br></br>
`import json`<br></br>
`SCOPES = ['https://www.googleapis.com/auth/calendar.readonly']`<br></br>
`def generate_token():`<br></br>
`    flow = InstalledAppFlow.from_client_secrets_file('credentials.json', SCOPES)`<br></br>
`    creds = flow.run_local_server(port=0)`<br></br>
`    with open('token.json', 'w') as token:`<br></br>
`        token.write(creds.to_json())`<br></br>
`    print("Successfully generated token.json!")`<br></br>
`if __name__ == '__main__':`<br></br>
`    generate_token()`<br></br>

This script will open a web browser where you can then generate the token.json.

**token.json MUST be placed in the directory where you will build the docker image.**

**Environmental variables:**
* `ENABLE_CALENDAR=true` Enables the calendar tool.
* `GOOGLE_CALENDAR_IDS=primary` Tells the tool which calendar to pull. To find the names of your calendars, run this command in the same directory of your token.json file:
`curl "https://www.googleapis.com/calendar/v3/users/me/calendarList" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"`<br></br>
* `GOOGLE_CREDENTIALS_PATH=credentials.json`
* `GOOGLE_TOKEN_PATH=token.json` If you have it in the same directory as the Dockerfile, just "token.json" will work.

The script will auto-refresh your token, so you will only need to generate the token.json once.

