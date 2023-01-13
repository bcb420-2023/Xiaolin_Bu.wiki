



# Journal 1 Wiki and Docker


# Objectives:

  * Set up my Student Wiki Page and add links to the main page
  * Download and install docker
  * Create a new image and container
  * Record the whole process on the wiki

# Outcomes:

## Wiki
* Edit and complete the first course log by learning some basic wiki tags

## Docker
* I have a remote server

* Run the command

`sudo wget -qO- https://get.docker.com/ | bash`

* Enter administrator password
* So docker was installed

* Then visit [[https://hub.docker.com/repository/docker/risserlin/bcb420-base-image|https://hub.docker.com/repository/docker/risserlin/bcb420-base-image]] and found a 1.83 GB docker image containing a lot of R packages

* Pull it to my remote server

`docker pull risserlin/bcb420-base-image:latest`

* It took a lot of time.

* Run this container

`docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:latest`



Upon concluding this unit you should be able to ...

  * Begin a structured course journal on the Student Wiki using proper wiki text;
  * Write your own journal entries, including media images and code as required;
  * Cross-reference journal entries with links;
  * Link to external sources and deliverables on internal pages as appropriate;
  * Estimate the time you need for tasks, and develop a habit of improving your time-management skills.

# Results
* Successfully completed wiki writing
* Complete the installation of docker software and image download
  
# Conclusions
* I am ready to start the systematic bioinformatics course
# References

[https://bcb420-2021.github.io/General_course_prep/wiki.html](https://bcb420-2021.github.io/General_course_prep/wiki.html)

[https://bcb420-2022.github.io/General_course_prep/journal.html](https://bcb420-2022.github.io/General_course_prep/journal.html)

[https://docs.docker.com/](https://docs.docker.com/)
