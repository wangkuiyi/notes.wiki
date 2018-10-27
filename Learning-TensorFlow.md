## Graph, Operation, Tensor

TensorFlow, or its default mode, the graph mode, works in a style that allows users to define a program as a graph and to run the graph.

In particular, the nodes in the directed acyclic graph (DAG) are *operations*, and edges are *tensors*.  An operation is an elementary computation unit in TensorFlow, and tensors hold values returned by operations.

```python
x = tf.constant(1.0) # tf.constant -> x -> +10 -> y
y = x + 10           # tf.costant and +10 are operations, x and y are tensors.
```

When we run a graph, we call `tf.Session().run(target)`, where the target could be an operation or a tensor.  If it is an operation, `run` returns `None`; otherwise, it returns the value of the tensor. Actually, the target could be a tuple of operations and tensors; in which case, the returned values could be assigned to multiple Python variables.

```python
yy, xx = print(tf.Session().run((y,x))
print(yy, xx)
```

The running of the graph could provide inputs.  To allow a graph to take inputs, TensorFlow provides placeholders. To feed values to placeholders, we can specify the `feed_dict` of the `Session.run()` method.

```python
x = tf.placeholder(tf.float32, shape=[])
y = x + 10
print(tf.Session().run(y, feed_dict={x:10}))
```