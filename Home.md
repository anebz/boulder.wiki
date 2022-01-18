Welcome to the boulder wiki!

Other pages in this wiki

* [Initial data cleanup](https://github.com/anebz/boulder/wiki/Initial-data-cleanup)
* [Classical ML experiments](https://github.com/anebz/boulder/wiki/Classical-ML-experiments)

This wiki contains how-to steps to develop the project, for internal use.

## Enable virtual environment

[Pyenv](https://github.com/pyenv/pyenv-virtualenv)

```bash
# List virtual environments
pyenv virtualenvs
# activate virtualenv
pyenv activate boulderenv
pyenv deactivate
```

## Analytics

* [streamlit-analytics](https://github.com/jrieke/streamlit-analytics)
* [Firestore integration](https://blog.streamlit.io/streamlit-firestore)
* [Firestore db](https://console.firebase.google.com/project/boulder-analytics/firestore/data)

## Backend Lambda

Set up the [serverless](https://www.serverless.com/framework/docs/getting-started/) directory. This requires AWS credentials.

```bash
cd capture_data/
sls --verbose
sls plugin install -n serverless-python-requirements
```

Before deploying, invoke Lambda function locally:

```bash
serverless invoke local -f s3tos3
```

Deploy and invoke the Lambda function.

```bash
serverless deploy
serverless invoke -f s3tos3 --log
```

## Front-end

```python
pip install -r requirements.txt
```

Run [Streamlit](https://streamlit.io/) locally. Set up the AWS profile to access the dataset in AWS:

```bash
export AWS_PROFILE=my_profile
streamlit run app.py
```

### Front-end deployment: [Heroku](https://devcenter.heroku.com/)

1. Create app in Heroku and set a name. In this case, **`bouldern`**.
2. Create `Dockerfile` with [specific streamlit commands](https://discuss.streamlit.io/t/how-to-use-streamlit-in-docker/1067/2)
3. Set web and backend in `heroku.yml`
4. Create environment variables in Heroku: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `OWM_API` from [PyOWM](https://github.com/csparpa/pyowm)

Log in to Heroku from the terminal

```bash
# attach project to heroku app
heroku git:remote -a bouldern
# log in with the CLI. docker must be running
heroku container:login
```

Push and release project in Heroku

```bash
# push changes to heroku
heroku container:push web
# release app
heroku container:release web
# check logs
heroku logs --tail
```

Alternatively, as the way it's set up now, you can connect Heroku to Github so that the commits to the main branch trigger a Heroku deployment.

---------

## Resources

Legal info about scraping/crawling

1. [Web Scraping and Crawling Are Perfectly Legal, Right?](https://benbernardblog.com/web-scraping-and-crawling-are-perfectly-legal-right/)
2. [robots.txt file](https://www.boulderwelt-muenchen-ost.de/robots.txt) doesn't prohibit scraping the main webpage
3. No prohibitions in AGB or Datenschutzerklärung. No Nutzunsbedingungen

## Unify interval data

[Issue 23 of the repo](https://github.com/anebz/boulder/issues/239): Fixed with this script:

```python
import pandas as pd
df = pd.read_csv('boulderdata.csv')

# change the time and the value. :15 -> :20 and :45 -> :40. remove the :30

df['current_time'] = df['current_time'].apply(lambda x: x.replace(':15', ':20').replace(':45', ':40'))
df = df[~df['current_time'].str.contains(':30')]

df = df.set_index('current_time')
df.to_csv('boulderdata.csv')
```