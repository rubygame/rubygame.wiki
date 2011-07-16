## Installing Library Dependencies

### Debian, Ubuntu, etc.

    sudo apt-get install ruby ruby-dev irb ri rubygems
    sudo apt-get install libsdl1.2-dev libsdl-gfx1.2-dev libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev

### Fedora

    su -c "yum install ruby ruby-devel rubygems"
    su -c "yum install SDL-devel SDL_gfx-devel SDL_image-devel SDL_mixer-devel SDL_ttf-devel"

### Gentoo

    sudo emerge ruby rubygems
    sudo emerge libsdl sdl-gfx sdl-image sdl-mixer sdl-ttf

## Installing Rubygame

    gem install rubygame
