# Quick start

## Hosting
The steps to host a pipeline with eden are:

1. Configuring a block and defining the input arguments 

```python
from eden.block import BaseBlock
from eden.datatypes import Image

eden_block = BaseBlock()

my_args = {
        'prompt': 'hello world', ## text input
        'input_image': Image(),  ## for image input
    }
```

2. Define `run`
```python
@eden_block.run(args = my_args, progress = True)
def do_something(config): 

    prompt = config['prompt']
    pil_image = config['input_image']

    ## Do your stuff here

    return {
        'some_text': 'hello world',  ## returning text (str)
        'image': Image(pil_image)   ## Image() works on PIL.Image, numpy.array and on jpg an png files
    }
```

Now in order to host the block, run the following: 

```python
from eden.hosting import host_block

host_block(
    block = eden_block, 
    port= 5656,
    max_num_workers= 4 
)
```

## Client side
Now in order to send requests to this hosted block, open another file and: 

1. Set up a `Client`
```python
from eden.client import Client
from eden.datatypes import Image

c = Client(url = 'http://127.0.0.1:5656', username= 'abraham')
```

2. In order to start a job:
```python
config = {
    'prompt': 'let there be light',
    'number': 2233,
    'input_image': Image('test_images/krusty_krab.png')  ## Image() supports jpg, png filenames, np.array or PIL.Image
}

run_response = c.run(config)
```
After you start a task with `run()` as shown above, it returns a token as `run_response['token']`. This token should be used later on to check the status of the task or to obtain your results.