# Introduction
For each file mentioned below, I have extracted the python code to use as a guide during teaching.

## 01-numpy.md
- import numpy
- numpy.loadtxt('inflammation-01.csv', delimiter=',')
- weight_kg = 55
- print weight_kg
- print 'weight in pounds:', 2.2 * weight_kg
- weight_kg = 57.5
- print 'weight in kilograms is now:', weight_kg
- weight_lb = 2.2 * weight_kg
- print 'weight in kilograms:', weight_kg, 'and in pounds:', weight_lb
- weight_kg = 100.0
- print 'weight in kilograms is now:', weight_kg, 'and weight in pounds is still:', weight_lb

- data = numpy.loadtxt(fname='inflammation-01.csv', delimiter=',')
- print data
- print type(data)
- print data.shape
- print 'first value in data:', data[0, 0]
- print 'middle value in data:', data[30, 20]
- print data[0:4, 0:10]
- print data[5:10, 0:10]
- small = data[:3, 36:]
- print 'small is:'
- print small
- doubledata = data * 2.0
- print 'original:'
- print data[:3, 36:]
- print 'doubledata:'
- print doubledata[:3, 36:]
- tripledata = doubledata + data
- print 'tripledata:'
- print tripledata[:3, 36:]

- print data.mean()
- print 'maximum inflammation:', data.max()
- print 'minimum inflammation:', data.min()
- print 'standard deviation:', data.std()
- patient_0 = data[0, :] # 0 on the first axis, everything on the second
- print 'maximum inflammation for patient 0:', patient_0.max()
- print 'maximum inflammation for patient 2:', data[2, :].max()
- print data.mean(axis=0)
- print data.mean(axis=0).shape
- print data.mean(axis=1)

- import matplotlib.pyplot
- image  = matplotlib.pyplot.imshow(data)
- matplotlib.pyplot.show(image)
- ave_inflammation = data.mean(axis=0)
- ave_plot = pyplot.plot(ave_inflammation)
- pyplot.show(ave_plot)
- max_plot = pyplot.plot(data.max(axis=0))
- pyplot.show(max_plot)
- min_plot = pyplot.plot(data.min(axis=0))
- pyplot.show(min_plot)

- import numpy
- import matplotlib.pyplot
- data = numpy.loadtxt(fname='inflammation-01.csv', delimiter=',')
- fig = matplotlib.pyplot.figure(figsize=(10.0, 3.0))
- axes1 = fig.add_subplot(1, 3, 1)
- axes2 = fig.add_subplot(1, 3, 2)
- axes3 = fig.add_subplot(1, 3, 3)
- axes1.set_ylabel('average')
- axes1.plot(data.mean(axis=0))
- axes2.set_ylabel('max')
- axes2.plot(data.max(axis=0))
- axes3.set_ylabel('min')
- axes3.plot(data.min(axis=0))
- fig.tight_layout()
- matplotlib.pyplot.show(fig)

> mass = 47.5
> age = 122
> mass = mass * 2.0
> age = age - 20
>
> first, second = 'Grace', 'Hopper'
> third, fourth = second, first
> print third, fourth
>
> element = 'oxygen'
> print 'first three characters:', element[0:3]
> print 'last three characters:', element[3:6]
>

## 02-loop.md
word = 'lead'
print word[0]
print word[1]
print word[2]
print word[3]


word = 'tin'
print word[0]
print word[1]
print word[2]
print word[3]


word = 'lead'
for char in word:
    print char


word = 'oxygen'
for char in word:
    print char

for variable in collection:
    do things with variable

length = 0
for vowel in 'aeiou':
    length = length + 1
print 'There are', length, 'vowels'

letter = 'z'
for letter in 'abc':
    print letter
print 'after the loop, letter is', letter

print len('aeiou')

> 1
> 2
> 3
>
> print 5**3
> 125
>

## 03-lists.md
odds = [1, 3, 5, 7]
print 'odds are:', odds

