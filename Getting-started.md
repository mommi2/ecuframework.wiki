Follow the following steps to correctly apply the framework:
<br><br>
- Establish the job goals of our project and catalog them in an `Enum` class. 

> We will need them to make certain modules perform actions when a certain job goal occurs in the queue.

```python
class JobGoal(Enum):
    GOAL1 = 1
    GOAL2 = 2
```
<br><br>
- Subsequently, create another class which will basically be the list of modules currently operating in our application. 

> It is preferable to use an `Enum` class also for this case.<br>
Should we wish to add other modules, this list must also be updated

```python
class ModuleType(Enum):
    MODULE1 = 1,
    MODULE2 = 2
```
<br><br>
- Write the classes of our modules which will inherit the `Module` class. In this case, we will write two modules.

```python
class Module1(Module):
    mp = ModulePattern()

    name = 'm1'
    count = 2
    recevied_count = 0

    def __init__(self):
        super().__init__(name=self.name, module_type=ModuleType.MODULE1)
        self.controller.init(self, self.mp)

    @mp.setup()
    def setup(self):
        print(f'{self.name}: setup')

    @mp.on_incoming_data()
    def on_incoming_data(self, job):
        print(f'{self.name}: received a new job')
        self.controller.run_job(job)

    @mp.timer(name='timer1', interval=5)
    def timer1(self):
        print(f'{self.name}: send job from timer1')
        self.controller.send_new_job(
            Job(data={'x': 'module1'}, goal=JobGoal.GOAL1, producer=self.name, target=ModuleType.MODULE2)

    @mp.main_loop()
    def main_loop(self):
        print(f'{self.name}: count = {self.count + self.recevied_count}')
        self.count += self.recevied_count

```

```python
class Module2(Module):
    mp = ModulePattern()

    name = 'm2'
    count = 0

    def __init__(self):
        super().__init__(name=self.name, module_type=ModuleType.MODULE2)
        self.controller.init(self, self.mp)

    @mp.setup()
    def setup(self):
        print(f'{self.name}: setup')

    @mp.on_incoming_data()
    def on_incoming_data(self, job):
        self.controller.run_job(job)

    @mp.timer(name='timer2', interval=8)
    def timer1(self):
        print(f'{self.name}: send job from timer2')
        self.controller.send_new_job(
            Job(data={'x': 2}, goal=JobGoal.GOAL2, producer=self.name, target=ModuleType.MODULE1))
```
<br><br>
- Establish goal solvers for both modules
<br>

_**Module1**_
```python
@mp.solve(JobGoal.GOAL2)
def goal2(self, job):
    print(f'{self.name}: Received {job.data} from {job.producer}')
    self.recevied_count = job.data['x']
```
<br>

_**Module2**_
```python
@mp.solve(JobGoal.GOAL1)
def goal2(self, job):
    print(f'{self.name}: Received {job.data} from {job.producer}')
```
<br><br>
- Finally, write the class of our MCU that will have to assign the jobs that the modules are sent. To do this we need two methods decorated with `@on_receiver()` and `@assinging_job()`

```python
class MyMcu(Mcu):
    mp = McuPattern()

    name = 'mcu'

    def __init__(self):
        super().__init__(name=self.name)
        self.controller.init(self, self.mp)

    @mp.on_receiver()
    def on_receiver(self, job):
        if job is None:
            return
        self.controller.shared_queue.put(job)

    @mp.assigning_job()
    def assigning_job(self, job):
        module_target = self.controller.get_module_target(job.target)
        module_target.controller.put_job(job) if module_target else print(
            f'The {job.target} destination of the job {job.goal} is unreachable')
```
<br><br>
- Obviously, we have to register the modules in the MCU by calling the `register_modules()` method. Let's add the following content to the bottom of the code. To start the whole application call the method from the instance of MCU `start()`

```python
if __name__ == '__main__':
    print('Start')
    mcu = MyMcu()
    mcu.register_modules([Module1(), Module2()])
    mcu.start()
```

