Welcome to the Cppfsm wiki!

Cppfsm aim is to provide a simple interface to create Finite State Machine(FSM). To achieve this goal,
Cppfsm relies on template to generate all the necessary code. It **requires** C++11 to compile as it uses
a lot of C++11 template and type traits features.

Let's dive into a simple example. (It is extracted from the tests of Cppfsm, if you are curious go check it out)
```cpp
#include <iostream>
#include <cppfsm.hh>

class TestMachine : public cppfsm::Cppfsm<TestMachine>
{
  public:
  void virtual entry(void) { };
  void virtual exit(void) { };
  void virtual react(void) { };
};
```
Here we define a simple top level machine with virtual functions that will be called later when the machine is
running. Please note it is **necessary** to define these functions.

We then need to define states for the machine.
```cpp
//Forward declaration to allow transitions
class Init;
class Middle;
class End;

class Init : public TestMachine
{
  public:
  void entry(void) override
  {
    std::cout << "Init state entry\n";
  }

  void exit(void) override
  {
    std::cout << "Init state exit\n";
  }

  void react(void) override
  {
    std::cout << "Transition to middle state\n";
    transit<Middle>();
  }
};

class Middle : public TestMachine
{
  public:
  void entry(void) override
  {
    std::cout << "Middle state entry\n";
  }

  void exit(void) override
  {
    std::cout << "Middle state exit\n";
  }

  void react(void) override
  {
    std::cout << "Transition to end state\n";
    transit<End>();
  }
};

class End : public TestMachine
{
  public:
  void entry(void) override
  {
    std::cout << "End state entry\n";
  }

  void react(void) override
  {
    std::cout << "I'm not going further\n";
  }
};
```

Here we defined 3 states: Init, Middle, End.
We overrided on some of them entry exit or react to add our logic (which let's be honest is not logic,
more like IO).

Note that to transit to a new state, we simply call transit<NewState>(); and Cppfsm will properly exit, update
current state and entry in the other state.

There is one last thing that we need to do. We need to define the first state of our TestMachine, the one it will start with. To do this, we can use a macro defined in Cppfsm like this.
```cpp
CPPFSM_INIT_STATE(TestMachine, Init);
```
As all machine are static, we can put it kind of anywhere it suit in our code.
Let's test it:
```cpp
CPPFSM_INIT_STATE(TestMachine, Init);
int main(void)
{
  TestMachine::start();
  TestMachine::event();
  TestMachine::event();
  TestMachine::event();
}
```
start() and event() are function defined in the library.
start() will call entry on the initialisation state, it should be called only once.
event() is a function that will call react() on the current state.