Make sure to install all of the SDL framework files under `/Library/Frameworks`:

Download each `.dmg` and then:

* [SDL 1.2](https://www.libsdl.org/download-1.2.php) then move SDL.framework to `/Library/Frameworks`
* [SDL_mixer 1.2](https://www.libsdl.org/projects/SDL_mixer/release-1.2.html) then move SDL_mixer to `/Library/Frameworks`
* [SDL_image](https://www.libsdl.org/projects/SDL_image/release-1.2.html) then move SDL_image to `/Library/Frameworks`
* [SDL_ttf](https://www.libsdl.org/projects/SDL_ttf/release-1.2.html) then move SDL_ttf to `/Library/Frameworks`

Secondly, we create symlinks to all the necessary `SDL_*.h` files

```
cd rockbot # Your clone of github.com/protoman/rockbot
mkdir SDL
cd SDL
ln -s /Library/Frameworks/SDL.framework/Headers/* .
ln -s /Library/Frameworks/SDL_mixer.framework/Headers/* .
ln -s /Library/Frameworks/SDL_image.framework/Headers/* .
ln -s /Library/Frameworks/SDL_ttf.framework/Headers/* .
``` 

From there you can run `qmake cpp_rockbot.pro && make` to get a fresh binary of Rockbot on OS X!

If you find any errors, contact [farleyknight](http://github.com/farleyknight).