print 'first and last:', odds[0], odds[-1]

for number in odds:
    print number

names = ['Newton', 'Darwing', 'Turing'] # typo in Darwin's name
print 'names is originally:', names
names[1] = 'Darwin' # correct the name
print 'final value of names:', names

name = 'Bell'
name[0] = 'b'

odds.append(11)
print 'odds after adding a value:', odds

del odds[0]
print 'odds after removing the first element:', odds

odds.reverse()
print 'odds after reversing:', odds

## 04-files.md
import glob

print glob.glob('*.html')

filenames = glob.glob('*.csv')
filenames = filenames[0:3]
for f in filenames:
    print f

    data = np.loadtxt(fname=f, delimiter=',')

    fig = plt.figure(figsize=(10.0, 3.0))

    axes1 = fig.add_subplot(1, 3, 1)
    axes2 = fig.add_subplot(1, 3, 2)
    axes3 = fig.add_subplot(1, 3, 3)

    axes1.set_ylabel('average')
    axes1.plot(data.mean(axis=0))

    axes2.set_ylabel('max')
    axes2.plot(data.max(axis=0))

    axes3.set_ylabel('min')
    axes3.plot(data.min(axis=0))

    fig.tight_layout()
    plt.show(fig)


## 05-cond.md
num = 37
if num > 100:
    print 'greater'
else:
    print 'not greater'
print 'done'

num = 53
print 'before conditional...'
if num > 100:
    print '53 is greater than 100'
print '...after conditional'

num = -3

if num > 0:
    print num, "is positive"
elif num == 0:
    print num, "is zero"
else:
    print num, "is negative"

if (1 > 0) and (-1 > 0):
    print 'both parts are true'
else:
    print 'one part is not true'

if (1 < 0) or (-1 < 0):
    print 'at least one test is true'

if data.min(axis=0)[0] == 0 and data.max(axis=0)[20] == 20:
    print 'Suspicious looking maxima!'

else:
    print 'Seems OK!'

> if 4 > 5:
>     print 'A'
> elif 4 == 5:
>     print 'B'
> elif 4 < 5:
>     print 'C'
>
> if '': print 'empty string is true'
> if 'word': print 'word is true'
> if []: print 'empty list is true'
> if [1, 2, 3]: print 'non-empty list is true'
> if 0: print 'zero is true'
> if 1: print 'one is true'
>
> x = 1  # original value
> x += 1 # add one to x, assigning result back to x
> x *= 3 # multiply x by 3
> print x
>
> left = 'L'
> right = 'R'
>
> temp = left
> left = right
> right = temp
>
> left, right = right, left
>

## 06-func.md
def fahr_to_kelvin(temp):
    return ((temp - 32) * (5/9)) + 273.15

print 'freezing point of water:', fahr_to_kelvin(32)
print 'boiling point of water:', fahr_to_kelvin(212)

# We'll use temp = 212, the boiling point of water, which was incorrect
print "212 - 32:", 212 - 32

print "(212 - 32) * (5/9):", (212 - 32) * (5/9)

5/9

print '10/3 is:', 10/3

print '10.0/3 is:', 10.0/3

print 'float(10)/3 is:', float(10)/3

a = 10
b = 3
print 'a/b is:', a/b
print 'float(a)/b is:', float(a)/b

def fahr_to_kelvin(temp):
    return ((temp - 32) * (5.0/9.0)) + 273.15

print 'freezing point of water:', fahr_to_kelvin(32)
print 'boiling point of water:', fahr_to_kelvin(212)

def kelvin_to_celsius(temp):
    return temp - 273.15

print 'absolute zero in Celsius:', kelvin_to_celsius(0.0)

def fahr_to_celsius(temp):
    temp_k = fahr_to_kelvin(temp)
    result = kelvin_to_celsius(temp_k)
    return result

print 'freezing point of water in Celsius:', fahr_to_celsius(32.0)

