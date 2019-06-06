Scheduler behaviour
====================

The scheduler is the part of the engine that runs the programs of the NPCs and the routines. Its basic unit is the tick, with 1 tick = 1 second. It keeps track of the time, and each time a second passes, it is responsible for running the tasks and programs that need to be ran.

## Scheduler

The scheduler contains tasks. A task consists of some code to run, and the time in ticks at which this code should run. When some time passes, because a player did an action or a NPC, the scheduler will iterate over the tasks and run the ones that should be ran.

```
context.currentTick is the current tick
context.tasks(i) returns all the tasks that are scheduled to run at tick i

RunTick(tick):
  i <- context.currentTick

  While i < tick:
    i <- i + 1
    RunTasks(i)

RunTasks(tick):
  tasks <- context.tasks(tick)

  For i <- 0 to #tasks do
    to_schedule <- tasks[i].run()

    For j <- 0 to #to_schedule do
      schedule(to_schedule[j])
```

A task is only executed once, but it can return new tasks to schedule, so it can effectively repeat itself.

## Programs execution context

The characters program execution context is backed by a task, that runs every tick. 

```
global state
state.nextRun <- 0
state.stack <- program
state.moreEnv <- {} 

global states = []
global triggers = (the "when" clauses of the program)
global interrupts = (the "on" clauses of the program)
global scheduler

RunTick(tick):
  If state.nextRun > 0:
    state.nextRun <- state.nextRun - 1

  -- Check all the triggers every tick, even in the program is paused (nextRun > 0)
  For i <- 0 to #triggers:
    trigger <- triggers[i]
    If ComputeAsBoolean(trigger.condition, CreateEnvironment({})) is True:
      Execute(trigger.code)

  -- Run instructions while nextRun is lte 0
  While state.nextRun <= 0:
    While state.stack.isEmpty() and states.notEmpty():
    	UnBranch()
    
    If state.stack.isEmpty() and states.isEmpty():
        break

    If state.nextRun <= 0:
      RunInstruction(state.stack.pop())

CreateEnvironment(moreEnv):
  environment <- map (see the documentation for the content)
  environment <- environment + moreEnv

  return environment

Schedule(inst):
  state.stack.push(inst)

Branch(moreEnv <- {}):
  states.push(state)
  state <- {}
  state.nextRun <- 0
  state.stack <- []
  state.moreEnv <- moreEnv

UnBranch():
  state <- states.pop()

RunInstruction(instruction):
  env <- CreateEnvironment()

  If instruction.type = "if":
    If ComputeAsBoolean(instruction.condition, env) is True:
      Schedule(instruction.left)
    Else
      Schedule(instruction.right)
  ElseIf instruction.type = "while":
    If ComputeAsBoolean(instruction.condition, env) is True:
      Schedule(instruction) -- Re-schedule the while
      Schedule(instruction.content) -- Schedule the while content
  ElseIf instruction.type = "do":
    time <- RunAction(instruction.action)

    If instruction.immediate is False:
      state.nextRun <- state.nextRun + time

    If instruction.blocking is True:
      scheduler.spendTime(time)
  ElseIf instruction.type = ":=":
    path <- ComputePath(instruction.lhs, env)
    value <- ComputeValue(instruction.rhs, env)

    UpdatePath(env, path, value) -- will update the relevant value in the relevant character
  ElseIf instruction.type = "{}":
    instructions <- instruction.blockContent

    For i <- #instructions downto 0:
      Schedule(instructions[i])



```

The `ComputeValue` and `ComputeAsBoolean` functions use operations, values, literals, variables, ... to compute and return a value. `ComputeAsBoolean` ensures that the returned value can be interpreted as a boolean.

When a message arrives, the following function is executed:
```
HandleMessage(message):
  relevant <- Filter(interupts, interupt -> interupt.type = message.type)

  If relevant.notEmpty():
    moreEnv <- {}
    moreEnv.trigger <- message

    For i <- 0 to #relevant:
      Branch(moreEnv)
      Schedule(relevant[i])
```
