## Anim Files ##
or 'animatic' files, are a feature that _battleMETAL_ adds to the original game code. Animatic files play a series of images with optional sound playback. Essentially they're slide shows, but in context of the game, they are used for important transmissions to the player. The animatic files are called by map trigger, and files must be located in the folder _/data/anim/_ 

The files use the _.anim_ extension and are using a JSON-like format.

 * keys and values are set with this format-
   * 'key' : value, 
   * lines are comma terminated.
   * string values do not need quotes, no line breaks or escape characters.

[demo file](https://github.com/Subject9x/battleMETAL/blob/master/data_dir_backup/anim/test.anim)

the first object is always the meta-data header for the anim.

  * _music_ : <string> path to a music file you want to play.
  * _nomusic_ : <boolean 0 or 1> nomusic on _TRUE_ will stop all music playback for the duration of the animatic.
  * _backimg_ : <string> path to an image that will be drawn behind every frame of the animatic.
  * _trans_   : <float 0.1 - 1> the base alpha transparency of the entire animatic.

after this, each object is 1 frame of the animatic.
  * _image_ : <string> path to file of image to be drawn.
  * _pos_   : <vector 0.1 - 1> 2D position of frame expressed as %'s of screen width and height.
  * _size_  : <vector 0.1 - 1> 2D size of frame expressed as %'s of screen width and height.
  * _sound_ : <string> path to file of sound to be played on this frame, will overplay if frame is shorter than sound.
  * _text_  : <string> a message in text, no line breaks, keep it short.
  * _alpha_ : <float 0.1 - 1> the alpha level of the image being shown.
  * _color_ : <vector 0.1-1> the color tint of the image being shown.
  * _text_color_ : <vector 0.1 - 1> the color of the text.
  * _time_  : <float> time in game seconds for frame to display.


