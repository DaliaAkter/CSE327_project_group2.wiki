## **PyTest-Unit Testing Framework**
# **Overview**
PyTest is a testing framework which allows to write test codes using python. is a software test framework, which means pytest is a command-line tool .We can write code to test anything like database , API, even UI if want. PyTest is very easy to start with because of its simple and easy syntax.It can run tests in parallel, run a specific test or a subset of tests and tests can also be Automatically detected.
	
# **PyTest fixtures**
pytest fixtures offer dramatic improvements over the classic xUnit style of setup/teardown functions:
* fixtures have explicit names and are activated by declaring their use from test functions, modules, classes or whole projects.
* fixtures are implemented in a modular manner, as each fixture name triggers a fixture function which can itself use other fixtures.
* fixture management scales from simple unit to complex functional testing, allowing to parametrize fixtures and tests according to configuration and component options, or to re-use fixtures across function, class, module or whole test session scopes.
# **Test case**
Pytest provides a class, Test Case, which may be used to create new test cases.
# **Basic Example**
If  we want to write a test that depends on a command line option. Here is a basic pattern to achieve this:
content of test_sample.py
```
def test_answer(cmdopt):
if cmdopt == "type1":
       print("first")
else if cmdopt == "type2":
        print("second")
    assert 0  # to see what was printed
```
For this to work we need to add a command line option and provide the cmdopt through a fixture function:
  content of conftest.py
import pytest

```
def pytest_addoption(parser):
    parser.addoption(
        "--cmdopt"
, action="store", default="type1", help="my option: type1 or type2"
    )


@pytest.fixture
def cmdopt(request):
    return request.config.getoption("--cmdopt")
```

#**Basic Pytest Usage**

* Import pytest
* Test name must start with test_
* To run the test, Have to execute the pytest command:
An example is given bellow:
test_capitalize.py
```
    def capital_case(x):
        return x.capitalize()
    def test_capital_case():
         assert capital_case('semaphore') == 'Semaphore'
```

# **Test Class**
 ### wallet.py

class InsufficientAmount(Exception):
    pass


class Wallet(object):

    def __init__(self, initial_amount=0):
        self.balance = initial_amount

    def spend_cash(self, amount):
        if self.balance < amount:
            raise InsufficientAmount('Not enough available to spend {}'.format(amount))
        self.balance -= amount

    def add_cash(self, amount):
        self.balance += amount