def analyze(filename):

    data = np.loadtxt(fname=filename, delimiter=',')

    fig = plt.figure(figsize=(10.0, 3.0))

    axes1 = fig.add_subplot(1, 3, 1)
    axes2 = fig.add_subplot(1, 3, 2)
    axes3 = fig.add_subplot(1, 3, 3)

    axes1.set_ylabel('average')
    axes1.plot(data.mean(axis=0))

    axes2.set_ylabel('max')
    axes2.plot(data.max(axis=0))

    axes3.set_ylabel('min')
    axes3.plot(data.min(axis=0))

    fig.tight_layout()
    plt.show(fig)

def detect_problems(filename):

    data = np.loadtxt(fname=filename, delimiter=',')

    if data.max(axis=0)[0] == 0 and data.max(axis=0)[20] == 20:
        print 'Suspicious looking maxima!'
    elif data.min(axis=0).sum() == 0:
        print 'Minima add up to zero!'
    else:
        print 'Seems OK!'

for f in filenames[:3]:
    print f
    analyze(f)
    detectProblems(f)

def center(data, desired):
    return (data - data.mean()) + desired

z = numpy.zeros((2,2))
print center(z, 3)

data = numpy.loadtxt(fname='inflammation-01.csv', delimiter=',')
print center(data, 0)

print 'original min, mean, and max are:', data.min(), data.mean(), data.max()
centered = center(data, 0)
print 'min, mean, and and max of centered data are:', centered.min(), centered.mean(), centered.max()

print 'std dev before and after:', data.std(), centered.std()

print 'difference in standard deviations before and after:', data.std() - centered.std()

# center(data, desired): return a new array containing the original data centered around the desired value.
def center(data, desired):
    return (data - data.mean()) + desired

def center(data, desired):
    '''Return a new array containing the original data centered around the desired value.'''
    return (data - data.mean()) + desired

help(center)

def center(data, desired):
    '''Return a new array containing the original data centered around the desired value.
    Example: center([1, 2, 3], 0) => [-1, 0, 1]'''
    return (data - data.mean()) + desired

help(center)

numpy.loadtxt('inflammation-01.csv', delimiter=',')

numpy.loadtxt('inflammation-01.csv', ',')

def center(data, desired=0.0):
    '''Return a new array containing the original data centered around the desired value (0 by default).
    Example: center([1, 2, 3], 0) => [-1, 0, 1]'''
    return (data - data.mean()) + desired

test_data = numpy.zeros((2, 2))
print center(test_data, 3)

more_data = 5 + numpy.zeros((2, 2))
print 'data before centering:'
print more_data
print 'centered data:'
print center(more_data)

def display(a=1, b=2, c=3):
    print 'a:', a, 'b:', b, 'c:', c

print 'no parameters:'
display()
print 'one parameter:'
display(55)
print 'two parameters:'
display(55, 66)

print 'only setting the value of c'
display(c=77)

help(numpy.loadtxt)

> print fence('name', '*')
> *name*
>
> print outer('helium')
> hm
>
> f = 0
> k = 0
>
> def f2k(f):
>   k = ((f-32)*(5.0/9.0)) + 273.15
>   return k
>
> f2k(8)
> f2k(41)
> f2k(32)
>
> print k
>

## 07-errors.md
import errors_01
errors_01.favorite_ice_cream()

def some_function()
    msg = "hello, world!"
    print msg
     return msg

def some_function():
    msg = "hello, world!"
    print msg
     return msg

> def some_function():
>     msg = "hello, world!"
>     print msg
>     return msg
>
print a

print hello

for number in range(10):
    count = count + number
print "The count is: " + str(count)

Count = 0
for number in range(10):
    count = count + number
print "The count is: " + str(count)

letters = ['a', 'b', 'c']
print "Letter #1 is " + letters[0]
print "Letter #2 is " + letters[1]
print "Letter #3 is " + letters[2]
print "Letter #4 is " + letters[3]

