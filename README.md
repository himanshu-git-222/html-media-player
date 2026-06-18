# html-media-player

A simple media player webpage made using only HTML5. This project plays multiple audio and video files directly in the browser using the built-in `<audio>` and `<video>` tags, without using any JavaScript or external libraries.

## About the Project

This is a basic project I made while learning HTML5. The page has two sections, one for audio files and one for video files. Each file is shown in a table cell along with its own player controls (play, pause, volume, seek bar). The whole page also has a light background color just to make it look a bit nicer.

The main goal of this project was to practice using the HTML5 audio and video tags and understand how media playback works natively in the browser without needing any plugins or extra code.

## Features

- Plays multiple audio files with default browser controls
- Plays multiple video files with default browser controls
- Audio and video sections are separated for better organization
- Table layout to arrange the media files neatly
- Basic background styling for a cleaner look
- No JavaScript or external libraries used, pure HTML5

## Technologies Used

- HTML5

That's it. This project doesn't use any CSS frameworks or JavaScript, it's all done with plain HTML and the native media elements.

## Project Structure

The HTML file uses relative paths to load the media files, so the audio and video files need to be kept in a folder one level up named "HTML basics" (or you can just change the paths in the code to match wherever you keep your files).

media_player.html
HTML basics folder containing audio.mp3, audio2.mp3, audio3.mp3, audio4.mp3, audio5.mp3, video.mp4, video2.mp4, video3.mp4, video4.mp4, video5.mp4

## How to Run

1. Download or clone this repo.
2. Keep the audio/video files in the correct folder as mentioned above, or update the file paths in the HTML if your folder is named differently.
3. Open the media_player.html file in any browser like Chrome or Firefox.
4. Use the controls under each audio/video to play it.

No setup or installation needed since it's just a static HTML file.

## What I Learned

- How the audio and video tags work in HTML5
- Using the controls attribute to get default play/pause/volume options
- Organizing content using tables
- Linking media files using relative paths
- How much you can do with just HTML, without needing JavaScript for basic media playback

## Future Improvements

- Maybe add a playlist so songs/videos can be switched without scrolling
- Use CSS to make the layout look better instead of a plain table
- Add custom buttons instead of relying only on default browser controls
- Make it more responsive for mobile screens

## License

This project is free to use under the MIT License.
