How to configure:

By default, all tools are disabled.

All configuration happens via docker environmental variables. There are a lot of variables, especially as tools are enabled. The easiest way to configure EmeryChat is through the use of a .env file. [Example](https://github.com/TheEmeryverse/EmeryChat/blob/main/example.env).

**Please note, all values with spaces and commas (that aren't explicitly needed for lists) need to be in " ".**

Starting with the essentials:

* `MODEL_NAME=Emery`
* `TELEGRAM_TOKEN=YOUR_TELEGRAM_TOKEN`
* `OPEN_WEBUI_URL=http://localhost:3000/api/v1/chat/completions`
* `OPEN_WEBUI_KEY=YOUR_OPEN_WEBUI_KEY`
* `MODEL_ID=qwen3.6:35b-a3b`
* `VISION_MODEL_ID=gemma4:e4b`
* `USER_NAME=User`
* `USER_GENDER=Male`
* `USER_BIRTHDAY="January 1, 2000"`
* `USER_FAMILY="Wife, Jessica, born June 7 1999. Son, Adam, born August 18 2022."`
* `USER_LOCATION="New York City, NY"`
* `USER_TIMEZONE="America/New York"`
* `USER_PROFESSION="AI Enthusiast"`