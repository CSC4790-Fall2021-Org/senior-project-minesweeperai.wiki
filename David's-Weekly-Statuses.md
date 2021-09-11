## 09.10.2021

This week I mostly tried to figure out exactly how I wanted to enact the particular project I want to implement. My idea is to use an auto-clicker in order to solve a game of Minesweeper with high efficiency. The program would both solve the puzzle quickly, and also make the moves that give the least chance of clicking on a mine. There are a lot of ways of implementing an idea such as this that I researched, but eventually I came up with the idea of using a python screengrab function. This idea came a bit as a result of a Code Bullet video (check him out if you haven't already). 

In his [BREAKING Storm The House with an AUTO CLICKER](https://www.youtube.com/watch?v=fURH8z3hb6Y) video, he creates an AI that will play a browser game by clicking on every black pixel multiple times every second. I thought that I could teach a similar AI to analyze squares in a minesweeper board based on it seeing how many mines are around a space by using the color of the number. The AI would then be able to click on the spaces that are safe, and make probability chances for all the other squares before clicking on the 100% safe ones, or the squares with the lowest chance of blowing up.

I spent the rest of the week analyzing the different python functions that he used, as well as looking at the pixels that the game board actually occupies on. I have pasted them into a rudimentary python file with the right import statements. Code Bullet graciously has a GitHub page where I was able to look into the backend of how his Storm the House AI worked, and I think that using ImageGrab.grab and analyzing that image is a good place to start. I also imported queryMousePosition, click, numpy, and some other python functions that might be useful as I continue to develop this project.

As far as where to go from here, making sure that the clicker will actually click the spaces that I intend it to, as well as implementing a failsafe are top priority. The last thing I want is a rogue clicker going through my computer that I can't stop. After I implement this successfully, I can look into implementing a color recognizer as well as implementing the strategies for figuring out which spaces are mines next. 



## 09.17.2021