file_handle = open('myfile.txt', 'r')

file_handle = open('myfile.txt', 'w')
file_handle.read()

> import errors_02
> errors_02.print_friday_message()
>
> def another_function
>   print "Syntax errors are annoying."
>    print "But at least python tells us about them!"
>   print "So they are usually not too hard to fix."
>
> for number in range(10):
>     # use a if the number is a multiple of 3, otherwise use b
>     if (Number % 3) == 0:
>         message = message + a
>     else:
>         message = message + "b"
> print message
>
> seasons = ['Spring', 'Summer', 'Fall', 'Winter']
> print 'My favorite season is ', seasons[4]
>

## 08-defensive.md
numbers = [1.5, 2.3, 0.7, -0.001, 4.4]
total = 0.0
for n in numbers:
    assert n > 0.0, 'Data should only contain positive values'
    total += n
print 'total is:', total

def normalize_rectangle(rect):
    '''Normalizes a rectangle so that it is at the origin and 1.0 units long on its longest axis.'''
    assert len(rect) == 4, 'Rectangles must contain 4 coordinates'
    x0, y0, x1, y1 = rect
    assert x0 < x1, 'Invalid X coordinates'
    assert y0 < y1, 'Invalid Y coordinates'

    dx = x1 - x0
    dy = y1 - y0
    if dx > dy:
        scaled = float(dx) / dy
        upper_x, upper_y = 1.0, scaled
    else:
        scaled = float(dx) / dy
        upper_x, upper_y = scaled, 1.0

    assert 0 < upper_x <= 1.0, 'Calculated upper X coordinate invalid'
    assert 0 < upper_y <= 1.0, 'Calculated upper Y coordinate invalid'

    return (0, 0, upper_x, upper_y)

print normalize_rectangle( (0.0, 1.0, 2.0) ) # missing the fourth coordinate

print normalize_rectangle( (4.0, 2.0, 1.0, 5.0) ) # X axis inverted

print normalize_rectangle( (0.0, 0.0, 1.0, 5.0) )

print normalize_rectangle( (0.0, 0.0, 5.0, 1.0) )

assert range_overlap([ (0.0, 1.0) ]) == (0.0, 1.0)
assert range_overlap([ (2.0, 3.0), (2.0, 4.0) ]) == (2.0, 3.0)
assert range_overlap([ (0.0, 1.0), (0.0, 2.0), (-1.0, 1.0) ]) == (0.0, 1.0)

assert range_overlap([ (0.0, 1.0), (5.0, 6.0) ]) == ???

assert range_overlap([ (0.0, 1.0), (1.0, 2.0) ]) == ???

assert range_overlap([ (0.0, 1.0), (5.0, 6.0) ]) == None
assert range_overlap([ (0.0, 1.0), (1.0, 2.0) ]) == None

def range_overlap(ranges):
    '''Return common overlap among a set of [low, high] ranges.'''
    lowest = 0.0
    highest = 1.0
    for (low, high) in ranges:
        lowest = max(lowest, low)
        highest = min(highest, high)
    return (lowest, highest)

def test_range_overlap():
    assert range_overlap([ (0.0, 1.0), (5.0, 6.0) ]) == None
    assert range_overlap([ (0.0, 1.0), (1.0, 2.0) ]) == None
    assert range_overlap([ (0.0, 1.0) ]) == (0.0, 1.0)
    assert range_overlap([ (2.0, 3.0), (2.0, 4.0) ]) == (2.0, 3.0)
    assert range_overlap([ (0.0, 1.0), (0.0, 2.0), (-1.0, 1.0) ]) == (0.0, 1.0)

test_range_overlap()

> def running(values):
>     assert len(values) > 0
>     result = [values[0]]
>     for v in values[1:]:
>         assert result[-1] >= 0
>         result.append(result[-1] + v)
>         assert result[-1] >= result[0]
>     return result
>

## 09-debugging.md
