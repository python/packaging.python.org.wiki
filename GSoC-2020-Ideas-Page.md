This is the first time that the Python Packaging Authority (PyPA) is applying as a sub-org of the Python Software Foundation, for Google Summer of Code.

## Participating tools

[pip](https://pip.pypa.io/en/stable/) is the most popular [package installer](https://packaging.python.org/guides/tool-recommendations/#installation-tool-recommendations) for Python. It is one of the main tools that Python programmers use, to install packages from the [Python Package Index](https://pypi.org/) and other indexes.

[tox](https://tox.readthedocs.io/en/latest/) is a generic virtualenv management and a command line driven development task automation tool. At its core, tox provides a convenient way to run arbitrary commands in isolated environments to serve as a single entry point for build, test and release activities.

## Getting Started

Before tackling a bigger idea, students are advised to start with some "good first issues" which can be found on the tool-specific issue trackers (listed in the next section).

Each participating tool also has a contributing/development guide, which contain instructions on setting up a development environment and how to work on it.

- pip: [issue tracker](https://github.com/pypa/pip/issues), [good first issues](https://github.com/pypa/pip/issues?utf8=✓&q=is%3Aissue+is%3Aopen+label%3A"good+first+issue"), [contributing guide](https://github.com/pypa/pip/blob/master/.github/CONTRIBUTING.md)
- tox: [issue tracker](https://github.com/tox-dev/tox/issues), [good first issues](https://github.com/tox-dev/tox/issues?utf8=✓&q=is%3Aissue+is%3Aopen+label%3A"good+first+issue"), [contributing guide](https://github.com/tox-dev/tox/blob/master/CONTRIBUTING.rst)

## Communication Guidelines

We use issue trackers on the GitHub repositories of the tools for most of the tool-specific discussions. 

Most of our cross-project development discussions happen on:

- Discourse: [Packaging on discuss.python.org](https://discuss.python.org/c/packaging)
- IRC: [#pypa-dev on Freenode](https://webchat.freenode.net/#pypa-dev)
- Mailing List: [pypa-dev](mailto:pypa-dev@googlegroups.com)
- Mailing List: [distutils-sig](https://mail.python.org/mailman3/lists/distutils-sig.python.org/)

### Introductions

Please introduce yourself on IRC, we would love to hear from you!

Note that IRC is a "synchronous" chat medium - i.e. you need to be online and connected to be able to receive messages. However, it is fairly common for other folks to be in different timezones or regions of the world, or plain busy at the moment, so it is usually a good idea to stick around for 2 hours or so after posting a question.

If you haven't used IRC before and are OK with using web-hosted seevices, we suggest making an account on IRCCloud and joining the #pypa-dev channel on the Freenode server. 

Do **not** send introduction emails to pypa-dev, distutils-sig or discuss.python.org. Those platforms are intended for discussions / announcement.

### Asking Questions

If you have questions, you can ask them on the tool-specific issue trackers, #pypa-dev on Freenode (IRC), discuss.python.org/c/packaging (Discourse) or the pypa-dev mailing list. Do **not** ask GSoC-related questions on distutils-sig.

When asking questions, be specific and explain the issue clearly and completely. Include complete error messages or output that may be relevant. For example: Instead of "Please help me setup my development environment", try saying "I'm stuck at trying to install [some tool] while setting up my development environment, and facing the following error (including the complete error message), could someone please guide me?". 

## Writing your GSoC application

Our sub-org name is "PyPA". Make sure to mention it in the title, both in Google's system and in your document.

We suggest you follow the [application template](https://github.com/python-gsoc/python-gsoc.github.io/blob/master/2019/application2019.md) provided by the Python Software Foundation (PSF) GSoC page. Google's [GSoC Student Guide](https://google.github.io/gsocguides/student/) is a very useful resource for students wish to participate.

## Project Ideas

1. Improve pip's test helpers

    **Project description**: This project is aimed at simplifying the test suite's complexity as well as improving it's robustness, by improving existing helpers as well as enhancing the functionality of pip's test suite. 
    
    The main tasks for this project will be to set up code coverage metric tracking for pip, better organize pip's pytest fixtures and improve related automation. Additional "stretch" goals may be included in the project, such as improving pip's inter-operability with other tools, fixing bugs in pip, or implementing existing feature requests.

    **Skills**: Python, experience with pytest and testing will help.  
    **Difficulty level**: Intermediate  
    **Related Readings/Links**:
    
    - https://pip.pypa.io/
    - https://github.com/pypa/pip/
    - https://github.com/pypa/pip/issues/6871
    - https://github.com/pypa/pip/issues/7414
    - https://github.com/pypa/pip/issues/7356
    - https://github.com/pypa/pip/issues/6050
    - https://github.com/pypa/pip/tree/master/tests/lib
    - https://github.com/pypa/pip/blob/master/tests/conftest.py

    **Potential mentors**: Pradyun Gedam (pradyunsg+gsoc@gmail.com)

1. Speed up pip's tests

    **Project description**: This project is aimed at speeding up the tests, by improving the tests themselves.
    
    pip's test suite is a fairly extensive test suite. These tests involve fairly expensive operations to ensure that the tests are actually checking pip's behavior. Over time, as the functionality has changes, some of these tests are no longer needed or need improvement so that they can be executed quicker.

    The main tasks for this project are to identify and remove redundant/no-op tests, enhancing existing tests (e.g. by making them independent of external services like GitHub) and, overall, improving test suite run time. Additional "stretch" goals may be included in the project, such as improving pip's CI automation, fixing bugs in pip, or implementing existing feature requests.

    **Skills**: Python, experience with pytest and testing will help.  
    **Difficulty level**: Intermediate  
    **Related Readings/Links**:

     - https://pip.pypa.io/
     - https://github.com/pypa/pip/
     - https://github.com/pypa/pip/issues/4497
     - https://github.com/pypa/pip/tree/master/tests/unit
     - https://github.com/pypa/pip/tree/master/tests/functional

    **Potential mentors**: Pradyun Gedam (pradyunsg+gsoc@gmail.com)

1. Docker images as tox environments

    **Project description**: Currently, tox supports Python virtual environments as a tox environment (created by either the venv module or virtualenv tool). These create Python environments by referring to the system Python installation. The downside to this is that the user first has to install at system level a Python interpreter that matches the requirements of the test environment (e.g., CPython3.8 if one wants to run the tests under CPython3.8). An alternative approach would be to use docker images to provision Python environments. To allow this, we need a significant shift in strategy.
    
    At the moment, tox always assumes that environments exist on the local disk and that they can be communicated to via subprocess calls. Introducing these new abstractions is breaking changes, so the tox team already had rewritten the core tool, supporting now Python3.5+ only in a brand new code base with type annotations. The goal of this project is to validate the rewrite by implementing a tox plugin that allows the usage of tox images/containers as tox environments. One will likely need to touch both the core tox code to add fixes and extensions while in parallel working on the plugin that integrates tox and Docker.

    **Skills**: Python, Python packaging, Docker  
    **Difficulty level**: Intermediate to Difficult  
    **Related Readings/Links**:

      - http://tox.readthedocs.org/
      - https://github.com/tox-dev/tox/issues/1394
      - https://github.com/tox-dev/tox-via-docker

    **Potential mentors**: Bernat Gabor (gaborjbernat@gmail.com)

### Submitting Your Own Idea

You can apply with something completely different if you like, as long as it is related to improving Python Packaging. The best project for you, is one you are interested in and would be useful to the broader Python community on the whole. That way, you will be the most successful in your project and have the most fun doing it, while we will be the most confident in your commitment and your ability to complete it.

You are welcome to discuss such ideas on [distutils-sig](https://mail.python.org/mailman3/lists/distutils-sig.python.org/) or [Packaging on discuss.python.org](https://discuss.python.org/c/packaging) to seek inputs from the community and determine if any mentor is available for the project, prior to submitting a proposal.
