# Introduction

From what I can tell, [rocker](https://registry.hub.docker.com/u/rocker/) is a docker container specifically for all things R. What is docker? Docker is basically a way of shipping and containing clean virtual environments to either deploy or test things on. Since it is a major pain in the ass to try and download R-devel on Mac, Windows, and even Linux, Docker is a neat solution. I had previously [written up a gist](https://gist.github.com/zkamvar/c3ecc332353fcbf205f6) on testing poppr with a the [rocker r-devel container](https://registry.hub.docker.com/u/rocker/r-devel/), and now I'm writing it here because it is ultimately useful for whomever decides to develop on poppr. Note that most of the heavy lifting was really done by Ted Hart and Carl Boettiger, I'm just applying what I got from them to poppr.

### Step 1 - Install Docker:

This is relatively painless. You go to [the docker website (I'm linking the mac version)](https://docs.docker.com/installation/mac/) and you follow the instructions. I'm going to write this for a mac from here on out, but after boot2docker, all the commands are the same. 

Do this once and only once:

```sh
boot2docker init
```

### Step 2 - start the docker...thing

The commands are 

```sh
boot2docker start
eval "$(boot2docker shellinit)"
```

But I got tired of having to copy+paste these over and over, so I created an alias for them and placed them in my .bash_profile (that's .bashrc for you linux nerds). 

```sh
alias dock='boot2docker start;eval "$(boot2docker shellinit)"';
```

So, now all I have to type is 

```sh
dock
```

### Step 3 - enter the container

#### UPDATE 2015-08-26

I have recently figured out how to actually make a container and host it.

All you have to do to get things going is:

```sh
cd /path/to/poppr

docker pull zkamvar/r-devel-san-poppr; \
docker run --rm -ti -v $(pwd):/poppr zkamvar/r-devel-san-poppr bash
```

And then go directly to step 5!



Now that Docker is started, you will want to pull the r-devel docker image and then enter it:

```sh
cd /path/to/poppr

docker pull rocker/r-devel; \
docker run --rm -ti -v $(pwd):/poppr rocker/r-devel bash
```

Notice here, there are some tags that are cryptic. Look them up yourself. Basically, in the second line, you are running the container and linking your current working directory to a folder called "poppr" inside of the container. This allows you to work on the package in the container itself and keep the changes!

### Step 4 - install the dependencies

There are some caveats to doing this thing. Things like libssl and libxml act kinda weird for whatever reason, so do this:

```sh
apt-get update; \
apt-get install -t unstable libxml2-dev; # You should hit enter after this

apt-get install -t unstable libssl-dev; # This one, too
```

After that's stuff set up, you have to install all of the necessary packages for R. Look at the gist linked above for why I'm doing two different 'install.packages' commands. 

```sh
RD -e "install.packages(c('MASS', 'lattice', 'nlme', 'mgcv', 'Matrix', 'boot', 'cluster'), .Library, repos = 'http://cran.rstudio.org')"; \
RD -e 'install.packages("devtools", repos = "http://cran.rstudio.org"); devtools::install_deps("poppr/", dependencies = TRUE)'; 
```

### Step 5 - Build and Check

One thing I didn't know is that apparently the development version of R is simply just RD:

```sh 
RD CMD build --resave-data --compact-vignettes=gs+qpdf poppr; \
RD CMD check --as-cran poppr_2.0.0.tar.gz # or whatever version you have.
```

### Step 6 - Save your self the pain, and save that container

You can commit the container and have it as is for development checking. IN A NON-DOCKER SHELL:

```sh
dock
docker ps
docker commit -m "set up poppr dependencies" b8e911f0a6bb rocker/r-devel:poppr-deps
```

and then you can exit your docker shell with

```sh
exit
```

After that, you can start from step 2 and skip to step 5 :)

> Note: from here on, start step 2 with:

```sh
cd /path/to/poppr

docker pull rocker/r-devel; \
docker run --rm -ti -v $(pwd):/poppr rocker/r-devel:poppr-deps bash
```