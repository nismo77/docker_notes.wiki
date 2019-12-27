### Disclaimer: This is my personal cheat sheet for docker. Provided descriptions are not taken from docker's help nor man. They are as I understand them so it might be wrong sometimes.


1. Run container from image in detach,interactive mode and start shell on it

`docker run -dit my_image /bin/bash`

2. Attach to rug container

`docker attach my_container`

3. Start stopped container (container which has been already run at least once):

`docker start my_container`

4. List previous containers

`docker start <TAB> <TAB>`

5. Run container from image and expose its ports (80 - container's port, 8080 - local port)

`docker run my_image -dit -p 80:8080 /bin/bash`

6. Mount local directory as container's dir

`docker run -it --mount src="$(pwd)",target=/test_container,type=bind test_image`

7. Gently escape from attached container

`<ctrl>+P <ctrl>+Q`