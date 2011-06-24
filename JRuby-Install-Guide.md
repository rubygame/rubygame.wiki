Rubygame 2.6 and higher can be used with [JRuby](http://jruby.org) 1.3 and higher.

## Installing JRuby

### Linux

* **Debian, Ubuntu, etc.:** `sudo apt-get install jruby`
* **Gentoo:** `sudo emerge jruby`

### Mac

There are several ways to install JRuby on Mac, but this is probably the easiest:

1. [Install Homebrew](https://github.com/mxcl/homebrew/wiki/installation/).
2. Install JRuby: `sudo brew install jruby`

### Windows

On the [JRuby downloads page](http://jruby.org/download), choose the "Windows Executable+JRE" package.

## Installing Dependencies

Install SDL, SDL_gfx, SDL_image, SDL_mixer, and SDL_ttf according to the installation guide for your operating system:

* [[Linux Install Guide]]
* [[Windows Install Guide]]
* [[Mac Install Guide]]

## Installing the FFI gem

JRuby includes FFI support by default, but you must install the `ffi` gem in order to resolve gem dependencies.

First, try to install the ffi gem this way:
```
jruby -S gem install --platform=java ffi
```

If that fails, you should [download the latest ffi-*-java.gem](http://rubyforge.org/frs/?group_id=7208) (e.g. [ffi-0.5.3-java.gem](http://rubyforge.org/frs/download.php/67415/ffi-0.5.3-java.gem)) and install it like so:

```
jruby -S gem install --local ./ffi-*-java.gem
```

## Installing Rubygame

```
jruby -S gem install rubygame
```
