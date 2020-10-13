# Protocols

## Making a daccs from _meta variables in `mdat` pkg

The protocol I’ve defined is. If you have an mdat module and you want it to be picked up by the init (to create a ledger of the available datasets), you need to make a _meta variable (see at the end of each of the mdat module. Example:

```python
_meta = dict(
    name='xe',
    description='Fridge compressor data',
    mk_dacc=mk_dacc
)
```

or

```python
_meta = dict(
    name='iatis',
    description='Over 5 million tagged sounds',
    mk_dacc=Dacc
)
```

In the `__init__.py` of `odat`, there is this:

```python
daccs = dict(dacc_info_gen(on_error='ignore'))
```

which makes a `{submodule_name: _meta_of_submodule, ...}` dictionary. 
Note that the key is  `submodule_name` and the value is the `_meta` variable as is. 
No protocol is enforced (yet) on the `_meta` variable. 

At this point it has a `name`, a `description` and a `mk_dacc`. 
The `name` could, but is not, taken automatically to be the name of the submodule. 
This is just for extra debugging possibilities, and completely ignored at this point.




