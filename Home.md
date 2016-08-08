Welcome to the pybuzz_calisthenics wiki! (the pybuzz manual I wish I had)

# Pybuzz

I'm assuming you know what a peer controller is, if not see [this page](peer_controllers) first. In essence each pybuzz machine instance is a scriptable peer controller. We have a total of 256 assignments possible at the same time per machine. These assignments can either be done by hand, or they can be scripted (even on the fly).

load a pybuzz machine.

```python
# contrary to good python practice, we will import all of the buzz module
from buzz import *
```


