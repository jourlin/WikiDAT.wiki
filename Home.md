Installation procedures : 
Ubuntu 22.04.1 LTS (GNU/Linux 5.14.0-1034-oem x86_64)

The following steps install all software dependencies required for both data extraction and data analysis with WikiDAT.

    Install pip (if required):

      $ sudo apt-get install python-pip

    Install or update all Python dependencies listed above:

      $ sudo pip3 install -U PyMySQL
      $ sudo pip3 install -U lxml
      $ sudo pip3 install -U requests
      $ sudo pip3 install -U beautifulsoup4
      $ sudo pip3 install -U configparser
      $ sudo pip3 install -U pyzmq
      $ sudo pip3 install -U ujson
      $ sudo pip3 install -U python-dateutil

    [Install 0MQ](http://zeromq.org/distro:debian) (ZeroMQ):

      $ sudo apt-get install libzmq3-dev
      $ sudo apt-get install redis-server
      $ sudo apt-get install p7zip-full

    Install R, then all required R packages:

      > install.packages(c('RMySQL', 'Hmisc', 'car', 'ineq', 'ggplot2', 'eha', 'zoo'), dep=T)

    Clone the latest stable version of WikiDAT on your local machine:

      $ git clone https://github.com/glimmerphoenix/WikiDAT.git

    If you are not working with virtualenv in Python, make sure that your environment variable PYTHONPATH points to the cloned WikiDAT directory:

      $ export PYTHONPATH=$PYTHONPATH:path/to/WikiDAT

    You can add this line to the end of your .bashrc file to make these changes permanent.
    
    In order to load the module named wikidat, you should launch:
`           $ cd path/to/WikiDAT
     WikiDAT$ python3 setup.py install`

   Then, change to the WikiDAT/wikidat directory. You should modify the default config.ini file to indicate a valid user and password to connect to your local database. Finally, to run the program execute the main.py file. This will run the whole process for the case of scowiki.

      WikiDAT/wikidat$ python main.py
