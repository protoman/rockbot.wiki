Make sure to install all of the SDL framework files under /Library/Frameworks:

Download each and then:

* https://www.libsdl.org/download-1.2.php <= Move SDL.framework to /Library/Frameworks
* https://www.libsdl.org/projects/SDL_mixer/release-1.2.html <= Move SDL_mixer to /Library/Frameworks
* https://www.libsdl.org/projects/SDL_image/release-1.2.html <= Move SDL_image to /Library/Frameworks
* https://www.libsdl.org/projects/SDL_ttf/release-1.2.html <= Move SDL_ttf to /Library/Frameworks

Secondly, we create symlinks to all the necessary `SDL_*.h` files

```
cd rockbot
mkdir SDL
cd SDL
ln -s /Library/Frameworks/SDL.framework/Headers/* .
ln -s /Library/Frameworks/SDL_mixer.framework/Headers/* .
ln -s /Library/Frameworks/SDL_image.framework/Headers/* .
ln -s /Library/Frameworks/SDL_ttf.framework/Headers/* .
``` 

From there you can run `qmake cpp_rockbot.pro && make` to get a fresh binary of Rockbot on OS X!

If you find any errors, contact github.com/farleyknight.