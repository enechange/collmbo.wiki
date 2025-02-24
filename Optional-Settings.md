Collmbo works fine with defaults, but you can customize its behavior by setting the following environment variables:

- `LITELLM_SYSTEM_TEXT`
- `LITELLM_TIMEOUT_SECONDS`
- `LITELLM_TEMPERATURE`
- `LITELLM_MAX_TOKENS`
- `SLACK_APP_LOG_LEVEL`
- `USE_SLACK_LANGUAGE` (If `"false"`, ignores Slack locale and lets the model handle translations.)

See [`app/env.py`](https://github.com/iwamot/collmbo/blob/main/app/env.py) for details.