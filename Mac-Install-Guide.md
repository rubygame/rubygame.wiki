## Easy Install

If you have an Intel Mac (any Mac from 2007 or newer) and are using the default version of Ruby that comes with Mac OS X, try out the **[Rubygame Mac Pack](http://blog.rubygame.org/articles/2009/10/28/rubygame-mac-pack)** for a really easy install!

## More Difficult Install

If you have a PowerPC Mac (older than 2007) or are using a non-default version of Ruby, you will need to compile Rubygame's dependencies yourself, or ask nicely in the [forums](http://rubygame.org/forums/) or [#rubygame IRC channel](irc://chat.freenode.net/%23rubygame) for someone to do it for you.

_Note:_ Due to a limitation in SDL, Rubygame does not work on JRuby on Macs, sorry.

### Installing Xcode

Rubygame does not need to be compiled anymore (since version 2.6), but you will need to install the Xcode development tools in order to install the dependencies with Fink, Darwinports, or Homebrew, as well as to compile rsdl.

You can find Xcode on your Mac OS X installation disc. Or, you can download Xcode online. You must first [register as a Mac developer](http://developer.apple.com/programs/register/) (it's free) to download.

* Mac OS X 10.5 (Leopard) and 10.6 (Snow Leopard): [Xcode 3.1](https://connect.apple.com/cgi-bin/WebObjects/MemberSite.woa/wa/getSoftware?bundleID=20414)
* Mac OS X 10.3 (Panther) and 10.4 (Tiger): [Xcode 2.5](https://connect.apple.com/cgi-bin/WebObjects/MemberSite.woa/wa/getSoftware?bundleID=19907)

### Installing dependencies...

You have three options for installing the software libraries that Rubygame depends on: Homebrew, Fink, or Darwinports. Which option you choose is just a matter of preference. The end results will be more-or-less the same.

(Actually there is a fourth option: manually compiling each library from the source code. That is much more difficult, so it's not covered here.)

#### ...with [Homebrew](http://mxcl.github.com/homebrew/)

1. [Install Homebrew](https://github.com/mxcl/homebrew/wiki/installation/).
2. Install SDL: `sudo brew install sdl`
3. (Optional, but _highly_ recommended:) Install the SDL companion libraries: <pre>sudo brew install sdl_gfx sdl_image sdl_mixer sdl_ttf</pre> 

Thanks to Nonesuchplace for these instructions.

#### ...with [Fink](http://www.finkproject.org/)

1. [Install Fink](http://www.finkproject.org/download/index.php?phpLang=en) and update to the latest version.
2. Open a new terminal (can be found in /Applications/Utilities).
3. Install SDL: `sudo apt-get install sdl`
4. (Optional, but _highly_ recommended:) Install the SDL companion libraries: <pre>sudo apt-get install sdl-gfx13 sdl-image sdl-mixer sdl-ttf</pre>

Thanks to Matt Crinklaw for these instructions.

#### ...with [Darwinports](http://darwinports.com/)

1. [Install Darwinports](http://darwinports.com/download/) (you must register first).
2. Open a new terminal (can be found in /Applications/Utilities).
3. Install SDL: `sudo port install libsdl`
4. (Optional, but _highly_ recommended:) Install the SDL companion libraries: <pre>sudo port install libsdl_gfx libsdl_image libsdl_mixer libsdl_ttf</pre>

Thanks to Raffael Mancini (sepisultrum) for these instructions.

### Installing rsdl

In order to use Rubygame applications on Mac OS X, you must use a special wrapper for the Ruby interpreter, called rsdl.

1. [Get rsdl](http://github.com/knu/rsdl).
2. From within the rsdl directory: <pre>ruby ./configure.rb
make
sudo cp rsdl /usr/local/bin/</pre>

### Installing Rubygame

The simplest way to install Rubygame is: `gem install rubygame`

Or you can [download the source from Github](http://github.com/jacius/rubygame/) and follow the installation instructions in README.

### Running an application

If all went well, you can now run Rubygame applications like so: 

    rsdl a_rubygame_app.rb

If something bad happened along the way, you can ask for help in the [forums](http://rubygame.org/forums/). Be sure to include plenty of details and paste any error messages that occur (plus some of the text right before the error messages).
