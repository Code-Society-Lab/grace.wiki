# Introduction
> 
This guide is designed for new contributors (and beginners) who wish to learn everything necessary to easily install and contribute to Grace. We don’t assume that you have contribution experience or discord bot development experience. 

Working on Grace is fairly easy and you don’t need to be an “expert”, but just knowing the basics might not be enough. You need to have at least an adequate understanding of programming. With that said, we don’t want to prevent anyone from contributing, yet if you are unable to code by yourself without our constant assistance we might ask you to practice programming and Python before continuing.

> ⚠️ Grace officially support **Linux** only. Although it should work on **Windows** and **MacOS**, it could have unexpected behavior or errors. Consequentially, this guide has been constructed around Linux (Ubuntu).
>
> The [troubleshooting](https://github.com/Code-Society-Lab/grace/wiki/Troubleshooting) page contains common issues with Linux, MacOS, and Windows.

# Requirements and Dependencies

## Python Installation

Grace requires Python 3.12 or higher but we recommend using the latest version as we try to keep it updated as much as possible. Download Python [here](https://www.python.org/downloads/).

If you’re not familiar with Python, they offer a collection of useful [tutorials](https://docs.python.org/3/tutorial/index.html)  for beginner, intermediate, and advanced programmers. You can also find more information about Python through their [documentation](https://www.python.org/doc/).

We follow rigorously the official [styling guide (PEP0008)](http://s.python.org/pep-0008/) so it’s recommended to read it (at least the [Code Layout](https://peps.python.org/pep-0008/#code-lay-out) and [Naming Conventions](https://peps.python.org/pep-0008/#naming-conventions))  and refer to it when write code.

## Virtual Environment

### What is a Virtual Environnement

 A [virtual environment](https://peps.python.org/pep-0405/) (venv) is an isolated Python environment. In other words, it allows you to isolate dependencies required by different projects from each other. This prevents version issues between projects and system tools.

### Create and Activate your Virtual Environment

In this example, we use [virtualenv](https://virtualenv.pypa.io/en/latest/index.html) to create and activate the venv. 

**Commands**

```bash
virtualenv venv
source venv/bin/activate
```

**Example**

![Executed in a virtual environment](https://user-images.githubusercontent.com/49426163/194434242-f4bce840-deeb-4bca-8888-762ebae68e03.gif)

**Tutorials**

- [Python’s doc](https://docs.python.org/3/library/venv.html)
- [RealPython tutorial](https://realpython.com/python-virtual-environments-a-primer/#how-can-you-work-with-a-python-virtual-environment)
- [GeeksForGeeks](https://www.geeksforgeeks.org/python-virtual-environment/)

> 💡 Configuring a virtual environnement is optional but **highly** **recommended**.


## Installing Dependencies

Once Python is installed and you configured your virtual environment (optional) you have to install Grace decencies. We use [setuptools](https://setuptools.pypa.io/en/latest/setuptools.html) to automatically install everything required.

### Development Installation (recommended)

When working on Grace, you want the [installation to be editable](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#working-in-development-mode), meaning you want your change to be applied without needing a new installation. To install the dependencies while making Grace editable, execute the command below.

**Command**

```bash
pip install -e .[dev]
```

**Example**

![Executed in a virtual environment](https://user-images.githubusercontent.com/49426163/194434287-8b66764f-1a91-42e8-9630-51137d4d72ef.gif)

Executed in a virtual environment

### Production Installation

If you want to install Grace in production execute the command beneath.

**Command**

```bash
pip install .
```

> 💡 All the commands have to be executed from the **project root directory**. If you decide to use a virtual environment, be sure that it is **activated** before completing this step.

# Configuration

## Discord Application and Token

The most important part of the configuration is your bot token. Without it will be impossible to communicate with discord. 

To get your discord bot token, you must first [create a discord application](https://discord.com/developers/docs/getting-started#creating-an-app). Once you’ve successfully created your app, copy your bot’s token located in the bot section, then in the project root directory, edit or create `.env` and add `DISCORD_TOKEN=<Your Token>` (do not include the `< >`).

Don’t forget to invite your bot into your discord server to test it.

> 🚨 DO NOT SHARE YOUR TOKEN OR `.env` WITH ANYONE. [In case of accidental reveal, reset it as soon as possible.](https://support-dev.discord.com/hc/en-us/articles/6470840524311-Why-can-t-I-copy-my-bot-s-token-)

The bot also requires discord `Privileged Gateway Intents` to be enabled. To do so, in your discord bot dashboard, go to the `bot` tab on the menu to the right and enable `PRESENCE INTENT`, `SERVER MEMBERS INTENT`, and `MESSAGE CONTENT INTENT`. 

![image](https://user-images.githubusercontent.com/49426163/218136910-a261b01a-d5d1-4f1e-8796-f62481e5a2c4.png)

## Database

Grace requires a database to work. Lucky for you, everything is set up automatically upon installation and your first execution.

### **Changing database (optional)**

Follow [this](https://github.com/Code-Society-Lab/grace/wiki/Database) guide If you want to use another database then the [default](https://github.com/Code-Society-Lab/grace/wiki/Database#default-configuration) one configured automatically. Otherwise, you can skip that section.

## Advanced Configurations
**Under construction**

# Grace Script

Grace comes equipped with a script to start and manage the bot. The script allows you to start the bot, create, destroy, and seed the database. 

### Usage

grace [-h] [-e {production,development,test}] [--sync | --no-sync] [command]

**Commands**

| Commands                         | Description                                      | Notes                                |
| -------------------------------- | ------------------------------------------------ | ------------------------------------ |
| start                            | Starts the bot (ctrl+c to stop)                  |                                      |
| db create                        | Creates the database and the tables              |                                      |
| db drop                          | Deletes, create and seeds the database.          | **DANGEROUS**: All data will be lost |
| db seed                          | Seeds the tables (Initialize the default values) |                                      |
| db reset                         | Deletes, creates and seeds the database.          | **DANGEROUS**: All data will be lost |

**Options**

| Options                            | Description                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| -h, --help                         | Show the help message and exit.                                                |
| -e {production, development, test} | Set’s the working environment (default is production)                          |
| --sync, --no-sync                  | Enable (default) or disable the command syncing. (Can accelerate the startup) |

> 💡 Use “development” when bringing changes to Grace (ex. `grace start -e development`)


**Example**

![Executed in a virtual environment with development configurations](https://user-images.githubusercontent.com/49426163/194434964-6f95a90c-c8f0-4050-8bec-78497ec897f6.gif)

Executed in a virtual environment with development configurations

# Working on Grace

In this section, we will visit and explain the purpose of the important components of the bot. We will see the file structure and the purpose of each main package. 

## Project Structure

### **Project tree**

```bash
grace
  ├── bot
  │   ├── classes
  │   ├── extensions
  │   ├── helpers
  │   └── models
  │         └── extensions
  ├── config
  ├── db
  │   ├── alembic
  │   │   └── versions
  │   └── seeds
  ├── docs
  ├── lib
  ├── logs
  └── scripts
```

### **Folders**

| Folder  | Purpose                                                                                             |
| ------- | --------------------------------------------------------------------------------------------------- |
| grace   | Project root directory                                                                              |
| bot     | Contains the extensions, helpers, classes, and models for the bot.                                   |
| config  | Contains the configuration scripts and the bot’s settings, environment, and database configurations. |
| db      | Contains the database scripts seeds and migrations.                                                 |
| lib     | Additional internal modules for the bot.                                                            |
| logs    | Bot log file                                                                                        |
| scripts | Contains scripts to start and manage Grace.                                                         |

## Extensions

[Extension](https://github.com/Code-Society-Lab/grace/wiki/Extension)

## Model

[Grace Framework - Creating a Database Model](https://github.com/Code-Society-Lab/grace-framework/wiki/Getting-Started#creating-a-database-model)

## Migration

[Grace Framework - Database Migrations](https://github.com/Code-Society-Lab/grace-framework/wiki/Getting-Started#database-migrations)

# Contributing

## What Counts as a Contribution?

> **Whenever you commit to a project's default branch [main] or the gh-pages branch, open an issue, or propose a Pull Request, we'll count that as a contribution**

**[GitHub](https://github.blog/2013-01-07-introducing-contributions/#:~:text=Whenever%20you%20commit%20to%20a,than%20a%20commit%20last%20week.)**

Thus you can contribute by

- [Proposing](https://github.com/Code-Society-Lab/grace/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=) a new feature by opening an issue
- [Reporting](https://github.com/Code-Society-Lab/grace/issues/new?assignees=PenguinBoi12&labels=bug&template=bug_report.md&title=) a bug by opening an issue
- Adding or improving a feature
- Fixing a bug, typo, etc

As per GitHub's explanation of a contribution, we consider that you have contributed to the development of Grace if you did any of those. That being said, there’s a small difference in recognition of contributions. Only someone whose Pull Request has been accepted and merged on the main branch will be displayed on the [repository contributor list](https://github.com/Code-Society-Lab/grace/graphs/contributors).

## Contribution Guidelines

### **Issues**

**Create a new issue**

If you find a problem with the documentation or the bot, [search if an issue already exists](https://github.com/Code-Society-Lab/grace/issues), if no issue has been created for the problem, you can open a new [issue](https://github.com/Code-Society-Lab/grace/issues/new/choose). Be sure to select the appropriate templates.

**Solve an issue**

If you’d like to solve an issue, go through our [issues](https://github.com/Code-Society-Lab/grace/issues) and select the one that you’d like to solve. You can filter them by using the labels. When you find an issue you’d like to work on, be sure there’s no one assigned to it and that it’s not labeled `not ready` or `wontfix`.

### Pull Request

When you're finished with the changes, create a pull request, also known as a PR.

- Label your PR as `ready for review`
- Be sure to [link the issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue) if your PR is related to one.
- Run `pytest` and make sure all tests passes and `black check .` to format your code 

Change may be required by the team before merging. If it’s the case, [suggestions](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/incorporating-feedback-in-your-pull-request) or comments will be given directly on the PR. It will also be labeled `change needed`. 

- Resolve each conversation before asking for a new review.
- When ready, change the label to `ready for review` and click on Ask re-request review.

Test your changes as much as possible with all use cases before creating a pull request. If you doubt some aspect of your changes (code, visual aspect, etc), don’t hesitate to discuss it or ask for help on the [server](https://discord.gg/code-society-823178343943897088).

> ⚠️ Ensure that your code respects the official Python [styling guide (PEP0008)](http://peps.python.org/pep-0008/)


## Tutorials

Here are a few helpful tutorials to get started with Git, GitHub, and contributions

- [Getting Started with GitHub](https://docs.github.com/en/get-started)
- [Contributing to a project on GitHub](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)
- [Setting up Git](https://docs.github.com/en/get-started/quickstart/set-up-git)

# Resources

### Python

- [Python3 documentation](https://docs.python.org/3/)
  - [PEP-0008](https://www.python.org/dev/peps/pep-0008/)
  - [Setuptools](https://setuptools.pypa.io/en/latest/setuptools.html)
  - [Virtual Environment](https://virtualenv.pypa.io/en/latest/index.html)

### Discord

- [Developer Portal](https://discord.com/developers/docs/intro)
- [Discord Application Doc](https://discord.com/developers/docs/game-sdk/applications)
- [Discord.py](https://github.com/Rapptz/discord.py)
  - [Discord.py Documentation](https://discordpy.readthedocs.io/)

### Database

- [SQLite](https://www.sqlite.org/index.html)
  - [Documentation](https://www.sqlite.org/docs.html)
  - [Download](https://www.sqlite.org/download.html)
- [SQLModel Toolkit](https://github.com/Code-Society-Lab/sqlmodel-toolkit)
- [SQLModel](https://sqlmodel.tiangolo.com/)
- [SQLAlchemy](https://www.sqlalchemy.org/)
- [Alembic](https://alembic.sqlalchemy.org/en/latest/)

### Git/GitHub

- [Git’s website](https://git-scm.com/)
- [Git cheatsheet](https://docs.github.com/en/get-started/quickstart/git-cheatsheet)
- [Getting Started](https://docs.github.com/en/get-started)
- [Contributing](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)