## Advansed usage 
<p>You can pass special configs to the HandWrittenBlot class to override its behavior.</p>  
<a href="https://github.com/TheDenk/augmixations/blob/master/examples/blots_example.ipynb">Colab Example</a>  

### Example with configs  

```python
from augmixations import HandWrittenBlot

blots = HandWrittenBlot(rectangle_info, process_box_config)

new_img = blots(img)
```

## Configs description   
### Rectangle parameters  

<p>Config of rectangle that should contains blot.</p>  

```python
rectangle_info = {
    'x': (None, None), ## Minimum and maximum X coordinate for blot position. Can be single int value.

    'y': (None, None), ## Minimum and maximum Y coordinate for blot position. Can be single int value.

    'h': (None, None), ## Minimum and maximum blots Height. Can be single int value.  

    'w': (None, None), ## Minimum and maximum blots Width. Can be single int value. 
}
```
  
### Blots parameters
<p>Config of different blots parameters.</p>  
  
```python 
blot_params = {
    'incline': (-10, 10), # Incline of blots. All left or right points of blot will be shifted on this value. Can be single int value.

    'intensivity': (0.5, 0.9), # Points count that will be generated for blots. Can be single float value (0, 1).

    'transparency': (0.05, 0.4), # Blots transparency. Can be single float value (0, 1).

    'count': 1, # Blots count.
}
```  

  
  