Welcome to the PlotlyAndDashProject wiki!

### Python Code in general: 
[[PythonGeneral]] 
useful functions/Libraries:
1. Time the functions:

```py
import time

def timing(f):
	Decorator for timing functions
	Usage:
	@timing
	def function(a):
		pass

@wraps(f)
def wrapper(*args, **kwargs):
	start = time.time()
	result = f(*args, **kwargs)
	end = time.time()
	print('function:%r took: %2.2f sec' % (f.__name__,  end - start))
	return result
```

2. Show Progress:
	* **Using Fastprogress:**

```py
from fastprogress.fastprogress import master_bar, progress_bar
from time import sleep
mb = master_bar(range(10))
for i in mb:
    for j in progress_bar(range(100), parent=mb):
        sleep(0.01)
        mb.child.comment = f'second bar stat'
    mb.first_bar.comment = f'first bar stat'
    mb.write(f'Finished loop {i}.')
```

*  **Using Tqdm**

```py
from tqdm import tqdm
import time

tqdm.pandas()

df['col'] = df['col'].progress_apply(lambda x: x**2)

text = ""
for char in tqdm(["a", "b", "c", "d"]):
    time.sleep(0.25)
    text = text + char
```
