Running the following example

```python
import tangent

def f(x):
    a = 1
    if x > 10 or x < -10:
        if x > 0:
            a = 10
            x = x * x
        else:
            a = 20
            x = x * x * x
    else:
        a = 30
    return a * x

print(f(10))
df = tangent.grad(f, verbose=1)
```

leads to the following derivation of the backward pass

```python
def dfdx(x, ba_times_x=1.0):
    # Initialize the tape
    _stack = tangent.Stack()
    x_times_x = None
    cond2 = x > 10 or x < -10
    if cond2:
        cond = x > 0
        if cond:
            a = 10
            tangent.push(_stack, x, '_9c84b93e')
            x = x * x
        else:
            a = 20
            x_times_x = x * x
            tangent.push(_stack, x, '_72a13073')
            x = x_times_x * x
        tangent.push(_stack, cond, '_48713b8a')
    else:
        a = 30
    tangent.push(_stack, cond2, '_6e468221')
    a_times_x = a * x
    assert tangent.shapes_match(a_times_x, ba_times_x
        ), 'Shape mismatch between return value (%s) and seed derivative (%s)' % (
        numpy.shape(a_times_x), numpy.shape(ba_times_x))

    # Grad of: a = 30
    _bx6 = tangent.unbroadcast(ba_times_x * a, x)
    bx = _bx6
    cond2 = tangent.pop(_stack, '_6e468221')
    if cond2:
        cond = tangent.pop(_stack, '_48713b8a')
        if cond:
            # Grad of: x = x * x
            x = tangent.pop(_stack, '_9c84b93e')
            _bx = tangent.unbroadcast(bx * x, x)
            _bx2 = tangent.unbroadcast(bx * x, x)
            bx = tangent.init_grad(x, allow_lazy_initializer=True)
            bx = tangent.add_grad(bx, _bx)
            bx = tangent.add_grad(bx, _bx2)
        else:
            # Grad of: x = x * x * x
            x = tangent.pop(_stack, '_72a13073')
            _bx_times_x = tangent.unbroadcast(bx * x, x_times_x)
            _bx5 = tangent.unbroadcast(bx * x_times_x, x)
            bx = tangent.init_grad(x, allow_lazy_initializer=True)
            bx_times_x = _bx_times_x
            bx = tangent.add_grad(bx, _bx5)
            _bx3 = tangent.unbroadcast(bx_times_x * x, x)
            _bx4 = tangent.unbroadcast(bx_times_x * x, x)
            bx = tangent.add_grad(bx, _bx3)
            bx = tangent.add_grad(bx, _bx4)
    return bx
```