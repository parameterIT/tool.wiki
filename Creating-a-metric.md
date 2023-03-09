# What is a metric?

A metric is a capsulated piece of logic, that measures source code on a given parameter. The logic defined within the metric is user-defined, and can easily be extended and removed. 

Creating your own metrics is also super simple, and allows for measuring niche attributes on the given source code.

## Initial setup

For the sake of simplicity let's take a look at a concrete metric example, here we see _file_length.py_

```python
class FileLength(Metric):
    def __init__(self):
        self._coordinator = None

    def set_coordinator(self, coordinator: SourceCoordinator):
        self._coordinator = coordinator

    def run(self):
        count = 0
        for file in self._coordinator.src_paths:
            with open(file) as f:
                count += self._parse(f)
        return count

    def _parse(self, file):
        count = 0
        loc = sum(1 for line in file if line.rstrip())
        if loc > 250:
            count += 1
        return count


metric = FileLength()
```

When implementing a new metric it is important complying to the interface passed down via the Metric class. 

The metric class itself is very simple, and only describes a single method, that is **run()**.
```python
class Metric(ABC):
    def __init__(self):
        pass

    @abstractmethod
    def run(self) -> int | float:
        pass
```

## Implementing your metric