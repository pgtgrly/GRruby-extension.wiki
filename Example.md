# Example Code

```ruby
require_relative '../../lib/grruby'
x1 = [1, 2, 3, 4, 5]
y1 = [10, 20, 30, 40, 50]
x2 = [2, 4, 16]
y2 = [10, 20, -40]
values = [0, 24, -12, 48]
a = Rubyplot::Figure.new
a.subplot!(2, 2, 1)
a.line! x1, y1, marker_size: 1
a.scatter! x2, y2
a.subplot!(2, 2, 2)
a.bar! values, bar_color: :orange, bar_gap: 1
a.subplot!(2, 1, 2)
a.clear!
a.scatter! x2, y2
a.view
a.clear_figure!
a.line! x1, y1, line_color: :red, line_type: :dashed
a.view
``` 
Code is present in : GRRruby-extension/examples/Wiki_example.rb

# Explanation 

```ruby
require_relative '../../lib/grruby' #Including the library
```
```ruby
#Defining the data
x1 = [1, 2, 3, 4, 5] 
y1 = [10, 20, 30, 40, 50]
x2 = [2, 4, 16]
y2 = [10, 20, -40]
values = [0, 24, -12, 48]
```
```ruby
a = Rubyplot::Figure.new # Initializing new Figure Object a
```
![Imgur](https://i.imgur.com/Ookh3oI.png)
```ruby
a.subplot!(2, 2, 1) # Initializing a new subplot, the figure is divided
# into 2 rows and 2 columns and index 1 is chosen as the active subplot
# and this active subplot is pushed to the subplot list.
````
![Imgur](https://i.imgur.com/BOdiJuA.png)
```ruby
a.line! x1, y1, marker_size: 1 # Tasks for line plot is pushed into the
# task list of subplot(2,2,1)
```
![Imgur](https://i.imgur.com/N57TXV2.png)
```ruby
a.scatter! x2, y2  # Tasks for scatter plot is pushed into the task
# list of subplot(2,2,1)
```
![Imgur](https://i.imgur.com/CgavC55.png)
```ruby
a.subplot!(2, 2, 2) # Initializing a new subplot, the figure is divided
# into 2 rows and 2 columns and index 2 is chosen as the active subplot
# and this active subplot is pushed to the subplot list
```
![Imgur](https://i.imgur.com/SS59z8F.png)
```ruby
a.bar! values, bar_color: :orange, bar_gap: 1 # Tasks for bar plot are
# instantiated and directly called because it is inherited from Lazy
# base i.e. it is a lazy plot
```
![Imgur](https://i.imgur.com/CU5oY9c.png)
```ruby
a.subplot!(2, 1, 2) # Initializing a new subplot, the figure is divided
# into 2 rows and 1 column and index 2 is chosen as the active subplot
# and this active subplot is pushed to the subplot list
```
![Imgur](https://i.imgur.com/AgE1xVz.png)
```ruby
a.clear! # calls the clear function of the subplot(2,1,2) object and
# clears the task list of the object
# Here, since the subplot object is initialized just before clear,
# it has no effect as the task list is empty
```
```ruby
a.scatter! x2, y2 # Tasks for scatter plot is pushed into the task
# list of subplot(2,1,2)
```
![Imgur](https://i.imgur.com/JELvmpZ.png)
```ruby
a.view # view function of plotspace is called, the state of figure is
# copied to the plotsapce object and it starts calling tasks from the
# task list of every subplot from subplot list. After calling all
# tasks it views the figure
```
![Imgur](https://i.imgur.com/Qsnz6k2.png)
```ruby
a.clear_figure! # Figure is cleared
```
![Imgur](https://i.imgur.com/Ookh3oI.png)
```ruby
a.line! x1, y1, line_color: :red, line_type: :dashed # Since, now the figure
# has no subplots defined, this plot is treated as a subplot with identity(1,1,1)
# which is default when no subplots are defined. This subplot is pushed into the
# subplot list and the tasks of line plot are pushed into the task list.
```
![Imgur](https://i.imgur.com/9FJxDxM.png)
```ruby
a.view # view function of plotspace is called, the state of figure is copied
# to the plotsapce object and it starts calling tasks from the task list of
# every subplot from subplot list. After calling all tasks it views the figure
```
![Imgur](https://i.imgur.com/cgJCnl4.png)