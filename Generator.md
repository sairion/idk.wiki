### Materialize generator

python
```python
def gen():
    for i in xrange(0, 50):
        yield i

gen_ins = gen()
list(gen_ins)
```

js
```js
[...(function*(){
    let i = 0;
    while(i < 50) {
        yield i
        i++
    }
})()]
```

### Get next value of generator

python
```python
__builtins__.next(gen)
```

js
```js
genInstance().next()
```



