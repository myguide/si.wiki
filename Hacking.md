### Getting Started

#### NOTE: As of the current API in master branch this is out of date and will be updated in the near future

Adding your own Go code to this is fairly straight forward.
There are a few things you need to do.

Firstly, if you are planning on using any external Go
packages, then need to be pulled down as submodules
as appose to `go get`. This may be changed at some
point in the future, but for now that's just the way it
is.

This is added to the vendor directory, so for example:

```bash
$ git submodule add http://github.com/person/repo.git vendor/src/github.com/person/repo
```

Obviously if you're planning to only use packages from the Go standard
library, you don't need to do this.

Next, lets create our "class", or basically what will be represented
as our class in wren. This is done in the `classes` directory.
So let's make that file:

```bash
$ touch src/classes/greeter.go
```

The only thing required by Wrengo in these files is the `class` package.
So lets put that at the top and start writing our code:

```go
package class

type Greeter struct {
	
}

func NewGreeter() Greeter {
	return Greeter{}
}

func (g Greeter) SayHello() string {
	return "Hello!"
}
```

And that's it! You can put whatever you want in this file, all you have to
worry about is your native Go code. So if you're importing external packages
into here, you can do, as long as it exists in your GOPATH (which should be
`vendor`).

Now we need to bridge that in to work with Wren. So if you head over to
`wren.go` and at the bottom of the file you'll see where we define functions
that are linked with Wren. So let's link our new `Greeter` class and our
`SayHello` method.

```go
//export class_greeter_sayhello
func class_greeter_sayhello(vm *C.WrenVM) {
    g := class.NewGreeter()
    r := g.SayHello()
    C.wrenReturnString(vm, C.CString(r), -1);
}
```

So there's a few things going on here, first we create a new instance
of `Greeter`. We store our returned string in `r` and pass it through to
our special C function call `wrenReturnString`. The VM is always the
first param, we convert our returned Go string to a CString and as we
are returning a string, the `-1` tells us the length of the string.

Passing `-1` tells Wren to find the length of the string. Any other value
there should be an int with the number of characters.
Since this is a static value being returned we could (should) state that value
but we'll just stick with the `-1` for now.

The `//export class_greeter_sayhello` comment is important as it allows us
to use this function in our C code, which we'll be doing in jsut a moment.

So all that's left to do now is to register our new class and method with
Wren by defining it in `register.c`.

It's as simple as adding a line to this function:

```c
void register_classes(WrenVM *vm)
{
    wrenDefineMethod(vm, "Markdown", "Parse", 1, class_markdown_parse);
}
```

So to add our new Greeter it would look like this:

```c
void register_classes(WrenVM *vm)
{
	wrenDefineMethod(vm, "Markdown", "Parse", 1, class_markdown_parse);

	// Greeter
    wrenDefineMethod(vm, "Greeter", "SayHello", 0, class_greeter_sayhello);
}
```

All we need to do now is add one more thing to our `register.h` file.
Another line just needs to be added with the name of our new function.

```c
extern void class_greeter_sayhello(WrenVM *vm);
```

And that's it! So from the root of our project we should be able to
run `make`. If there are no problems, Wrengo will be at `build/wrengo`.
Now in Wren we can test out our new class.

```javascript
var main = new Fn {
	var g = new Greeter
	IO.print(g.SayHello)
}
```

And finally we run `wrengo run script.wren` to see if it has worked.

### Improving your API

So you'll have noticed that here we have created our class and method.
It's good, and could be very useful however the class is very limited
in terms of what we can actually do with it. There are not even any
notion of fields / properties or anything here. As far as I'm aware
this is not yet nativly supported as part of embedding Wren yet.

But, this doesn't mean we can't extend our own class, using Wren and
then design a mucher nicer API for our end user / developer. Wrengo
has already taken this into account. That is what the `api` directory
is for. This directory only contains Wren source code. We can define
classes in here that extend our base classes previously defined in
our C code. So let's extend our Greeter!

```bash
$ touch src/api/greeter.wren
```

You can read more about
[class inheritance in Wren here](http://munificent.github.io/wren/classes.html#inheritance).
But for now, let's just go ahead and extend our new Greeter class in Wren.

```javascript
class FriendlyGreeter is Greeter {
	GreetMe(name) {
		return super.SayHello + name
	}
}
```

As you can see here this is extending our previous method to include
the name of somebody to greet, using the subclass, `FriendlyGreeter`.
Since we have defined a new class in the `api` directory, we need to let
Wrengo know about that.

If you head over to `src/wren.go` and look for the line:

```go
WrengoVM.Script.readApi([]string{
```

you'll notice this is where we specify what Wren classes we are going to
include as part of our implementation of Wrengo. Just add your new class
there on a new line and we're all set.

All that's left now is to run `make` from the root of the project and hope
that all has gone well. You should be able to use your new class in Wren
programs like so:

```javascript
var main = new Fn {
	var fg = new FriendlyGreeter
	IO.print(fg.GreetMe("Harry"))
}
```

And there we go!