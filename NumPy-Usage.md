Since TensorFlow assumes a basic knowledge of NumPy, let's review some of its usage.

Here's a good tutorial:
http://cs231n.github.io/python-numpy-tutorial/

<code>
import numpy as np
</code><br><br>
<code>
a = np.array([1, 2, 3])                 # Create a rank 1 array
</code><br>
<code>
print(type(a))                          # Prints "class 'numpy.ndarray'"
</code><br>
<code>
print(a.shape)                          # Prints "(3,)"
</code><br>
<code>
print(a[0], a[1], a[2])                 # Prints "1 2 3"
</code><br>
<code>
a[0] = 5                                # Change an element of the array
</code><br>
<code>
print(a)                                # Prints "[5, 2, 3]"
</code><br><br>
<code>
b = np.array([[1, 2, 3], [4, 5, 6]])    # Create a rank 2 array
</code><br>
<code>
print(b.shape)                          # Prints "(2, 3)"
</code><br>
<code>
print(b[0, 0], b[0, 1], b[1, 0])        # Prints "1 2 4"
</code>