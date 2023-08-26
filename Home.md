# Before to start

- If you don't know anything about main glacier processes, this [website](https://www.antarcticglaciers.org/) is great to provide the basics. If you don't know anything about glacier evolution modeling, you may watch first this [video](https://youtu.be/eJNIr_0zOyk), which gives some basics. 

- IGM requires **very basic knowledges in Python** (mainly to set-up the environement), and to be a bit familiar with geographic information files (NetCDF or TIF) for provding input and analyze outputs. Number of applications can be performed by chaging parameter file without coding at all.

- **OS:** IGM was developed in a Linux environment but should be working on any system. At the time of writing, IGM worked well on Linux and Windows OS, but issues were reported for the installation of TensorFlow on mac OS.

- **Disclaimer:** IGM implements empirical physical laws, with an important amount of approximations (of any kind). Make sure to understand what you do, to explore key parameters, and interpret the results with care.

# How to start

- Running IGM consists essentially of runing a short python script `python igm-run.py`, which is made functions of the IGM python package. This documentation will help you to i) understand the parameters ii) set-up your model by listing the modules you need iii) custumize your own module for your application if it deviates from available modules.

- Running IGM examples is key for starting. If you are unfamiliar with python, I can do that with online [Colab](https://colab.research.google.com/github/jouvetg/igm2/) notebooks. Otherwise, I recommend first [installing](https://github.com/jouvetg/igm2/wiki/1.-Installation) an igm python environment on your system and starting with [examples](https://github.com/jouvetg/igm2/wiki/6.-Examples). Then, you may explore step-by-step the [IGM workflow](https://github.com/jouvetg/igm2/wiki/2.-Runing-IGM), before looking at individual IGM [modules](https://github.com/jouvetg/igm2/wiki/3.-Modules-documentation) and going further by developping your own IGM modules.




