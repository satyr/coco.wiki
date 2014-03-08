<table><tr>
<th><big><center>CoffeeScript</center></big></th>
<th><big><center>Coco        </center></big></th></tr><tr><td><pre>
last = (a) -> a[a.length-1]
# Workaround the lack of `function` and `==`.
class equals
  constructor: (x, y) -> return `x == y`
</pre></td><td><pre>
last = -> it[*-1]
function equals
  @@0 == @@1
</pre></td></tr><tr><td><pre>
$('.account')
  .addClass('active')
  .show 'slow'
</pre></td><td><pre>
$ \.account
  .addClass \active
  .show \slow
</pre></td></tr><tr><td><pre>
pythagorases = []
for a in [9..1]
  for b in [a...99] by 1
    h = Math.sqrt a*a + b*b
    pythagorases.push [a, b, h] unless h % 1
</pre></td><td><pre>
pythagorases =
  for a from 9 to 1 by -1
    for b from a til 99
      h = (a*a + b*b) ** 0.5
      [a, b, h] unless h % 1
</pre></td></tr><tr><td><pre>
for filename, index in ['head', 'body', 'tail']
  do (filename, index, timestamp = new Date) =>
    fs.readFile filename, (err, contents) =>
      @compile filename, index, contents, timestamp
</pre></td><td><pre>
for filename, index of &lt;[ head body tail ]>
  let filename, index, timestamp = new Date
    err, contents &lt;~ fs.readFile filename
    @compile filename, index, contents, timestamp
</pre></td></tr><tr><td><pre>
mixin = (objects...) ->
  for obj in objects
    @[key] = val for own key, val of obj
  this
</pre></td><td><pre>
mixin = (...objects) ->
  for objects => @ &lt;&lt;&lt; &
  this
</pre></td></tr><tr><td><pre>
loop
  node = node.parentNode
  break unless node instanceof Element or
               node instanceof Elephant
</pre></td><td><pre>
do
  node.=parentNode
while node instanceof [Element, Elephant]
</pre></td></tr><tr><td><pre>
alert(
  try
    nonexistent / undefined
  catch error
    "And the error is ... #{error}"
)
</pre></td><td><pre>
alert do
  try
    nonexistent / void
  catch
    "And the error is ... #e"

</pre></td></tr><tr><td><pre>
exports.Cat = class Cat extends Animal
  constructor: (@name) ->
    super
    @meowed = 0
  @interval: 5000
  meow: => ++@meowed
  play: -> setInterval @meow, @constructor.interval
  bark: -> throw Error 'unimplemented'
</pre></td><td><pre>
export class Cat extends Animal
  (@name) ->
    super ...
    @meowed = 0
    @meow   = ~> ++@meowed
  @interval = 5000ms
  play: -> setInterval @meow, ..interval
  bark: -> ...
</pre></td></tr><tr><td><pre>
switch day
  when "Fri", "Sat"
    if day isnt rainy
      go bingo
      go dancing
  when "Sun" then go church
  else go work
</pre></td><td><pre>
switch day
case \Fri \Sat
  if day is not rainy
    go bingo
    go dancing
case \Sun then go church
default go work
</pre></td></tr><tr><td><pre>
(->
  if match = /\d+/.exec location.hash
    @value = match[0]
    @focus()
  else
    @disabled = yes
).call document.getElementById 'page'
</pre></td><td><pre>
let this = document.getElementById \page
  if /\d+/exec location.hash
    @value = that.0
    @focus!
  else
    @disabled = true
</pre></td></tr><tr><td><pre>
###
 * Released under the MIT License
 ###
</pre></td><td><pre>
/*
 * Released under the MIT License
 */
</pre></td></tr><tr><td><pre>
RegExp /// he (re){1,2} gex ///.source, flag
</pre></td><td><pre>
// he (re){1,2} gex #flag //?
</pre></td></tr><tr><td><pre>
dicts = [
  I2: [
    [1, 0]
    [0, 1]
  ]
,
  'baz qux': 2
]
assert dicts[1]['baz qux'] is 2
</pre></td><td><pre>
dicts =
  * I2:
    * 1 0
    * 0 1
  * 'baz qux': 2
assert dicts.1.'baz qux' is 2
</pre></td></tr><tr><td><pre>
child = new class extends prototype: parent
child.x = 6
child.y = 9
</pre></td><td><pre>
child = ^parent &lt;&lt;&lt; x: 6, y: 9
</pre></td></tr><tr><td><pre>
options = {}
options[k] = v for own k, v of defaults
options[key] = value
run options
</pre></td><td><pre>
run {...defaults, (key): value}
</pre></td></tr><tr><td><pre>
x = !x
</pre></td><td><pre>
!=x
</pre></td></tr><tr><td><pre>
Array(-~num).join(str).replace /\D+/g, ''
</pre></td><td><pre>
"#str" * num - /\D+/g
</pre></td></tr><tr><td><pre>
biggest = if a > b then a else b
</pre></td><td><pre>
biggest = a >? b
</pre></td></tr><tr><td><pre>
pages = ((root.com ||= {}).github ||= {}).satyr ||= []
</pre></td><td><pre>
pages = root@com@github@@satyr
</pre></td></tr><tr><td><pre>
options = clearStyle: true, collapsible: true, active: false
</pre></td><td><pre>
options = {+clearStyle, +collapsible, -active}
</pre></td></tr><tr><td><pre>
rotate = (point) ->
  if 0 of point
  then [point[2], point[0], point[1]]
  else x: point.z, y: point.x, z: point.y
</pre></td><td><pre>
rotate = (point) ->
  if 0 in point
  then point[2 0 1]
  else point{x: z, y: x, z: y}
</pre></td></tr><tr><td><pre>
(String.fromCharCode i for i in [65..90])
</pre></td><td><pre>
[\A to \Z]
</pre></td></tr></table>