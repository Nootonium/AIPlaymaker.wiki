## Getting Started

To get started with AIPlayMaker, you'll need to have [Poetry](https://python-poetry.org/docs/) installed. If you don't have Poetry, you can install it with the following command:

```sh
curl -sSL https://install.python-poetry.org | python -
```

Next, clone the repository:

```sh
git clone https://github.com/yourgithubusername/aiplaymaker.git
cd aiplaymaker
```

Then, set up the virtual environment and install the required dependencies with Poetry:

```sh
poetry install
```

Before you can run the application, ensure that the `FLASK_APP` environment variable is set to your application:

```sh
export FLASK_APP=app.py
```

Finally, start the server by running the Flask application:

```sh
poetry run flask run
```

Now, AIPlayMaker will be running on `localhost:5000` (or whatever port Flask is configured to use).

---