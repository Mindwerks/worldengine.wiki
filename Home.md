## FAQ

_to be written_

## Roadmap

To be updated

## Trouble shooting
 * If you get an error similar to the one below:
```
$ python lands/generator.py -h
Traceback (most recent call last):
  File "lands/generator.py", line 7, in <module>
    from lands.plates import world_gen
ImportError: No module named lands.plates
```
   Then try something like:
```
$ export PYTHONPATH=.:..
```